---
title: "트랜잭션과 동시성: ACID, 격리 수준, MVCC, 그리고 락"
date: 2026-12-14 15:30:00 +0900
categories: [Database, MySQL]
tags: [mysql, database, transaction, isolation-level, mvcc, lock, deadlock, innodb]
mermaid: true
---

[지난 글](/posts/db-optimization-basics/)에서 `UPDATE`가 훑은 범위를 잠근다는 이야기를 하다가 REPEATABLE READ라는 단어가 나왔다. 그런데 정작 격리 수준과 MVCC는 잘 모르고 있었다. 이번 글에서는 트랜잭션이 무엇을 보장하는지부터 시작한다. 동시에 실행되는 트랜잭션끼리 무엇이 보이는지(격리 수준, MVCC), 동시에 고칠 때 누가 기다리는지(락)까지 차례로 정리했다.

> 이 글의 동작 설명은 MySQL InnoDB 기준이다. DB마다 다른 부분은 따로 적었다.
{: .prompt-info }

## 1. ACID

트랜잭션이 보장하는 네 가지 성질이다.

| 성질 | 뜻 |
|---|---|
| **원자성** (Atomicity) | 트랜잭션 안의 작업은 모두 적용되거나, 하나도 적용되지 않는다. |
| **일관성** (Consistency) | 트랜잭션 전후로 DB의 규칙과 제약 조건이 항상 지켜진다. |
| **격리성** (Isolation) | 동시에 실행되는 트랜잭션들이 서로 끼어들지 않고, 하나씩 차례로 실행한 것과 같은 결과를 낸다. |
| **지속성** (Durability) | 커밋된 내용은 서버가 죽어도 남는다. |

두 가지를 덧붙여 둔다.

- **격리성은 정도를 고를 수 있다.** 완벽하게 지키면 트랜잭션을 줄 세워 실행하는 것과 같아서 동시 처리 성능이 크게 떨어진다. 그래서 DB는 어느 정도까지 지킬지 고르게 해 두었고, 그게 뒤에 나올 **격리 수준**이다.
- **지속성은 로그로 지킨다.** 커밋할 때 데이터 파일을 바로 고치는 게 아니라, 먼저 **Redo 로그**에 변경 내용을 적고 디스크에 확실히 기록한다. 서버가 죽으면 재시작할 때 이 로그로 복구한다. 로그를 먼저 쓴다고 해서 WAL(Write-Ahead Logging)이라고 부른다.

## 2. 동시에 실행하면 생기는 문제

트랜잭션 A와 B가 동시에 돈다고 하자. 격리가 약하면 세 가지 문제가 생긴다.

**Dirty Read: 커밋 안 된 값을 읽는다**

```mermaid
sequenceDiagram
    participant A as 트랜잭션 A
    participant DB as DB
    participant B as 트랜잭션 B
    B->>DB: UPDATE 잔액 = 0 (커밋 전)
    A->>DB: SELECT 잔액
    DB-->>A: 0 (확정되지 않은 값)
    B->>DB: ROLLBACK
    Note over A,B: 잔액은 원래대로인데 A는 0으로 알고 있다
```

**Non-Repeatable Read: 같은 행을 두 번 읽었는데 값이 다르다**

```mermaid
sequenceDiagram
    participant A as 트랜잭션 A
    participant DB as DB
    participant B as 트랜잭션 B
    A->>DB: SELECT 잔액
    DB-->>A: 100
    B->>DB: UPDATE 잔액 = 50, COMMIT
    A->>DB: SELECT 잔액
    DB-->>A: 50
    Note over A: 같은 트랜잭션 안에서 값이 바뀌었다
```

**Phantom Read: 같은 조건으로 두 번 조회했는데 행이 늘거나 준다**

```mermaid
sequenceDiagram
    participant A as 트랜잭션 A
    participant DB as DB
    participant B as 트랜잭션 B
    A->>DB: SELECT COUNT(*) WHERE 만료일이 오늘 이전
    DB-->>A: 10건
    B->>DB: INSERT 만료된 쿠폰, COMMIT
    A->>DB: SELECT COUNT(*) WHERE 만료일이 오늘 이전
    DB-->>A: 11건
    Note over A: 없던 행(유령)이 나타났다
```

Non-Repeatable Read는 **있던 행의 값**이 바뀌는 것이고, Phantom Read는 **행 자체가** 새로 생기거나 사라지는 것이다.

## 3. 격리 수준

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | 생김 | 생김 | 생김 |
| READ COMMITTED | 막음 | 생김 | 생김 |
| REPEATABLE READ | 막음 | 막음 | 표준상 생김 (InnoDB는 대부분 막음) |
| SERIALIZABLE | 막음 | 막음 | 막음 |

아래로 갈수록 안전하지만 동시 처리 성능은 떨어진다.

- **READ UNCOMMITTED**: 커밋 안 된 값까지 보인다. 거의 쓰지 않는다.
- **READ COMMITTED**: 커밋된 값만 보인다. Oracle과 PostgreSQL의 기본값이다.
- **REPEATABLE READ**: 트랜잭션 안에서는 처음 읽은 값이 끝까지 똑같이 보인다. **MySQL InnoDB의 기본값**이다.
- **SERIALIZABLE**: InnoDB에서는 일반 `SELECT`도 공유 잠금을 걸어 사실상 줄 세워 실행한다.

여기서 궁금했던 점은 READ COMMITTED와 REPEATABLE READ가 **잠금 없이** 어떻게 "커밋된 것만", "처음 본 그대로"를 보여 주느냐였다. 그 답이 MVCC다.

## 4. MVCC

### 핵심 아이디어

MVCC(Multi-Version Concurrency Control)는 **한 행의 여러 버전을 보관해 두고, 읽는 트랜잭션에게는 그 트랜잭션이 봐야 할 버전을 보여 주는 방식**이다. 그래서 읽기는 쓰기를 기다리지 않고, 쓰기도 읽기를 기다리지 않는다.

### 여러 버전을 보관하는 방법: Undo 로그

InnoDB의 각 행에는 숨은 칸이 있다.

- `DB_TRX_ID`: 이 행을 마지막으로 바꾼 트랜잭션 번호
- `DB_ROLL_PTR`: 바꾸기 전 버전이 있는 **Undo 로그**를 가리키는 포인터

`UPDATE`를 하면 테이블의 행은 새 값으로 바뀌고, 이전 값은 Undo 로그에 남아 사슬처럼 이어진다.

```mermaid
flowchart LR
    T["테이블의 행<br/>잔액 = 50<br/>trx 200 (최신)"] --> U1["Undo<br/>잔액 = 100<br/>trx 150"]
    U1 --> U2["Undo<br/>잔액 = 80<br/>trx 90"]
```

Undo 로그는 원래 롤백용이다. 롤백할 때 이 사슬을 따라가 이전 값으로 되돌린다. MVCC는 이걸 읽기에도 재활용한다.

### 어떤 버전을 보여 줄지 정하는 것: Read View

트랜잭션이 읽을 때 **Read View(스냅숏)**를 만든다. Read View에는 "이 시점에 이미 커밋된 트랜잭션이 어디까지인가"가 담긴다. 행을 읽을 때는 이렇게 판단한다.

1. 행의 `trx_id`가 내 Read View 기준으로 이미 커밋된 트랜잭션이면 이 버전을 보여 준다.
2. 아니면(아직 진행 중이거나 나보다 나중에 시작했으면) Undo 사슬을 따라 이전 버전으로 가서 다시 판단한다.

### 격리 수준의 차이는 "Read View를 언제 만드느냐"

이 글에서 가장 중요한 부분이다.

| 격리 수준 | Read View를 만드는 때 | 결과 |
|---|---|---|
| READ COMMITTED | `SELECT` 문마다 새로 만든다 | 매번 그 순간의 최신 커밋 값이 보인다 |
| REPEATABLE READ | 트랜잭션의 첫 `SELECT` 때 한 번 만들고 계속 쓴다 | 끝까지 같은 스냅숏이 보인다 |

앞의 Non-Repeatable Read 예시에 적용해 보면 이렇다.

```mermaid
sequenceDiagram
    participant A as 트랜잭션 A
    participant DB as DB
    participant B as 트랜잭션 B
    A->>DB: SELECT 잔액
    Note over DB: A의 Read View 생성
    DB-->>A: 100
    B->>DB: UPDATE 잔액 = 50, COMMIT
    Note over DB: 테이블은 50, Undo에 100
    A->>DB: SELECT 잔액
    alt READ COMMITTED
        Note over DB: 새 Read View에서는 B가 커밋됨
        DB-->>A: 50
    else REPEATABLE READ
        Note over DB: 처음 Read View에서는 B가 커밋 전이라 Undo를 따라감
        DB-->>A: 100
    end
```

### 그런데 UPDATE는 왜 잠금을 거나

스냅숏을 읽는 건 일반 `SELECT`뿐이다. 이걸 **일관된 읽기(consistent read)**라고 한다.

`UPDATE`, `DELETE`, `SELECT ... FOR UPDATE`는 **현재 읽기(current read)**를 한다. 과거 버전을 고칠 수는 없으니 항상 최신 커밋 값을 읽고, 그 행에 잠금을 건다.

```mermaid
sequenceDiagram
    participant A as 사용자 A
    participant DB as DB
    participant B as 사용자 B
    A->>DB: UPDATE 쿠폰 1번 (행 잠금)
    B->>DB: SELECT 쿠폰 1번
    DB-->>B: Undo의 이전 버전 (기다리지 않음)
    B->>DB: UPDATE 쿠폰 1번
    Note over B: 현재 읽기라 A의 잠금이 풀리기를 기다림
    A->>DB: COMMIT (잠금 해제)
    DB-->>B: UPDATE 진행
```

지난 글의 쿠폰 만료 배치로 말하면 이렇다. 배치가 `UPDATE`로 쿠폰 행을 잠그고 있어도 다른 요청의 일반 `SELECT`는 막히지 않는다. 같은 쿠폰을 `UPDATE`하려는 요청만 기다린다.

### InnoDB의 REPEATABLE READ에서 Phantom이 대부분 막히는 이유

- **일반 `SELECT`**: 스냅숏을 읽으니 나중에 들어온 행은 처음부터 안 보인다.
- **잠금 읽기(`UPDATE`, `FOR UPDATE`)**: 넥스트 키 락으로 조회 범위의 **틈(gap)까지 잠가서** 다른 트랜잭션이 그 범위에 `INSERT`하지 못하게 막는다.

다만 한 트랜잭션 안에서 스냅숏 읽기와 현재 읽기를 섞으면 어긋날 수 있다. 일반 `SELECT`로는 10건이 보였는데, `UPDATE`는 최신 데이터를 대상으로 하니 11건이 바뀔 수 있다. 그래서 "MySQL REPEATABLE READ에서는 팬텀이 완전히 없다"는 말은 정확하지 않다.

### 긴 트랜잭션은 MVCC의 적

오래 열려 있는 트랜잭션이 하나라도 있으면, 그 트랜잭션의 Read View가 볼 수도 있는 옛 버전을 지울 수 없다. Undo 로그가 계속 쌓이고, 다른 조회들도 긴 Undo 사슬을 따라가느라 느려진다. `SHOW ENGINE INNODB STATUS`의 History list length로 확인할 수 있다. 트랜잭션을 짧게 유지하라는 말은 잠금뿐 아니라 MVCC 때문이기도 하다.

## 5. 락: 동시에 고칠 때 누가 기다리나

격리 수준이 "무엇이 보이느냐"를 다룬다면, 락은 "동시에 고칠 때 누가 기다리느냐"를 다룬다. 두 사용자가 재고가 10개인 상품을 동시에 하나씩 산다고 해 보자.

### 아무 대책이 없을 때: Lost Update

```mermaid
sequenceDiagram
    participant A as 사용자 A
    participant DB as DB
    participant B as 사용자 B
    A->>DB: SELECT 재고
    DB-->>A: 10
    B->>DB: SELECT 재고
    DB-->>B: 10
    Note over A: 10 - 1 = 9 계산
    A->>DB: UPDATE 재고 = 9, COMMIT
    Note over B: 10 - 1 = 9 계산
    B->>DB: UPDATE 재고 = 9, COMMIT
    Note over A,B: 2개 팔렸는데 재고는 9 (A의 변경이 사라짐)
```

REPEATABLE READ여도 생긴다. 두 `SELECT`가 모두 잠금 없는 스냅숏 읽기이기 때문이다. **격리 수준이 막아 주지 않는 문제**라서 락으로 해결해야 한다.

### 해결 1. 원자적 UPDATE

계산을 애플리케이션이 아니라 DB에 맡긴다.

```sql
UPDATE product SET stock = stock - 1 WHERE id = 1 AND stock > 0;
```

```mermaid
sequenceDiagram
    participant A as 사용자 A
    participant DB as DB
    participant B as 사용자 B
    A->>DB: UPDATE 재고 = 재고 - 1 (행 잠금)
    B->>DB: UPDATE 재고 = 재고 - 1
    Note over B: A의 잠금이 풀리기를 기다림
    A->>DB: COMMIT (재고 9)
    DB-->>B: 최신 값 9를 읽어 8로 변경
    B->>DB: COMMIT (재고 8)
```

`UPDATE`는 현재 읽기라서 최신 값을 기준으로 차례대로 처리된다. 단순한 증감이면 이게 가장 간단하다.

### 해결 2. 비관적 락

**충돌이 자주 생긴다고 보고, 읽을 때부터 잠근다.**

```sql
SELECT stock FROM product WHERE id = 1 FOR UPDATE;
```

```mermaid
sequenceDiagram
    participant A as 사용자 A
    participant DB as DB
    participant B as 사용자 B
    A->>DB: SELECT 재고 FOR UPDATE (행 잠금)
    DB-->>A: 10
    B->>DB: SELECT 재고 FOR UPDATE
    Note over B: A의 잠금이 풀리기를 기다림
    A->>DB: UPDATE 재고 = 9
    A->>DB: COMMIT (잠금 해제)
    DB-->>B: 9 (최신 값)
    B->>DB: UPDATE 재고 = 8
    B->>DB: COMMIT
```

- **장점**: 확실하다. 읽은 값을 바탕으로 복잡한 검사(잔액 확인, 여러 테이블 수정)를 해도 안전하다.
- **단점**: 기다리는 시간이 생기고, 잠금을 여러 개 잡으면 데드락 위험이 생긴다.
- **맞는 곳**: 충돌이 잦고 실패하면 안 되는 곳(재고, 잔액, 좌석 예약).

### 해결 3. 낙관적 락

**충돌이 드물다고 보고, 잠그지 않고 진행하다가 쓸 때 확인한다.** DB의 잠금 기능이 아니라 애플리케이션이 **버전 컬럼**으로 구현한다(JPA의 `@Version`).

```sql
UPDATE product SET stock = 9, version = version + 1
WHERE id = 1 AND version = 3;   -- 그 사이 누가 바꿨으면 0건
```

```mermaid
sequenceDiagram
    participant A as 사용자 A
    participant DB as DB
    participant B as 사용자 B
    A->>DB: SELECT 재고, 버전
    DB-->>A: 10, 버전 3
    B->>DB: SELECT 재고, 버전
    DB-->>B: 10, 버전 3
    A->>DB: UPDATE 재고 = 9, 버전 = 4 WHERE 버전 = 3
    DB-->>A: 1건 성공
    B->>DB: UPDATE 재고 = 9, 버전 = 4 WHERE 버전 = 3
    DB-->>B: 0건 (버전이 이미 4)
    Note over B: 충돌로 판단하고 다시 읽어서 재시도
    B->>DB: SELECT 재고, 버전
    DB-->>B: 9, 버전 4
    B->>DB: UPDATE 재고 = 8, 버전 = 5 WHERE 버전 = 4
    DB-->>B: 1건 성공
```

- **장점**: 잠금 대기가 없어 충돌이 드물면 빠르다.
- **단점**: 충돌이 잦으면 재시도가 계속 생겨 오히려 느려진다. 재시도 로직을 직접 짜야 한다.
- **맞는 곳**: 충돌이 드문 곳(게시글 수정, 설정 변경).

| | 비관적 락 | 낙관적 락 |
|---|---|---|
| 가정 | 충돌이 자주 생긴다 | 충돌은 드물다 |
| 언제 막나 | 읽을 때부터 잠근다 | 쓸 때 버전을 확인한다 |
| 충돌 시 | 뒤에 온 쪽이 기다린다 | 뒤에 온 쪽이 실패하고 재시도한다 |
| 구현 | DB 잠금(`FOR UPDATE`) | 애플리케이션(버전 컬럼) |

## 6. 데드락

잠금을 여러 개 잡다 보면 서로가 서로를 기다리는 상황이 생긴다. 사용자 A는 1번 → 2번 상품 순서로, 사용자 B는 2번 → 1번 순서로 재고를 잠근다고 해 보자.

```mermaid
sequenceDiagram
    participant A as 사용자 A
    participant DB as DB
    participant B as 사용자 B
    A->>DB: 1번 상품 잠금
    B->>DB: 2번 상품 잠금
    A->>DB: 2번 상품 잠금 요청
    Note over A: B가 2번을 쥐고 있어 기다림
    B->>DB: 1번 상품 잠금 요청
    Note over B: A가 1번을 쥐고 있어 기다림
    Note over DB: 서로를 기다리는 고리 발견 (데드락)
    DB-->>B: 데드락 에러, B를 롤백
    Note over DB: B의 잠금이 풀림
    DB-->>A: 2번 상품 잠금 획득, 진행
```

### 발생 조건 네 가지

네 가지가 **동시에** 성립해야 생긴다.

1. **상호 배제**: 자원을 한 번에 하나만 쓸 수 있다.
2. **점유 대기**: 자원을 쥔 채 다른 자원을 기다린다.
3. **비선점**: 남이 쥔 자원을 뺏을 수 없다.
4. **순환 대기**: A는 B를, B는 A를 기다린다.

### 운영체제만의 문제가 아니다

데드락은 운영체제 과목에서 처음 배우지만 OS만의 문제는 아니다. 자원을 독점하고 기다리는 구조가 있으면 어디서든 생긴다.

| 위치 | 자원 | 누가 처리하나 |
|---|---|---|
| 운영체제 | 파일, 장치, 커널 잠금 | OS (대부분 사실상 방치) |
| 애플리케이션 | 자바 `synchronized`, `ReentrantLock` | 아무도 안 풀어 준다. 스레드 덤프로 찾아 코드를 고친다 |
| DB | 행 잠금, 테이블 잠금 | DB가 감지해서 한쪽을 롤백 |
| 분산 시스템 | 분산 락(Redis 등) | 보통 타임아웃 |

DB 데드락은 DB 엔진 안에서 일어나는 일이라 OS는 전혀 모른다. InnoDB는 "누가 누구를 기다리나"를 그래프(wait-for graph)로 관리하다가 고리가 생기면 데드락으로 보고, 되돌릴 작업이 적은 쪽을 롤백한다. 그래서 애플리케이션은 데드락 에러를 받으면 재시도할 수 있어야 한다. 어떤 쿼리끼리 부딪혔는지는 `SHOW ENGINE INNODB STATUS`의 `LATEST DETECTED DEADLOCK`에서 볼 수 있다.

### 줄이는 방법

- **잠금 순서를 통일한다.** 위 예시에서 둘 다 1번 → 2번 순서로 잠갔다면 B는 1번에서 기다렸을 뿐 고리가 생기지 않는다. 순환 대기 조건을 깨는 방법이다.
- **트랜잭션을 짧게 한다.** 잠금을 쥐고 있는 시간이 짧을수록 겹칠 확률이 줄어든다.
- **인덱스로 잠금 범위를 줄인다.** 맞는 인덱스가 없으면 InnoDB는 훑은 행을 전부 잠근다([지난 글](/posts/db-optimization-basics/) 참고). 잠근 범위가 넓을수록 다른 트랜잭션과 부딪히기 쉽다.

## 7. MVCC는 낙관적 락인가?

정리하면서 든 의문이다. MVCC도 버전을 쓰고 읽을 때 잠그지 않으니 낙관적 락의 한 형태가 아닐까?

답은 **아니다**. 둘이 다루는 충돌이 다르다.

- **MVCC**: **읽기와 쓰기**가 부딪히지 않게 하는 기술이다.
- **낙관적·비관적 락**: **쓰기와 쓰기**가 부딪힐 때의 대응 전략이다.

결정적인 근거는 Lost Update다. InnoDB가 MVCC로 낙관적 락을 하는 거라면, 사용자 B가 `UPDATE`할 때 "내가 읽은 뒤 A가 바꿨다"며 실패해야 한다. 실제로는 A의 잠금이 풀리기를 기다렸다가 그냥 덮어쓴다. 그래서 InnoDB는 **읽기는 MVCC, 쓰기는 비관적 잠금**을 조합한 구조다.

DB마다 다르다는 점도 재미있다. PostgreSQL은 REPEATABLE READ 이상에서 내 스냅숏 이후 다른 트랜잭션이 고친 행을 `UPDATE`하려 하면 에러를 내고 실패시킨다(`could not serialize access due to concurrent update`). 이건 낙관적 방식에 가깝다.

동시성 제어를 두 축으로 나눠 보면 깔끔해진다.

- **축 1. 버전을 몇 개 두나**: 하나만(단일 버전) vs 여러 개(MVCC)
- **축 2. 쓰기 충돌을 어떻게 다루나**: 잠금으로 미리 막기(비관적) vs 일단 진행하고 나중에 검사(낙관적)

MVCC는 축 1의 선택이라 축 2의 어느 쪽과도 조합할 수 있다. InnoDB는 MVCC + 잠금, PostgreSQL의 SERIALIZABLE은 MVCC + 낙관적 검사다.

## 정리

> - **ACID** 중 격리성은 정도를 고를 수 있고, 그게 **격리 수준**이다.
> - 격리 수준은 **무엇이 보이느냐**를 정한다. InnoDB는 이를 **MVCC**로 구현하고, READ COMMITTED와 REPEATABLE READ의 차이는 **Read View를 언제 만드느냐**다.
> - 일반 `SELECT`는 스냅숏을 읽어 기다리지 않는다. `UPDATE`·`FOR UPDATE`는 최신 값을 읽고 잠근다.
> - **락**은 동시에 고칠 때 **누가 기다리느냐**를 정한다. Lost Update는 격리 수준이 막아 주지 않으니 원자적 UPDATE, 비관적 락, 낙관적 락 중에 고른다.
> - **데드락**은 잠금 순서 통일, 짧은 트랜잭션, 인덱스로 줄이고, 생기면 재시도한다.
{: .prompt-tip }
