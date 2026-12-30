# [MySQL 심화] InnoDB 인덱스와 커버링 인덱스 — 실행 계획에서 병목을 읽는 법

인덱스는 걸려 있는데 쿼리는 여전히 느립니다. `EXPLAIN`을 찍어 보면 `Using index`, `Using where`, `Using index condition`, `Using filesort` 가 뒤섞여 나오는데, 어느 값이 비싼 작업이고 무엇을 고쳐야 하는지 알기 어렵습니다. "인덱스만 타면 빠르다"는 말만으로는 왜 같은 인덱스에서 어떤 쿼리는 10ms에 끝나고 어떤 쿼리가 수 초를 쓰는지 설명되지 않습니다.

이전 글 [인덱스 — SELECT가 느릴 때 개발자가 할 수 있는 것](https://find-marshmello.tistory.com/253)과 개발 블로그의 [MySQL 대량 데이터 쿼리 최적화](https://find-marshmello.blogspot.com/2026/12/mysql-explain-n1.html) 글에서는 B-Tree와 복합 인덱스의 기본, 커버링 인덱스의 정의 정도를 다뤘습니다. 이 글은 그 위에서 InnoDB가 인덱스와 행을 실제로 어떻게 저장하고 읽는지, `EXPLAIN`의 각 컬럼이 무엇을 말하는지, 그리고 커버링 인덱스가 성립하는 조건과 깨지는 지점을 정리합니다.

본 아티클에서는 InnoDB의 클러스터드 인덱스와 보조 인덱스 구조에서 출발해, `EXPLAIN`의 `type`·`key_len`·`Extra`를 읽는 순서, 커버링 인덱스와 ICP(Index Condition Pushdown)를 구분하는 법, 카디널리티·컬럼 순서·묵시적 형변환·인덱스 머지·`ORDER BY`·`OFFSET` 페이징에서 병목이 생기는 원인과 대응을 분석합니다.

이 글의 근거는 MySQL 8.4 Reference Manual(8.0과 공통되는 내용 포함)이며 2026-12-31 기준으로 확인했습니다. 필자가 별도의 벤치마크를 돌려 수치를 측정한 것은 아니며, 본문의 `EXPLAIN` 출력은 설명을 위해 만든 예시로 실제 측정값이 아닙니다. 예제 스키마와 SQL은 MySQL 8.0/8.4 InnoDB를 기준으로 한 설명용 코드입니다.

---

## 1. InnoDB 인덱스의 구조 — 행은 클러스터드 인덱스에, PK는 보조 인덱스에

커버링 인덱스가 왜 "테이블을 안 간다"고 말하는지 알려면, InnoDB에서 테이블과 인덱스가 물리적으로 무엇을 뜻하는지부터 봐야 합니다.

### 1.1 클러스터드 인덱스가 곧 테이블이다

InnoDB 테이블은 각자 **클러스터드 인덱스(clustered index)** 라는 특별한 인덱스를 하나 갖고, 그 인덱스가 **행 데이터 자체를 저장**합니다. 매뉴얼은 보통 클러스터드 인덱스가 기본 키(PRIMARY KEY)와 같은 것이라고 설명합니다.

- 테이블에 `PRIMARY KEY`를 정의하면 InnoDB는 그것을 클러스터드 인덱스로 씁니다. 매뉴얼은 테이블마다 기본 키를 정의하라고 권합니다.
- `PRIMARY KEY`가 없으면 모든 키 컬럼이 `NOT NULL`인 첫 번째 `UNIQUE` 인덱스를 클러스터드 인덱스로 씁니다.
- 둘 다 없으면 `GEN_CLUST_INDEX`라는 숨은 클러스터드 인덱스를 6바이트 행 ID로 만들어 씁니다. 이 행 ID는 삽입 순서대로 증가합니다.

그래서 클러스터드 인덱스의 리프 페이지에는 인덱스 키만 있는 것이 아니라 행의 모든 컬럼과 트랜잭션 관련 헤더가 함께 들어 있습니다. "테이블을 읽는다"는 것은 사실상 클러스터드 인덱스 B-tree의 리프 페이지를 읽는다는 뜻입니다.

### 1.2 보조 인덱스 한 레코드에는 PK가 함께 저장된다

클러스터드 인덱스가 아닌 인덱스는 **보조 인덱스(secondary index)** 입니다. 매뉴얼은 InnoDB 보조 인덱스의 각 레코드가 **인덱스로 지정한 컬럼**과 함께 **그 행의 기본 키 컬럼**을 저장한다고 명시합니다. InnoDB는 그 PK 값을 다시 클러스터드 인덱스에 조회해 실제 행을 찾습니다.

여기서 실무에 바로 영향을 주는 사실이 세 가지 나옵니다.

- **보조 인덱스만으로 PK를 조회할 수 있습니다.** `SELECT id FROM orders WHERE store_id = 'S001'` 처럼 선택한 컬럼이 PK뿐이면, 보조 인덱스 레코드에 이미 PK가 있으므로 테이블(클러스터드 인덱스)을 다시 조회하지 않습니다. 매뉴얼도 InnoDB 보조 인덱스는 PK를 함께 저장하므로 쿼리가 PK를 선택해도 보조 인덱스가 선택 컬럼을 커버할 수 있다고 설명합니다.
- **PK가 길면 모든 보조 인덱스가 커집니다.** 매뉴얼은 "기본 키가 길면 보조 인덱스가 더 많은 공간을 쓰므로 짧은 기본 키가 유리하다"고 적고 있습니다. UUID 문자열을 PK로 쓰는 테이블에서 보조 인덱스를 여러 개 걸면 인덱스 크기가 눈에 띄게 불어납니다.
- **보조 인덱스에서 행을 찾는 것은 PK 순서대로의 랜덤 조회입니다.** 보조 인덱스는 자기 키 순서로 정렬돼 있지만, 그 키에 딸린 PK 값은 정렬 순서와 무관합니다. 그래서 범위 스캔 결과만큼 클러스터드 인덱스를 하나씩 찾으면 페이지 접근이 튀게 됩니다. 이 문제를 줄이는 최적화가 MRR(Multi-Range Read)이고, 2.3절 표와 3.5절에서 다룹니다.

### 1.3 B-tree 페이지와 정렬 — 랜덤 I/O가 생기는 자리

매뉴얼에 따르면 공간 인덱스를 제외한 InnoDB 인덱스는 B-tree이고, 인덱스 레코드는 B-tree의 리프 페이지에 저장됩니다. **기본 페이지 크기는 16KB**이며, 이 값은 인스턴스를 초기화할 때 `innodb_page_size`로 정해집니다.

- 새 레코드가 클러스터드 인덱스에 삽입될 때 InnoDB는 향후 삽입과 수정을 위해 페이지의 1/16을 비워 둡니다. 키가 순서대로(오름차순 또는 내림차순) 들어오면 페이지는 약 15/16까지 차고, 무작위 순서로 들어오면 1/2에서 15/16 사이로 찹니다.
- 인덱스를 만들거나 다시 만들 때는 정렬된 인덱스 빌드(sorted index build)를 하며, `innodb_fill_factor`가 각 페이지를 얼마나 채울지 정합니다.
- 페이지의 채움 정도가 `MERGE_THRESHOLD`(지정하지 않으면 기본 50%) 아래로 떨어지면 InnoDB는 인덱스 트리를 합치려고 시도합니다.

이 구조에서 자연스럽게 따라오는 결론은 **순차 키(PK AUTO_INCREMENT)와 범위 스캔은 페이지를 순서대로 읽지만, 보조 인덱스로 여러 행을 찾아갈 때는 클러스터드 인덱스 페이지를 여기저기 읽는다**는 것입니다. 뒤에서 보게 될 "커버링 인덱스가 빠른 이유"와 "테이블이 커지면 옵티마이저가 인덱스를 포기하는 이유"는 모두 이 비용 구조에서 나옵니다.

**표 1.1 클러스터드 인덱스와 보조 인덱스 비교**

| 구분 | 클러스터드 인덱스 | 보조 인덱스 |
|---|---|---|
| 저장하는 것 | 행 전체 데이터 | 인덱스 컬럼 + 기본 키 컬럼 |
| 개수 | 테이블당 하나 | 여러 개 가능 |
| 선택 기준 | PRIMARY KEY, 없으면 첫 UNIQUE NOT NULL, 없으면 숨은 GEN_CLUST_INDEX | `CREATE INDEX`로 지정한 인덱스 |
| 리프 순서 | 기본 키 순서 | 인덱스 컬럼 순서 |
| 행을 찾을 때 | 리프에서 바로 행을 읽음 | 리프에서 PK를 얻고 클러스터드 인덱스를 한 번 더 조회 |
| 커버링에 쓰일 때 | 선택 컬럼이 모두 PK이면 커버링으로 볼 수 있음 | 인덱스 컬럼 + PK만 선택하면 커버링 |

---

## 2. EXPLAIN 한 줄에서 병목을 읽는 순서

`EXPLAIN`은 MySQL이 어떤 순서로 테이블을 읽고 어떤 인덱스를 쓸지 보여 주는 실행 계획입니다. 컬럼이 많지만, 병목을 판단할 때는 **`type` → `key`·`key_len` → `rows`·`filtered` → `Extra`** 순서로 보면 됩니다.

### 2.1 type — 접근 경로

매뉴얼은 `type`을 좋은 순서부터 나쁜 순서로 나열합니다: `system`, `const`, `eq_ref`, `ref`, `fulltext`, `ref_or_null`, `index_merge`, `unique_subquery`, `index_subquery`, `range`, `index`, `ALL`.

| type | 의미 | 실무 해석 |
|---|---|---|
| `const` | PK나 UNIQUE의 모든 부분을 상수와 비교해 최대 1건 | 단건 조회의 정상 경로 |
| `eq_ref` | 조인에서 이전 테이블 행마다 PK/UNIQUE NOT NULL로 정확히 1건 | 조인의 정상 경로 |
| `ref` | 인덱스의 왼쪽 접두부 또는 비유니크 인덱스로 여러 건 | 목록 조회의 일반 경로 |
| `range` | 인덱스 값 구간으로 범위 조회 | 범위 조건이 인덱스를 탔는지 확인 |
| `index` | 인덱스 트리 전체 스캔. 커버링이면 `Using index`, 아니면 인덱스 순서로 행을 찾는 전체 스캔 | `index`라는 이름 때문에 좋아 보이지만 전체를 읽는 것은 느리다 |
| `ALL` | 테이블 전체 스캔 | 필터가 거의 전부를 걸러내지 않으면 옵티마이저의 선택일 수 있음 |

`index`는 `ALL`과 비슷하지만 인덱스 트리를 스캔한다는 점만 다릅니다. 매뉴얼은 커버링 인덱스라서 인덱스 트리만 스캔하면 `Using index`가 붙고 인덱스가 보통 테이블 데이터보다 작아서 `ALL`보다 빠른 경우가 많다고 설명합니다. 반대로 `Using index`가 없는 `index`는 인덱스 순서대로 행을 찾아가는 전체 스캔이므로 "인덱스를 탔다"는 이유로 안심하면 안 됩니다.

### 2.2 key와 key_len — 어느 인덱스를 몇 컬럼까지 썼나

- `possible_keys`는 옵티마이저가 후보로 본 인덱스, `key`는 실제로 고른 인덱스입니다.
- `key_len`은 **복합 인덱스에서 실제로 몇 번째 컬럼까지 사용했는지**를 보여 줍니다. 매뉴얼은 `key_len`으로 다중 컬럼 키의 몇 부분이 쓰였는지 판단할 수 있다고 설명하며, `NULL`이 허용되는 컬럼은 저장 형식 때문에 키 길이가 하나 더 크다고 적고 있습니다.
- `key`가 `NULL`이면 인덱스를 쓰지 않았다는 뜻입니다.
- 재미있는 예외가 하나 있습니다. 매뉴얼에 따르면 **`key`는 `possible_keys`에 없는 인덱스 이름일 수 있습니다.** 조회 조건으로는 쓸 인덱스가 없지만, 선택한 컬럼을 모두 담은 다른 인덱스가 커버링으로 동작한다면 옵티마이저는 그 인덱스 전체 스캔을 고릅니다. "후보에도 없던 인덱스가 key로 나왔다"는 것은 커버링이 동작했다는 신호일 수 있습니다.

**예시 schema**

```sql
CREATE TABLE orders (
  id          BIGINT       NOT NULL AUTO_INCREMENT,
  store_id    VARCHAR(20)  NOT NULL,
  status      VARCHAR(20)  NOT NULL,
  order_date  DATE         NOT NULL,
  amount      BIGINT       NOT NULL,
  customer_id BIGINT       NOT NULL,
  memo        VARCHAR(500) NULL,
  PRIMARY KEY (id),
  KEY idx_store_status_date (store_id, status, order_date),
  KEY idx_customer (customer_id),
  KEY idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

이 테이블에서 세 컬럼을 모두 조건으로 쓰는 쿼리를 보겠습니다.

```sql
EXPLAIN
SELECT id, store_id, order_date, amount
FROM orders
WHERE store_id = 'S001'
  AND status = 'CONFIRMED'
  AND order_date BETWEEN '2026-01-01' AND '2026-03-31'
ORDER BY order_date DESC
LIMIT 20;
```

| id | select_type | table | type | possible_keys | key | key_len | ref | rows | filtered | Extra |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | SIMPLE | orders | range | idx_store_status_date | idx_store_status_date | 165 | NULL | 1240 | 100.00 | — |

(`rows`와 `key_len`은 설명을 위한 예시 값입니다. `store_id`·`status`가 `utf8mb4` `VARCHAR(20) NOT NULL`으로 각각 81바이트, `order_date`가 `DATE`로 3바이트여서 세 컬럼을 모두 쓰면 165바이트가 됩니다.)

이 한 줄에서 읽을 수 있는 것은 다음과 같습니다.

1. `type`이 `range`이므로 `store_id`와 `status`의 등호 조건에 `order_date` 구간 조건까지 인덱스로 좁혔다.
2. `key_len`이 165이므로 인덱스의 세 컬럼을 모두 썼다.
3. 그런데 `Extra`가 비어 있습니다. 선택한 `amount`가 인덱스에 없으므로, 조건에 맞는 행마다 클러스터드 인덱스를 한 번씩 조회해 `amount`를 읽었다는 뜻입니다. `Using index`가 없는 이유가 바로 이것입니다. (`id`는 PK로서 보조 인덱스에 이미 들어 있습니다.) 아래 3.3절에서 이 인덱스를 넓혔을 때와 비교합니다.
4. `rows`는 InnoDB가 통계로 추정한 검사 대상 행 수이며 매뉴얼도 InnoDB의 `rows`는 추정치라고 밝힙니다.

### 2.3 Extra — Using index, Using where, Using index condition, Using filesort, Using temporary

`Extra`는 "그래서 실제로 어떤 부가 작업이 일어났는가"를 알려 주는 컬럼입니다. 매뉴얼은 쿼리를 빠르게 하려면 `Using filesort`와 `Using temporary`를 경계하라고 먼저 말합니다.

**표 2.1 자주 만나는 Extra 값 비교**

| Extra | 매뉴얼의 의미 | 지금 테이블(클러스터드 인덱스)을 읽었나 | 읽는 법과 다음 행동 |
|---|---|---|---|
| `Using index` | 인덱스 트리 정보만으로 컬럼을 가져옴. 테이블로 추가 조회하지 않음 | 아니오 | 커버링 인덱스가 동작함. 인덱스만으로 응답했는지 확인 |
| `Using where` | `WHERE` 조건으로 행을 제한. 엔진이 넘긴 행을 서버가 거름 | 조건에 따라 다름 | 인덱스로 좁히지 못한 조건이 남아 있음. 인덱스 컬럼인지, 범위로 바꿀 수 있는지 확인 |
| `Using index condition` | 인덱스 튜플을 먼저 읽어 인덱스 컬럼만으로 조건을 검사한 뒤 필요한 행만 테이블에서 읽음(ICP) | 조건을 통과한 행은 읽음 | 커버링이 아님. `Using index`와 완전히 다른 상태 |
| `Using filesort` | 정렬을 위해 추가 패스를 함. 조건에 맞는 행의 정렬 키와 행 포인터를 모아 정렬 | 예 | `ORDER BY`가 인덱스 순서와 맞는지 확인. 인덱스로 정렬을 없앨 수 있는지 판단 |
| `Using temporary` | 결과를 담을 임시 테이블을 만듦. 보통 `GROUP BY`와 `ORDER BY`가 다른 컬럼을 나열할 때 생김 | 예 | `GROUP BY`·`DISTINCT`와 인덱스 순서를 맞출 수 있는지 확인 |
| `Using index for group-by` | `GROUP BY`·`DISTINCT`에 필요한 컬럼을 인덱스만으로 꺼내고 그룹마다 적은 인덱스 엔트리만 읽음 | 아니오 | 그룹 조회에 인덱스가 잘 맞은 상태 |
| `Using index for skip scan` | Skip Scan 접근 방식 사용 | 아니오 | 복합 인덱스 앞 컬럼이 빠진 쿼리에서 옵티마이저가 건너뛰며 읽음 |
| `Using MRR` | Multi-Range Read 최적화로 행을 읽음 | 예 | 보조 인덱스 범위 스캔 뒤 PK 순서로 행을 읽어 랜덤 접근을 줄임 |
| `Using union(...)`, `Using intersect(...)`, `Using sort_union(...)` | `index_merge` 타입에서 여러 인덱스 스캔을 합침 | 조건에 따라 다름 | `key`에 여러 인덱스가 나열됨. 하나의 복합 인덱스로 대체할 수 있는지 검토 |

여기서 가장 자주 오해하는 것이 `Using index`와 `Using index condition`입니다.

- `Using index`는 "인덱스만 읽고 끝냈다"는 뜻입니다.
- `Using index condition`은 "인덱스 컬럼으로 조건을 먼저 걸러서 테이블 조회 횟수를 줄였다"는 뜻일 뿐, 조건을 통과한 행은 클러스터드 인덱스에서 읽습니다.

매뉴얼도 ICP가 쓰이면 `Extra`에 `Using index condition`이 나오고, 전체 행을 읽어야 하므로 `Using index`는 나오지 않는다고 못 박고 있습니다.

또 하나, `Using where`가 없다고 해서 필터가 없다는 뜻은 아닙니다. `Using where`는 "다음 테이블로 넘기거나 클라이언트로 보내기 전에 `WHERE` 절로 행을 제한"할 때 붙는 값입니다. 인덱스 범위 자체가 조건을 만족해서 별도 서버 필터가 필요 없으면 표시되지 않습니다.

### 2.4 rows와 filtered, 그리고 EXPLAIN ANALYZE

- `rows`는 MySQL이 "이 쿼리를 실행하려면 살펴봐야 한다고 믿는 행 수"의 추정치이고, `filtered`는 테이블 조건으로 걸러지는 비율의 추정치(%)입니다. 매뉴얼은 `rows × filtered`가 다음 테이블과 조인되는 행 수라고 설명합니다.
- 추정은 통계에 기반하므로 틀릴 수 있습니다. InnoDB의 `rows`는 항상 정확하지는 않습니다.
- 그래서 "추정이 맞았는지"를 보려면 `EXPLAIN ANALYZE`를 씁니다. 매뉴얼의 문법은 `EXPLAIN ANALYZE [FORMAT = TREE] select_statement`이고, `FORMAT=TREE` 출력은 해시 조인 사용 여부까지 보여 주는 유일한 형식입니다.

```text
-> Limit: 20 row(s)  (cost=1245.2 rows=20) (actual time=1.82..1.90 rows=20 loops=1)
    -> Filter: (...)
        -> Index range scan on orders using idx_store_status_date
```

(`EXPLAIN ANALYZE` 출력은 실제로 실행해 측정한 시간과 행 수를 보여 줍니다. 위 출력은 형식을 설명하기 위한 예시입니다.)

실무에서는 `EXPLAIN`으로 **어떤 경로를 골랐는지** 보고, `EXPLAIN ANALYZE`로 **그 경로가 실제로 몇 행을 읽고 얼마나 걸렸는지** 확인하는 식으로 나눠 씁니다.

---

## 3. 커버링 인덱스 — 클러스터드 인덱스로 돌아가지 않는 실행

### 3.1 성립 조건

커버링 인덱스(covering index)는 **쿼리가 필요로 하는 모든 컬럼을 하나의 인덱스가 담고 있어서, 인덱스만 읽고 결과를 만들 수 있는 상태**를 말합니다. 매뉴얼의 `Using index` 설명은 "쿼리가 하나의 인덱스의 일부인 컬럼만 사용할 때 이 전략을 쓸 수 있다"고 적고 있습니다.

필요로 하는 컬럼에는 `SELECT` 목록뿐 아니라 다음이 모두 들어갑니다.

- `WHERE` 조건에서 비교하는 컬럼
- `ORDER BY`, `GROUP BY`, `DISTINCT`에 쓰는 컬럼
- 조인 키에 쓰는 컬럼(해당 테이블 쪽)
- 함수나 식에 쓰는 컬럼(이 경우 식 자체를 인덱스 키로 정의하는 함수 키 파트가 아니면 커버되지 않습니다)

그리고 InnoDB에서는 **보조 인덱스에 기본 키가 이미 포함**되어 있으므로, 쿼리가 PK를 함께 선택해도 보조 인덱스가 커버할 수 있습니다. 매뉴얼의 `EXPLAIN` 문서가 이 점을 명시적으로 설명합니다.

### 3.2 EXPLAIN에서 확인하는 법

- `Extra`에 `Using index`가 있는지 봅니다. `Using index condition`과 헷갈리지 않습니다.
- `key`가 `possible_keys`에 없던 인덱스일 수 있습니다. 매뉴얼이 말하는 대로, 조건 검색용으로는 적합하지 않지만 선택 컬럼을 모두 커버하는 인덱스가 `key`로 나올 수 있습니다.
- InnoDB에서 사용자가 정의한 클러스터드 인덱스(즉 PK)를 쓰는 경우, `type`이 `index`이고 `key`가 `PRIMARY`이면 `Extra`에 `Using index`가 없어도 커버링으로 동작한 경우가 있습니다. 매뉴얼은 이를 "사용자 정의 클러스터드 인덱스가 있는 InnoDB 테이블에서 `type=index`, `key=PRIMARY`이면 `Using index`가 없어도 그 인덱스가 쓰일 수 있다"고 설명합니다.

### 3.3 설계 예 — 인덱스에 컬럼 하나를 더할지

앞의 `orders` 테이블에서 목록 화면이 필요한 컬럼을 `id`, `store_id`, `order_date`, `amount`로 줄였다고 합시다.

```sql
-- 인덱스: (store_id, status, order_date)
SELECT id, store_id, order_date, amount
FROM orders
WHERE store_id = 'S001'
  AND status = 'CONFIRMED'
  AND order_date BETWEEN '2026-01-01' AND '2026-03-31'
ORDER BY order_date DESC
LIMIT 20;
```

이 쿼리는 `amount`가 인덱스에 없으므로 조건에 맞는 행마다 클러스터드 인덱스를 한 번씩 찾아 `amount`를 읽습니다. 조건에 맞는 행이 1,240건이라면 클러스터드 인덱스 조회도 1,240번 일어납니다.

인덱스를 `(store_id, status, order_date, amount)`로 넓히면 이 쿼리는 `Using index`를 받고 클러스터드 인덱스 조회가 사라집니다.

```sql
CREATE INDEX idx_store_status_date_amount
  ON orders (store_id, status, order_date, amount);

EXPLAIN
SELECT id, store_id, order_date, amount
FROM orders
WHERE store_id = 'S001'
  AND status = 'CONFIRMED'
  AND order_date BETWEEN '2026-01-01' AND '2026-03-31'
ORDER BY order_date DESC
LIMIT 20;
```

| id | select_type | table | type | possible_keys | key | key_len | ref | rows | filtered | Extra |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | SIMPLE | orders | range | idx_store_status_date, idx_store_status_date_amount | idx_store_status_date_amount | 165 | NULL | 1240 | 100.00 | Using index; Backward index scan |

(`key_len`은 `amount`가 조건이 아니라서 그대로 165입니다. 예시 값입니다.)

인덱스를 넓히는 판단은 다음과 같이 정리할 수 있습니다.

- **얻는 것**: 해당 목록 쿼리에서 행 수만큼 발생하던 클러스터드 인덱스 랜덤 조회가 사라집니다. 결과가 많을수록 차이가 커집니다.
- **잃는 것**: 인덱스가 커지고, `INSERT`·`UPDATE` 때 유지해야 할 인덱스 엔트리의 크기가 커집니다. `amount`처럼 자주 바뀌는 컬럼을 넣으면 수정 비용도 늘어납니다.
- **주의할 것**: 인덱스 뒤쪽 컬럼은 앞쪽 등호 조건이 있을 때만 의미가 있습니다. `amount`를 `order_date` 앞에 두면 범위 조건 `order_date BETWEEN` 뒤의 컬럼은 범위를 좁히는 데 쓰이지 못합니다.

### 3.4 Using index condition(ICP)과 혼동하지 않기

ICP(Index Condition Pushdown)는 인덱스를 이용해 행을 읽는 상황에서, `WHERE` 조건 중 **인덱스 컬럼만으로 검사할 수 있는 부분**을 스토리지 엔진으로 내려 보내 먼저 거르는 최적화입니다. 매뉴얼의 예를 그대로 보면 이해가 쉽습니다.

```sql
-- 인덱스: INDEX (zipcode, lastname, firstname)
SELECT *
FROM people
WHERE zipcode = '95054'
  AND lastname LIKE '%etrunia%'
  AND address LIKE '%Main Street%';
```

`zipcode = '95054'`는 인덱스로 좁힐 수 있지만 `lastname LIKE '%etrunia%'`는 앞 와일드카드 때문에 범위를 좁히지 못합니다. ICP가 없으면 `zipcode`에 맞는 모든 행의 전체 행을 읽은 뒤 서버에서 `lastname` 조건을 검사합니다. ICP가 있으면 인덱스 엔트리에서 `lastname` 조건을 먼저 검사하고, 통과한 엔트리만 전체 행을 읽습니다.

ICP의 적용 조건에서 실무에 중요한 것들은 이렇습니다.

- `range`, `ref`, `eq_ref`, `ref_or_null` 접근 방식이면서 전체 행을 읽어야 할 때 쓰입니다.
- InnoDB에서는 **보조 인덱스에만** 쓰입니다. 클러스터드 인덱스는 행 전체가 이미 버퍼에 있으므로 ICP로 줄일 I/O가 없기 때문입니다.
- 서브쿼리·저장 함수·트리거를 참조하는 조건은 내려 보낼 수 없습니다.
- 기본적으로 켜져 있고, `optimizer_switch`의 `index_condition_pushdown`으로 제어합니다.

정리하면 ICP는 "테이블 조회를 줄이는 최적화"이고, 커버링 인덱스는 "테이블 조회가 아예 없는 상태"입니다. 두 값은 목적도 결과도 다릅니다.

### 3.5 커버링이 항상 빠른 것은 아니다

커버링 인덱스는 테이블 조회를 없애지만, 공짜는 아닙니다.

- **넓은 인덱스는 커집니다.** 보조 인덱스는 인덱스 컬럼과 PK를 저장합니다. PK가 긴 테이블이거나 커버링을 위해 컬럼을 많이 넣었다면 인덱스 페이지 수가 늘어나서, 읽어야 할 인덱스 페이지가 테이블을 읽는 것보다 많아질 수도 있습니다.
- **읽는 행 수가 많으면 풀스캔이 나을 수 있습니다.** 매뉴얼은 `index` 타입의 커버링 스캔이 보통 `ALL`보다 빠르다고 말하지만, 조건이 테이블 대부분을 선택하는 경우에는 옵티마이저가 비용을 비교해 다른 경로를 고를 수 있습니다.
- **커버링이어도 `Using MRR`은 쓰이지 않습니다.** MRR은 보조 인덱스 범위 스캔에서 얻은 키를 모아 기본 키 순서로 정렬한 뒤 행을 읽어 랜덤 접근을 줄이는 최적화입니다. 매뉴얼은 결과를 인덱스 튜플 정보만으로 만들 수 있으면(커버링) MRR이 이득이 없으므로 InnoDB와 MyISAM이 MRR을 쓰지 않는다고 적고 있습니다. 커버링이 이미 더 나은 상태라는 뜻입니다.
- **커버링은 정렬에도 유리합니다.** 매뉴얼의 `ORDER BY` 최적화 설명처럼, 인덱스가 조회하는 컬럼을 다 담고 있으면 옵티마이저가 인덱스 순서를 정렬 대신 쓰기 쉬워집니다.

---

## 4. 현장에서 인덱스가 무력화되거나 병목이 되는 지점

### 4.1 카디널리티와 컬럼 순서

**카디널리티(cardinality)** 는 `SHOW INDEX`의 `Cardinality` 컬럼에 나오는, 인덱스의 서로 다른 값 개수에 대한 추정치입니다. 매뉴얼은 이 값이 정수 통계라서 작은 테이블에서도 정확하지 않을 수 있고, 값을 갱신하려면 `ANALYZE TABLE`을 실행한다고 안내합니다.

```sql
SHOW INDEX FROM orders;
ANALYZE TABLE orders;
```

컬럼 순서를 정할 때 흔히 "고유값이 많은 컬럼을 앞에 두라"고 말하지만, 실제 규칙은 조금 다릅니다.

- **등호 조건(`=`, `IN`)으로만 비교하는 컬럼들 사이에서는 순서가 읽는 행 수를 크게 바꾸지 않습니다.** `WHERE a = ? AND b = ?`에서 `(a, b)`와 `(b, a)` 모두 두 컬럼을 다 씁니다. 카디널리티는 인덱스 자체를 고를 때(어느 인덱스가 더 선택적인가) 더 중요합니다.
- **등호 컬럼을 앞에, 범위·정렬 컬럼을 뒤에 둡니다.** 복합 인덱스는 왼쪽부터 연속으로 매칭되므로, `WHERE store_id = ? AND status = ? AND order_date BETWEEN ? AND ?`에는 `(store_id, status, order_date)` 순서가 맞습니다. 범위 조건이 나온 뒤의 컬럼은 인덱스 범위를 더 좁히는 데 쓰이지 못합니다.
- **앞 컬럼이 빠지면 그 뒤는 쓰지 못합니다.** `(store_id, status, order_date)` 인덱스는 `WHERE status = ?`만으로는 왼쪽 접두부가 빠져서 인덱스 범위 스캔에 쓰지 못합니다.

MySQL 8.0.13 이후에는 **Skip Scan** 접근 방식이 있어서 첫 컬럼이 빠져도 옵티마이저가 첫 컬럼의 서로 다른 값을 건너뛰며 뒤 컬럼 조건으로 서브 범위 스캔을 할 수 있습니다. `Extra`에 `Using index for skip scan`으로 표시됩니다. 다만 매뉴얼이 나열한 적용 조건(단일 테이블, 쿼리가 인덱스 컬럼만 참조, 앞쪽 키 파트가 상수 등호, 뒤쪽 키 파트에 범위 조건 등)을 모두 만족해야 하므로, 설계 단계에서 Skip Scan을 기대하고 첫 컬럼을 빼는 결정은 하지 않는 편이 좋습니다.

### 4.2 묵시적 형변환과 콜레이션

타입이 다르면 MySQL은 비교하기 전에 값을 변환합니다. 문제는 **컬럼 쪽이 변환 대상이 되면 인덱스를 정상적으로 쓸 수 없다**는 점입니다. 매뉴얼은 문자열 컬럼과 숫자를 비교할 때 문자열 컬럼의 인덱스를 빠르게 쓸 수 없다고 명시합니다. `'1'`, `' 1'`, `'1a'`처럼 숫자로 변환될 수 있는 문자열이 여러 가지이기 때문입니다.

```sql
-- store_id는 VARCHAR, 1001은 숫자
-- 문자열 컬럼에 숫자를 비교하면 인덱스를 빠른 조회에 쓰지 못한다
SELECT id FROM orders WHERE store_id = 1001;

-- 타입을 맞춘다
SELECT id FROM orders WHERE store_id = '1001';
```

매뉴얼의 예는 더 극단적입니다. `VARCHAR` 컬럼 `c3`를 정수 `0`과 비교하면 `'grape'`, `'apple'` 같은 문자열이 모두 숫자 0으로 변환되어 모든 행이 반환됩니다. 경고가 나고, `SELECT`에서는 결과가 그대로 나옵니다.

```sql
-- c3는 VARCHAR
SELECT * FROM t1 WHERE c3 = 0;    -- 모든 행이 반환될 수 있음
SELECT * FROM t1 WHERE c3 = '0';  -- 문자열 비교
```

비슷한 함정이 날짜에도 있습니다.

```sql
-- 인덱스가 있어도 컬럼에 함수를 씌우면 범위로 쓰지 못한다
SELECT id FROM orders WHERE YEAR(order_date) = 2026;

-- 컬럼은 그대로 두고 상수 쪽을 범위로 바꾼다
SELECT id FROM orders
WHERE order_date >= '2026-01-01' AND order_date < '2027-01-01';
```

매뉴얼은 `TIMESTAMP`·`DATETIME` 컬럼과 상수를 비교할 때 상수가 타임스탬프로 변환된다고 설명하며, `IN()` 인자에서는 이 변환이 적용되지 않으므로 완전한 날짜·시간 문자열을 쓰라고 권합니다.

조인에서는 타입뿐 아니라 **콜레이션(collation)** 도 맞아야 합니다. 매뉴얼은 `EXPLAIN` 예시에서 `CHAR(10)`과 `CHAR(15)` 컬럼을 조인한 뒤 컬럼 길이를 맞춰 성능이 달라지는 과정을 보여 줍니다. 조인 키의 타입·길이·문자셋·콜레이션이 다르면 한쪽 컬럼이 변환 대상이 되어 인덱스 사용이 꺾일 수 있습니다.

### 4.3 인덱스 머지와 OR

`WHERE` 절이 서로 다른 인덱스 컬럼에 걸린 조건을 `OR`로 묶으면, 옵티마이저는 **Index Merge** 접근을 고를 수 있습니다. 이때 `type`은 `index_merge`이고 `key`에는 사용한 인덱스들이 나열됩니다. 매뉴얼은 알고리즘을 세 가지로 나눕니다.

- `Using intersect(...)`: `AND`로 묶인 여러 인덱스 범위의 교집합
- `Using union(...)`: `OR`로 묶인 여러 인덱스 범위의 합집합
- `Using sort_union(...)`: 합집합이지만 먼저 행 ID를 모두 가져와 정렬한 뒤 반환

```sql
-- store_id에는 idx_store_status_date, customer_id에는 idx_customer
SELECT id FROM orders
WHERE store_id = 'S001' OR customer_id = 1004;
```

이 쿼리는 `type: index_merge`, `key: idx_store_status_date,idx_customer`, `Extra: Using union(idx_store_status_date,idx_customer)` 형태로 나올 수 있습니다. 매뉴얼은 교집합(Intersection)에서 쿼리가 쓰는 모든 컬럼이 사용된 인덱스들에 덮이면 전체 행을 가져오지 않고 `Using index`가 붙는다고 설명합니다. 위처럼 PK만 선택하면 각 보조 인덱스에 PK가 있으므로 이 조건을 만족할 수 있습니다.

하지만 `OR`은 인덱스 머지보다 **같은 컬럼들에 대한 `AND` 조건을 하나의 복합 인덱스로 받는 편**이 단순하고 빠른 경우가 많습니다.

```sql
-- 인덱스 두 개를 교집합으로 합치는 대신
SELECT id FROM orders WHERE store_id = 'S001' AND customer_id = 1004;

-- (store_id, customer_id) 복합 인덱스 하나로 좁힌다
CREATE INDEX idx_store_customer ON orders (store_id, customer_id);
```

인덱스 머지는 어디까지나 옵티마이저가 비용을 보고 고르는 대안입니다. `OR`로 다른 컬럼을 묶는 화면이 핵심 쿼리라면 인덱스 머지에 기대지 말고 쿼리 모양과 인덱스를 함께 설계하는 것이 좋습니다. Index Merge는 전문 검색 인덱스에는 쓰이지 않는다는 제한도 매뉴얼에 적혀 있습니다.

### 4.4 ORDER BY·GROUP BY와 filesort

`ORDER BY`는 인덱스 순서와 맞으면 정렬 작업을 생략할 수 있습니다. 매뉴얼이 드는 조건은 다음과 같습니다.

- 인덱스 `(key_part1, key_part2)`가 있고 `WHERE key_part1 = 상수`이면, 그 인덱스로 행을 읽는 순서가 이미 `key_part2` 순서이므로 `ORDER BY key_part2`에 정렬이 필요 없습니다.
- 인덱스의 남은 부분이 `WHERE`에서 상수로 고정돼 있거나, `ORDER BY`에 쓰지 않는 컬럼이 상수일 때도 인덱스를 쓸 수 있습니다.
- `ORDER BY` 방향이 섞여 있으면(하나만 `DESC`) 인덱스도 그 방향 조합에 맞아야 합니다. MySQL 8.0부터 내림차순 인덱스를 정의할 수 있고, 반대 방향으로 읽는 역방향 스캔(`Backward index scan`)은 `Using index`와 함께 표시됩니다.

반대로 인덱스를 정렬에 쓰지 못하는 대표적인 경우는 매뉴얼이 이렇게 정리합니다.

- 서로 다른 인덱스의 컬럼으로 `ORDER BY`하는 경우
- 인덱스의 연속되지 않은 부분으로 정렬하는 경우
- `WHERE`에서 쓰는 인덱스와 `ORDER BY`에 쓰는 인덱스가 다른 경우
- `ORDER BY ABS(key)`처럼 식이 들어간 경우
- 컬럼의 접두부(prefix)에만 인덱스가 걸린 경우

이 경우 `Extra`에 `Using filesort`가 붙고, MySQL은 조건에 맞는 행의 정렬 키와 행 포인터를 모아 정렬합니다. `sort_buffer_size`를 넘으면 임시 디스크 파일을 쓰고, `Sort_merge_passes` 상태 변수로 병합 패스를 확인할 수 있습니다. 매뉴얼은 `ORDER BY 비인덱스 컬럼 LIMIT N` 형태처럼 결과가 적은 쿼리에서는 메모리 내 filesort로 처리할 수 있다고 설명합니다.

또 하나 주의할 점은 **`ORDER BY`에 동률이 있을 때의 순서는 비결정적**이라는 것입니다. 매뉴얼은 `ORDER BY` 컬럼 값이 같은 행들의 순서는 보장되지 않고, `LIMIT` 유무에 따라 실행 계획이 달라져 결과 순서가 달라질 수도 있다고 적고 있습니다. 페이징에서 행이 중복되거나 빠지지 않게 하려면 PK 같은 유일한 컬럼을 `ORDER BY`에 함께 넣습니다.

```sql
SELECT id, order_date, amount
FROM orders
WHERE store_id = 'S001' AND status = 'CONFIRMED'
ORDER BY order_date DESC, id DESC
LIMIT 20;
```

`GROUP BY`도 마찬가지입니다. 매뉴얼은 MySQL 8.4부터 `GROUP BY`가 특정 조건에서 암묵적으로 정렬하지 않으므로 원하는 정렬은 `ORDER BY`로 명시하라고 밝히고 있습니다. `GROUP BY`와 `ORDER BY`가 서로 다른 컬럼을 나열하면 `Using temporary`가 붙기 쉽습니다.

### 4.5 OFFSET 페이지네이션

목록 화면에서 가장 흔히 만나는 병목은 깊은 `OFFSET`입니다.

```sql
SELECT id, order_date, amount
FROM orders
WHERE store_id = 'S001' AND status = 'CONFIRMED'
ORDER BY order_date DESC, id DESC
LIMIT 100000, 20;
```

이 쿼리는 20건을 돌려주기 위해 앞의 100,000건을 인덱스 순서대로 읽어 버립니다. 커버링 인덱스가 동작하더라도 **건너뛰어야 할 행을 세는 비용은 그대로**입니다. `LIMIT` 최적화 문서는 `LIMIT`이 결과를 다 가져오지 않고 필요한 만큼 보내면 쿼리를 중단한다고 설명하지만, `OFFSET` 부분은 이미 읽고 버리는 행입니다.

대안은 두 가지입니다.

**(1) 키셋(커서) 페이지네이션** — 마지막으로 본 행의 정렬 키를 기준으로 다음 페이지를 조회합니다.

```sql
-- 이전 페이지의 마지막 (order_date, id)가 ('2026-03-31', 982341)일 때
SELECT id, order_date, amount
FROM orders
WHERE store_id = 'S001' AND status = 'CONFIRMED'
  AND (order_date, id) < ('2026-03-31', 982341)
ORDER BY order_date DESC, id DESC
LIMIT 20;
```

인덱스가 `(store_id, status, order_date, id)` 순서로 정렬되어 있으면, 행 생성자(row constructor) 비교로 바로 다음 위치부터 20건만 읽습니다. MySQL의 행 생성자 범위 최적화가 이 비교를 인덱스 범위로 바꿔 줍니다(매뉴얼 10.2.1.2의 "Range Optimization of Row Constructor Expressions"). 단, 화면을 "N페이지로 바로 이동"하는 UI에는 맞지 않으므로 무한 스크롤이나 다음 페이지 버튼과 함께 씁니다.

**(2) 지연 조인(deferred join)** — 먼저 커버링 인덱스로 PK만 골라 낸 뒤, 그 PK로 필요한 컬럼을 읽습니다.

```sql
SELECT o.id, o.order_date, o.amount, o.memo
FROM orders o
JOIN (
  SELECT id
  FROM orders
  WHERE store_id = 'S001' AND status = 'CONFIRMED'
  ORDER BY order_date DESC, id DESC
  LIMIT 100000, 20
) t ON o.id = t.id
ORDER BY o.order_date DESC, o.id DESC;
```

이 형태는 `memo` 같은 넓은 컬럼을 클러스터드 인덱스에서 읽는 횟수를 100,020번에서 20번으로 줄입니다. 다만 앞의 100,000건을 인덱스에서 세는 비용은 남으므로, `OFFSET`이 수만 건을 넘어가면 키셋 페이지네이션이 근본적인 해법입니다.

---

## 5. 실행 계획으로 병목을 읽는 절차

현장에서 느린 쿼리를 만났을 때는 다음 순서로 확인합니다.

1. **실제로 느린지, 얼마나 느린지 먼저 잰다.** 슬로우 쿼리 로그의 실행 시간과 `Rows_examined`·`Rows_sent`를 확인합니다. 반환 행 수에 비해 검사한 행 수가 크면 인덱스가 좁히지 못한 것입니다.
2. **`EXPLAIN`으로 경로를 본다.** `type`, `key`, `key_len`, `rows`, `filtered`, `Extra`를 표 2.1과 대조합니다.
3. **`Extra`에서 비싼 작업을 찾는다.** `Using filesort`, `Using temporary`가 있으면 정렬·그룹화가 인덱스 순서와 맞는지 봅니다.
4. **`Using index`인지 확인한다.** 목록 조회가 조건에 맞는 행마다 클러스터드 인덱스를 조회하고 있다면, 보조 인덱스를 넓혀 커버링으로 만들 수 있는지 검토합니다.
5. **`key_len`과 조건을 대조한다.** 인덱스 컬럼이 조건에 있는데 `key_len`이 짧으면, 중간 컬럼이 빠졌거나 범위 조건 뒤의 컬럼이 쓰이지 못한 것입니다.
6. **타입·콜레이션 불일치를 확인한다.** 문자열 컬럼에 숫자를 넘기지 않는지, 조인 키의 타입·길이·콜레이션이 같은지 봅니다.
7. **`EXPLAIN ANALYZE`로 추정과 실측을 비교한다.** `rows` 추정이 크게 어긋나면 통계가 오래되었을 수 있습니다. `ANALYZE TABLE`로 통계를 갱신하고 다시 봅니다.
8. **인덱스를 바꿨으면 같은 방법으로 다시 검증한다.** 인덱스를 바로 지우지 말고 `INVISIBLE`로 숨겨 옵티마이저가 다른 계획을 고르는지 비교해 볼 수 있습니다(MySQL 8.0의 보이지 않는 인덱스). 인덱스 추가·변경은 쓰기 비용과 저장 공간을 함께 봅니다.
9. **측정 지표로 확인한다.** `SHOW GLOBAL STATUS LIKE 'Handler_read%'`에서 `Handler_read_rnd_next`가 높으면 테이블 전체 스캔이 많은 상태입니다. 매뉴얼은 이 값이 많은 테이블 스캔을 할 때 높다고 설명합니다.

**표 5.1 증상별 1차 대응**

| 증상 | 먼저 볼 것 | 흔한 원인 | 대응 |
|---|---|---|---|
| `type: ALL`, `rows`가 큼 | `possible_keys`, 조건 컬럼 타입 | 인덱스 없음, 묵시적 형변환, 함수 적용 | 인덱스 추가, 타입 맞춤, 컬럼 대신 상수 가공 |
| `type: index`인데 `Using index` 없음 | `Extra` | 인덱스 전체를 읽고 행을 찾음 | 커버링 인덱스로 컬럼 보강하거나 범위 조건 추가 |
| `Using where`가 붙음 | `key_len`, 남은 조건 | 인덱스로 좁히지 못한 조건 | 조건 순서·컬럼 추가·범위 형태 검토 |
| `Using index condition` | 인덱스 컬럼 조건 | ICP로 줄였지만 행 조회는 남음 | 자주 쓰는 조건이면 커버링으로 확장 검토 |
| `Using filesort` | `ORDER BY`, 인덱스 순서 | 정렬 방향·컬럼 순서 불일치 | `(등호 컬럼, 정렬 컬럼)` 인덱스 검토 |
| `Using temporary` | `GROUP BY`, `ORDER BY` | 그룹 컬럼과 정렬 컬럼 불일치 | 그룹·정렬을 인덱스 순서에 맞춤 |
| `index_merge` | `key` 목록 | `OR` 또는 여러 단일 인덱스 | 복합 인덱스나 쿼리 분리 검토 |
| 깊은 `OFFSET`이 느림 | `LIMIT n, m` | 앞 행을 읽고 버림 | 키셋 페이지네이션 또는 지연 조인 |

---

## 6. 정리

- InnoDB에서 테이블은 클러스터드 인덱스(PK)이고, 보조 인덱스에는 인덱스 컬럼과 함께 PK가 저장됩니다. 이 구조 때문에 인덱스만으로 응답하는 커버링 인덱스가 가능해지고, 동시에 보조 인덱스로 행을 찾을 때 랜덤 I/O가 생깁니다.
- `EXPLAIN`은 `type` → `key`·`key_len` → `rows`·`filtered` → `Extra` 순서로 읽습니다. `Using index`(커버링)와 `Using index condition`(ICP)은 다르고, `Using filesort`·`Using temporary`는 줄일 대상입니다.
- 커버링 인덱스는 선택 컬럼·조건·정렬·그룹에 쓰는 모든 컬럼을 하나의 인덱스가 덮을 때 성립하며, PK는 보조 인덱스에 암묵적으로 포함됩니다. 인덱스를 넓히면 행 조회는 줄지만 쓰기 비용과 크기는 늘어납니다.
- 카디널리티·컬럼 순서(등호 뒤 범위), 묵시적 형변환, 인덱스 머지, `ORDER BY`의 동률, 깊은 `OFFSET`은 실행 계획에서 병목으로 드러나는 대표적인 지점입니다.

### 참고 문서

- MySQL 8.4 Reference Manual 17.6.2.1, Clustered and Secondary Indexes: `https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html`
- MySQL 8.4 Reference Manual 17.6.2.2, The Physical Structure of an InnoDB Index: `https://dev.mysql.com/doc/refman/8.4/en/innodb-physical-structure.html`
- MySQL 8.4 Reference Manual 10.8.2, EXPLAIN Output Format: `https://dev.mysql.com/doc/refman/8.4/en/explain-output.html`
- MySQL 8.4 Reference Manual 15.8.2, EXPLAIN Statement: `https://dev.mysql.com/doc/refman/8.4/en/explain.html`
- MySQL 8.4 Reference Manual 10.2.1.6, Index Condition Pushdown Optimization: `https://dev.mysql.com/doc/refman/8.4/en/index-condition-pushdown-optimization.html`
- MySQL 8.4 Reference Manual 10.2.1.11, Multi-Range Read Optimization: `https://dev.mysql.com/doc/refman/8.4/en/mrr-optimization.html`
- MySQL 8.4 Reference Manual 10.2.1.3, Index Merge Optimization: `https://dev.mysql.com/doc/refman/8.4/en/index-merge-optimization.html`
- MySQL 8.4 Reference Manual 10.2.1.2, Range Optimization(Skip Scan): `https://dev.mysql.com/doc/refman/8.4/en/range-optimization.html`
- MySQL 8.4 Reference Manual 10.2.1.16, ORDER BY Optimization: `https://dev.mysql.com/doc/refman/8.4/en/order-by-optimization.html`
- MySQL 8.4 Reference Manual 10.2.1.19, LIMIT Query Optimization: `https://dev.mysql.com/doc/refman/8.4/en/limit-optimization.html`
- MySQL 8.4 Reference Manual 10.3.13, Descending Indexes: `https://dev.mysql.com/doc/refman/8.4/en/descending-indexes.html`
- MySQL 8.4 Reference Manual 14.3, Type Conversion in Expression Evaluation: `https://dev.mysql.com/doc/refman/8.4/en/type-conversion.html`
- MySQL 8.4 Reference Manual 15.7.7.23, SHOW INDEX Statement: `https://dev.mysql.com/doc/refman/8.4/en/show-index.html`
