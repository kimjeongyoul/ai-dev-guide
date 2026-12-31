# [MySQL 트러블슈팅] Lock wait timeout exceeded 해결: InnoDB 잠금 대기와 innodb_lock_wait_timeout 진단

트래픽이 몰리는 시간대나 배치가 도는 시각에 `ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction`이 로그에 쏟아집니다. 데드락(1213)처럼 순환 대기가 뚜렷하게 보이는 것도 아닌데 특정 API만 50초씩 멈췄다가 실패하고, 그 사이 커넥션 풀과 요청 스레드가 함께 소진됩니다. 문제는 대개 락을 너무 오래 쥔 트랜잭션인데, 정작 그 트랜잭션이 무엇을 하는 중인지는 애플리케이션 로그만으로 보이지 않습니다.

본 아티클에서는 InnoDB가 행 잠금을 어디에 거는지, `innodb_lock_wait_timeout`이 적용되는 범위와 메타데이터 락과의 차이, `performance_schema.data_locks`·`data_lock_waits`·`INNODB_TRX`·`SHOW ENGINE INNODB STATUS`로 차단 관계를 추적하는 순서, 1205가 난 뒤 트랜잭션이 어떻게 남는지, Spring `@Transactional` 안에서 외부 호출로 락을 오래 쥐는 안티패턴과 재시도 설계를 분석합니다.

이 글의 근거는 MySQL 8.4 Reference Manual과 Spring Framework의 JDBC 오류 코드 매핑(`sql-error-codes.xml`)이며 2026-12-31 기준으로 확인했습니다. 필자가 별도의 MySQL 서버에서 부하 실험이나 벤치마크를 돌려 수치를 측정한 것은 아니며, 본문의 쿼리 출력은 출력 형태를 설명하기 위한 예시입니다.

---

## 1. 1205와 1213은 무엇이 다른가

### 1.1 Lock wait timeout exceeded는 기다리다 지친 결과다

`innodb_lock_wait_timeout`은 InnoDB 트랜잭션이 행 잠금을 기다리는 최대 시간(초)입니다. 매뉴얼의 정의는 다음과 같습니다.

- 범위: Global, Session (둘 다 런타임에 변경 가능)
- 기본값: **50초**, 최솟값 1, 최댓값 1073741824, 단위는 초
- 시간이 지나면 나오는 오류: `ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction`

중요한 점은 이 변수가 **InnoDB 행 잠금에만 적용**된다는 것입니다. 매뉴얼은 MySQL 테이블 잠금은 InnoDB 안에서 일어나지 않으며 이 타임아웃이 테이블 잠금 대기에는 적용되지 않는다고 명시합니다. 그리고 타임아웃이 나면 **현재 문장만 롤백되고 트랜잭션 전체는 롤백되지 않습니다**. 이 동작은 4장에서 다시 다룹니다.

> 1205는 "누군가 락을 오래 쥐고 있다"는 신호이고, 1213은 "트랜잭션끼리 서로를 기다린다"는 신호입니다. 먼저 어느 쪽인지 에러 코드로 가르는 것이 진단의 출발점입니다.

### 1.2 데드락(1213)은 기다리지 않고 즉시 끝난다

데드락은 여러 트랜잭션이 서로가 가진 락을 필요로 해서 아무도 진행하지 못하는 상태입니다. `innodb_deadlock_detect`가 켜져 있으면(기본값 ON) InnoDB는 데드락을 즉시 감지하고, 트랜잭션 중 하나를 희생자(victim)로 골라 롤백합니다. 매뉴얼은 삽입·수정·삭제한 행 수로 크기를 가늠해 작은 트랜잭션을 고르는 편이라고 설명합니다. 이때 애플리케이션이 받는 오류는 `ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction`입니다.

`innodb_lock_wait_timeout`은 데드락 감지가 켜져 있는 동안에는 데드락에 적용되지 않습니다. 데드락은 50초를 기다리지 않고 바로 결론이 납니다. 반대로 `innodb_deadlock_detect`를 끄면 InnoDB는 데드락 해소를 `innodb_lock_wait_timeout`에 의존하게 되므로, 이때는 데드락도 1205로 나타날 수 있습니다.

**표 1.1 Lock wait timeout(1205)과 Deadlock(1213) 비교**

| 구분 | Lock wait timeout (1205) | Deadlock (1213) |
|---|---|---|
| 발생 조건 | 다른 트랜잭션이 쥔 행 잠금을 기다리다 시간 초과 | 두 개 이상 트랜잭션의 락 대기 그래프에 순환 대기 발생 |
| 대기 시간 | `innodb_lock_wait_timeout`만큼 대기(기본 50초) | 감지 즉시(기본 `innodb_deadlock_detect=ON`) |
| 에러 코드와 SQLSTATE | 1205, HY000 | 1213, 40001 |
| InnoDB의 롤백 범위 | 기본은 현재 문장만 롤백 | 희생자 트랜잭션 전체 롤백 |
| 관련 변수 | `innodb_lock_wait_timeout`, `innodb_rollback_on_timeout` | `innodb_deadlock_detect`, `innodb_print_all_deadlocks` |
| 대표 진단 도구 | `INNODB_TRX`, `data_locks`, `data_lock_waits`, `SHOW ENGINE INNODB STATUS`의 TRANSACTIONS | `SHOW ENGINE INNODB STATUS`의 LATEST DETECTED DEADLOCK, `innodb_print_all_deadlocks` 로그 |
| 재시도 단위 | 트랜잭션 경계에서 새 트랜잭션으로 재시도 | 트랜잭션 전체를 새로 재시도 |

`SHOW ENGINE INNODB STATUS`의 `LATEST DETECTED DEADLOCK` 섹션은 마지막 데드락만 보여 줍니다. 1205는 데드락이 아니므로 이 섹션에 남지 않는다는 점도 기억해야 합니다. 모든 데드락 기록을 남기려면 `innodb_print_all_deadlocks`를 켜서 mysqld 오류 로그로 받습니다.

### 1.3 같은 1205라도 메타데이터 락 대기일 수 있다

1205 메시지는 같지만 원인이 InnoDB 행 잠금이 아닌 경우가 있습니다. **메타데이터 락(metadata lock)** 대기입니다. 메타데이터 락은 테이블 정의, 스키마, 저장 프로그램 같은 객체를 보호합니다. 트랜잭션이 테이블을 사용하면 그 테이블의 메타데이터 락을 트랜잭션이 끝날 때까지 쥐고, `ALTER TABLE` 같은 DDL은 배타적 메타데이터 락을 얻어야 하므로 그 트랜잭션이 끝날 때까지 기다립니다. 이 대기는 `innodb_lock_wait_timeout`이 아니라 **`lock_wait_timeout`**이 지배합니다(기본 31536000초, 즉 1년, 최솟값 1초). `lock_wait_timeout`이 먼저 끝나도 같은 `ER_LOCK_WAIT_TIMEOUT`(1205) 오류가 반환됩니다.

이 차이는 진단에서 결정적입니다. `performance_schema.data_locks`와 `data_lock_waits`가 비어 있는데 1205가 났다면, 행 잠금이 아니라 메타데이터 락 대기를 의심해야 합니다. 메타데이터 락은 `performance_schema.metadata_locks` 테이블에서 볼 수 있고, 대기 중인 요청은 `LOCK_STATUS`가 `PENDING`으로 표시됩니다. 타임아웃으로 끝난 요청은 잠시 `TIMEOUT` 상태를 거쳐 사라집니다.

### 1.4 기본 50초를 그대로 두면 생기는 일

매뉴얼은 상호작용이 많은 애플리케이션이나 OLTP 시스템에서는 이 값을 낮춰 사용자에게 빠르게 피드백을 주거나 처리를 큐로 넘기라고 권하고, 데이터 웨어하우스의 변환 작업처럼 오래 기다려야 하는 작업에서는 높이라고 안내합니다. 반대로 기본 50초를 그대로 두면 OLTP 요청 하나가 락 뒤에서 최대 50초 동안 스레드와 커넥션을 붙잡고 있게 됩니다. 같은 인기 상품 행에 요청이 몰리면 대기 요청이 커넥션 풀을 채우고, 락과 무관한 API까지 커넥션을 못 받아 함께 느려집니다.

값을 바꿀 때는 적용 범위를 확인해야 합니다. 매뉴얼에 따르면 `SET GLOBAL innodb_lock_wait_timeout`은 **이후에 새로 연결하는 클라이언트**에 적용되고, 이미 열려 있는 세션은 기존 값을 유지합니다. `SET SESSION innodb_lock_wait_timeout`은 그 세션에만 적용됩니다. 커넥션 풀을 쓰는 애플리케이션에서 전역 값만 바꾸면 풀에 남아 있는 커넥션은 여전히 50초로 동작할 수 있습니다.

```sql
-- 현재 세션 값 확인
SELECT @@SESSION.innodb_lock_wait_timeout, @@GLOBAL.innodb_lock_wait_timeout;

-- 이후 새 연결에 적용
SET GLOBAL innodb_lock_wait_timeout = 10;

-- 현재 세션에만 적용
SET SESSION innodb_lock_wait_timeout = 5;
```

타임아웃을 줄이는 것은 증상 완화이고 원인 해결은 아닙니다. 락을 오래 쥔 트랜잭션을 찾아 고치는 작업이 본질이고, 타임아웃 단축과 재시도는 장애가 다른 API로 번지지 않게 막는 안전장치로 함께 쓰는 편이 좋습니다.

---

## 2. InnoDB는 어디에 락을 거는가

### 2.1 행 잠금은 테이블 행이 아니라 인덱스 레코드에 걸린다

InnoDB의 행 잠금은 테이블의 행에 직접 붙는 것이 아니라 **인덱스 레코드**에 붙습니다. InnoDB 테이블은 클러스터드 인덱스(보통 기본 키)가 행 데이터 자체를 저장하고, 기본 키가 없으면 첫 번째 `UNIQUE NOT NULL` 인덱스, 그것도 없으면 숨은 `GEN_CLUST_INDEX`를 클러스터드 인덱스로 씁니다. 보조 인덱스 레코드에는 인덱스 컬럼과 함께 기본 키가 저장되고, 보조 인덱스에서 행을 찾을 때는 클러스터드 인덱스를 한 번 더 조회합니다.

이 구조는 진단 화면에도 그대로 드러납니다. `performance_schema.data_locks`의 `INDEX_NAME`은 잠금이 걸린 인덱스를, `LOCK_DATA`는 잠긴 레코드의 키 값을 보여 줍니다. 기본 키 인덱스의 잠금이면 기본 키 값이, 보조 인덱스의 잠금이면 보조 인덱스 값 뒤에 기본 키가 붙어 표시됩니다.

실무에서 중요한 결론은 하나입니다. `WHERE` 조건에 인덱스가 없으면 InnoDB는 **스캔한 모든 레코드와 그 사이의 갭**에 잠금을 겁니다. 10건을 수정하려던 `UPDATE`가 수십만 건을 훑으면 그 범위가 전부 잠기고, 다른 트랜잭션이 엉뚱한 행에서 1205를 맞습니다. MySQL 심화 시리즈의 [InnoDB 인덱스와 커버링 인덱스](https://find-marshmello.tistory.com/305)와 기존 글 [인덱스: SELECT가 느릴 때 개발자가 할 수 있는 것](https://find-marshmello.tistory.com/253)에서 실행 계획을 읽는 방법을 다뤘으니, 락 대기 진단에서도 `EXPLAIN`으로 스캔 범위를 먼저 확인하는 습관이 필요합니다.

### 2.2 REPEATABLE READ의 갭 락과 넥스트키 락

InnoDB의 기본 격리 수준은 `REPEATABLE READ`입니다. 매뉴얼에 따르면 `REPEATABLE READ`에서 잠금 읽기(`SELECT ... FOR UPDATE`, `SELECT ... FOR SHARE`), `UPDATE`, `DELETE`가 잠그는 범위는 검색 조건의 모양에 따라 갈립니다.

- 고유 인덱스에 고유 검색 조건이면 그 인덱스 레코드 하나만 잠그고 앞의 갭은 잠그지 않습니다.
- 그 밖의 조건이면 스캔한 인덱스 범위를 잠그며, 갭 락과 넥스트키 락으로 다른 세션이 그 갭에 삽입하는 것을 막습니다.

`UPDATE`와 `DELETE`도 마찬가지입니다. 매뉴얼의 예시에서 `REPEATABLE READ`의 첫 번째 `UPDATE`는 읽은 모든 행에 X 락을 걸고, 수정하지 않은 행의 락도 트랜잭션이 끝날 때까지 놓지 않습니다. 그래서 인덱스 컬럼이 아닌 조건으로 수정하면 "일치하는 행만 잠긴다"는 기대와 달리 스캔한 범위 전체가 잠깁니다.

`READ COMMITTED`는 이 동작이 다릅니다. 매뉴얼에 따르면 잠금 읽기, `UPDATE`, `DELETE`가 갭을 잠그지 않고 인덱스 레코드만 잠그며, 갭 락은 외래 키 제약 검사와 중복 키 검사에만 쓰입니다. `UPDATE`나 `DELETE`는 실제로 수정·삭제한 행에만 락을 유지하고, `WHERE` 조건에 맞지 않은 행의 레코드 락은 조건 평가 후 바로 놓습니다. 대신 갭을 잠그지 않으므로 다른 세션이 갭에 행을 삽입하는 팬텀 행이 생길 수 있고, `READ COMMITTED`에서는 행 기반 바이너리 로깅만 지원됩니다(`binlog_format=MIXED`면 서버가 자동으로 행 기반을 씁니다).

**표 2.1 REPEATABLE READ와 READ COMMITTED의 잠금 동작 차이**

| 항목 | REPEATABLE READ (기본) | READ COMMITTED |
|---|---|---|
| 고유 인덱스 + 고유 조건 | 레코드 하나만 잠금 | 레코드 하나만 잠금 |
| 범위 조건의 갭 | 갭 락·넥스트키 락으로 삽입 차단 | 갭 락 없음(외래 키·중복 키 검사 제외) |
| 일치하지 않는 행의 락 | 트랜잭션 끝까지 유지 | 조건 평가 후 해제 |
| 팬텀 행 | 차단 | 발생 가능 |
| 바이너리 로그 | 문장 기반 가능 | 행 기반만 지원 |
| 락 대기·데드락 가능성 | 상대적으로 높음 | 상대적으로 낮음 |

격리 수준을 바꾸는 것은 강력한 처방이지만 공짜가 아닙니다. 팬텀 행을 전제로 하지 않는 코드인지, 복제 포맷이 행 기반인지 확인한 뒤 적용해야 합니다.

### 2.3 락 범위를 넓히는 흔한 실수: 인덱스 미사용과 형변환

락 대기가 갑자기 늘었다면 먼저 락을 잡는 SQL의 실행 계획을 봅니다.

- 조건 컬럼에 함수를 씌우면 인덱스를 쓰지 못합니다. 예: `WHERE DATE(created_at) = '2026-12-31'`
- 문자열 컬럼을 숫자와 비교하는 암묵적 형변환도 인덱스 사용을 막습니다.
- 인덱스가 전혀 없는 조건으로 `UPDATE`나 `DELETE`를 실행하면 클러스터드 인덱스 전체를 훑으며 잠급니다.
- 대량 삭제를 한 트랜잭션으로 실행하면 잠금 범위가 넓어지고 언두 로그도 커집니다.

대량 작업은 기본 키 범위로 잘라 여러 트랜잭션으로 나누고, 조건 컬럼에 인덱스를 만든 뒤 `EXPLAIN`으로 `type`과 `key`를 확인하는 것이 기본입니다. 락 대기 장애의 상당수는 "느린 쿼리"가 아니라 "넓게 잠그는 쿼리"에서 시작됩니다.

### 2.4 잠금 읽기의 옵션: NOWAIT과 SKIP LOCKED

행이 잠겨 있을 때 무작정 기다리지 않게 하는 옵션도 있습니다. 매뉴얼에 따르면 `SELECT ... FOR UPDATE`와 `SELECT ... FOR SHARE`에 `NOWAIT`을 붙이면 락을 얻지 못할 때 기다리지 않고 즉시 오류로 실패하고, `SKIP LOCKED`를 붙이면 잠긴 행을 결과에서 제외하고 바로 실행됩니다. MySQL 8.0 이상에서 지원되며, `SKIP LOCKED`는 문장 기반 복제에서는 안전하지 않다고 매뉴얼이 안내합니다.

- `NOWAIT`: 이미 누가 잡고 있으면 즉시 실패하게 해서, 대기 대신 다른 처리(재시도, 사용자 안내, 작업 큐 전환)를 하게 합니다. 이때 오류 코드는 3572(`ER_LOCK_NOWAIT`)이며 Spring은 이 코드도 잠금 획득 실패로 번역합니다.
- `SKIP LOCKED`: 여러 워커가 작업 큐 테이블에서 서로 다른 행을 가져가게 할 때 유용합니다. 다만 결과의 일관성을 포기하는 조회라는 점을 알고 써야 합니다.

---

## 3. 누가 누구를 막고 있는지 찾는 순서

장애 순간에 가장 먼저 할 일은 "어느 트랜잭션이 어느 트랜잭션을 막고 있는가"를 세우는 것입니다. MySQL 8.0 이상에서는 Performance Schema 테이블 세 개와 `INNODB_TRX`, 그리고 `sys` 스키마 뷰로 이 관계를 볼 수 있습니다. MySQL 8.0.1에서 `INFORMATION_SCHEMA.INNODB_LOCKS`와 `INNODB_LOCK_WAITS` 테이블이 제거되었으므로, 오래된 블로그의 쿼리를 그대로 쓰면 테이블이 없다는 오류가 납니다. 대신 `performance_schema.data_locks`와 `data_lock_waits`, 또는 `sys.innodb_lock_waits` 뷰를 씁니다.

### 3.1 1단계: INNODB_TRX에서 LOCK WAIT와 오래 열린 트랜잭션을 찾는다

`INNODB_TRX`는 현재 InnoDB 안에서 실행 중인 모든 트랜잭션을 보여 줍니다. `TRX_STATE` 값은 `RUNNING`, `LOCK WAIT`, `ROLLING BACK`, `COMMITTING` 중 하나입니다. 대기 중인 트랜잭션은 `LOCK WAIT`로 표시되고 `TRX_WAIT_STARTED`에 대기 시작 시각이, `TRX_REQUESTED_LOCK_ID`에 기다리는 락의 ID가 들어갑니다.

```sql
SELECT
  TRX_ID,
  TRX_STATE,
  TRX_STARTED,
  TRX_WAIT_STARTED,
  TIMESTAMPDIFF(SECOND, TRX_WAIT_STARTED, NOW()) AS wait_seconds,
  TRX_MYSQL_THREAD_ID AS connection_id,
  TRX_ISOLATION_LEVEL,
  TRX_ROWS_LOCKED,
  TRX_ROWS_MODIFIED,
  LEFT(TRX_QUERY, 200) AS query_tail
FROM information_schema.INNODB_TRX
WHERE TRX_STATE = 'LOCK WAIT'
ORDER BY TRX_WAIT_STARTED;
```

대기 중인 트랜잭션만 보면 원인이 보이지 않을 때가 많습니다. 진짜 원인은 대기하지 않고 **락을 쥔 채 오래 살아 있는 트랜잭션**이기 때문입니다. 그래서 시작한 지 오래된 트랜잭션도 함께 봅니다.

```sql
SELECT
  TRX_ID,
  TRX_MYSQL_THREAD_ID AS connection_id,
  TRX_STATE,
  TRX_STARTED,
  TIMESTAMPDIFF(SECOND, TRX_STARTED, NOW()) AS age_seconds,
  TRX_ROWS_LOCKED,
  TRX_ROWS_MODIFIED,
  LEFT(TRX_QUERY, 200) AS last_query
FROM information_schema.INNODB_TRX
WHERE TRX_STARTED < NOW() - INTERVAL 30 SECOND
ORDER BY TRX_STARTED;
```

컬럼을 읽을 때의 주의사항이 있습니다. `TRX_ROWS_LOCKED`는 대략적인 값이며 삭제 표시된 행까지 포함할 수 있습니다. `TRX_MYSQL_THREAD_ID`는 `INFORMATION_SCHEMA.PROCESSLIST`의 `ID`와 조인해 그 연결이 지금 무엇을 하고 있는지 볼 수 있습니다. 그리고 `TRX_QUERY`는 그 트랜잭션이 마지막으로 실행한 문장이지, 트랜잭션 전체의 목적을 말해 주지는 않습니다.

### 3.2 2단계: data_lock_waits로 차단 관계를 따라간다

`performance_schema.data_lock_waits`는 `data_locks`의 락 요청과 그 요청을 막고 있는 보유 락 사이의 관계를 보여 줍니다. 요청 락 ID, 차단 락 ID, 요청 트랜잭션 ID, 차단 트랜잭션 ID, 요청 스레드 ID, 차단 스레드 ID가 한 행에 들어 있습니다. `BLOCKING_ENGINE_TRANSACTION_ID`가 "범인"의 트랜잭션 ID이고, `BLOCKING_THREAD_ID`로 그 세션을 찾아갈 수 있습니다.

가장 빠르게 보는 방법은 `sys.innodb_lock_waits` 뷰입니다. 대기 시간, 잠긴 테이블과 인덱스, 양쪽 PID와 쿼리, 차단 세션을 죽이는 `KILL` 문까지 미리 조합해 줍니다.

```sql
SELECT
  wait_age_secs,
  locked_table_schema,
  locked_table_name,
  locked_index,
  waiting_trx_id,
  waiting_pid,
  LEFT(waiting_query, 120) AS waiting_query,
  blocking_trx_id,
  blocking_pid,
  blocking_trx_age,
  LEFT(blocking_query, 120) AS blocking_query,
  sql_kill_blocking_connection
FROM sys.innodb_lock_waits
ORDER BY wait_age_secs DESC;
```

> `blocking_query`가 NULL이거나 `blocking_pid` 쪽 연결의 Command가 Sleep인데 `blocking_trx_age`만 길다면, 트랜잭션을 열어 둔 채 DB 밖의 작업(외부 API 호출, 애플리케이션 로직, 커밋 누락)을 하고 있을 가능성이 큽니다. 매뉴얼도 차단 세션이 유휴 상태가 되면 `blocking_query`가 NULL로 보고된다고 설명합니다.

`sys` 뷰 없이 원본 테이블을 직접 조인해 대기 중인 락의 모양까지 같이 보려면 다음 쿼리를 씁니다. `data_lock_waits`의 요청 락 ID를 `data_locks.ENGINE_LOCK_ID`와 조인하면 대기 중인 락의 테이블, 인덱스, 모드, `LOCK_DATA`를 얻을 수 있고, 양쪽 트랜잭션 ID를 `INNODB_TRX`와 조인하면 시작 시각과 쿼리를 볼 수 있습니다.

```sql
SELECT
  w.REQUESTING_ENGINE_TRANSACTION_ID AS waiting_trx,
  w.BLOCKING_ENGINE_TRANSACTION_ID   AS blocking_trx,
  r.OBJECT_SCHEMA,
  r.OBJECT_NAME,
  r.INDEX_NAME,
  r.LOCK_TYPE,
  r.LOCK_MODE,
  r.LOCK_DATA,
  bt.TRX_MYSQL_THREAD_ID             AS blocking_conn_id,
  TIMESTAMPDIFF(SECOND, bt.TRX_STARTED, NOW()) AS blocking_age_sec,
  pt.PROCESSLIST_COMMAND             AS blocking_command,
  LEFT(bt.TRX_QUERY, 150)            AS blocking_query,
  LEFT(wt.TRX_QUERY, 150)            AS waiting_query
FROM performance_schema.data_lock_waits w
JOIN performance_schema.data_locks r
  ON r.ENGINE_LOCK_ID = w.REQUESTING_ENGINE_LOCK_ID
 AND r.ENGINE = w.ENGINE
JOIN information_schema.INNODB_TRX wt
  ON wt.TRX_ID = w.REQUESTING_ENGINE_TRANSACTION_ID
JOIN information_schema.INNODB_TRX bt
  ON bt.TRX_ID = w.BLOCKING_ENGINE_TRANSACTION_ID
JOIN performance_schema.threads pt
  ON pt.THREAD_ID = w.BLOCKING_THREAD_ID
ORDER BY blocking_age_sec DESC;
```

### 3.3 3단계: data_locks로 어떤 잠금인지 읽는다

`performance_schema.data_locks`는 보유 중인 락과 대기 중인 락 요청을 모두 보여 줍니다. 대부분의 Performance Schema 수집과 달리 별도 계측기(instrument)나 크기 변수가 필요 없고, 서버가 이미 갖고 있는 정보를 그대로 노출합니다.

- `LOCK_TYPE`: `TABLE`은 테이블 수준 잠금(보통 `IX`, `IS` 같은 의도 잠금), `RECORD`는 행 수준 잠금입니다.
- `LOCK_MODE`: 잠금 모드입니다. `X`는 배타, `S`는 공유이며 뒤에 붙는 `,GAP`, `,REC_NOT_GAP`, `,INSERT_INTENTION`이 잠금의 세부 형태를 나타냅니다.
- `LOCK_STATUS`: `GRANTED`는 보유 중, `WAITING`은 기다리는 중입니다.
- `LOCK_DATA`: 잠긴 레코드의 키 값입니다. 기본 키 인덱스면 기본 키 값, 보조 인덱스면 보조 인덱스 값과 기본 키가 함께 표시되고, 마지막 레코드 뒤의 갭이면 `supremum pseudo-record`로 표시됩니다. 잠긴 레코드가 버퍼 풀에 없으면 페이지를 디스크에서 읽지 않고 `NULL`로 보고합니다.
- `INDEX_NAME`: 잠금이 걸린 인덱스입니다. InnoDB는 항상 인덱스를 만들므로(`GEN_CLUST_INDEX` 포함) 레코드 잠금이면 값이 있습니다.

**표 3.1 data_locks의 LOCK_MODE 읽는 법**

| LOCK_TYPE | LOCK_MODE 예 | 의미 |
|---|---|---|
| TABLE | `IX`, `IS` | 테이블에 행 잠금을 걸겠다는 의도 잠금. 서로 충돌하지 않음 |
| TABLE | `X`, `S` | 테이블 전체 잠금 |
| RECORD | `X,REC_NOT_GAP`, `S,REC_NOT_GAP` | 레코드 하나만 잠금(레코드 락) |
| RECORD | `X`, `S` | 레코드와 그 앞의 갭을 함께 잠금(넥스트키 락) |
| RECORD | `X,GAP`, `S,GAP` | 레코드 앞의 갭만 잠금(갭 락) |
| RECORD | `X,GAP,INSERT_INTENTION`, `X,INSERT_INTENTION` | INSERT가 다른 트랜잭션의 갭 락에 막혀 대기(삽입 의도 락) |
| RECORD | `AUTO_INC` | AUTO_INCREMENT 관련 잠금 |

아래는 대기 중인 락과 보유 락이 어떤 모양으로 보이는지 설명하기 위한 예시입니다.

```text
+-----------------------+-----------+-------------+------------+-----------+-------------------+-------------+-----------+
| ENGINE_TRANSACTION_ID | THREAD_ID | OBJECT_NAME | INDEX_NAME | LOCK_TYPE | LOCK_MODE         | LOCK_STATUS | LOCK_DATA |
+-----------------------+-----------+-------------+------------+-----------+-------------------+-------------+-----------+
|                  2569 |        46 | orders      | PRIMARY    | RECORD    | X,REC_NOT_GAP     | GRANTED     | 1001      |
|                  2570 |        47 | orders      | PRIMARY    | RECORD    | X,REC_NOT_GAP     | WAITING     | 1001      |
+-----------------------+-----------+-------------+------------+-----------+-------------------+-------------+-----------+
```

이 출력은 2569번 트랜잭션이 `orders` 테이블 기본 키 1001번 레코드에 X 락을 쥐고 있고, 2570번 트랜잭션이 같은 레코드에 X 락을 걸려고 대기 중이라는 뜻입니다. `LOCK_DATA`가 `supremum pseudo-record`이고 모드가 `X,GAP`라면 마지막 레코드 뒤의 갭이 잠긴 것이므로, 새 행 INSERT가 그 갭에서 `INSERT_INTENTION`으로 대기하고 있을 가능성이 큽니다. 이때는 "어느 행이 막혔나"보다 "어떤 범위 조건의 UPDATE가 갭을 잡았나"를 봐야 합니다.

### 3.4 4단계: SHOW ENGINE INNODB STATUS의 TRANSACTIONS 섹션

`SHOW ENGINE INNODB STATUS`의 `TRANSACTIONS` 섹션에서도 대기 중인 트랜잭션이 보입니다. `LOCK WAIT`로 시작하는 트랜잭션 블록에 `TRX HAS BEEN WAITING N SEC FOR THIS LOCK TO BE GRANTED:`와 기다리는 인덱스·테이블·잠금 모드, 그리고 그 트랜잭션이 실행 중인 SQL이 함께 출력됩니다. 아래는 MySQL 8.4 매뉴얼의 Standard Monitor 출력 예시를 줄인 것입니다.

```text
------------
TRANSACTIONS
------------
---TRANSACTION 7747, ACTIVE 23 sec starting index read
mysql tables in use 1, locked 1
LOCK WAIT 2 lock struct(s), heap size 1136, 1 row lock(s)
MySQL thread id 9, OS thread handle 140286987249408, query id 51 localhost root updating
DELETE FROM t WHERE i = 1
------- TRX HAS BEEN WAITING 23 SEC FOR THIS LOCK TO BE GRANTED:
RECORD LOCKS space id 4 page no 4 n bits 72 index GEN_CLUST_INDEX of table `test`.`t`
trx id 7747 lock_mode X waiting
```

이 출력을 볼 때 주의할 점이 있습니다. `SHOW ENGINE INNODB STATUS`의 Standard Monitor 출력은 1MB로 제한됩니다. 잠금 상세를 더 보고 싶으면 `innodb_status_output_locks`를 켜서 Lock Monitor 정보를 포함하게 합니다. 또한 이 섹션의 `LATEST DETECTED DEADLOCK`은 이름 그대로 마지막 데드락만 담으므로, 1205의 흔적을 여기서 찾으면 안 됩니다. 1205의 핵심은 `TRX HAS BEEN WAITING ...`이 보여 주는 "몇 초째, 어떤 SQL이, 무엇을 기다리는가"입니다.

### 3.5 data_locks가 비어 있다면 metadata_locks를 본다

행 잠금 대기 관계가 아무것도 보이지 않는데 1205가 났다면 메타데이터 락 대기를 확인합니다.

```sql
SELECT
  OBJECT_TYPE,
  OBJECT_SCHEMA,
  OBJECT_NAME,
  LOCK_TYPE,
  LOCK_DURATION,
  LOCK_STATUS,
  OWNER_THREAD_ID,
  t.PROCESSLIST_ID AS connection_id,
  t.PROCESSLIST_COMMAND AS command,
  t.PROCESSLIST_TIME AS command_sec
FROM performance_schema.metadata_locks m
LEFT JOIN performance_schema.threads t
  ON t.THREAD_ID = m.OWNER_THREAD_ID
WHERE m.OBJECT_SCHEMA NOT IN ('performance_schema', 'mysql', 'sys')
  AND m.LOCK_STATUS IN ('GRANTED', 'PENDING')
ORDER BY m.LOCK_STATUS, m.OBJECT_NAME;
```

전형적인 모습은 이렇습니다. 한 세션이 테이블을 사용한 트랜잭션을 커밋하지 않고 오래 열어 두면 그 테이블의 메타데이터 락을 계속 쥡니다. 다른 세션의 `ALTER TABLE`이 배타적 메타데이터 락을 기다리며 `PENDING`으로 쌓이고, 그 뒤의 평범한 `SELECT`까지 대기 줄에 서게 됩니다. 마이그레이션이 `lock_wait_timeout`을 낮춰 두었다면 이 DDL이 1205로 실패하고, 아니면 기본값 1년 동안 줄을 서게 됩니다. 마이그레이션 세션에는 `SET SESSION lock_wait_timeout = 5`처럼 짧은 제한을 두고 실행하는 편이 안전합니다.

### 3.6 차단 세션을 죽일지 판단한다

`sys.innodb_lock_waits`는 차단 세션을 위한 `sql_kill_blocking_query`와 `sql_kill_blocking_connection`을 만들어 줍니다. 하지만 죽이기 전에 판단할 것이 있습니다.

- `KILL QUERY`는 실행 중인 문장만 중단합니다. 트랜잭션은 남아 있으므로 이미 걸어 둔 행 잠금은 그대로 유지될 수 있습니다.
- `KILL CONNECTION`은 연결을 끊고 그 트랜잭션을 롤백합니다. 롤백해야 할 변경이 많으면 `ROLLING BACK` 상태로 시간이 걸립니다.
- 차단 세션이 배치나 정산처럼 오래 기대어도 되는 작업인지, 아니면 버그로 커밋을 누락한 연결인지 `blocking_trx_age`와 `blocking_query`로 먼저 확인합니다.
- 잠금을 기다리는 요청이 여럿이면 하나를 죽여도 줄의 다음 요청이 이어서 락을 얻어 대기가 반복될 수 있습니다. 근본 원인을 고치지 않으면 kill은 반복됩니다.

---

## 4. 1205가 난 뒤 트랜잭션은 어떻게 되는가

### 4.1 기본은 문장만 롤백, 트랜잭션은 살아 있다

매뉴얼은 락 대기 타임아웃이 나면 **현재 문장만 롤백되고 트랜잭션 전체는 롤백되지 않는다**고 명시합니다. 트랜잭션 전체를 롤백하려면 서버를 `--innodb-rollback-on-timeout` 옵션(`innodb_rollback_on_timeout = ON`)으로 시작해야 합니다. 이 변수는 Global 범위이고 정적(런타임 변경 불가)이며 기본값은 OFF입니다.

이 기본 동작은 애플리케이션 코드에서 함정이 됩니다. 트랜잭션 안에서 첫 번째 `UPDATE`가 성공한 뒤 두 번째 `UPDATE`가 1205로 실패했다고 합시다. 두 번째 문장만 롤백되고 첫 번째 `UPDATE`는 그대로 남아 있으며, 그 트랜잭션이 쥔 락도 풀리지 않습니다. 애플리케이션이 예외를 catch해서 삼키고 계속 진행하면 이전 변경이 그대로 커밋되어 부분 반영이 일어납니다. 예외를 밖으로 던지면 Spring의 트랜잭션 인터셉터가 `RuntimeException`을 보고 트랜잭션 전체를 롤백합니다.

> 1205를 catch했다고 그 트랜잭션을 계속 쓰면 안 됩니다. 기본값에서는 앞서 실행한 문장과 락이 그대로 남아 있습니다. 예외는 트랜잭션 경계 밖으로 전파해 전체를 롤백하고, 재시도는 새 트랜잭션에서 시작합니다.

**표 4.1 1205와 1213에서 인스턴스에 남는 상태**

| 상황 | 현재 문장 | 트랜잭션 | 트랜잭션이 쥔 락 |
|---|---|---|---|
| 1205, `innodb_rollback_on_timeout=OFF`(기본) | 롤백됨 | 열린 채 유지 | 해제되지 않고 유지 |
| 1205, `innodb_rollback_on_timeout=ON` | 롤백됨 | 전체 롤백 | 해제 |
| 1213(데드락, 감지 ON) | 희생자 트랜잭션의 문장 | 희생자 트랜잭션 전체 롤백 | 해제 |

### 4.2 재시도는 트랜잭션 경계에서 새 트랜잭션으로

1205와 1213 모두 재시도로 회복할 수 있는 일시적 오류입니다. 매뉴얼의 오류 메시지 자체가 `try restarting transaction`이라고 안내합니다. 다만 재시도 단위를 잘못 잡으면 위의 부분 반영 문제가 그대로 따라옵니다.

- 재시도는 **트랜잭션 전체**를 새 트랜잭션으로 다시 실행합니다. 트랜잭션 안쪽 문장 하나만 다시 돌리지 않습니다.
- 재시도할 작업은 멱등해야 합니다. 결제나 재고 차감처럼 부수 효과가 있는 작업이라면 [백엔드 심화] [멱등성 키(Idempotency-Key) API](https://find-marshmello.tistory.com/300)에서 다룬 것처럼 요청 키나 상태 전이로 중복 처리를 막습니다.
- 재시도 횟수와 백오프에 상한을 두고, 지터를 더해 여러 요청이 같은 순간에 다시 몰리지 않게 합니다. 전체 재시도 시간이 상위 타임아웃보다 짧아야 합니다.

Spring에서는 MySQL 오류 코드가 예외로 번역됩니다. Spring Framework의 `sql-error-codes.xml`은 MySQL에 대해 1205와 3572를 `cannotAcquireLockCodes`로, 149와 1213을 `cannotSerializeTransactionCodes`로 둡니다. 각각 `CannotAcquireLockException`과 `DeadlockLoserDataAccessException`으로 번역되며, 둘 다 `PessimisticLockingFailureException`의 하위 클래스입니다. 그래서 재시도 대상은 `Exception` 전체가 아니라 이 잠금 관련 예외로 좁히는 편이 좋습니다.

```java
@Service
public class PaymentRetryService {

    private final PaymentTxService txService; // 별도 빈에 @Transactional

    public PaymentRetryService(PaymentTxService txService) {
        this.txService = txService;
    }

    @Retryable(
        retryFor = PessimisticLockingFailureException.class,
        maxAttempts = 3,
        backoff = @Backoff(delay = 200, multiplier = 2, random = true)
    )
    public void pay(Long orderId) {
        txService.payInTransaction(orderId);
    }
}
```

재시도 메서드와 트랜잭션 메서드를 **다른 빈으로 나눈 이유**가 있습니다. 같은 빈 안에서 `this.txService.payInTransaction(...)`처럼 자기 메서드를 호출하면 Spring 프록시를 거치지 않아 `@Transactional`이 새로 동작하지 않습니다. 재시도 어노테이션이 트랜잭션 어노테이션과 같은 메서드에 겹쳐 있으면 어느 프록시가 먼저 바깥을 감싸느냐에 따라 재시도가 같은 트랜잭션 안에서 일어날 수 있습니다. 바깥 메서드에서 재시도하고, 안쪽 빈의 트랜잭션 메서드를 호출하는 구조가 경계가 분명합니다. `@Retryable`은 Spring Retry 의존성이 필요하며, 같은 역할을 직접 작성한 재시도 루프나 다른 회복성 라이브러리로 대체해도 됩니다.

---

## 5. 1205를 만드는 대표 패턴과 해결

### 5.1 @Transactional 안의 외부 HTTP 호출

가장 흔하고 타격이 큰 패턴은 트랜잭션 안에서 외부 시스템을 호출하는 것입니다. 트랜잭션은 보통 메서드에 들어가 첫 DB 접근을 할 때 시작되고, `UPDATE`나 `SELECT ... FOR UPDATE`가 행 락을 잡으면 메서드가 끝나 커밋될 때까지 락을 유지합니다. 그 사이에 외부 결제 API, SMS, 사내 승인 API를 호출하면 네트워크 지연과 상대 서버의 지연이 고스란히 락 보유 시간이 됩니다.

```java
// 안티패턴: 락을 잡은 채 외부 HTTP 호출을 기다린다
@Transactional
public void pay(Long orderId) {
    Order order = orderRepository.findByIdForUpdate(orderId); // SELECT ... FOR UPDATE
    order.markPaying();
    PaymentResult result = paymentClient.charge(order);       // 외부 HTTP 호출, 수 초에서 수십 초
    order.confirm(result);
}
```

이 코드에서 외부 API가 평소 1초 걸리다 5초, 10초로 느려지면 같은 주문을 건드리는 요청들이 그 뒤에 줄을 서고, 50초를 넘기면 1205가 쏟아집니다. 호출을 기다리는 동안 애플리케이션 스레드는 일을 하고 있지만 DB 커넥션과 행 락은 잡혀 있으므로, 스레드 풀과 커넥션 풀이 함께 마릅니다.

해결은 **외부 호출을 트랜잭션 밖으로 빼고, DB 작업을 짧은 트랜잭션 두 개로 쪼개는 것**입니다.

```java
public void pay(Long orderId) {
    PaymentAttempt attempt = txService.startPayment(orderId);   // 짧은 트랜잭션 1: 검증, 상태 전이(결제중), 시도 키 기록 후 커밋

    PaymentResult result;
    try {
        result = paymentClient.charge(attempt);                 // 트랜잭션 밖에서 외부 호출
    } catch (Exception e) {
        txService.markPaymentUnknown(orderId, attempt);          // 짧은 트랜잭션: 결과 미확정 상태 기록
        return;
    }

    txService.completePayment(orderId, attempt, result);         // 짧은 트랜잭션 2: 결과 반영, 상태 전이 완료
}
```

`startPayment`와 `completePayment`는 별도 빈의 `@Transactional` 메서드로 두어 각각 짧게 커밋합니다. 상태 전이는 `WHERE status = 'READY'` 같은 조건부 `UPDATE`로 하면 같은 주문에 대한 중복 요청이 동시에 들어와도 한쪽만 통과합니다. 외부 호출과 DB 반영 사이에 애플리케이션이 죽는 경우까지 다뤄야 한다면 시도 키를 저장해 두고 정산이나 재조회로 결과를 확정합니다. DB 커밋과 이벤트 발행을 함께 보장해야 한다면 [백엔드 심화] [Transactional Outbox 패턴](https://find-marshmello.tistory.com/299)을 참고하면 됩니다.

> 트랜잭션 안에서는 외부 HTTP 호출, 파일 I/O, 긴 루프, 메시지 브로커 동기 전송, `Thread.sleep`을 하지 않습니다. 트랜잭션은 DB 변경과 그 일관성이 필요한 최소 구간에만 엽니다.

### 5.2 오래 열린 트랜잭션과 커밋 누락

Spring을 쓰지 않거나 직접 `Connection`을 다루는 코드에서는 커밋·롤백 누락으로 트랜잭션이 열린 채 남는 사고가 납니다.

```java
// 안티패턴: 예외 경로에서 롤백이 없고, 커밋 전에 오래 대기한다
Connection conn = dataSource.getConnection();
conn.setAutoCommit(false);
PreparedStatement ps = conn.prepareStatement(
    "UPDATE stock SET qty = qty - 1 WHERE sku = ?");
ps.setString(1, sku);
ps.executeUpdate();
externalNotifier.notifyStockChanged(sku); // 여기서 지연되면 락을 쥔 채 남는다
conn.commit();
```

이런 코드는 예외가 나면 `rollback` 없이 커넥션이 풀로 돌아가고, 다음 요청이 그 커넥션을 빌려갔을 때 알 수 없는 열린 트랜잭션과 락을 물려받기도 합니다. `try` 블록에서 예외가 나면 `rollback`하고, `finally`에서 `autoCommit`을 원래 값으로 되돌리고 커넥션을 반납하는 구조가 필요합니다. 직접 트랜잭션을 다룰 일이 있다면 Spring의 `TransactionTemplate`이나 `@Transactional`에 맡기는 편이 실수가 적습니다.

진단 화면에서 이 패턴은 이렇게 나타납니다. 차단 트랜잭션은 `INNODB_TRX`에 `RUNNING`으로 보이는데 `PROCESSLIST`의 Command는 `Sleep`이고 `TRX_QUERY`는 마지막 SQL 그대로이며, `blocking_trx_age`만 계속 늘어납니다. `sys.innodb_lock_waits.blocking_query`가 NULL이면 이 가능성을 먼저 의심합니다.

### 5.3 인덱스와 락 순서로 범위와 충돌을 줄인다

락 대기가 반복되는 시스템에서는 쿼리와 트랜잭션 구조를 함께 손봅니다.

- **조건 컬럼에 인덱스를 만든다.** `EXPLAIN`에서 `type`이 `ALL`이거나 `key`가 NULL이면 락 범위가 넓어질 수 있습니다.
- **기본 키 단건으로 잠근다.** 목록 조회 후 각 행을 `SELECT ... FOR UPDATE`로 하나씩 잠그기보다, 대상 기본 키를 정렬해 단건 조건으로 잠급니다.
- **락 획득 순서를 통일한다.** 여러 계좌나 재고를 건드리는 트랜잭션은 항상 기본 키 오름차순으로 잠가 순환 대기를 줄입니다.
- **대량 변경은 기본 키 범위로 나눈다.** 한 트랜잭션에서 수만 건을 수정·삭제하지 않고, `WHERE id BETWEEN ? AND ?`로 잘라 여러 트랜잭션으로 처리합니다.
- **낙관적 잠금을 검토한다.** 충돌이 드물고 재시도가 저렴한 도메인에서는 `@Version` 기반 낙관적 잠금이 비관적 락보다 유리합니다. 충돌 시 `OptimisticLockingFailureException`이 나며 재시도로 회복합니다.
- **격리 수준을 검토한다.** 2.2절의 차이를 이해하고 팬텀 행 허용 여부와 복제 포맷을 확인한 뒤에만 `READ COMMITTED`로 바꿉니다. HikariCP에서는 `spring.datasource.hikari.transaction-isolation: TRANSACTION_READ_COMMITTED`로 지정할 수 있습니다.

**표 5.1 락 대기 처방과 주의사항**

| 처방 | 기대 효과 | 주의할 점 |
|---|---|---|
| 트랜잭션 밖으로 외부 호출 분리 | 락 보유 시간이 DB 작업 시간으로 줄어듦 | 상태 전이·멱등성·보상 흐름 설계 필요 |
| 조건 컬럼 인덱스, 기본 키 단건 잠금 | 스캔·갭 잠금 범위 축소 | 인덱스 추가에 따른 쓰기 비용과 저장 공간 |
| 락 순서 통일, 대량 작업 분할 | 순환 대기와 긴 트랜잭션 감소 | 중간 실패 시 재처리 설계 필요 |
| `innodb_lock_wait_timeout` 단축 | 대기를 빨리 끊어 장애 확산 방지 | 원인 해결 아님. 재시도·알림과 함께 사용 |
| `READ COMMITTED` 전환 | 갭 락 감소, 락 해제 범위 축소 | 팬텀 행 허용, 행 기반 바이너리 로그 필요 |
| `NOWAIT`·`SKIP LOCKED` | 대기 없는 조회, 큐 워커 분산 | 3572 오류 처리, `SKIP LOCKED`는 문장 기반 복제에 부적합 |

### 5.4 타임아웃을 줄이고 빨리 실패하게 만든다

락 대기가 장애로 번지는 것을 막는 데는 빠른 실패가 효과적입니다. 커넥션 풀의 새 커넥션마다 세션 값을 정해 두면 애플리케이션 전체에 일관되게 적용됩니다. HikariCP는 `connectionInitSql`을 지원합니다.

```yaml
spring:
  datasource:
    hikari:
      connection-init-sql: "SET SESSION innodb_lock_wait_timeout = 10"
```

이렇게 하면 50초를 기다리지 않고 10초 안에 1205가 나므로, 스레드와 커넥션이 오래 묶이지 않고 재시도나 오류 응답으로 빨리 전환됩니다. 락 대기가 잦은 API라면 이 값과 함께 재시도 정책, 알림 지표를 세트로 봅니다.

JPA와 Hibernate에서는 `@Lock(LockModeType.PESSIMISTIC_WRITE)`가 `SELECT ... FOR UPDATE`를 만듭니다. 다만 MySQL에는 문장 단위 락 대기 시간을 SQL로 지정하는 문법이 없어서, JPA의 `jakarta.persistence.lock.timeout` 힌트가 모든 버전과 다이얼렉트에서 그대로 반영되지는 않습니다. 실제 대기 시간은 세션의 `innodb_lock_wait_timeout`이 결정하므로, 실행되는 SQL 로그와 `SELECT @@SESSION.innodb_lock_wait_timeout`으로 확인하고, 즉시 실패가 필요하면 네이티브 쿼리로 `FOR UPDATE NOWAIT`를 직접 쓰는 편이 확실합니다. 그리고 `@Transactional(timeout = ...)` 같은 트랜잭션 타임아웃과 락 대기 타임아웃은 서로 다른 변수이므로, 락 대기 시간은 `innodb_lock_wait_timeout`으로 다룹니다.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select o from Order o where o.id = :id")
    Optional<Order> findForUpdate(@Param("id") Long id);
}
```

운영 모니터링에는 누적 락 대기 지표를 함께 봅니다.

```sql
SHOW GLOBAL STATUS WHERE Variable_name LIKE 'Innodb_row_lock%';
```

`Innodb_row_lock_waits`는 행 잠금 대기가 발생한 횟수, `Innodb_row_lock_time`과 `Innodb_row_lock_time_max`는 각각 대기 시간의 누적과 최댓값(밀리초), `Innodb_row_lock_current_waits`는 현재 대기 중인 수입니다. 이 값의 증가 추이를 애플리케이션의 1205 오류 카운터와 함께 보면, 락 대기가 특정 배포나 배치 시간대에 몰리는지 확인할 수 있습니다.

### 5.5 Spring에서 자주 하는 실수 체크리스트

- 같은 클래스 안에서 `@Transactional` 메서드를 `this.`로 호출하면 프록시를 거치지 않아 트랜잭션이 걸리지 않습니다.
- 트랜잭션 안에서 1205 같은 예외를 catch해 삼키면 앞선 문장이 남은 채 커밋될 수 있습니다.
- `@Transactional` 메서드 전체를 감싸고 외부 API나 긴 루프를 넣으면 그 시간만큼 락이 유지됩니다.
- 커넥션 풀 크기를 DB의 동시 처리량보다 크게 잡으면 락 대기와 함께 DB 스레드가 포화됩니다.
- 재시도 어노테이션을 트랜잭션 어노테이션과 같은 메서드에 겹치면 재시도가 같은 트랜잭션 안에서 일어날 수 있습니다.
- 락을 잡는 조회는 최대한 기본 키 단건으로 좁히고, 목록 단위 잠금은 필요할 때만 씁니다.

---

## 6. 정리

- `Lock wait timeout exceeded`(1205)는 InnoDB 행 잠금을 `innodb_lock_wait_timeout`(기본 50초)만큼 기다리다 실패한 것이고, 데드락(1213)은 감지 즉시 희생자를 롤백하는 별개의 사건입니다.
- `innodb_lock_wait_timeout`은 행 잠금에만 적용됩니다. 테이블 잠금은 여기 해당하지 않고, 메타데이터 락 대기는 `lock_wait_timeout`이 지배하며 끝나면 같은 1205가 납니다.
- InnoDB의 행 잠금은 인덱스 레코드에 붙습니다. 기본 격리 수준 `REPEATABLE READ`에서는 범위 조건이 갭과 넥스트키 락으로 확장되고, 인덱스를 못 쓰는 조건은 락 범위를 스캔 범위 전체로 넓힙니다.
- 진단은 `INNODB_TRX`로 대기 중인 트랜잭션과 오래 열린 트랜잭션을 찾고, `data_lock_waits`(또는 `sys.innodb_lock_waits`)로 차단 관계를, `data_locks`로 잠금 모드와 `LOCK_DATA`를 확인합니다. 행 잠금이 비어 있으면 `metadata_locks`를 봅니다. `SHOW ENGINE INNODB STATUS`의 TRANSACTIONS 섹션은 대기 시간과 SQL을 함께 보여 줍니다.
- 1205의 기본 롤백 범위는 현재 문장 하나입니다. 트랜잭션 전체 롤백은 `innodb_rollback_on_timeout=ON`에서만 일어나므로, 예외는 트랜잭션 밖으로 전파하고 재시도는 새 트랜잭션에서 합니다.
- 가장 흔한 원인은 `@Transactional` 안의 외부 호출과 커밋 누락입니다. 짧은 트랜잭션으로 상태를 전이하고 외부 호출을 트랜잭션 밖으로 빼며, 타임아웃 단축·인덱스·락 순서·재시도를 함께 갖춥니다.

> 진단 순서를 한 줄로 줄이면 이렇습니다. 1205인지 1213인지 가르고, 1205면 `data_lock_waits`로 막고 있는 트랜잭션을 찾고, 그 트랜잭션이 락을 쥔 채 무엇을 하고 있었는지 코드에서 확인합니다. 타임아웃을 늘리는 것은 마지막 수단입니다.

### 참고 문서

- MySQL 8.4 Reference Manual 17.14, InnoDB Startup Options and System Variables (`innodb_lock_wait_timeout`, `innodb_rollback_on_timeout`): `https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html`
- MySQL 8.4 Reference Manual 17.7.5, Deadlocks in InnoDB: `https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html`
- MySQL 8.4 Reference Manual 17.7.5.2, Deadlock Detection: `https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlock-detection.html`
- MySQL 8.4 Reference Manual 17.7.2.1, Transaction Isolation Levels: `https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html`
- MySQL 8.4 Reference Manual 17.7.2.4, Locking Reads (NOWAIT, SKIP LOCKED): `https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html`
- MySQL 8.4 Reference Manual 17.15.2, InnoDB INFORMATION_SCHEMA Transaction and Locking Information: `https://dev.mysql.com/doc/refman/8.4/en/innodb-information-schema-transactions.html`
- MySQL 8.4 Reference Manual 28.4.28, The INFORMATION_SCHEMA INNODB_TRX Table: `https://dev.mysql.com/doc/refman/8.4/en/information-schema-innodb-trx-table.html`
- MySQL 8.4 Reference Manual 29.12.13.1, The data_locks Table: `https://dev.mysql.com/doc/refman/8.4/en/performance-schema-data-locks-table.html`
- MySQL 8.4 Reference Manual 29.12.13.2, The data_lock_waits Table: `https://dev.mysql.com/doc/refman/8.4/en/performance-schema-data-lock-waits-table.html`
- MySQL 8.4 Reference Manual 30.4.3.9, The innodb_lock_waits and x$innodb_lock_waits Views: `https://dev.mysql.com/doc/refman/8.4/en/sys-innodb-lock-waits.html`
- MySQL 8.4 Reference Manual 10.11.4, Metadata Locking: `https://dev.mysql.com/doc/refman/8.4/en/metadata-locking.html`
- MySQL 8.4 Reference Manual 29.12.13.3, The metadata_locks Table: `https://dev.mysql.com/doc/refman/8.4/en/performance-schema-metadata-locks-table.html`
- MySQL 8.4 Reference Manual 17.17.3, InnoDB Standard Monitor and Lock Monitor Output: `https://dev.mysql.com/doc/refman/8.4/en/innodb-standard-monitor.html`
- MySQL 8.0 Release Notes, Changes in MySQL 8.0.1 (INNODB_LOCKS, INNODB_LOCK_WAITS removal): `https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-1.html`
- Spring Framework, sql-error-codes.xml (MySQL error code mapping): `https://github.com/spring-projects/spring-framework/blob/main/spring-jdbc/src/main/resources/org/springframework/jdbc/support/sql-error-codes.xml`
