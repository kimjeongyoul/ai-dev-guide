# [MySQL 트러블슈팅] ALTER TABLE이 멈췄을 때(Waiting for table metadata lock): Online DDL(INSTANT·INPLACE)과 MDL 대기 진단

배포 창구에서 컬럼 하나를 추가하는 `ALTER TABLE`을 실행했는데 끝나지 않고, `SHOW FULL PROCESSLIST`에는 `Waiting for table metadata lock`만 보입니다. 잠시 뒤에는 그 DDL 뒤로 평범한 `SELECT`와 `INSERT`까지 같은 상태로 줄을 서면서 해당 테이블을 쓰는 API 전체가 멈춥니다. "Online DDL이니까 괜찮다"거나 "INSTANT면 즉시 끝난다"고 생각했다면, 그 가정이 바로 장애의 출발점입니다.

`ALTER TABLE`이 기다리는 것은 행 잠금이 아니라 **메타데이터 락(Metadata Lock, MDL)**입니다. 그리고 Online DDL은 이름과 달리 MDL을 완전히 피하지 않습니다. 초기화, 실행, 테이블 정의 커밋의 세 단계를 거치면서 정의를 보호하는 락을 잡고, 마지막에는 배타적(exclusive) MDL로 올려야 합니다. 이 순간 오래 열린 트랜잭션이나 커밋되지 않은 세션이 락을 쥐고 있으면 DDL이 멈추고, 멈춘 DDL이 다시 뒤따르는 트래픽을 막습니다.

본 아티클에서는 MySQL 8.4 공식 문서를 기준으로 ALTER TABLE이 `Waiting for table metadata lock`에서 멈추는 메커니즘, MDL의 획득·해제 규칙과 `lock_wait_timeout`, Online DDL 알고리즘(INSTANT, INPLACE, COPY)과 `LOCK` 절의 의미, `sys.schema_table_lock_waits`와 `performance_schema.metadata_locks`로 차단 관계를 추적하는 순서, 그리고 안전한 마이그레이션 절차를 분석합니다.

이 글은 2027-01-02에 확인한 MySQL 8.4 Reference Manual(17.12 InnoDB and Online DDL, 17.12.1 Online DDL Operations, 17.12.2 Online DDL Performance and Concurrency, 17.12.8 Online DDL Limitations, 17.16.1 Monitoring ALTER TABLE Progress, 15.1.9 ALTER TABLE Statement, 10.11.4 Metadata Locking, 29.12.13.3 The metadata_locks Table, 30.4.3.28 The schema_table_lock_waits View, 7.1.8 Server System Variables, 15.7.8.4 KILL Statement, 15.7.7.31 SHOW PROCESSLIST, 28.4.28 INNODB_TRX, 1.4 What Is New in MySQL 8.4), MySQL 8.4.4와 8.0.29 릴리스 노트, MySQL 8.0 문서를 근거로 작성했습니다. **필자가 실제 MySQL 서버에서 이 장애를 재현하거나 벤치마크를 측정한 수치는 없으며, 본문의 출력 예시는 설명을 위해 재구성한 것입니다.** 버전과 설정에 따라 기본값과 세부 동작이 달라질 수 있으므로, 운영 적용 전에 `SELECT VERSION()`과 매뉴얼을 한 번 더 확인해야 합니다.

이 블로그의 MySQL 카테고리에는 이미 [Lock wait timeout exceeded 해결](https://find-marshmello.tistory.com/310), [InnoDB 인덱스와 커버링 인덱스](https://find-marshmello.tistory.com/305), [Replication Lag(복제 지연) 원인과 해결](https://find-marshmello.tistory.com/319), 인덱스 기초 글([253번](https://find-marshmello.tistory.com/253))이 있습니다. 310번 글이 행 잠금과 `innodb_lock_wait_timeout`을 다루면서 메타데이터 락을 짧게 언급했다면, 이 글은 DDL이 멈추는 지점과 Online DDL 선택, MDL 대기 추적에 초점을 맞춥니다. 기존 글은 수정하지 않았습니다.

---

## 1. ALTER TABLE이 멈추면 왜 테이블 전체가 멈추는가

### 1.1 화면에서 보이는 증상

운영에서 가장 먼저 보게 되는 화면은 `SHOW FULL PROCESSLIST`입니다. 매뉴얼의 온라인 DDL 예시와 같은 모양으로, DDL과 그 뒤에 밀린 조회가 나란히 `Waiting for table metadata lock`으로 표시됩니다.

```text
mysql> SHOW FULL PROCESSLIST\G
*************************** 2. row ***************************
     Id: 4021
   User: migrator
   Host: 10.0.1.15:51322
     db: shop
Command: Query
   Time: 44
  State: Waiting for table metadata lock
   Info: ALTER TABLE orders ADD COLUMN coupon_id BIGINT NULL, ALGORITHM=INPLACE, LOCK=NONE
*************************** 4. row ***************************
     Id: 4055
   User: app
   Host: 10.0.1.21:52344
     db: shop
Command: Query
   Time: 5
  State: Waiting for table metadata lock
   Info: SELECT id, user_id, total_amount FROM orders WHERE id = 12345
```

여기서 중요한 것은 **대기 중인 DDL 뒤에 일반 조회와 쓰기가 함께 쌓인다**는 점입니다. DDL 한 문장만 느린 것이 아니라, 그 테이블을 쓰는 거의 모든 요청이 같은 상태로 멈춥니다. 그래서 애플리케이션에서는 타임아웃, 커넥션 풀 고갈, 연쇄적인 5xx로 번집니다.

이 증상을 310번 글에서 다룬 InnoDB 행 잠금 문제와 혼동하면 안 됩니다. 행 잠금 대기라면 `performance_schema.data_locks`와 `data_lock_waits`에 요청 락과 차단 락이 보이지만, **메타데이터 락 대기는 `data_locks`에 나타나지 않습니다.** `SHOW ENGINE INNODB STATUS`의 TRANSACTIONS, LOCKS 섹션도 MDL 대기 자체를 보여 주지 않습니다. `data_locks`가 비어 있는데 1205 오류가 나거나 `Waiting for table metadata lock`이 보이면 `performance_schema.metadata_locks`를 봐야 합니다.

### 1.2 Online DDL도 메타데이터 락을 쓴다: 세 단계

매뉴얼 17.12.2절은 Online DDL 작업을 세 단계로 설명합니다.

| 단계 | 하는 일 | 메타데이터 락 |
|---|---|---|
| 1단계: 초기화(Initialization) | 스토리지 엔진 능력, 문장 내용, 사용자가 지정한 `ALGORITHM`·`LOCK` 옵션을 보고 허용할 동시성을 결정합니다 | 현재 테이블 정의를 보호하려고 **shared upgradeable** 메타데이터 락을 잡습니다 |
| 2단계: 실행(Execution) | 문장을 준비하고 실행합니다. 동시 DML이 허용되면 온라인 로그에 변경을 기록합니다 | 필요하면 준비 단계에서 exclusive로 올리며, 이때 잠깐 exclusive MDL을 가질 수 있습니다 |
| 3단계: 테이블 정의 커밋(Commit Table Definition) | 이전 테이블 정의를 밀어내고 새 정의를 커밋합니다 | **exclusive 메타데이터 락으로 업그레이드**합니다. 획득한 뒤 유지 시간은 짧습니다 |

문제는 3단계의 exclusive 업그레이드입니다. 매뉴얼은 이렇게 못 박습니다.

> 온라인 DDL 작업은 테이블에 메타데이터 락을 쥐고 있는 동시 트랜잭션이 커밋하거나 롤백할 때까지 기다려야 할 수 있습니다. DDL 시작 전이나 실행 중에 시작된 트랜잭션이 바뀌는 테이블의 메타데이터 락을 쥘 수 있습니다. 오래 실행되거나 비활성 상태인 트랜잭션은 exclusive 메타데이터 락 대기 때문에 online DDL 작업을 타임아웃시킬 수 있습니다. 또한 **online DDL 작업이 요청한 대기 중인 exclusive 메타데이터 락은 그 테이블에 대한 후속 트랜잭션을 막습니다.**

마지막 문장이 장애의 핵심입니다. DDL이 3단계에서 exclusive 락을 요청했는데 누군가 락을 쥐고 있으면 그 요청은 `PENDING`으로 남고, 그 뒤에 테이블을 읽거나 쓰려는 새 문장은 모두 그 대기열 뒤에 섭니다. 시간 순서로 그리면 다음과 같습니다.

```text
시간 ->
[트랜잭션 A] BEGIN; SELECT ... ─────────── (SHARED_READ, TRANSACTION 락 유지) ─────────── COMMIT
                     │
[DDL 세션]           └─ ALTER TABLE ... (SHARED_UPGRADEABLE 획득)
                              └─ EXCLUSIVE 요청: PENDING ──────────────(A가 커밋해야 획득)
                                       │
[새 SELECT]                            └─ SELECT ... (SHARED_READ) PENDING ─────────── 계속 대기
[새 INSERT]                            └─ INSERT ... (SHARED_WRITE) PENDING ─────────── 계속 대기
[새 UPDATE]                            └─ UPDATE ... (SHARED_WRITE) PENDING ─────────── 계속 대기
```

즉 원인은 "DDL이 오래 걸린다"가 아니라 **DDL이 락을 얻지 못해 줄의 머리에서 막혀 있고, 그 뒤의 트래픽이 함께 멈춘 것**입니다. 이 상태에서 DDL을 죽이면 대기 줄이 풀리지만, 원인 트랜잭션은 그대로 남아 다음 DDL에서 같은 일이 반복됩니다.

### 1.3 "Online"이라는 이름이 막아 주지 않는 것

`ALGORITHM=INPLACE, LOCK=NONE`은 "동시 DML을 허용한다"는 뜻이지 "메타데이터 락을 전혀 쓰지 않는다"는 뜻이 아닙니다. 매뉴얼 17.12.8절은 in-place online DDL 제한으로 다음을 명시합니다.

- in-place online DDL 작업이 끝나기 전에, 테이블의 메타데이터 락을 쥔 트랜잭션이 커밋하거나 롤백하기를 기다려야 합니다.
- online DDL은 실행 단계에서도 잠깐 exclusive 메타데이터 락이 필요할 수 있고, 테이블 정의를 갱신하는 마지막 단계에서는 **항상** exclusive 메타데이터 락이 필요합니다.
- 그래서 메타데이터 락을 쥔 트랜잭션이 online DDL 작업을 막을 수 있으며, DDL 시작 전에 이미 시작된 트랜잭션도, DDL 실행 중에 시작된 트랜잭션도 원인이 될 수 있습니다.

INSTANT도 예외가 아닙니다. MySQL 8.4의 ALTER TABLE 문서는 세 알고리즘을 이렇게 구분합니다.

- `COPY`: 원본 테이블의 복사본에 데이터를 행 단위로 복사합니다. 동시 DML은 허용되지 않습니다.
- `INPLACE`: 테이블 데이터를 복사하지 않거나(인덱스 추가 등) 제자리에서 재구축합니다. 준비·실행 단계에서 exclusive 메타데이터 락이 잠깐 필요할 수 있고, 보통 동시 DML을 지원합니다.
- `INSTANT`: 데이터 사전의 메타데이터만 수정합니다. **실행 단계에서 exclusive 메타데이터 락이 잠깐 필요할 수 있습니다.** 테이블 데이터는 건드리지 않아 즉시 끝나고, 동시 DML이 허용됩니다.

> MySQL 8.0 "What Is New" 초기 문구는 INSTANT 연산에 대해 "No metadata locks are taken on the table"이라고 표현했지만, 현재 8.0과 8.4의 ALTER TABLE 문서는 INSTANT도 실행 단계에서 exclusive 메타데이터 락을 잠깐 가질 수 있다고 설명합니다. 운영에서 INSTANT `ADD COLUMN`이 `Waiting for table metadata lock`으로 보인다면 현재 문서의 설명이 맞습니다.

그래서 "컬럼 하나 추가라서 INSTANT로 즉시 끝난다"는 판단은 테이블이 한가할 때만 맞습니다. 커밋되지 않은 트랜잭션이 같은 테이블의 메타데이터 락을 쥐고 있으면 INSTANT도 락을 못 얻어 기다리고, 그 요청이 exclusive이기 때문에 뒤따르는 트래픽 역시 함께 막습니다.

---

## 2. Metadata Lock의 규칙을 정확히 알기

### 2.1 언제 얻고 언제 놓는가

매뉴얼 10.11.4절의 규칙은 단순하지만, 실무에서 놓치기 쉬운 예외가 몇 가지 있습니다.

- **락 획득**: 문장이 테이블을 사용할 때 메타데이터 락을 잡습니다. 문장은 락을 한 번에 하나씩 얻으며, 그 과정에서 데드락 감지도 수행합니다.
- **트랜잭션 단위 유지**: 트랜잭션 안에서 테이블을 사용하면 그 락은 **트랜잭션이 끝날 때까지** 유지됩니다. 트랜잭션 테이블뿐 아니라 비트랜잭션 테이블에도 같은 원칙이 적용됩니다. DDL은 그 트랜잭션이 끝날 때까지 기다립니다.
- **autocommit**: autocommit 모드에서는 각 문장이 사실상 하나의 트랜잭션이므로, 메타데이터 락도 그 문장이 끝날 때까지만 유지됩니다.
- **실패한 문장도 락을 일찍 놓지 않습니다**: 문법은 맞지만 실행 중 실패한 문장이 락을 획득했다면, 그 문장은 binary log에 기록되므로 락 해제는 여전히 트랜잭션 끝으로 미뤄집니다.
- **PREPARE**: `PREPARE` 중 획득한 메타데이터 락은 준비가 끝나면 해제됩니다. 여러 문장 트랜잭션 안이어도 마찬가지입니다.
- **XA PREPARED**: `PREPARED` 상태의 XA 트랜잭션은 클라이언트 연결이 끊기거나 서버가 재시작되어도 `XA COMMIT`이나 `XA ROLLBACK`이 실행될 때까지 메타데이터 락을 유지합니다.

메타데이터 락은 테이블만의 것이 아닙니다. 스키마, 저장 프로그램(프로시저·함수·트리거·이벤트), 테이블스페이스, `GET_LOCK()` 사용자 락, locking service 락에도 적용됩니다. 그리고 외래 키 제약으로 연결된 테이블에도 락이 확장됩니다. 부모 테이블을 갱신할 때 외래 키 메타데이터를 갱신하기 위해 자식 테이블에 메타데이터 락이 잡힙니다.

### 2.2 락 타입과 상태 값 읽기

`performance_schema.metadata_locks` 테이블의 `LOCK_TYPE` 열에 올 수 있는 값은 매뉴얼 기준으로 다음과 같습니다.

`INTENTION_EXCLUSIVE`, `SHARED`, `SHARED_HIGH_PRIO`, `SHARED_READ`, `SHARED_WRITE`, `SHARED_UPGRADABLE`, `SHARED_NO_WRITE`, `SHARED_NO_READ_WRITE`, `EXCLUSIVE`

이 중 진단에서 가장 자주 보게 되는 조합은 다음과 같습니다. 실제 타입은 문장과 서버 버전에 따라 달라질 수 있으므로, 아래는 대표적인 패턴으로 읽어야 합니다.

| 문장 예시 | 잡는 락 타입 | 유지 기간 | 의미 |
|---|---|---|---|
| autocommit `SELECT` | `SHARED_READ` | `STATEMENT` | 문장이 끝나면 바로 해제되어 DDL을 막지 않습니다 |
| 트랜잭션 안의 `SELECT` | `SHARED_READ` | `TRANSACTION` | 커밋 전까지 DDL을 막습니다 |
| `INSERT`, `UPDATE`, `DELETE` | `SHARED_WRITE` | `STATEMENT` 또는 `TRANSACTION` | 트랜잭션 안이면 커밋 전까지 DDL을 막습니다 |
| Online DDL 실행 중 | `SHARED_UPGRADEABLE` | `TRANSACTION` 계열 | 테이블 정의를 보호하며 동시 DML은 허용합니다 |
| DDL 정의 커밋 | `EXCLUSIVE` | 짧게 | 이 요청이 대기 상태가 되면 뒤의 트래픽이 막힙니다 |

`LOCK_DURATION`은 `STATEMENT`, `TRANSACTION`, `EXPLICIT` 중 하나입니다. `STATEMENT`와 `TRANSACTION`은 각각 문장 끝, 트랜잭션 끝에 암묵적으로 해제되는 락이고, `EXPLICIT`은 `FLUSH TABLES WITH READ LOCK`처럼 명시적으로 풀어야 하는 락입니다.

`LOCK_STATUS`는 다음 값을 가집니다.

- `GRANTED`: 락을 얻은 상태입니다.
- `PENDING`: 요청했지만 아직 얻지 못한 상태입니다. 이 행이 바로 대기 줄입니다.
- `VICTIM`: 데드락 감지기가 데드락을 끊기 위해 요청을 취소한 직후의 짧은 상태입니다(`ER_LOCK_DEADLOCK`, 1213).
- `TIMEOUT`: 대기 요청이 타임아웃된 직후의 짧은 상태입니다(`ER_LOCK_WAIT_TIMEOUT`, 1205).
- `KILLED`: 락이나 대기 요청이 kill된 직후의 짧은 상태입니다.
- `PRE_ACQUIRE_NOTIFY`, `POST_RELEASE_NOTIFY`: 메타데이터 락 서브시스템이 스토리지 엔진에 알리는 동안의 짧은 상태입니다.

`VICTIM`, `TIMEOUT`, `KILLED`는 곧 행이 삭제되므로 순간적으로만 보입니다. 대기 원인을 분석할 때는 `PENDING`과 `GRANTED` 행을 나란히 놓고 보는 것이 핵심입니다.

메타데이터 락 계측은 `wait/lock/metadata/sql/mdl` instrument를 사용하며 기본값은 활성화입니다. 서버 설정에서 이 instrument를 끄면 `metadata_locks` 테이블이 비어 버리므로, 진단 전에 활성 여부를 확인하는 편이 좋습니다.

```sql
SELECT NAME, ENABLED, TIMED
FROM performance_schema.setup_instruments
WHERE NAME = 'wait/lock/metadata/sql/mdl';
```

테이블 크기는 자동으로 조정되며, 서버 시작 시 `performance_schema_max_metadata_locks`로 상한을 조정할 수 있습니다. `TRUNCATE TABLE`은 허용되지 않는 읽기 전용 테이블입니다.

### 2.3 대기 우선순위와 메타데이터 락 데드락

`metadata_locks`의 대기 행이 단순히 먼저 온 순서대로 처리되는 것은 아닙니다. 매뉴얼 10.11.4절은 락 획득 규칙을 이렇게 설명합니다.

- 여러 세션이 같은 락을 기다리면 **우선순위가 가장 높은 요청**이 먼저 처리됩니다. 쓰기 락 요청이 읽기 락 요청보다 우선순위가 높습니다.
- `max_write_lock_count`가 낮은 값으로 설정되어 있으면, 읽기 락 요청이 이미 10개의 쓰기 락 요청에 밀린 뒤에는 읽기 요청이 우선될 수 있습니다. 기본값이 매우 커서 보통은 이 동작이 나타나지 않습니다.
- 문장들은 메타데이터 락을 동시에 잡지 않고 하나씩 잡으며, 그 과정에서 데드락을 감지합니다.
- DDL 문장, `LOCK TABLES` 같은 문장은 동시 DDL 간 데드락을 줄이기 위해 **명시적으로 지정된 테이블을 이름 순서대로** 락합니다. 외래 키 관계처럼 암묵적으로 쓰이는 테이블은 다른 순서로 락될 수 있습니다.

이 규칙 때문에 DDL이 exclusive 락을 기다리기 시작하면, 그 뒤에 도착한 `SELECT`의 `SHARED_READ` 요청은 우선순위에서 밀려 계속 대기합니다. DDL이 락을 얻는 순간 잠깐 진행되고 곧 락을 놓지만, 그때까지 쌓인 요청이 다시 처리되면서 지연이 파도처럼 번집니다.

메타데이터 락에도 데드락은 있습니다. 예를 들어 두 세션이 서로 다른 순서로 두 테이블의 DDL을 실행하거나, `LOCK TABLES`와 `RENAME TABLE`이 엇갈리면 서로의 락을 기다리다 데드락이 됩니다. 이때 한 요청이 `VICTIM`으로 표시되며 1213 오류를 받습니다. `SHOW FULL PROCESSLIST`에는 1213이 보이지 않고 대기만 보일 수 있으므로, 애플리케이션 로그의 1213도 함께 봐야 합니다. 외래 키가 있는 테이블은 다음 상황에서도 서로를 기다릴 수 있습니다.

- 자식 테이블의 `ALTER TABLE`이, 부모 테이블의 변경이 `ON UPDATE`나 `ON DELETE`의 `CASCADE`·`SET NULL`로 자식 테이블을 바꾸는 트랜잭션의 커밋을 기다릴 수 있습니다.
- 부모 테이블은 외래 키 절이 없어도, `INSERT`·`UPDATE`·`DELETE`가 자식 테이블에 `ON UPDATE`·`ON DELETE` 동작을 일으키는 동안 `ALTER TABLE` 완료를 기다릴 수 있습니다.

### 2.4 lock_wait_timeout: 기본값이 1년이다

메타데이터 락 대기 시간을 정하는 변수는 `innodb_lock_wait_timeout`(행 잠금용, 기본 50초)이 아니라 **`lock_wait_timeout`**입니다. 매뉴얼의 정의는 다음과 같습니다.

| 항목 | 값 |
|---|---|
| 이름 | `lock_wait_timeout` |
| 범위 | Global, Session |
| 동적 변경 | 가능 |
| 타입 | Integer |
| 기본값 | `31536000` (1년) |
| 최솟값 | `1` |
| 최댓값 | `31536000` |
| 단위 | 초 |

이 타임아웃은 메타데이터 락을 사용하는 **모든 문장**에 적용됩니다. 테이블·뷰·저장 프로시저·저장 함수에 대한 DML과 DDL, `LOCK TABLES`, `FLUSH TABLES WITH READ LOCK`, `HANDLER` 문장이 포함됩니다. `GRANT`·`REVOKE`처럼 `mysql` 시스템 테이블에 암묵적으로 접근하는 경우에는 적용되지 않지만, 시스템 테이블을 직접 `SELECT`·`UPDATE`하는 경우에는 적용됩니다.

주의할 점이 하나 더 있습니다. **타임아웃 값은 각 메타데이터 락 획득 시도마다 따로 적용됩니다.** 한 문장이 락을 여러 개 필요로 하면 `lock_wait_timeout`보다 더 오래 기다린 뒤에야 타임아웃 오류를 낼 수 있습니다. 타임아웃이 발생하면 `ER_LOCK_WAIT_TIMEOUT`(1205)이 보고됩니다. 이 변수는 `LOCK INSTANCE FOR BACKUP` 문장이 락을 기다리는 시간에도 적용됩니다.

```sql
SELECT @@GLOBAL.lock_wait_timeout, @@SESSION.lock_wait_timeout;

-- 마이그레이션 세션에서만 짧게 제한합니다
SET SESSION lock_wait_timeout = 10;
```

기본값이 1년이라는 점이 실무에서 특히 위험합니다. 마이그레이션 도구가 `lock_wait_timeout`을 따로 설정하지 않으면, **DDL은 1년까지 `PENDING` 상태로 앉아 있을 수 있고, 그동안 테이블을 쓰는 모든 트래픽이 줄을 서게 됩니다.** 반대로 1205 오류가 났을 때 그것이 행 잠금 타임아웃인지 메타데이터 락 타임아웃인지 구분하려면 2.2절의 `metadata_locks`와 310번 글의 `data_lock_waits`를 함께 봐야 합니다. 두 경우 모두 같은 1205 코드를 쓰기 때문입니다.

---

## 3. Online DDL: INSTANT, INPLACE, COPY

### 3.1 세 알고리즘 비교

매뉴얼 15.1.9절과 17.12절을 기준으로 세 알고리즘을 비교하면 다음과 같습니다.

| 항목 | INSTANT | INPLACE | COPY |
|---|---|---|---|
| 데이터 처리 | 데이터 사전의 메타데이터만 수정 | 데이터를 복사하지 않거나 제자리에서 재구축 | 원본 복사본을 만들어 행 단위로 복사 |
| 동시 DML | 허용 | 보통 허용(작업과 `LOCK` 절에 따라 다름) | 허용되지 않음 |
| 동시 조회 | 허용 | 허용 | 교체 직전까지 허용, 교체 순간에는 막힘 |
| 메타데이터 락 | 실행 단계에서 exclusive를 잠깐 가질 수 있음 | 초기화에 `SHARED_UPGRADEABLE`, 실행·커밋에서 exclusive를 잠깐 | 시작과 교체 단계에서 exclusive 필요 |
| 작업 시간 | 테이블 크기와 무관하게 즉시 | 스캔·정렬·재구축으로 테이블 크기에 비례할 수 있음 | 가장 무겁고 임시 공간이 더 필요 |
| 대표 작업 | 열 추가·삭제, 열 이름 변경, 기본값 변경, `ENUM`·`SET` 값 추가, 가상 열, 테이블 이름 변경 | 보조 인덱스 추가·삭제, `VARCHAR` 확장, `NULL`·`NOT NULL` 변경, 기본 키·외래 키 추가(조건) | 데이터 타입 변경, 열 순서 변경, `STORED` 생성 열 추가, 문자 집합 변환, 파일-퍼-테이블 암호화 |

`ALGORITHM` 절을 생략하면 MySQL은 지원되는 작업에 **INSTANT**를 먼저 쓰고, 지원하지 않으면 **INPLACE**, 그것도 지원하지 않으면 **COPY**를 씁니다. `ALGORITHM=DEFAULT`는 생략과 같습니다. 반대로 `ALGORITHM=INSTANT`나 `ALGORITHM=INPLACE`를 명시하면 지정한 알고리즘이 불가능한 경우 다른 알고리즘으로 슬그머니 넘어가지 않고 **즉시 오류로 실패**합니다. 실수로 COPY가 도는 것을 막는 가장 확실한 방법이 명시입니다.

### 3.2 INSTANT: 기본 알고리즘이지만 공짜가 아니다

MySQL 8.4에서 열 추가와 삭제는 지원되는 경우 `ALGORITHM=INSTANT`가 기본 알고리즘입니다. 하지만 INSTANT에는 분명한 제약이 있고, 그 제약을 모르면 "왜 INSTANT가 안 되지"에서 시간을 잃습니다.

매뉴얼 기준으로 INSTANT를 지원하는 작업은 다음과 같습니다.

| 작업 | INSTANT 지원 | 참고 |
|---|---|---|
| 열 추가(`ADD COLUMN`) | 지원 | 8.4 기본. 제약 있음 |
| 열 삭제(`DROP COLUMN`) | 지원 | 8.0.29부터. 제약 있음 |
| 열 이름 변경 | 지원 | 같은 데이터 타입과 `NULL` 속성을 유지할 때 |
| 열 기본값 설정·삭제 | 지원 | 데이터 사전의 기본값만 변경 |
| `ENUM`·`SET` 정의 수정 | 지원 | 끝에 값 추가, 저장 크기 유지 시 |
| 가상(`VIRTUAL`) 생성 열 추가·삭제 | 지원 | 비파티션 테이블 |
| 인덱스 타입 변경 | 지원 | `USING BTREE` 같은 변경 |
| 테이블 이름 변경 | 지원 | 파일 이름만 변경 |

INSTANT 열 추가·삭제에 적용되는 제약은 다음과 같습니다.

- INSTANT를 지원하지 않는 다른 `ALTER TABLE` 동작과 한 문장에 섞을 수 없습니다. 예를 들어 열 추가와 열 타입 변경을 한 `ALTER TABLE`에 쓰면 INSTANT가 아닙니다.
- `ROW_FORMAT=COMPRESSED` 테이블, `FULLTEXT` 인덱스가 있는 테이블, 데이터 사전 테이블스페이스에 있는 테이블, 임시 테이블에서는 열을 추가·삭제할 수 없습니다. 임시 테이블은 COPY 알고리즘만 지원합니다.
- 시스템 스키마 테이블(`mysql` 내부 테이블 등)에는 열을 추가·삭제할 수 없습니다.
- 함수 기반 인덱스(functional index)에 쓰인 열은 INSTANT로 삭제할 수 없습니다.
- 다른 테이블의 외래 키가 참조하는 열에는 INSTANT를 쓸 수 없습니다. 8.4.4 릴리스 노트는 이 규칙을 검사하는 코드가 제약의 마지막 필드를 확인하지 않던 버그(Bug #115457)를 고쳤다고 기록합니다. 이는 규칙 자체가 존재함을 보여 줍니다.
- `AUTO_INCREMENT` 열 추가는 INSTANT 대상이 아닙니다. 동시 DML이 허용되지 않고, 최소 `ALGORITHM=INPLACE, LOCK=SHARED`가 필요합니다.

행 크기와 열 개수, 행 버전에도 한도가 있습니다. 열을 INSTANT로 추가할 때 행 크기가 한도를 넘으면 다음 오류가 납니다.

```text
ERROR 4092 (HY000): Column can't be added with ALGORITHM=INSTANT as after this max possible row size crosses max permissible row size. Try ALGORITHM=INPLACE/COPY.
```

테이블의 내부 표현에서 열 개수가 1022개를 넘으면 다음 오류가 납니다.

```text
ERROR 4158 (HY000): Column can't be added to `tbl_name` with ALGORITHM=INSTANT anymore. Please try ALGORITHM=INPLACE/COPY
```

INSTANT로 열을 추가하거나 삭제할 때마다 **행 버전(row version)** 이 하나 늘어납니다. `INFORMATION_SCHEMA.INNODB_TABLES.TOTAL_ROW_VERSIONS`가 이 값을 추적하며, 처음 값은 0입니다. 테이블을 재구축하는 `ALTER TABLE`이나 `OPTIMIZE TABLE`을 실행하면 다시 0으로 초기화됩니다. MySQL 8.4에서 허용되는 최대 행 버전은 64입니다(문서 기준 9.1.0부터 255). 한도에 도달하면 INSTANT 추가·삭제가 거부됩니다.

```text
ERROR 4092 (HY000): Maximum row versions reached for table test/t1. No more columns can be added or dropped instantly. Please use COPY/INPLACE.
```

INSTANT로 추가한 열의 메타데이터는 `INFORMATION_SCHEMA.INNODB_COLUMNS.DEFAULT_VALUE`, `HAS_DEFAULT`와 `INNODB_TABLES.INSTANT_COLS`에서 확인할 수 있습니다. 실행 전에 상태를 점검하는 쿼리는 이렇습니다.

```sql
SELECT NAME, ROW_FORMAT, TOTAL_ROW_VERSIONS, INSTANT_COLS
FROM information_schema.innodb_tables
WHERE NAME = 'shop/orders';

SELECT NAME, HAS_DEFAULT, DEFAULT_VALUE
FROM information_schema.innodb_columns
WHERE TABLE_ID = (
  SELECT TABLE_ID FROM information_schema.innodb_tables WHERE NAME = 'shop/orders'
)
AND NAME = 'coupon_id';
```

INSTANT에는 `LOCK` 절도 제약이 있습니다. **`ALGORITHM=INSTANT`를 쓰는 작업에는 `LOCK=DEFAULT`만 허용되며 나머지 `LOCK` 값은 적용되지 않습니다.** 그래서 `ALGORITHM=INSTANT, LOCK=NONE`처럼 쓰지 말고 `ALGORITHM=INSTANT` 또는 `ALGORITHM=INSTANT, LOCK=DEFAULT`로 씁니다.

버전별로 세부 동작도 다릅니다.

- MySQL 8.0.12에서 INSTANT `ADD COLUMN`이 도입됐지만, 그때는 테이블의 **마지막 열**로만 추가할 수 있었습니다.
- MySQL 8.0.29부터 아무 위치에나 INSTANT로 열을 추가할 수 있고, INSTANT `DROP COLUMN`도 지원하게 됐습니다. `TOTAL_ROW_VERSIONS` 열도 이때 추가됐습니다. 참고로 8.0.29 릴리스는 심각한 문제로 배포가 회수되어 8.0.30 이상 사용을 권고하고 있습니다.
- MySQL 8.4.4부터는 **빈 테이블**에 대한 `ADD COLUMN`·`DROP COLUMN`은 기본값이 INSTANT가 아니라 INPLACE로 동작해 행 버전이 늘지 않습니다.

마지막으로 다시 강조하면, INSTANT는 "테이블 데이터를 안 건드린다"는 뜻이지 "메타데이터 락을 안 기다린다"는 뜻이 아닙니다. 실행 단계에서 exclusive 메타데이터 락을 잠깐 얻어야 하므로, 1.2절의 대기 구조에 그대로 들어갑니다.

### 3.3 INPLACE와 LOCK 절

`LOCK` 절은 in-place 작업과 일부 copy 작업에 지정할 수 있으며, 동시 조회와 DML의 수준을 조정합니다. 제한이 강한 순서대로 다음과 같습니다.

| LOCK 값 | 허용하는 동시성 | 설명 |
|---|---|---|
| `NONE` | 동시 조회와 DML 모두 허용 | 지원되지 않는 작업이면 오류가 납니다 |
| `SHARED` | 동시 조회 허용, DML 차단 | DML은 작업이 끝날 때까지 막힙니다 |
| `DEFAULT` | 가능한 한 많은 동시성 허용 | `LOCK` 절을 생략한 것과 같습니다 |
| `EXCLUSIVE` | 동시 조회와 DML 모두 차단 | 작업을 최단 시간에 끝내려 할 때 씁니다 |

동시 DML이 필요해서 `LOCK=NONE`을 지정했는데 그 작업이 동시 DML을 지원하지 않으면 문장은 즉시 오류로 중단됩니다. 그래서 `LOCK=NONE`은 "가능하면 온라인으로"가 아니라 "온라인이 아니면 실패해라"라는 강한 요구 사항입니다. 운영에서는 이 편이 오히려 안전합니다. 예상치 못한 DML 차단을 막아 주기 때문입니다.

```sql
-- 보조 인덱스 추가: 테이블 재구축 없이 동시 DML 허용
ALTER TABLE orders
  ADD INDEX idx_orders_user_created (user_id, created_at),
  ALGORITHM=INPLACE, LOCK=NONE;
```

INPLACE에서 주의할 점은 작업마다 동시 DML 지원 여부가 다르다는 것입니다.

- **보조 인덱스 추가·삭제**: 테이블을 재구축하지 않고 동시 DML을 허용합니다. 다만 `FULLTEXT` 인덱스는 첫 추가 시 `FTS_DOC_ID` 열이 없으면 테이블을 재구축하고 동시 DML을 허용하지 않습니다. `SPATIAL` 인덱스도 동시 DML을 허용하지 않습니다.
- **기본 키 추가**: INPLACE로 재구축하며 동시 DML은 허용되지만 데이터를 상당히 재배치하므로 비용이 큽니다. 클러스터드 인덱스 구조를 바꾸는 작업이라 보조 인덱스 같은 온라인 이점은 적용되지 않습니다. 기본 키 삭제는 `ALGORITHM=COPY`만 지원합니다.
- **열 추가**: INSTANT가 불가능하면 INPLACE로 넘어가는데, INPLACE `ADD COLUMN`은 테이블을 재구축합니다. 동시 DML은 허용되지만 테이블 크기에 비례해 오래 걸릴 수 있습니다.
- **열 타입 변경**: INPLACE로는 안 되고 COPY만 가능합니다.
- **외래 키 추가**: `foreign_key_checks`가 꺼져 있을 때만 INPLACE가 가능하고, 그렇지 않으면 COPY만 지원합니다. 외래 키 삭제는 INPLACE로 가능합니다.

매뉴얼 17.12.8절의 제한도 함께 기억해야 합니다.

- 테이블에 `ON ... CASCADE`나 `ON ... SET NULL` 제약이 있으면 `LOCK=NONE`을 사용할 수 없습니다.
- in-place online DDL은 동시에 실행된 DML을 온라인 로그로 기록했다가 나중에 적용합니다. 이 과정에서 일시적이지만 `Duplicate entry`(1062) 오류가 날 수 있습니다.
- online DDL을 일시 중지하거나 I/O·CPU 사용량을 조절하는 장치는 없습니다.
- online DDL이 실패하면 롤백 비용이 클 수 있습니다.
- 오래 실행되는 online DDL은 복제 지연을 일으킬 수 있습니다. source에서 DDL이 끝나야 replica에서 실행되고, source에서 동시에 처리된 DML은 replica의 DDL이 끝난 뒤에나 적용됩니다.

진행 상황은 Performance Schema의 stage 이벤트로 볼 수 있습니다. `stage/innodb/alter table%` instrument와 stage consumer를 켜면 `events_stages_current`에서 `WORK_COMPLETED`와 `WORK_ESTIMATED`를 볼 수 있습니다.

```sql
UPDATE performance_schema.setup_instruments
SET ENABLED = 'YES'
WHERE NAME LIKE 'stage/innodb/alter%';

UPDATE performance_schema.setup_consumers
SET ENABLED = 'YES'
WHERE NAME LIKE '%stages%';

SELECT EVENT_NAME, WORK_COMPLETED, WORK_ESTIMATED
FROM performance_schema.events_stages_current;
```

단계 이름은 `read PK and internal sort`, `merge sort`, `insert`, `log apply index`, `flush`, `log apply table`, `end` 등이며, `WORK_ESTIMATED`는 작업 중에 보정될 수 있습니다. 이 계측은 공간 인덱스 추가는 반영하지 않는다는 제한이 있습니다.

### 3.4 COPY: 가장 무겁고, 조용히 트래픽을 멈춘다

COPY는 원본 테이블의 복사본을 만들어 데이터를 행 단위로 복사한 뒤, 원본을 지우고 복사본의 이름을 원래 이름으로 바꾸는 방식입니다. 매뉴얼이 COPY에 대해 설명하는 동작은 다음과 같습니다.

- `ALTER TABLE`은 테이블을 수정하는 다른 작업이 끝나기를 기다립니다.
- 작업이 실행되는 동안 원본 테이블은 다른 세션에서 **읽을 수는 있습니다.**
- `ALTER TABLE`이 시작된 뒤에 들어온 업데이트와 쓰기는 새 테이블이 준비될 때까지 **멈춰 있다가**, 준비되면 새 테이블로 자동 전달됩니다.
- 예외가 하나 있습니다. 오래된 테이블 구조를 테이블 캐시와 테이블 정의 캐시에서 비울 시점이 되면 **읽기까지 막습니다.** 이 시점에 exclusive 락을 얻어야 하므로 현재 읽는 세션이 끝나기를 기다리고, 그동안 새 읽기와 쓰기를 모두 막습니다.

그래서 COPY 알고리즘이 도는 동안에는 처음부터 끝까지 쓰기가 멈춰 있고, 마지막 교체 시점에는 exclusive 락을 얻기 위해 기다리면서 읽기까지 막힙니다. 이 마지막 대기가 바로 `Waiting for table metadata lock`으로 보입니다. 긴 리포트 조회 하나가 교체 시점에 걸리면, 이미 오래 쓰기가 멈춘 상태에서 조회가 끝날 때까지 읽기와 쓰기가 모두 멈추게 됩니다.

COPY가 필요한 대표 작업은 데이터 타입 변경, 열 순서 변경(`FIRST`·`AFTER`), `STORED` 생성 열 추가, `CONVERT TO CHARACTER SET`에 의한 문자 집합 변환, 파일-퍼-테이블 테이블스페이스 암호화 등입니다. 이런 변경은 "온라인"이 아닙니다. 큰 테이블이라면 시간 창과 대안을 먼저 정해야 합니다.

### 3.5 자주 하는 변경별 알고리즘 정리

매뉴얼 17.12.1절과 17.12.2절의 표를 실무 빈도 순으로 요약하면 다음과 같습니다. 별표가 붙은 항목은 조건이 따릅니다.

| 변경 작업 | 기본 또는 가능한 알고리즘 | 테이블 재구축 | 동시 DML | 핵심 주의점 |
|---|---|---|---|---|
| 열 추가 | INSTANT(기본), INPLACE | INSTANT는 아님, INPLACE는 재구축 | 허용 | 제약·행 버전·4092/4158 오류 확인 |
| 열 삭제 | INSTANT(기본), INPLACE | INPLACE는 재구축 | 허용 | 8.0.29 이상, 함수 인덱스 열은 불가 |
| 열 이름 변경 | INSTANT, INPLACE | 아님 | 허용 | 타입과 `NULL` 속성 유지 시 |
| 열 기본값 변경·삭제 | INSTANT | 아님 | 허용 | 메타데이터만 수정 |
| `ENUM`·`SET` 값 추가 | INSTANT, INPLACE | 아님 | 허용 | 끝에 추가하고 저장 크기가 같을 때만 |
| 가상(`VIRTUAL`) 생성 열 추가·삭제 | INSTANT | 아님 | 허용 | 비파티션 테이블 |
| 보조 인덱스 추가·삭제 | INPLACE | 아님 | 허용 | `FULLTEXT`·`SPATIAL`은 DML 불가 |
| 열 순서 변경 | INPLACE | 재구축 | 허용 | 비용 큼 |
| 열 타입 변경 | COPY | 재구축 | 불가 | 온라인 불가, 시간 창 필요 |
| `VARCHAR` 크기 확장 | INPLACE | 아님 | 허용 | 255바이트 경계를 넘으면 COPY |
| `NULL`·`NOT NULL` 변경 | INPLACE | 재구축 | 허용 | 데이터 정리와 시간 필요 |
| 기본 키 추가 | INPLACE | 재구축 | 허용 | 비용 큼 |
| 기본 키 삭제 | COPY | 재구축 | 불가 | 같은 문장에서 새 PK를 추가하면 INPLACE 가능 |
| 외래 키 추가 | INPLACE 또는 COPY | 아님 | 허용 | `foreign_key_checks=0`일 때만 INPLACE |
| 외래 키 삭제 | INPLACE | 아님 | 허용 | |
| `STORED` 생성 열 추가 | COPY | 재구축 | 불가 | 서버가 식을 평가해야 함 |
| 문자 집합 변환(`CONVERT TO`) | INPLACE | 재구축 | 불가 | 읽기만 가능, 쓰기 차단 |
| `OPTIMIZE`, `FORCE`, `ENGINE=InnoDB` 재구축 | INPLACE | 재구축 | 허용 | `FULLTEXT` 테이블은 INPLACE 불가 |
| 테이블 이름 변경 | INSTANT, INPLACE | 아님 | 허용 | 권한은 새 이름으로 자동 이전되지 않음 |
| 파티션 작업 | 작업마다 다름 | 대개 재구축 | 대개 불가 | `PARTITION BY` 등은 COPY만 |

---

## 4. 진단: 누가 누구를 막고 있는지 찾는 순서

### 4.1 1단계: 대기 중인 세션 목록에서 DDL과 피해자 구분하기

먼저 `SHOW FULL PROCESSLIST` 또는 Performance Schema의 `processlist` 테이블에서 `Waiting for table metadata lock` 상태인 세션을 추립니다. 매뉴얼은 `SHOW PROCESSLIST`의 Information Schema 구현이 폐기 예정이고 Performance Schema 구현을 권장하므로, 아래처럼 조회하는 편이 안전합니다.

```sql
SELECT ID, USER, HOST, DB, COMMAND, TIME, STATE, LEFT(INFO, 200) AS SQL_TEXT
FROM performance_schema.processlist
WHERE STATE = 'Waiting for table metadata lock'
ORDER BY TIME DESC;
```

여기서 보는 것은 두 가지입니다.

1. **가장 오래 기다린 세션이 무엇인지**: `ALTER TABLE`, `DROP TABLE`, `CREATE INDEX` 같은 DDL이 머리에 있는 경우가 많습니다.
2. **그 DDL 뒤에 어떤 평범한 문장들이 밀려 있는지**: `SELECT`, `INSERT`, `UPDATE`가 `TIME`이 작은 값부터 줄 서 있으면 1.2절의 대기 줄이 만들어졌다는 뜻입니다.

하지만 이 목록만으로는 **원인 세션을 못 찾을 수 있습니다.** 원인 세션이 트랜잭션을 열어 둔 채 아무 문장도 실행하지 않는 `Sleep` 상태라면 `STATE`가 `Sleep`으로 보이고 `WAITING` 목록에 잡히지 않기 때문입니다. 그래서 다음 단계가 필요합니다.

### 4.2 2단계: sys.schema_table_lock_waits로 차단 관계 보기

MySQL의 `sys` 스키마에는 메타데이터 락을 기다리는 세션과 그 세션을 막는 세션을 짝지어 보여 주는 `schema_table_lock_waits` 뷰가 있습니다. 대기 중인 PID와 차단 중인 PID, 각각의 쿼리, 그리고 그대로 실행할 수 있는 `KILL` 문장까지 알려 줍니다.

```sql
SELECT
  object_schema,
  object_name,
  waiting_pid,
  waiting_lock_type,
  waiting_query,
  waiting_query_secs,
  blocking_pid,
  blocking_lock_type,
  blocking_query,
  sql_kill_blocking_query,
  sql_kill_blocking_connection
FROM sys.schema_table_lock_waits\G
```

읽는 법은 다음과 같습니다.

- `waiting_pid`: 지금 메타데이터 락을 기다리는 세션의 프로세스 목록 ID입니다.
- `waiting_lock_type`: 그 세션이 요청한 락 타입입니다. DDL이라면 `EXCLUSIVE`인 경우가 많습니다.
- `waiting_query_secs`: 얼마나 오래 기다렸는지 초 단위입니다. 이 값이 크면 서비스 영향이 이미 시작됐다고 봐야 합니다.
- `blocking_pid`: 락을 쥐고 있는 세션입니다.
- `blocking_query`: 차단 세션이 실행 중인 문장입니다. 이 값이 `NULL`이면 차단 세션이 **유휴 상태로 트랜잭션만 열어 둔 것**일 가능성이 큽니다.
- `sql_kill_blocking_query`, `sql_kill_blocking_connection`: 각각 차단 세션의 현재 문장만 끊는 `KILL QUERY`, 연결 자체를 끊는 `KILL` 문장입니다. 실행 전에 4.6절의 주의 사항을 확인합니다.

이 뷰가 보이지 않으면 `sys` 스키마가 설치되지 않았거나 권한이 부족한 경우입니다. 그때는 다음 절의 `performance_schema.metadata_locks`를 직접 조인해서 봅니다.

### 4.3 3단계: performance_schema.metadata_locks로 락 소유자와 대기자 나열

`metadata_locks`는 "누가 어떤 객체에 어떤 타입의 락을 잡고 있는지(GRANTED)", "누가 무엇을 기다리는지(PENDING)"를 행 단위로 보여 줍니다. `OWNER_THREAD_ID`를 `performance_schema.threads`와 조인하면 프로세스 목록 ID와 사용자·호스트·명령, 현재 문장을 붙일 수 있습니다.

```sql
SELECT
  ml.OBJECT_SCHEMA,
  ml.OBJECT_NAME,
  ml.LOCK_TYPE,
  ml.LOCK_DURATION,
  ml.LOCK_STATUS,
  t.PROCESSLIST_ID,
  t.PROCESSLIST_USER,
  t.PROCESSLIST_HOST,
  t.PROCESSLIST_TIME,
  t.PROCESSLIST_STATE,
  LEFT(c.SQL_TEXT, 200) AS SQL_TEXT
FROM performance_schema.metadata_locks ml
LEFT JOIN performance_schema.threads t
  ON t.THREAD_ID = ml.OWNER_THREAD_ID
LEFT JOIN performance_schema.events_statements_current c
  ON c.THREAD_ID = ml.OWNER_THREAD_ID
 AND c.EVENT_ID = ml.OWNER_EVENT_ID
WHERE ml.OBJECT_TYPE = 'TABLE'
  AND ml.OBJECT_SCHEMA = 'shop'
  AND ml.OBJECT_NAME = 'orders'
ORDER BY ml.LOCK_STATUS = 'PENDING' DESC, t.PROCESSLIST_TIME DESC;
```

이 쿼리의 결과를 표로 해석하면 다음과 같습니다. 값은 설명용 예시입니다.

| 세션 | PID | 락 타입 | 상태 | 기간 | 해석 |
|---|---|---|---|---|---|
| 원인 트랜잭션 | 3988 | `SHARED_READ` | `GRANTED` | `TRANSACTION` | `BEGIN` 후 `SELECT`를 하고 아직 커밋하지 않음 |
| DDL 세션 | 4021 | `SHARED_UPGRADEABLE` | `GRANTED` | `TRANSACTION` | 초기화 단계의 락은 얻음 |
| DDL 세션 | 4021 | `EXCLUSIVE` | `PENDING` | `TRANSACTION` | 정의 커밋을 위해 exclusive 요청, 3988을 기다림 |
| 새 조회 | 4055 | `SHARED_READ` | `PENDING` | `TRANSACTION` | DDL의 exclusive 요청 뒤에 줄 섬 |
| 새 쓰기 | 4062 | `SHARED_WRITE` | `PENDING` | `TRANSACTION` | 같은 대기 줄 |

`PENDING` 행의 `OWNER_THREAD_ID`를 따라가 `threads`와 `events_statements_current`에서 문장을 확인하면, 어떤 DDL이 무엇 때문에 막혔는지 보입니다. 차단 세션이 유휴 상태라 `events_statements_current`가 비어 있거나 마지막 문장만 남는다면, `events_statements_history`에서 최근 문장을 확인합니다. 이 테이블의 소비자는 `performance_schema.setup_consumers`에서 켜져 있는지 확인해야 합니다.

`metadata_locks`는 인덱스가 `(OBJECT_TYPE, OBJECT_SCHEMA, OBJECT_NAME)`과 `(OWNER_THREAD_ID, OWNER_EVENT_ID)`에 걸려 있으므로, 특정 테이블을 좁혀서 조회하면 부담이 적습니다. 테이블 이름을 모르면 `LOCK_STATUS = 'PENDING'`인 행부터 보고, 그 `OBJECT_NAME`으로 다시 조회하는 식으로 좁힙니다.

### 4.4 4단계: 차단 세션의 트랜잭션을 추적하기

`metadata_locks`에서 차단 세션의 `PROCESSLIST_ID`를 찾았다면, 그 세션이 어떤 트랜잭션을 열어 두고 있는지 확인합니다. InnoDB 트랜잭션은 `INNODB_TRX`에 보입니다.

```sql
SELECT
  trx_id,
  trx_state,
  trx_started,
  TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS age_sec,
  trx_mysql_thread_id AS processlist_id,
  trx_rows_modified,
  trx_query
FROM information_schema.innodb_trx
ORDER BY trx_started;
```

해석 포인트는 다음과 같습니다.

- `trx_mysql_thread_id`가 4.3절에서 찾은 차단 세션의 `PROCESSLIST_ID`와 같으면 그 트랜잭션이 원인입니다.
- `age_sec`가 크고 `trx_query`가 `NULL`이면, **유휴 상태로 트랜잭션만 열어 둔 것**입니다. `autocommit=0`으로 두고 커밋을 빠뜨렸거나, 애플리케이션의 트랜잭션이 외부 호출·대기·긴 계산을 하면서 열린 채 남아 있는 전형적인 모습입니다.
- `trx_state`가 `LOCK WAIT`이면 행 잠금을 기다리는 트랜잭션입니다. 이때는 `data_lock_waits`도 함께 봅니다. 310번 글에서 다룬 행 잠금 문제가 메타데이터 락 대기의 원인으로 겹칠 수도 있습니다.
- 읽기 전용 트랜잭션은 `INNODB_TRX`에 `trx_id`가 만들어지지 않거나 행이 나타나지 않을 수 있어, `INNODB_TRX`에 없다고 해서 원인이 아니라고 단정하면 안 됩니다. 이때는 4.3절의 `metadata_locks`의 `GRANTED` 행과 `threads`의 `PROCESSLIST_STATE`·`PROCESSLIST_TIME`을 기준으로 봅니다.

`SHOW ENGINE INNODB STATUS`는 데드락과 행 잠금 정보에는 도움이 되지만, 메타데이터 락 대기 자체는 보여 주지 않습니다. "INNODB STATUS에는 아무것도 없는데 테이블이 멈춰 있다"면 MDL을 의심해야 합니다.

### 4.5 전형적인 원인 패턴

| 패턴 | metadata_locks에서 보이는 모습 | 확인 방법 | 대응 방향 |
|---|---|---|---|
| 커밋되지 않은 트랜잭션 | `SHARED_READ`·`SHARED_WRITE`가 `GRANTED`(TRANSACTION), DDL `EXCLUSIVE`가 `PENDING` | `INNODB_TRX`의 오래된 `trx_started`, `trx_query` NULL | 커밋·롤백하도록 유도하거나 세션 종료, 애플리케이션 트랜잭션 경계 수정 |
| 오래 도는 리포트 조회·배치 | `SHARED_READ`가 `GRANTED`(TRANSACTION), DDL이 `PENDING` | `processlist`의 `TIME`, `info` | 조회 분리·리플리카로 이전, 쿼리 타임아웃, 배치 시간 조정 |
| 커넥션 풀에 남은 열린 트랜잭션 | 위와 같지만 원인 세션이 `Sleep` | `INNODB_TRX`에 오래된 트랜잭션, `threads`는 Sleep | 커밋 누락 코드 수정, `KILL`로 정리 |
| DDL이 오래 걸리는 중 | DDL의 `EXCLUSIVE`가 `GRANTED`이고 실행 중, `processlist`는 `altering table` | `events_stages_current`의 `WORK_COMPLETED` | 작업 시간 산정, 시간 창 조정, 온라인 도구 검토 |
| DDL 대기 뒤 트래픽 적체 | 다수의 `PENDING` `SHARED_READ`·`SHARED_WRITE` | `waiting_query_secs` 증가 | 먼저 DDL 대기를 끊고 원인 트랜잭션 해결 |
| XA PREPARED 트랜잭션 | `GRANTED` 락이 오래 유지되고 세션이 끊겼을 수 있음 | `XA RECOVER` | `XA COMMIT` 또는 `XA ROLLBACK` |
| 외래 키로 연결된 테이블 | 부모·자식 양쪽에 락 행 | `metadata_locks`를 테이블 필터 없이 조회 | 자식 테이블 갱신 트랜잭션 정리, 작업 순서 조정 |
| 복제본에서 같은 대기 | replica의 `metadata_locks`와 `applier` 스레드가 대기 | `SHOW REPLICA STATUS` | 복제 지연 점검, 319번 글의 절차 |

### 4.6 해소: 트랜잭션을 끝내거나 세션을 종료한다

원인 트랜잭션을 찾았으면 먼저 **그 트랜잭션을 정상적으로 끝내도록** 합니다. 애플리케이션이라면 커밋하도록 유도하고, 오래된 잡 세션이나 잘못 남은 세션이라면 관리자가 종료합니다.

```sql
-- 차단 세션의 현재 문장만 끊고 연결은 유지
KILL QUERY 3988;

-- 연결 자체를 종료 (KILL CONNECTION과 같음)
KILL 3988;
```

매뉴얼 기준으로 `KILL CONNECTION`은 `KILL`과 같으며, 그 연결이 실행 중인 문장을 종료한 뒤 연결을 끊습니다. `KILL QUERY`는 현재 실행 중인 문장만 종료하고 연결은 그대로 둡니다. 그래서 차단 세션이 **문장을 실행하지 않는 유휴 트랜잭션**이라면 `KILL QUERY`로는 트랜잭션이 끝나지 않습니다. 트랜잭션을 롤백하고 메타데이터 락을 풀려면 연결을 종료해야 합니다.

`KILL`은 반환 즉시 정리가 끝났다는 뜻이 아닙니다. 스레드별 kill 플래그를 세우고 정해진 지점에서 확인하므로, 롤백과 정리에 시간이 걸릴 수 있습니다. 특히 큰 트랜잭션을 롤백하거나 COPY 중인 `ALTER TABLE`을 중단하면 시간이 더 걸립니다. COPY 기반 `ALTER TABLE`은 복사한 행을 몇 개 읽을 때마다 kill 플래그를 확인해 중단하고 임시 테이블을 삭제합니다. 운영 세션을 종료하기 전에 그 세션이 무엇을 하고 있는지 확인해야 합니다.

또 하나의 함정은 **DDL 세션을 죽이는 것이 원인 해결이 아니라는 점**입니다. DDL이 `PENDING` 상태일 때는 `KILL QUERY`나 `KILL`로 대기 줄의 머리를 없앨 수 있습니다. 그러면 뒤에 쌓인 조회·쓰기는 풀리지만, 원인 트랜잭션은 그대로이므로 같은 DDL을 다시 실행하면 같은 일이 반복됩니다. 그리고 대기 중인 DDL이 exclusive 락을 잡은 뒤 실행 단계에 들어간 상태라면, 죽일 때 롤백 비용이 들 수 있습니다. 순서는 항상 **원인 트랜잭션 확인 → 원인 트랜잭션 해결 → DDL 재시도**입니다.

---

## 5. 예방과 안전한 마이그레이션 절차

### 5.1 DDL 세션에 짧은 lock_wait_timeout을 설정한다

가장 효과가 큰 변화는 마이그레이션 세션의 `lock_wait_timeout`을 짧게 두는 것입니다. 기본값이 1년이므로, 설정하지 않으면 DDL이 오래 대기하면서 그 뒤의 트래픽을 계속 막습니다.

```sql
SET SESSION lock_wait_timeout = 10;
ALTER TABLE orders
  ADD COLUMN coupon_id BIGINT NULL,
  ALGORITHM=INSTANT;
```

10초 안에 락을 못 얻으면 1205 오류로 빠르게 실패합니다. 이때 하나 알아 둘 점은 **`lock_wait_timeout`을 짧게 둬도 대기하는 동안 DDL의 `EXCLUSIVE` 요청은 계속 다른 트래픽을 막는다**는 사실입니다. `lock_wait_timeout`은 "DDL이 얼마나 오래 줄을 막고 있을지"의 상한일 뿐입니다. 그래서 값은 서비스가 감당할 수 있는 짧은 시간(예: 3~10초)으로 정하고, 타임아웃으로 실패하면 원인 트랜잭션을 정리한 뒤 다시 실행합니다.

마이그레이션 스크립트의 첫 문장으로 두면 Flyway나 Liquibase처럼 SQL 파일을 실행하는 도구에서 같은 세션에 적용됩니다. 운영 애플리케이션 커넥션에도 짧은 값을 두면 DDL 대기 중에 요청이 무한정 쌓이는 것을 줄일 수 있습니다. HikariCP를 쓴다면 새 연결마다 실행할 초기 SQL로 지정할 수 있습니다.

```yaml
spring:
  datasource:
    hikari:
      connection-init-sql: "SET SESSION lock_wait_timeout = 5"
```

### 5.2 마이그레이션 전 점검 체크리스트

큰 테이블의 DDL은 실행 전에 다음을 순서대로 확인합니다.

1. **버전 확인**: `SELECT VERSION();`로 8.0.x인지 8.4.x인지, 8.4.4 이상인지 확인합니다. INSTANT 기본값과 빈 테이블 동작, `metadata_locks`의 락 타입 갱신 수정(Bug #116625, 8.4.4)이 버전에 따라 다릅니다.
2. **적용할 알고리즘 확인**: 매뉴얼 17.12.1절 표에서 작업별 INSTANT, INPLACE, COPY 지원 여부를 확인합니다. 가능하면 `ALGORITHM=INSTANT` 또는 `ALGORITHM=INPLACE`를 명시해 우발적인 COPY를 막습니다. 동시 DML이 필요하면 `LOCK=NONE`을 명시해 요구 수준을 만족하지 못할 때 즉시 실패하게 합니다. 단 INSTANT에는 `LOCK=DEFAULT`만 허용됩니다.
3. **INSTANT 가능 조건 점검**: `SHOW CREATE TABLE`로 `ROW_FORMAT`과 `FULLTEXT` 인덱스 유무를 확인하고, `INNODB_TABLES.TOTAL_ROW_VERSIONS`가 64에 가깝지 않은지 봅니다. 행 크기 한도(4092)와 열 개수 한도(4158)도 확인합니다.
4. **오래 열린 트랜잭션 확인**: `INNODB_TRX`와 `processlist`에서 대상 테이블을 사용 중인 긴 트랜잭션이 없을 때 실행합니다.
5. **대기 중인 DDL 확인**: 이미 같은 테이블에 `metadata_locks`의 `PENDING` 요청이 있는지 봅니다. 이전 마이그레이션의 실패가 남아 있을 수 있습니다.
6. **복제본 영향 확인**: `SHOW REPLICA STATUS`로 복제 지연이 없는지 확인하고, 오래 걸리는 DDL이 replica 적용 지연을 만들 수 있음을 고려합니다(319번 글).
7. **실행 시간과 공간 산정**: INPLACE 재구축과 COPY는 임시 공간과 시간이 더 필요합니다. clone 테이블에 소량 데이터로 먼저 돌려 "rows affected"가 0인지(테이블 복사 여부)를 확인하라는 것이 매뉴얼의 안내입니다.
8. **실패 시 대응 정하기**: 타임아웃으로 실패하면 원인 트랜잭션을 찾아 정리하고, 알고리즘이 안 맞으면 다른 알고리즘과 시간 창을 다시 정합니다.

실행 직전에 점검용으로 쓸 수 있는 쿼리는 다음과 같습니다.

```sql
-- 1) 이 테이블에 대한 메타데이터 락 현황
SELECT OBJECT_NAME, LOCK_TYPE, LOCK_STATUS, LOCK_DURATION, OWNER_THREAD_ID
FROM performance_schema.metadata_locks
WHERE OBJECT_TYPE = 'TABLE'
  AND OBJECT_SCHEMA = 'shop'
  AND OBJECT_NAME = 'orders';

-- 2) 30초 이상 열려 있는 트랜잭션
SELECT trx_id, trx_state, trx_started,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS age_sec,
       trx_mysql_thread_id, trx_query
FROM information_schema.innodb_trx
WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > 30
ORDER BY trx_started;

-- 3) INSTANT 조건을 볼 단서
SELECT NAME, ROW_FORMAT, TOTAL_ROW_VERSIONS, INSTANT_COLS
FROM information_schema.innodb_tables
WHERE NAME = 'shop/orders';
```

### 5.3 애플리케이션에서 메타데이터 락을 오래 쥐지 않는다

메타데이터 락은 트랜잭션이 끝날 때까지 유지됩니다. 그러므로 DDL이 멈추지 않게 하는 가장 근본적인 방법은 **애플리케이션 트랜잭션을 짧게 유지하는 것**입니다.

- `@Transactional` 안에서 외부 API 호출, 파일 업로드, 메일 발송, 오래 걸리는 계산, 대기(sleep, lock, future join)를 하지 않습니다. DB 작업만 하고 커밋합니다.
- 리포트용 조회도 트랜잭션 안에서 오래 돌면 메타데이터 락을 `TRANSACTION` 단위로 쥡니다. 무거운 조회는 읽기 전용 복제본이나 별도 계정·시간대로 분리하고, 쿼리 타임아웃을 둡니다.
- `autocommit=0`으로 직접 커넥션을 다룬다면 `try/finally`로 커밋 또는 롤백을 보장합니다. 커넥션 풀에 반납된 커넥션에 열린 트랜잭션이 남으면, 다음 DDL에서 예고 없이 차단 세션이 됩니다.
- 큰 배치 UPDATE·DELETE는 작은 단위로 나눠 커밋합니다. 한 트랜잭션이 길어질수록 메타데이터 락과 행 잠금을 오래 쥡니다.
- `XA` 트랜잭션을 쓴다면 `PREPARED` 상태가 남지 않도록 모니터링하고 복구 절차를 둡니다. `PREPARED` 상태의 XA 트랜잭션은 연결이 끊겨도 서버가 재시작되어도 락을 유지합니다.
- 대기 중인 메타데이터 락은 `sys.schema_table_lock_waits`의 `waiting_query_secs`나 `threads.PROCESSLIST_TIME`으로 감시해, 임계값을 넘으면 알림이 오게 합니다. `metadata_locks` 자체에는 대기 시작 시각 열이 없으므로 `threads`나 `sys` 뷰의 시간 열을 씁니다.

### 5.4 큰 테이블 변경: 온라인 스키마 변경 도구

열 타입 변경처럼 COPY가 필요한 변경은 MySQL의 online DDL로는 동시 DML을 허용할 수 없습니다. 테이블이 크고 시간 창이 짧다면 gh-ost나 pt-online-schema-change 같은 도구를 검토합니다. 이 도구들은 그림자 테이블을 만들어 데이터를 작은 단위로 복사하고, 변경분을 캡처한 뒤, 짧은 순간에 테이블 이름을 교체(cut-over)합니다.

다만 도구를 쓴다고 메타데이터 락 문제가 사라지지는 않습니다. **cut-over 순간에는 결국 exclusive 메타데이터 락이 필요합니다.** 긴 트랜잭션이 남아 있으면 cut-over가 `Waiting for table metadata lock`으로 멈추거나 타임아웃으로 실패합니다. 도구의 cut-over 타임아웃 설정과 사전 트랜잭션 점검은 그대로 필요합니다. MySQL 8.4에서는 먼저 INSTANT로 처리할 수 있는 변경인지 확인하고, 안 되면 INPLACE와 도구를 비교하는 순서가 효율적입니다.

### 5.5 복제와 메타데이터 락

`ALTER TABLE`은 복제에서 문장으로 전달되어 replica의 SQL 스레드(applier)가 실행합니다. source에서 빨리 끝나는 online DDL이어도 replica에서 적용하는 시간은 그대로 걸리고, DDL이 끝나야 그 뒤의 DML이 적용됩니다. replica에 오래 열린 조회나 리포트 트랜잭션이 있으면 replica의 DDL도 같은 메타데이터 락 대기에 걸려 복제 지연이 커집니다. 지연이 시작되면 319번 글의 절차로 replica의 `metadata_locks`, `SHOW REPLICA STATUS`, 워커 상태를 함께 확인합니다.

### 5.6 버전별 차이 요약

| 버전 | 메타데이터 락·Online DDL 관련 변화 |
|---|---|
| 8.0.12 | `ALGORITHM=INSTANT` 도입. INSTANT `ADD COLUMN`은 마지막 열 위치만 가능 |
| 8.0.29 | INSTANT `DROP COLUMN` 추가, INSTANT `ADD COLUMN` 아무 위치 가능, `TOTAL_ROW_VERSIONS` 추가(최대 64). 이 릴리스는 회수되어 8.0.30 이상 권고 |
| 8.4 | 열 추가·삭제의 기본 알고리즘이 INSTANT. 문서가 INSTANT의 exclusive 메타데이터 락을 "실행 단계에 잠깐"으로 설명 |
| 8.4.4 | 빈 테이블의 `ADD COLUMN`·`DROP COLUMN`은 기본이 INPLACE로 변경(행 버전 증가 없음). `metadata_locks`에 락 타입 업그레이드·다운그레이드 반영 수정(Bug #116625) |
| 9.1.0 | 최대 행 버전이 64에서 255로 증가(8.4 문서의 주석 기준) |

---

## 6. 정리

> `Waiting for table metadata lock`은 "DDL이 느리다"는 뜻이 아니라 "DDL이 exclusive 메타데이터 락을 얻지 못해 줄의 머리에서 막혀 있고, 그 뒤의 모든 트래픽이 함께 멈춰 있다"는 뜻입니다. Online DDL(`ALGORITHM=INPLACE, LOCK=NONE`)도, `ALGORITHM=INSTANT`도 메타데이터 락을 완전히 피하지 못하며, 커밋되지 않은 트랜잭션이나 오래 도는 조회가 락을 쥐고 있으면 기다립니다. 진단은 `sys.schema_table_lock_waits`와 `performance_schema.metadata_locks`로 DDL의 `PENDING` `EXCLUSIVE` 요청과 `GRANTED` 락 소유자를 나란히 놓고, `threads`와 `INNODB_TRX`로 차단 트랜잭션을 찾는 순서로 합니다. 해소는 DDL을 반복해서 죽이는 것이 아니라 원인 트랜잭션을 커밋·롤백하거나 연결을 종료하는 것이고, 예방은 `lock_wait_timeout`을 짧게 둔 마이그레이션 세션, 알고리즘·`LOCK` 절 명시, 사전 점검, 그리고 짧은 애플리케이션 트랜잭션입니다.

---

## 참고 자료

- MySQL 8.4 Reference Manual, 17.12 InnoDB and Online DDL: https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl.html
- MySQL 8.4 Reference Manual, 17.12.1 Online DDL Operations: https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-operations.html
- MySQL 8.4 Reference Manual, 17.12.2 Online DDL Performance and Concurrency: https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-performance.html
- MySQL 8.4 Reference Manual, 17.12.8 Online DDL Limitations: https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-limitations.html
- MySQL 8.4 Reference Manual, 17.16.1 Monitoring ALTER TABLE Progress for InnoDB Tables Using Performance Schema: https://dev.mysql.com/doc/refman/8.4/en/monitor-alter-table-performance-schema.html
- MySQL 8.4 Reference Manual, 15.1.9 ALTER TABLE Statement: https://dev.mysql.com/doc/refman/8.4/en/alter-table.html
- MySQL 8.4 Reference Manual, 10.11.4 Metadata Locking: https://dev.mysql.com/doc/refman/8.4/en/metadata-locking.html
- MySQL 8.4 Reference Manual, 29.12.13.3 The metadata_locks Table: https://dev.mysql.com/doc/refman/8.4/en/performance-schema-metadata-locks-table.html
- MySQL 8.4 Reference Manual, 30.4.3.28 The schema_table_lock_waits and x$schema_table_lock_waits Views: https://dev.mysql.com/doc/refman/8.4/en/sys-schema-table-lock-waits.html
- MySQL 8.4 Reference Manual, 7.1.8 Server System Variables (lock_wait_timeout): https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html
- MySQL 8.4 Reference Manual, 15.7.8.4 KILL Statement: https://dev.mysql.com/doc/refman/8.4/en/kill.html
- MySQL 8.4 Reference Manual, 15.7.7.31 SHOW PROCESSLIST Statement: https://dev.mysql.com/doc/refman/8.4/en/show-processlist.html
- MySQL 8.4 Reference Manual, 28.4.28 The INFORMATION_SCHEMA INNODB_TRX Table: https://dev.mysql.com/doc/refman/8.4/en/information-schema-innodb-trx-table.html
- MySQL 8.4 Reference Manual, 28.4.23 The INFORMATION_SCHEMA INNODB_TABLES Table: https://dev.mysql.com/doc/refman/8.4/en/information-schema-innodb-tables-table.html
- MySQL 8.4 Reference Manual, 28.4.9 The INFORMATION_SCHEMA INNODB_COLUMNS Table: https://dev.mysql.com/doc/refman/8.4/en/information-schema-innodb-columns-table.html
- MySQL 8.4 Reference Manual, 29.12.22.7 The processlist Table: https://dev.mysql.com/doc/refman/8.4/en/performance-schema-processlist-table.html
- MySQL 8.4 Reference Manual, 1.4 What Is New in MySQL 8.4 since MySQL 8.0: https://dev.mysql.com/doc/refman/8.4/en/mysql-nutshell.html
- MySQL 8.4 Release Notes, Changes in MySQL 8.4.4 (2025-01-21): https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-4.html
- MySQL 8.0 Release Notes, Changes in MySQL 8.0.29 (2022-04-26): https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-29.html
- MySQL 8.0 Reference Manual, 1.3 What Is New in MySQL 8.0: https://dev.mysql.com/doc/refman/8.0/en/mysql-nutshell.html
- MySQL 8.0 Reference Manual, 15.1.9 ALTER TABLE Statement: https://dev.mysql.com/doc/refman/8.0/en/alter-table.html
