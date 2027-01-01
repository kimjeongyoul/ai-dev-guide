# [MySQL 트러블슈팅] Replication Lag(복제 지연) 원인과 해결: Seconds_Behind_Source, relay log, Performance Schema 점검

읽기 부하를 나누려고 복제본(replica)을 붙여 두면, 어느 날부터 방금 저장한 값이 replica 조회에서 보이지 않거나 `Seconds_Behind_Source`가 수십 초에서 수시간 단위로 튀기 시작합니다. 그런데 이 숫자 하나만 보고 원인을 판단하면 절반은 틀립니다. **`Seconds_Behind_Source`가 0이어도 실제로는 밀려 있을 수 있고, 300초라고 나와도 그것이 적용 지연인지 수신 지연인지 알려 주지 않습니다.** 수치는 "얼마나 늦었나"가 아니라 "지금 어느 다리가 막혔나"를 물어야 풀리는 문제입니다.

지연의 원인은 한 가지가 아닙니다. source의 binary log를 받아 relay log에 쓰는 수신 스레드가 막혔는지, relay log를 테이블에 적용하는 applier(워커)가 막혔는지, 병렬 복제가 이름만 병렬이고 실제로는 한 줄로 서 있는지, 아니면 큰 트랜잭션이나 DDL 하나가 전부를 세워 버렸는지에 따라 처방이 완전히 다릅니다.

본 아티클에서는 MySQL 8.4 공식 문서(8.0과 달라진 부분 포함)를 기준으로 `Seconds_Behind_Source`의 계산 방식과 한계, `SHOW REPLICA STATUS`의 파일·위치 필드와 relay log, Performance Schema 복제 테이블로 지연의 위치와 원인을 좁히는 순서, 원인별 해결(병렬 복제 설정, 대형 트랜잭션과 DDL, 재시도와 잠금, 디스크와 설정)을 분석합니다.

이 글은 2027-01-01에 확인한 MySQL 8.4 Reference Manual(15.7.7.35 `SHOW REPLICA STATUS`, 19.1.7.1 Checking Replication Status, 19.1.6.3 Replica Server Options and Variables, 19.2.3.2 Monitoring Replication Applier Worker Threads, 29.12.11 Performance Schema Replication Tables, 10.14.5와 10.14.6 스레드 상태, 19.5.1.32 Replication Retries and Timeouts, 19.5.1.20 Replication and max_allowed_packet, 1.4 What Is New in MySQL 8.4), MySQL 8.4.0 릴리스 노트, MySQL 8.0 문서, 그리고 2차 자료로 AWS Aurora MySQL의 복제 지연 트러블슈팅 문서와 MySQL WL#9556(WRITESET 의존성 추적)를 근거로 작성했습니다. **필자가 실제 MySQL 서버에서 지연을 재현하거나 벤치마크를 측정한 수치는 없으며, 본문의 예시 출력과 수치는 설명을 위해 재구성한 것입니다.** 기본값과 필드 이름은 버전마다 다를 수 있으므로, 운영에 적용하기 전에 `SELECT VERSION()`과 매뉴얼에서 한 번 더 확인해야 합니다. 특히 8.0.22 이전 버전은 `SHOW SLAVE STATUS`, `Seconds_Behind_Master`, `Master_Log_File` 같은 옛 이름을 사용하고, 8.4에서는 그 문장들이 제거되었습니다.

이 블로그의 MySQL 카테고리에는 이미 [InnoDB 인덱스와 커버링 인덱스](https://find-marshmello.tistory.com/305), [Lock wait timeout exceeded 해결](https://find-marshmello.tistory.com/310), 인덱스 기초 글([253번](https://find-marshmello.tistory.com/253))이 있습니다. 복제 지연 자체를 다룬 글은 없어서 이 글은 복제 채널과 relay log, Performance Schema에 초점을 맞춥니다. 기존 글은 수정하지 않았고, 개발 블로그의 [MySQL 대량 데이터 쿼리 최적화](https://find-marshmello.blogspot.com/2026/12/mysql-explain-n1.html)와 [WAL(Write-Ahead Logging)](https://find-marshmello.blogspot.com/2026/12/walwrite-ahead-logging.html)도 배경 지식으로만 링크합니다.

---

## 1. 복제 지연을 세 갈래로 나눠야 처방이 맞습니다

### 1.1 비동기 복제에서 데이터가 흐르는 길

MySQL의 기본 복제는 비동기입니다. source는 트랜잭션을 커밋하고 binary log에 기록한 뒤 replica의 응답을 기다리지 않습니다. 그래서 복제가 조금 늦는 것은 정상 동작의 일부이고, 문제는 "얼마나 늦고 왜 늦는가"입니다. 데이터는 다음 순서로 흐릅니다.

```text
[Source]
  COMMIT -> binary log (binlog.000123)
                  |
                  |  (1) 수신: Replication I/O (receiver) thread
                  v
[Replica]  relay log (relay-bin.000456)
                  |
                  |  (2) 적용: coordinator thread -> worker threads
                  v       (replica_parallel_workers, 기본 4)
           InnoDB 테이블 + replica 자신의 binary log (log_replica_updates)
```

MySQL 8.4 매뉴얼 19.2.3절 기준으로 replica에는 두 종류의 스레드가 있습니다. 수신 스레드(receiver, 예전 이름 I/O thread)는 source에 접속해 binary log 이벤트를 읽어 relay log에 씁니다. 적용 스레드(applier)는 relay log를 읽어 데이터를 반영합니다. `replica_parallel_workers`가 1 이상이면 coordinator 스레드가 relay log에서 트랜잭션을 읽어 워커 스레드에 배분하고, 1이면 coordinator 하나와 워커 하나가 순서대로 처리하며, 0이면 단일 스레드가 읽고 적용합니다. 8.4의 기본값은 `replica_parallel_workers=4`라서 **별도 설정을 하지 않아도 멀티스레드 복제로 동작합니다.**

relay log는 수신 스레드가 시작할 때마다, `FLUSH LOGS` 같은 flush가 있을 때, 그리고 파일 크기가 `max_relay_log_size`(0이면 `max_binlog_size`)를 넘을 때 새 파일로 넘어갑니다. 적용 스레드가 파일 안의 이벤트를 다 실행하면 그 파일은 더 이상 필요 없어지는 시점에 자동으로 삭제됩니다(`relay_log_purge=ON`).

### 1.2 지연의 세 갈래: 수신, 적용, 사용자 관점

"복제 지연"이라는 한 단어 안에 성격이 다른 세 가지가 섞여 있습니다. 진단의 첫 단계는 지금 보고 있는 숫자가 어느 갈래인지 가르는 일입니다.

| 구분 | 무엇을 비교하나 | 대표 지표 | 흔한 원인 |
|---|---|---|---|
| 수신 지연 | source의 최신 위치와 replica가 받아 둔 위치 | source의 현재 File/Position, `Read_Source_Log_Pos`, `Retrieved_Gtid_Set`, `LAST_HEARTBEAT_TIMESTAMP` | 네트워크 대역폭과 지연, 큰 이벤트, `relay_log_space_limit`, source의 디스크와 부하 |
| 적용 지연 | 받아 둔 트랜잭션과 실제로 적용한 트랜잭션 | `Exec_Source_Log_Pos`, `Executed_Gtid_Set`, `Relay_Log_Space`, `APPLYING_TRANSACTION_*` 타임스탬프 | 큰 트랜잭션과 DDL, 병렬화 실패, 디스크 fsync, 잠금 대기와 재시도, replica CPU와 읽기 부하 |
| 사용자 관점 지연 | source 커밋 시각과 replica 조회에 보이는 시점의 차이 | 애플리케이션의 읽기 오류나 재조회, `WAIT_FOR_EXECUTED_GTID_SET` 대기 시간 | 위의 두 지연, 그리고 읽기 라우팅 정책 |

실무에서 "복제 지연"이라고 부르는 장애의 대부분은 **적용 지연**입니다. 서버 한 대가 감당하는 쓰기 속도를 replica의 워커가 따라가지 못하면 relay log가 쌓이고, 사용자는 방금 쓴 데이터가 안 보이는 증상을 먼저 봅니다. 반면 네트워크가 좁거나 relay log 디스크가 가득 차면 적용 스레드는 놀고 있는데도 source와의 거리가 벌어집니다. 두 경우는 처방이 정반대에 가깝기 때문에, 먼저 갈래를 가르는 것이 중요합니다.

### 1.3 비동기 복제에서 피할 수 없는 부분

비동기 복제는 source 커밋과 replica 반영 사이에 구조적인 시차가 있습니다. source가 장애로 죽는 순간 replica에 아직 적용되지 않은 트랜잭션은 유실될 수 있고, 이것이 RPO(복구 시점 목표)가 0이 아닌 이유입니다. 반대로 지연을 0으로 만들려고 replica가 매 커밋을 기다리게 하면 쓰기 지연이 그만큼 늘어납니다. 그래서 목표는 "지연 0"이 아니라 **"업무가 허용하는 지연 범위 안에서, 지연이 커질 때 원인을 바로 찾을 수 있는 상태"**입니다.

---

## 2. Seconds_Behind_Source: 무엇을 재고, 무엇을 못 재는가

### 2.1 계산 방식

MySQL 8.4 매뉴얼의 `SHOW REPLICA STATUS` 항목은 `Seconds_Behind_Source`를 이렇게 설명합니다.

- replica가 이벤트를 처리하고 있는 동안에는 **replica의 현재 시각과, 지금 처리 중인 이벤트가 source에서 기록된 원래 타임스탬프의 차이**입니다.
- 처리 중인 이벤트가 없으면 0입니다.
- 본질적으로는 **적용 스레드와 수신 스레드 사이의 시간 차이**를 재는 값입니다. source와 replica 사이 네트워크가 빠르면 수신 스레드가 source에 바짝 붙어 있으므로, 이 값이 source 대비 적용 지연의 좋은 근사치가 됩니다.
- 네트워크가 느리면 이 근사가 깨집니다. 적용 스레드가 느리게 읽는 수신 스레드를 자주 따라잡아 버려서, **수신이 뒤처져 있어도 `Seconds_Behind_Source`가 0으로 보일 수 있습니다.** 매뉴얼은 이 값이 빠른 네트워크에서만 유용하다고 못 박습니다.
- source와 replica의 시계가 달라도, 수신 스레드가 시작될 때 계산한 차이가 그대로 유지되는 동안에는 계산이 됩니다. 반대로 NTP 보정처럼 시계 차이가 바뀌면 값이 부정확해집니다.
- 이 값은 이벤트에 저장된 타임스탬프를 기준으로 하며, 그 타임스탬프는 복제 과정에서 보존됩니다.

마지막 항목은 체인 복제에서 중요한 함정을 만듭니다. source M1이 M0의 replica이면서 동시에 클라이언트의 직접 쓰기도 받는다면, M1의 binary log에는 M0에서 온 이벤트와 M1에서 직접 만든 이벤트가 섞입니다. 그러면 M1의 replica에서 보는 `Seconds_Behind_Source`는 마지막 이벤트가 어디서 왔는지에 따라 0과 큰 값 사이를 오르내립니다.

### 2.2 0과 NULL이 거짓말하는 경우

`Seconds_Behind_Source`를 알림의 단일 기준으로 쓰면 안 되는 이유는 다음과 같습니다.

- **처리 중인 이벤트가 없으면 0입니다.** relay log가 비어 있고 적용 스레드가 쉬고 있으면 0이 나옵니다. 이 0은 "source와 같은 상태"라는 뜻이지 "source와 같은 시각"이라는 뜻이 아닙니다.
- **네트워크가 느리면 수신이 밀려도 0에 가깝게 보입니다.** 2.1절에서 본 대로 이 값은 수신과 적용의 상대적 차이입니다. 수신 스레드가 source에서 10분 뒤처져 있어도 적용 스레드가 그 뒤를 따라가면 0이 나옵니다.
- **연결이 끊겼는데 아직 모를 수 있습니다.** source와의 연결이 실제로 끊겼어도 `replica_net_timeout`(기본 60초)이 지나기 전까지는 수신 스레드가 이를 알아채지 못하므로 0이 유지될 수 있습니다. 매뉴얼이 직접 드는 예입니다.
- **8.4에서는 적용 스레드가 멈춰 있으면 NULL입니다.** 매뉴얼 기준으로 MySQL 8.4는 적용 스레드가 실행 중이 아니거나, 적용 스레드가 relay log를 다 소비했는데 수신 스레드가 실행 중이 아닐 때 이 필드를 `NULL`(알 수 없음)로 둡니다. 이전 버전에서는 수신 스레드가 실행 중이 아니거나 source에 연결되지 않았을 때도 NULL이었습니다. 수신 스레드가 실행 중이고 relay log만 비어 있으면 0입니다.
- **멀티스레드 replica에서는 마지막 커밋을 반영하지 않습니다.** 이 값은 `Exec_Source_Log_Pos`를 기준으로 계산되므로, 워커들이 병렬로 적용하는 중에는 가장 최근에 커밋된 트랜잭션의 위치가 아닐 수 있습니다. 매뉴얼이 명시한 주의사항입니다.
- **0과 큰 값 사이를 오갈 수 있습니다.** 적용 스레드가 수신을 따라잡아 0을 찍은 직후, 수신 스레드가 오래된 타임스탬프를 가진 이벤트를 relay log에 넣으면 그 이벤트를 처리하는 동안 값이 크게 튀었다가 다시 0으로 돌아옵니다. 짧은 시간에 여러 번 조회하면 값이 반복해서 오르내릴 수 있습니다. 매뉴얼은 이런 일시적인 값을 "상황을 정확히 반영하지 않을 수 있다"고 설명합니다.

> 지표 하나만 고집하지 않습니다. `Seconds_Behind_Source`는 "추세를 보는 방향 신호"로 쓰고, 실제 판단은 파일·위치와 GTID의 차이, Performance Schema의 워커 상태로 합니다.

### 2.3 값이 커 보인다고 해서 항상 나쁜 것은 아닙니다

`Seconds_Behind_Source`가 큰 값으로 유지되는 데는 나쁜 원인과 의도된 원인이 있습니다. `SQL_Delay`(지연 복제)를 설정해 둔 replica는 의도적으로 source보다 늦게 적용합니다. 이때 `Replica_SQL_Running_State`는 `Waiting until SOURCE_DELAY seconds after source executed event`가 되고, `SQL_Remaining_Delay`에 남은 지연 시간이 표시됩니다. 지연 복제는 실수로 지운 데이터를 되돌릴 시간을 벌어 주는 용도이므로, **이 replica의 지연을 알림으로 잡으면 매일 거짓 경보가 납니다.** `SQL_Delay`와 `SQL_Remaining_Delay`, Performance Schema `replication_applier_status.REMAINING_DELAY`를 함께 봐서 의도된 지연인지 구분해야 합니다.

---

## 3. 1차 진단: SHOW REPLICA STATUS와 relay log 위치 읽기

### 3.1 가장 먼저 실행할 명령

replica에 접속해서 아래 명령을 실행합니다. `SHOW REPLICA STATUS`는 `REPLICATION CLIENT` 권한(또는 폐기 예정인 `SUPER`)이 필요하고, `STOP REPLICA`와 동시에 실행해도 기다리지 않고 즉시 결과를 돌려주는 nonblocking 문장입니다.

```sql
-- 8.0.22 이상, 8.4에서는 이 이름만 사용할 수 있습니다
SHOW REPLICA STATUS\G

-- 채널이 여러 개라면 채널을 지정합니다
SHOW REPLICA STATUS FOR CHANNEL 'replica_a'\G

-- 접속해 있는 replica를 source 쪽에서 볼 때
SHOW REPLICAS;
```

출력 예시에서 지연 판단에 쓰는 줄만 추리면 다음과 같습니다. 값은 설명용 예시입니다.

```text
               Source_Log_File: mysql-bin.000123
           Read_Source_Log_Pos: 194837221
                Relay_Log_File: relay-bin.000456
                 Relay_Log_Pos: 88210455
         Relay_Source_Log_File: mysql-bin.000122
            Exec_Source_Log_Pos: 991200444
            Replica_IO_Running: Yes
           Replica_SQL_Running: Yes
        Seconds_Behind_Source: 42
                    SQL_Delay: 0
          SQL_Remaining_Delay: NULL
     Replica_SQL_Running_State: Reading event from the relay log
               Relay_Log_Space: 536870912
             Retrieved_Gtid_Set: 3a6f21d2-8f4e-11f0-9d41-0242ac120002:1-88213
              Executed_Gtid_Set: 3a6f21d2-8f4e-11f0-9d41-0242ac120002:1-88120
                     Auto_Position: 1
```

### 3.2 출력 필드 읽는 법

| 필드 | 의미 | 지연 판단에서 보는 법 |
|---|---|---|
| `Source_Log_File`, `Read_Source_Log_Pos` | 수신 스레드가 source binary log에서 어디까지 읽었는지 | source의 현재 위치와 비교해 수신 지연을 봅니다 |
| `Relay_Source_Log_File`, `Exec_Source_Log_Pos` | 적용 스레드가 source binary log 좌표로 어디까지 실행했는지 | 수신 위치와 비교해 적용 지연을 봅니다. 멀티스레드에서는 갭 때문에 "low-water mark"일 수 있습니다 |
| `Relay_Log_File`, `Relay_Log_Pos` | 적용 스레드가 relay log에서 어디까지 읽고 실행했는지 | 위의 source 좌표에 대응하는 relay log 좌표입니다 |
| `Relay_Log_Space` | 현재 존재하는 모든 relay log 파일의 총 크기 | 계속 커지면 적용보다 수신이 빠릅니다. 디스크 사용량 경보에도 씁니다 |
| `Replica_IO_Running` | 수신 스레드 상태. `Yes`, `No`, `Connecting` | `No`면 수신이 멈춘 것입니다. `Connecting`은 붙는 중입니다 |
| `Replica_SQL_Running` | 적용 스레드(coordinator)가 시작 상태인지 | `No`면 지연이 아니라 중단입니다 |
| `Seconds_Behind_Source` | 2장에서 설명한 근사 지연 | 방향 신호로만 씁니다. 8.4에서는 적용이 멈추면 `NULL`입니다 |
| `SQL_Delay`, `SQL_Remaining_Delay` | 의도적으로 설정한 지연과 남은 지연 | 지연 복제 replica를 구분합니다 |
| `Replica_SQL_Running_State` | 적용 스레드가 지금 무엇을 하는지 | `SHOW PROCESSLIST`의 `State`와 같은 값입니다. 4.5절 참고 |
| `Replica_IO_State` | 수신 스레드가 지금 무엇을 하는지 | `Queueing source event to the relay log`, `Waiting for source to send event` 등 |
| `Last_IO_Errno`, `Last_IO_Error` | 수신 스레드를 멈추게 한 마지막 오류 | 비어 있으면 오류 없음입니다 |
| `Last_SQL_Errno`, `Last_SQL_Error` | 적용 스레드를 멈추게 한 마지막 오류. 멀티스레드에서는 coordinator 기준 | 워커별 오류는 Performance Schema 워커 테이블에 따로 남습니다 |
| `Retrieved_Gtid_Set` | 수신한 GTID 집합 | `Executed_Gtid_Set`과의 차이가 적용 대기분입니다 |
| `Executed_Gtid_Set` | replica가 실행해 binary log에 기록한 GTID 집합 | `gtid_executed`와 같은 값입니다 |
| `Auto_Position` | GTID 자동 위치 지정 사용 여부(1이면 사용) | 파일·위치 기반인지 GTID 기반인지 구분합니다 |
| `Channel_Name` | 이 행이 어느 복제 채널인지 | 멀티소스에서는 채널별로 확인합니다 |

### 3.3 파일과 위치로 지연의 위치를 가르는 순서

`SHOW REPLICA STATUS`의 파일·위치를 읽는 순서는 다음과 같습니다. source에서 `SHOW BINARY LOG STATUS`(8.4, 8.0에서는 `SHOW MASTER STATUS`)로 현재 file과 position을 함께 확인한다고 가정합니다.

| 확인 | 관찰 | 해석 |
|---|---|---|
| 1 | source의 현재 File/Position이 replica의 `Source_Log_File`/`Read_Source_Log_Pos`보다 훨씬 앞 | 수신 지연입니다. 네트워크, source 부하, 큰 이벤트, relay_log_space_limit을 봅니다 |
| 2 | 수신 위치는 source에 가까운데 `Exec_Source_Log_Pos`가 수신 위치보다 한참 뒤 | 적용 지연입니다. 5장의 원인을 차례로 봅니다 |
| 3 | 두 위치가 모두 source에 가깝고 `Relay_Log_Space`도 작은데 `Seconds_Behind_Source`만 큼 | 일시적인 튐, 시계 차이, 체크포인트 주기 때문일 수 있습니다. 몇 번 더 읽고 워커 타임스탬프를 봅니다 |
| 4 | `Replica_SQL_Running=No` | 지연이 아니라 중단입니다. `Last_SQL_Error`와 워커 테이블의 `LAST_ERROR_MESSAGE`를 봅니다 |

3번에서 주의할 점이 있습니다. 8.4의 `CHANGE REPLICATION SOURCE TO`에서 `GTID_ONLY=1`을 쓰면 파일 이름과 위치가 디스크에 계속 저장되지 않고 메모리에서만 관리됩니다. 매뉴얼에 따르면 이런 채널은 서버 재시작 후 `Read_Source_Log_Pos`와 `Exec_Source_Log_Pos`가 0, `Source_Log_File`과 `Relay_Source_Log_File`이 `INVALID`로 보이고, relayer는 `Relay_Log_Pos`가 4에서 시작해 GTID auto-skip으로 이미 적용한 트랜잭션을 건너뜁니다. source에 접속해 위치를 받고 트랜잭션을 적용하면서 값이 다시 채워집니다. **GTID_ONLY를 쓰는 채널에서는 재시작 직후의 0과 INVALID를 지연으로 오해하지 마세요.** 이런 환경에서는 파일·위치보다 GTID 집합을 기준으로 판단하는 편이 안전합니다.

### 3.4 GTID로 남은 트랜잭션 계산하기

GTID 기반 복제라면 파일·위치보다 GTID 집합이 훨씬 직접적입니다. 수신한 집합에서 실행한 집합을 빼면 아직 적용하지 못한 트랜잭션의 GTID가 남습니다.

```sql
-- replica에서: 수신했지만 아직 적용하지 못한 GTID 집합
SELECT GTID_SUBTRACT(
         (SELECT RECEIVED_TRANSACTION_SET
            FROM performance_schema.replication_connection_status
           WHERE CHANNEL_NAME = ''),
         @@GLOBAL.gtid_executed) AS pending_gtids;
```

수백만 개의 트랜잭션이 밀려 있으면 이 결과 문자열이 아주 길어집니다. 모니터링에서는 결과가 비어 있는지만 보거나, `SHOW REPLICA STATUS`의 `Retrieved_Gtid_Set`과 `Executed_Gtid_Set`이 같은지로 "밀린 것이 있는지"를 판단하면 충분합니다. 특정 GTID까지 반영을 기다리는 기능이 애플리케이션에 필요하다면 `WAIT_FOR_EXECUTED_GTID_SET(gtid_set[, timeout])`을 씁니다. 매뉴얼 기준으로 이 함수는 지정한 GTID 집합이 replica에서 실행될 때까지 기다리고, timeout(초) 안에 끝나지 않으면 1을 돌려줍니다. 8.4에서는 옛 함수 `WAIT_UNTIL_SQL_THREAD_AFTER_GTIDS()`가 제거되었습니다.

GTID를 쓰지 않는 파일·위치 기반 복제라면 `Read_Source_Log_Pos`와 `Exec_Source_Log_Pos`의 차이, 그리고 source의 현재 position과의 차이를 비교하는 방법밖에 없습니다. 그래서 지연 진단이 편한 환경은 GTID를 켜 둔 환경입니다.

### 3.5 relay log와 관련 설정

relay log는 적용이 못 따라간 트랜잭션이 쌓이는 완충 공간입니다. 크기가 커지는 속도가 곧 수신과 적용의 속도 차이입니다.

| 변수 | 8.4 기본값 | 의미와 지연 관점의 함정 |
|---|---|---|
| `relay_log` | (비어 있음) | relay log 파일 이름의 기준입니다. 호스트 이름 기반인 경우 호스트 이름을 바꾸면 파일을 못 찾는 문제가 생길 수 있어 명시적으로 지정하는 편이 안전합니다 |
| `max_relay_log_size` | `0` | 0이면 `max_binlog_size`(기본 1GB)를 기준으로 회전합니다. 0이 아니면 이 값이 회전 기준이 됩니다 |
| `relay_log_purge` | `ON` | 적용을 마친 relay log를 자동 삭제합니다. 끄면 디스크가 계속 찹니다. `relay_log_recovery`를 켤 때 이 값을 끄면 크래시 안전성이 깨진다고 매뉴얼이 경고합니다 |
| `relay_log_recovery` | `OFF` | 서버 시작 시 새 relay log를 만들어 수신 위치를 적용 위치에 맞추는 자동 복구입니다. 읽기 전용이라 시작 옵션으로만 바꿉니다. 크래시 안전한 replica를 위해 켜는 것이 권장됩니다 |
| `relay_log_space_limit` | `0`(제한 없음) | 0이 아니면 모든 relay log 총합이 이 값을 넘을 때 수신 스레드가 멈춰 적용이 공간을 비우기를 기다립니다. 이때 `Replica_IO_State`가 `Waiting for the replica SQL thread to free enough relay log space`가 됩니다. 매뉴얼은 `max_relay_log_size`(또는 `max_binlog_size`)의 2배보다 작게 잡지 말라고 합니다 |
| `sync_relay_log` | `10000` | relay log를 몇 개 이벤트마다 `fdatasync()`로 디스크에 동기화할지입니다. 1이 가장 안전하지만 가장 느리고, 0이면 OS에 맡깁니다 |

`relay_log_space_limit`은 "디스크가 작아서 relay log를 제한해 두었다"는 환경에서 예기치 않은 지연의 원인이 됩니다. 적용이 느려져 relay log가 한도에 닿으면 수신까지 멈추고, 그러면 source의 binary log가 그만큼 커집니다. **한도를 걸어 두고 적용 지연이 있는 조합은 지연을 수신 쪽까지 증폭시킵니다.** 디스크를 늘릴 수 있다면 한도를 풀고 모니터링으로 경보를 거는 편이 낫습니다.
---

## 4. Performance Schema로 워커 단위까지 들어가기

`SHOW REPLICA STATUS`는 사람이 눈으로 보기 좋은 출력이지만, 스크립트와 모니터링에는 불편합니다. 멀티스레드 replica에서는 오류가 coordinator와 워커 여러 곳에서 나는데 `Last_SQL_Error`에는 그중 가장 최근 것만 보이고, "어느 워커가 어느 트랜잭션을 붙잡고 있는지"는 아예 나오지 않습니다. Performance Schema의 복제 테이블은 이 빈틈을 메웁니다. 매뉴얼은 이 테이블들을 "`SHOW REPLICA STATUS`보다 진단 정보가 낫고, SQL로 검색·조인할 수 있으며, 워커별로 마지막 트랜잭션을 볼 수 있다"고 설명합니다.

### 4.1 테이블 지도

| 테이블 | 담는 정보 | 지연 진단에서 주로 보는 컬럼 |
|---|---|---|
| `replication_connection_status` | 수신 스레드의 현재 상태, 마지막으로 relay log에 넣은 트랜잭션 | `SERVICE_STATE`, `RECEIVED_TRANSACTION_SET`, `LAST_HEARTBEAT_TIMESTAMP`, `COUNT_RECEIVED_HEARTBEATS`, `LAST_QUEUED_TRANSACTION`, `LAST_ERROR_NUMBER`, `LAST_ERROR_MESSAGE` |
| `replication_connection_configuration` | source 접속 설정 | heartbeat 간격, 접속 호스트와 포트 |
| `replication_applier_configuration` | 적용 설정 | `DESIRED_DELAY`(지연 복제 설정값) |
| `replication_applier_status` | 적용기의 일반 상태 | `SERVICE_STATE`, `REMAINING_DELAY`, `COUNT_TRANSACTIONS_RETRIES` |
| `replication_applier_status_by_coordinator` | coordinator 스레드 상태(멀티스레드일 때만 행이 있음) | `SERVICE_STATE`, `APPLYING_TRANSACTION`, `LAST_ERROR_MESSAGE` |
| `replication_applier_status_by_worker` | 워커별로 지금 적용 중인 트랜잭션과 타임스탬프, 재시도 | `APPLYING_TRANSACTION_ORIGINAL_COMMIT_TIMESTAMP`, `APPLYING_TRANSACTION_START_APPLY_TIMESTAMP`, `LAST_APPLIED_TRANSACTION_*`, `APPLYING_TRANSACTION_RETRIES_COUNT`, `LAST_ERROR_MESSAGE` |

알아 둘 성질이 네 가지 있습니다.

- **이 테이블들은 Performance Schema를 꺼 두어도 계속 채워집니다.** 다만 트랜잭션의 시작·종료 타임스탬프 같은 로컬 타이밍 정보는 Performance Schema를 꺼 두면 수집되지 않아 0으로 보입니다. 지연 계산에 타임스탬프를 쓰려면 Performance Schema가 켜져 있어야 합니다.
- **`replication_applier_status_by_worker`는 `replica_parallel_workers`가 0보다 클 때만 행이 있습니다.** 단일 스레드 replica라면 이 테이블 대신 `replication_applier_status_by_coordinator`나 `SHOW REPLICA STATUS`를 봅니다.
- **테이블은 GTID 중심입니다.** 파일 이름과 위치(`Source_Log_File`, `Read_Source_Log_Pos`, `Exec_Source_Log_Pos` 등)는 이 테이블에 없습니다.
- **`Seconds_Behind_Source`에 해당하는 컬럼은 Performance Schema 복제 테이블에 없습니다.** 매뉴얼은 이 필드를 "보존하지 않는 필드"로 분류합니다. 그래서 지연은 `NOW()`와 트랜잭션 타임스탬프의 차이로 직접 계산하거나 `SHOW REPLICA STATUS`에서 가져와야 합니다.

### 4.2 수신과 하트비트 상태 점검

source에 쓸 일이 없으면 binary log에 새 이벤트가 없고, heartbeat 신호가 일정 간격으로 replica에 도착합니다. heartbeat 간격은 `CHANGE REPLICATION SOURCE TO`의 `SOURCE_HEARTBEAT_PERIOD`로 정하며, 매뉴얼 기준 기본값은 `replica_net_timeout`(기본 60초)의 절반입니다. **`replica_net_timeout`을 바꾸면 heartbeat 간격이 자동으로 따라 바뀌지 않으므로, `CHANGE REPLICATION SOURCE TO`로 `SOURCE_HEARTBEAT_PERIOD`도 함께 조정해야 합니다.**

```sql
SELECT
  CHANNEL_NAME,
  SERVICE_STATE,
  LAST_HEARTBEAT_TIMESTAMP,
  TIMESTAMPDIFF(SECOND, LAST_HEARTBEAT_TIMESTAMP, NOW()) AS heartbeat_age_sec,
  COUNT_RECEIVED_HEARTBEATS,
  LAST_QUEUED_TRANSACTION,
  TIMESTAMPDIFF(SECOND, LAST_QUEUED_TRANSACTION_ORIGINAL_COMMIT_TIMESTAMP, NOW()) AS queue_lag_sec,
  LAST_ERROR_NUMBER,
  LEFT(LAST_ERROR_MESSAGE, 100) AS last_error
FROM performance_schema.replication_connection_status;
```

`SERVICE_STATE`는 `ON`(스레드가 살아서 작업 중이거나 유휴), `CONNECTING`(접속 중), `OFF`(스레드 없음) 중 하나입니다. `LAST_HEARTBEAT_TIMESTAMP`가 계속 갱신되면 source와 연결이 살아 있다는 뜻이고, 이 값이 `replica_net_timeout`보다 오래되면 연결 이상을 의심합니다. `LAST_QUEUED_TRANSACTION_ORIGINAL_COMMIT_TIMESTAMP`는 마지막으로 relay log에 들어온 트랜잭션이 원래 source에서 커밋된 시각이므로, 수신 지연의 대략적인 크기를 보여 줍니다. source와 replica의 시계가 어긋나면 이 차이도 어긋나므로 절대값보다 추세로 봅니다.

### 4.3 워커별 적용 지연과 재시도 점검

멀티스레드 replica에서 지연의 진짜 모습은 워커마다 다릅니다. 한 워커가 큰 트랜잭션을 붙잡고 있으면 나머지 워커는 `SERVICE_STATE=ON`인 채로 기다리고, coordinator는 새 트랜잭션을 배분하지 못할 수 있습니다.

```sql
SELECT
  CHANNEL_NAME,
  WORKER_ID,
  SERVICE_STATE,
  APPLYING_TRANSACTION,
  TIMESTAMPDIFF(SECOND, APPLYING_TRANSACTION_ORIGINAL_COMMIT_TIMESTAMP, NOW()) AS applying_lag_sec,
  TIMESTAMPDIFF(SECOND, APPLYING_TRANSACTION_START_APPLY_TIMESTAMP, NOW()) AS applying_elapsed_sec,
  APPLYING_TRANSACTION_RETRIES_COUNT AS retries,
  LAST_ERROR_NUMBER,
  LEFT(LAST_ERROR_MESSAGE, 100) AS last_error
FROM performance_schema.replication_applier_status_by_worker
ORDER BY applying_lag_sec DESC;
```

읽는 법은 이렇습니다.

- `APPLYING_TRANSACTION`이 비어 있는 워커는 지금 아무것도 적용하지 않는 유휴 워커입니다. `APPLYING_TRANSACTION_ORIGINAL_COMMIT_TIMESTAMP`도 NULL이므로 정렬에서 뒤로 밀립니다.
- `applying_lag_sec`가 특정 워커에서만 크고 `applying_elapsed_sec`도 계속 커지면, 그 워커가 큰 트랜잭션이나 DDL, 또는 잠금 대기에 붙잡혀 있는 것입니다.
- `retries`가 0보다 크면 그 트랜잭션이 데드락이나 `innodb_lock_wait_timeout` 초과로 재시도된 것입니다. `replication_applier_status_by_worker`에는 `LAST_APPLIED_TRANSACTION_RETRIES_COUNT`와 `APPLYING_TRANSACTION_LAST_TRANSIENT_ERROR_NUMBER`, `APPLYING_TRANSACTION_LAST_TRANSIENT_ERROR_MESSAGE`도 있어서 어떤 일시적 오류 때문에 몇 번 재시도했는지까지 보입니다.
- 전체 재시도 횟수의 합은 `replication_applier_status.COUNT_TRANSACTIONS_RETRIES`에서 볼 수 있습니다. 이 값이 꾸준히 늘고 있다면 지연의 상당 부분이 재시도에서 나오고 있다는 신호입니다.

지연 복제가 설정되어 있는지도 이 테이블에서 확인합니다.

```sql
SELECT CHANNEL_NAME, DESIRED_DELAY
FROM performance_schema.replication_applier_configuration;

SELECT CHANNEL_NAME, SERVICE_STATE, REMAINING_DELAY, COUNT_TRANSACTIONS_RETRIES
FROM performance_schema.replication_applier_status;
```

`DESIRED_DELAY`가 0보다 크고 `REMAINING_DELAY`에 값이 보이면 이 replica는 의도적으로 늦게 적용하는 중입니다.

### 4.4 스레드가 지금 무엇을 하는지

상태 문자열은 원인을 가장 빠르게 좁혀 줍니다. 아래는 MySQL 8.4 매뉴얼 10.14.5절과 10.14.6절에 정리된 수신·적용 스레드의 대표 상태입니다.

| 스레드 | State | 의미와 지연 관점의 해석 |
|---|---|---|
| 수신 | `Waiting for source to send event` | source에 접속해 새 이벤트를 기다리는 정상 대기 상태입니다. 이 상태가 `replica_net_timeout` 넘게 이어지면 재접속을 시도합니다 |
| 수신 | `Connecting to source`, `Reconnecting after a failed source event read`, `Reconnecting after a failed binlog dump request` | 접속 중이거나 실패 후 재접속 중입니다. `Last_IO_Error`를 함께 봅니다 |
| 수신 | `Queueing source event to the relay log` | 이벤트를 relay log에 쓰는 중입니다. 오래 머문다면 relay log 디스크가 느리거나 `sync_relay_log` 동기화가 부담일 수 있습니다 |
| 수신 | `Waiting for the replica SQL thread to free enough relay log space` | `relay_log_space_limit`에 걸려 적용이 공간을 비우기를 기다립니다. 적용 지연이 수신까지 멈춘 상태입니다 |
| 적용 | `Reading event from the relay log`, `Waiting for the next event in relay log` | relay log를 읽어 적용하는 중이거나 다음 이벤트를 기다리는 상태입니다 |
| 적용 | `Waiting for an event from Coordinator` | 워커가 coordinator의 배분을 기다리는 상태입니다. 유휴 워커가 많으면 병렬화가 안 되고 있다는 뜻입니다 |
| 적용 | `Waiting for preceding transaction to commit` | `replica_preserve_commit_order=ON`에서 앞선 트랜잭션의 커밋을 기다리는 상태입니다 |
| 적용 | `Waiting for Replica Workers to free pending events` | 워커 큐에 쌓인 이벤트 크기가 `replica_pending_jobs_size_max`를 넘어 coordinator가 배분을 멈춘 상태입니다 |
| 적용 | `Waiting until SOURCE_DELAY seconds after source executed event` | 지연 복제 설정 때문에 기다리는 상태입니다 |
| 적용 | `Replica has read all relay log; waiting for more updates` | relay log를 다 소진해 새 이벤트를 기다리는 상태입니다. 이 상태에서 `Seconds_Behind_Source`가 크다면 2.2절의 일시적 튐이나 수신 지연을 의심합니다 |

매뉴얼은 수신 스레드 상태 목록에 `Waiting for its turn to commit`도 넣어 두었는데, 설명은 `replica_preserve_commit_order`가 켜져 있을 때 앞선 워커의 커밋을 기다리는 상태입니다. 이름은 수신 쪽에 있지만 실제로는 커밋 순서 보장과 관련된 대기로 이해하면 됩니다.

### 4.5 에러 로그의 병렬 복제 통계

멀티스레드 replica의 coordinator는 에러 로그에 통계를 주기적으로 남깁니다. 매뉴얼 기준으로 로그 verbosity가 informational 수준일 때, 이벤트 물량에 따라 최대 120초에 한 번 출력됩니다.

| 항목 | 의미 |
|---|---|
| `Seconds elapsed` | 지난 출력 이후 지난 시간 |
| `Events assigned` | coordinator가 워커들에 배분한 총 이벤트 수 |
| `Worker queues filled over overrun level` | 최대 큐 길이(16384개 이벤트)의 90%를 넘긴 큐의 이벤트 수. 0이 아니면 워커가 포화 상태입니다 |
| `Waited due to worker queue full` | 워커 큐가 가득 차 coordinator가 배분을 기다린 횟수 |
| `Waited due to the total size` | `replica_pending_jobs_size_max` 한도 때문에 기다린 횟수 |
| `Waited at clock conflicts` | 의존하는 트랜잭션이 아직 커밋되지 않아 기다린 시간(나노초) |
| `Waited (count) when workers occupied` | 빈 큐가 없어 coordinator가 잠깐 기다린 횟수 |
| `Waited when workers occupied` | 빈 큐가 생길 때까지 기다린 시간(나노초) |

이 통계는 "워커가 부족한가, 메모리 한도가 부족한가, 의존성이 직렬화시키는가"를 가르는 데 유용합니다. `Waited due to the total size`가 늘면 `replica_pending_jobs_size_max`를 올릴 후보이고, `Waited at clock conflicts`가 늘면 source의 의존성 추적과 워크로드 특성을 봐야 하며, `Waited (count) when workers occupied`가 꾸준히 늘면 워커 수나 replica CPU를 점검합니다.

---

## 5. 원인별 분류와 해결

### 5.1 수신(receiver) 측 지연

수신이 밀리는 전형적인 모습은 `Read_Source_Log_Pos`가 source의 현재 위치보다 한참 뒤에 있고, `Replica_IO_Running=Yes`이며, `Replica_IO_State`가 `Queueing source event to the relay log`에 오래 머무는 것입니다.

- **네트워크 대역폭과 지연.** 대량 쓰기가 몰리면 binary log가 커지고, 회선이 좁으면 이벤트가 도착하는 속도가 적용 속도보다 느려집니다. 이때 `Seconds_Behind_Source`는 0에 가깝게 보일 수 있습니다(2.1절). source와 replica 사이 처리량을 측정하고, 같은 리전이나 가까운 존에 두며, 회선이 좁다면 replica 접속 압축(`SOURCE_COMPRESSION_ALGORITHMS`)을 검토합니다. 압축은 CPU를 더 쓰는 대신 전송량을 줄입니다.
- **큰 이벤트와 패킷 크기.** 행 기반 복제에서 `binlog_row_image`는 기본 `full`이라 UPDATE 한 건에도 변경 전후의 모든 컬럼이 실립니다. `max_allowed_packet`이 작으면 큰 행을 보내다 source가 실패하고 replica의 수신 스레드가 멈춥니다. 매뉴얼은 `max_allowed_packet`이 작을 때 replica의 수신 스레드가 멈춘다고 설명하고, 멀티스레드에서는 `replica_pending_jobs_size_max`가 source의 `max_allowed_packet` 이상이어야 한다고 안내합니다(둘의 기본값은 각각 128MB, 64MB). JSON 컬럼의 작은 변경만 자주 일어난다면 `binlog_row_value_options=PARTIAL_JSON`도 후보입니다(기본값은 비어 있어 꺼져 있습니다).
- **relay log 공간 제한.** 3.5절에서 본 `relay_log_space_limit`이 원인입니다. `Replica_IO_State`가 `Waiting for the replica SQL thread to free enough relay log space`라면 수신 자체는 문제가 아니고, 적용이 느려서 공간이 안 비는 것입니다. 한도를 늘리거나 없애고 5.2절과 5.3절로 넘어갑니다.
- **source 쪽 부하와 디스크.** source의 commit 그룹이 커지거나 binary log 디스크가 느리면 이벤트가 늦게 나옵니다. source의 `SHOW PROCESSLIST`에서 `Binlog Dump` 연결의 `Time`과 상태를 보고, source의 디스크 지연과 `binlog_group_commit_sync_delay` 같은 커밋 지연 설정도 함께 확인합니다.
- **하트비트와 타임아웃.** 조용한 시간대에 `Seconds_Behind_Source`가 0인데도 실제로는 연결이 끊겨 있는 경우가 있습니다. 4.2절의 `LAST_HEARTBEAT_TIMESTAMP`로 연결 생존을 따로 확인하면 이 거짓 0을 걸러낼 수 있습니다.

### 5.2 적용(applier) 측 지연: 큰 트랜잭션과 DDL

적용 지연의 가장 흔한 뿌리는 "하나의 트랜잭션은 쪼갤 수 없다"는 성질입니다. `replica_parallel_workers`를 아무리 올려도 **한 트랜잭션 안의 변경은 워커 하나가 끝까지 처리합니다.**

- **초대형 UPDATE, DELETE, INSERT SELECT, LOAD DATA.** 수십만에서 수백만 행을 한 트랜잭션으로 바꾸는 배치가 대표적입니다. source에서는 병렬로 돌던 다른 쓰기가 replica에서는 이 한 트랜잭션이 커밋될 때까지 커밋 순서 뒤에 줄을 섭니다(`replica_preserve_commit_order=ON`의 기본 동작). 배치를 수천 행 단위로 잘라 커밋하는 것이 가장 확실한 해법입니다. 이미 운영 중인 배치라면 실행 시간대를 분리하고, 밀린 뒤 따라잡을 시간을 확보합니다.
- **DDL과 온라인 스키마 변경.** `ALTER TABLE`은 복제에서 하나의 문장으로 전달되어 단일 스레드가 순서대로 적용합니다. MySQL 8.0 이상에서 `ALGORITHM=INSTANT`로 처리되는 변경은 부담이 거의 없지만, 테이블 재구축이 필요한 변경은 source에서 5분 걸리면 replica에서도 5분 동안 그 테이블과 무관한 뒤따르는 트랜잭션까지 멈춥니다. online DDL은 source의 쓰기를 막지 않을 뿐, **replica의 적용 시간을 줄여 주지는 않습니다.** 그래서 큰 테이블 변경은 `ALGORITHM=INSTANT`가 가능한지 먼저 확인하고, 불가능하면 변경 시간을 짧게 쪼개는 도구(gh-ost, pt-online-schema-change 같은 그림자 테이블 복사 방식)를 검토합니다.
- **replica에 열려 있는 긴 트랜잭션.** replica에서 리포팅 조회나 백업이 긴 트랜잭션을 열어 두면, 그 테이블에 대한 DDL이 metadata lock을 얻지 못해 줄을 서고, 그 뒤의 모든 트랜잭션이 함께 대기합니다. 또 오래된 스냅샷이 남아 있으면 InnoDB purge가 밀려 이력 목록이 커지고 적용 속도가 떨어질 수 있습니다. 복제 전용 계정에는 `wait_timeout`을 짧게 두고, 큰 DDL 전에는 replica의 `information_schema.innodb_trx`에서 오래 열린 트랜잭션이 없는지 확인하는 습관이 좋습니다.
- **기본 키 없는 테이블.** 행 기반 복제는 replica에서 변경된 행을 찾아야 하는데, 기본 키(또는 NOT NULL인 유니크 키)가 없으면 매 행 이벤트마다 테이블 전체를 훑습니다. source는 한 번의 스캔으로 끝낼 일을 replica는 행마다 반복하는 셈입니다. 8.0.30 이상에서 새 테이블에 자동으로 보이지 않는 기본 키를 붙이는 `sql_generate_invisible_primary_key`와, 기본 키 없는 테이블 생성을 거부하는 `sql_require_primary_key`가 이 문제를 예방합니다. 이미 있는 테이블은 온라인으로 기본 키를 추가하는 작업이 필요합니다.
- **잠금 대기와 재시도.** 워커가 어떤 트랜잭션을 적용하다가 InnoDB 데드락이나 `innodb_lock_wait_timeout`을 만나면, 매뉴얼 기준 `replica_transaction_retries`(기본 10)만큼 자동으로 다시 시도합니다. 재시도는 그 자체로 지연을 만듭니다. 특히 워커 여러 개가 병렬로 적용하면 source에서는 순서대로 커밋되어 부딪히지 않았던 트랜잭션끼리 replica에서 데드락이 날 수 있습니다. `replication_applier_status_by_worker`의 재시도 카운트와 `LAST_APPLIED_TRANSACTION_LAST_TRANSIENT_ERROR_NUMBER`로 이 상황을 구분합니다. 재시도가 아니라 오류가 확실한 경우(예: 1062 중복 키, 1032 행 없음)는 재시도하지 않고 적용이 멈춥니다.

### 5.3 병렬 복제가 이름만 병렬이 되는 조건

`replica_parallel_workers=4`가 기본이라 "멀티스레드 복제가 켜져 있으니 괜찮겠지"라고 넘기기 쉽습니다. 하지만 coordinator는 source가 binary log에 써 둔 의존성 정보(logical clock)를 근거로 트랜잭션을 배분하기 때문에, 의존성 정보가 없거나 촘촘하면 워커들은 사실상 한 줄로 섭니다.

- **의존성 정보의 원천.** MySQL 8.4에서는 `binlog_transaction_dependency_tracking` 변수가 제거되고 서버가 항상 writeset 방식으로 의존성 정보를 만듭니다(8.0에서는 기본값이 `COMMIT_ORDER`이고 `WRITESET`를 권장했으며, 이 변수는 8.0.35와 8.2.0에서 폐기된 뒤 8.4에서 제거되었습니다). 8.0 이하에서 이 값이 `COMMIT_ORDER`인 채 동시 커밋 수가 적으면, 서로 다른 행을 바꾸는 트랜잭션도 직렬로 표시되어 워커가 놀게 됩니다.
- **writeset이 비어 버리는 경우.** MySQL 8.0 문서와 WL#9556, AWS Aurora MySQL 문서가 정리한 대로, 기본 키나 유니크 키가 없는 테이블, DDL, 외래 키 부모 테이블을 변경하는 트랜잭션은 의존성 정보가 비거나 제한적이어서 직렬화됩니다. 또 source의 writeset 이력(`binlog_transaction_dependency_history_size`, 기본 25000개 행 해시)이 가득 차거나 binary log가 회전하면 이력이 비워져 일시적으로 병렬도가 떨어집니다.
- **`replica_preserve_commit_order=ON`의 대가.** 기본값이 켜짐인 이 설정은 replica가 relay log 순서대로 커밋하도록 보장합니다. 그 대가로 워커는 앞선 트랜잭션이 커밋될 때까지 `Waiting for preceding transaction to commit` 상태로 기다립니다. 매뉴얼은 이 설정이 "source binary log position lag, 즉 `Exec_Source_Log_Pos`가 실제 실행된 위치보다 뒤에 남는 문제"를 막아 주지는 않는다고 명시합니다. 순서가 보장된 읽기 일관성이 필요 없다면 끌 수도 있지만, 끄면 트랜잭션 순서에 갭이 생겨 복구와 로그 해석이 복잡해집니다. `replica_parallel_workers`가 1이면 이 설정은 무시됩니다.
- **`replica_parallel_type`.** 8.4의 기본값은 `LOGICAL_CLOCK`이고 `DATABASE`와 함께 폐기 예정입니다. `replica_preserve_commit_order`를 켜려면 `LOGICAL_CLOCK`이어야 하고, 두 변수를 바꾸려면 적용 스레드를 멈춘 상태여야 합니다. 체인 복제(M0 -> M1 -> M2)에서는 source에서 멀어질수록 `LOGICAL_CLOCK`의 병렬화 정도가 낮아질 수 있다고 매뉴얼은 설명합니다.
- **워커 수.** `replica_parallel_workers`는 0부터 1024까지이며 0은 폐기 예정, 기본은 4입니다. 이 변수는 `SET GLOBAL`로 바꿔도 즉시 반영되지 않고 다음 `START REPLICA`부터 적용됩니다. replica CPU가 이미 포화라면 워커를 늘리는 것이 오히려 지연을 키웁니다.
- **큐 메모리 한도.** `replica_pending_jobs_size_max`(기본 128MB)는 워커 큐에 쌓여 아직 적용되지 않은 이벤트가 쓸 수 있는 메모리의 소프트 한도입니다. 이 한도를 넘는 큰 이벤트 하나가 오면 매뉴얼 기준으로 **모든 워커의 큐가 빌 때까지 그 트랜잭션을 붙잡고, 그 뒤의 모든 트랜잭션도 함께 기다립니다.** 그동안 coordinator는 `Waiting for Replica Workers to free pending events` 상태가 됩니다. 그래서 이 값은 source의 `max_allowed_packet` 이상으로 두고, 정기적으로 큰 이벤트가 지나간다면 한도를 넉넉히 잡습니다.

### 5.4 replica의 디스크와 서버 자원

- **커밋마다 하는 동기화.** MySQL 8.0 이후 기본값은 `innodb_flush_log_at_trx_commit=1`, `sync_binlog=1`로, 커밋마다 redo log와 binary log를 디스크에 동기화합니다. 적용은 결국 replica에서도 커밋이므로, 적용이 빠르게 쏟아지는 동안 이 부담이 replica 디스크에 몰립니다. replica가 source보다 사양이 낮거나 디스크가 공유·네트워크 스토리지라면 여기서 밀립니다.
- **replica도 binary log를 씁니다.** MySQL 8.4는 binary log가 기본으로 켜져 있고, binary log가 켜져 있으면 replica update logging(`log_replica_updates`)도 기본으로 켜집니다. 즉 replica는 적용한 트랜잭션을 자기 binary log에도 다시 씁니다. 체인 복제나 특정 시점 복구가 필요 없는 말단 replica라면 이중 쓰기 부담이 됩니다. 다만 binary log를 끄면 체인 복제와 PITR이 불가능해지므로, 역할에 따라 선택해야 합니다.
- **relay log 디스크와 `sync_relay_log`.** 기본값 10000은 1만 개 이벤트마다 relay log를 동기화한다는 뜻입니다. 1로 낮추면 크래시 안전성은 올라가지만 그만큼 느립니다. relay log와 데이터 파일이 같은 느린 디스크를 공유하면 수신과 적용이 서로 디스크를 뺏습니다.
- **읽기 트래픽과의 경쟁.** replica가 읽기 요청을 처리하면서 CPU와 버퍼 풀을 나눠 쓰면 적용 속도가 떨어집니다. 읽기 부하가 큰 시간대에 지연이 반복된다면, replica를 늘려 부하를 나누거나, 지연에 민감한 읽기를 source나 여유 있는 replica로 라우팅합니다.

### 5.5 의도한 지연과 설정 때문에 생기는 오해

- **지연 복제.** `CHANGE REPLICATION SOURCE TO ... SOURCE_DELAY = N`은 N초 지연을 의도적으로 만듭니다. `SHOW REPLICA STATUS`의 `SQL_Delay`, `SQL_Remaining_Delay`, Performance Schema의 `DESIRED_DELAY`, `REMAINING_DELAY`로 구분합니다. 이런 replica는 일반 지연 알림에서 제외해야 합니다.
- **체크포인트 주기 때문에 늦게 보이는 상태.** 멀티스레드 replica는 `replica_checkpoint_group`(기본 512 트랜잭션, 32 이상, 8의 배수)과 `replica_checkpoint_period`(기본 300밀리초) 중 먼저 닿는 쪽마다 체크포인트를 실행하며 `SHOW REPLICA STATUS`에 보이는 진행 상태를 갱신합니다. 그 사이에는 위치와 지연 수치가 실제보다 덜 갱신되어 보일 수 있습니다. 모니터링에서 지연을 놓치기 싫다면 `replica_checkpoint_period`를 더 짧게 두는 방법이 있습니다(이 변수는 즉시 적용됩니다). `replica_checkpoint_group`은 다음 `START REPLICA`부터 적용됩니다.
- **상태 조회 시점의 차이.** `SHOW REPLICA STATUS`는 nonblocking이라 `STOP REPLICA`와 동시에 호출하면 최신 상태가 아닐 수 있습니다. 스크립트에서는 여러 지표를 한 번의 스냅샷으로 모아 일관성 있게 해석합니다.

### 5.6 지연이 아니라 중단된 경우

`Replica_SQL_Running=No`이거나 8.4에서 `Seconds_Behind_Source`가 `NULL`이면 지연을 논할 단계가 아닙니다. 적용 스레드가 멈춘 것입니다.

- `Last_SQL_Error`와 `replication_applier_status_by_worker`의 `LAST_ERROR_MESSAGE`, `LAST_ERROR_TIMESTAMP`를 봅니다. 멀티스레드에서는 워커별 오류가 각각 다를 수 있어 `SHOW REPLICA STATUS`의 마지막 오류 하나만으로는 부족합니다.
- 1062(중복 키)나 1032(행 없음)는 replica 데이터가 source와 어긋났다는 뜻이므로, 단순히 건너뛰기보다 어느 데이터가 어떻게 어긋났는지 확인합니다. 반대로 일시적인 잠금·데드락은 `replica_transaction_retries` 재시도로 풀리고, 재시도를 다 쓰면 같은 오류로 멈춥니다.
- GTID가 켜진 환경에서 하나의 트랜잭션만 건너뛰어야 한다면, 매뉴얼이 안내하는 빈 트랜잭션 주입 방식(`SET GTID_NEXT`로 해당 GTID를 지정하고 `BEGIN; COMMIT;` 후 `SET GTID_NEXT='AUTOMATIC'`)을 검토합니다. 이 방법은 그 트랜잭션을 적용한 것으로 기록하므로 이후 함께 복구할 수 없다는 점을 알고 써야 합니다. 파일·위치 기반에서 쓰는 `sql_replica_skip_counter`는 GTID가 켜진 서버에서는 쓸 수 없습니다.
- 원인이 해소되면 `START REPLICA`로 다시 시작하고, `Retrieved_Gtid_Set`과 `Executed_Gtid_Set`이 다시 좁혀지는지 확인합니다.
---

## 6. 해결과 예방: 설정, 모니터링, 애플리케이션

### 6.1 지연 관점에서 다시 보는 주요 변수

아래 기본값은 2027-01-01에 확인한 MySQL 8.4 매뉴얼 기준입니다. 앞 장들에서 다룬 변수를 한 표로 모아 두었습니다.

| 변수 | 8.4 기본값 | 지연 관점의 의미 | 손볼 때의 주의점 |
|---|---|---|---|
| `replica_parallel_workers` | `4` | 적용 워커 수. 0은 단일 스레드(폐기 예정), 1은 순차 적용 | 다음 `START REPLICA`부터 적용됩니다. CPU가 포화면 늘리지 않습니다 |
| `replica_preserve_commit_order` | `ON` | relay log 순서대로 커밋하도록 보장. 앞선 커밋 대기로 병렬도가 제한될 수 있음 | 끄면 갭이 생길 수 있어 신중해야 합니다. 바꾸려면 적용 스레드를 멈춥니다 |
| `replica_parallel_type` | `LOGICAL_CLOCK` | logical clock 기반 병렬 배분. `DATABASE`와 함께 폐기 예정 | `preserve_commit_order=ON`이면 `LOGICAL_CLOCK`이어야 합니다 |
| `replica_pending_jobs_size_max` | `128M` | 워커 큐 메모리 소프트 한도. 넘는 큰 이벤트가 오면 전체가 대기 | source의 `max_allowed_packet` 이상으로 둡니다 |
| `replica_transaction_retries` | `10` | 데드락·잠금 대기 초과 시 자동 재시도 횟수 | 재시도는 지연을 키웁니다. 재시도 원인을 따로 봅니다 |
| `replica_checkpoint_group` | `512` | 체크포인트까지 처리할 트랜잭션 수. 32 이상, 8의 배수 | 다음 `START REPLICA`부터 적용됩니다 |
| `replica_checkpoint_period` | `300`(ms) | 체크포인트까지 허용하는 최대 시간 | 즉시 적용됩니다. 상태 갱신 주기를 짧게 하려면 낮춥니다 |
| `replica_net_timeout` | `60`(초) | source로부터 데이터·하트비트를 기다리는 한도 | 바꾸면 `SOURCE_HEARTBEAT_PERIOD`도 함께 조정해야 합니다 |
| `relay_log_space_limit` | `0`(제한 없음) | 모든 relay log 총합 한도. 넘으면 수신이 멈춤 | 한도를 둘 때는 `max_relay_log_size`의 2배 이상으로 잡습니다 |
| `max_relay_log_size` | `0` | 0이면 `max_binlog_size`(기본 1GB) 기준으로 회전 | relay log만 작게 회전시키고 싶을 때만 지정합니다 |
| `relay_log_purge` | `ON` | 적용을 마친 relay log 자동 삭제 | `relay_log_recovery`와 함께 끄면 크래시 안전성이 깨집니다 |
| `relay_log_recovery` | `OFF` | 시작 시 relay log 자동 복구(읽기 전용) | 크래시 안전한 replica를 위해 켜는 것이 권장됩니다 |
| `sync_relay_log` | `10000` | relay log `fdatasync()` 주기(이벤트 수) | 1은 가장 안전하고 가장 느립니다 |
| `binlog_transaction_dependency_tracking` | 8.4에서 제거 | 의존성 정보 생성 방식. 8.0 기본 `COMMIT_ORDER`, `WRITESET` 권장 | 8.4는 항상 writeset 방식입니다 |
| `binlog_row_image` | `full` | 행 이벤트가 모든 컬럼을 기록 | `minimal`은 테이블 구조가 완전히 같을 때만 안전합니다 |
| `log_replica_updates` | binary log가 켜져 있으면 기본 켜짐(8.4) | replica가 적용한 트랜잭션을 자기 binary log에도 기록 | 말단 replica에서 끄면 이중 쓰기를 줄입니다 |

### 6.2 모니터링과 알림 설계

지연 알림을 "`Seconds_Behind_Source`가 N초 초과" 하나로 만들면 2장에서 본 거짓 신호를 그대로 받습니다. 아래 질의를 주기적으로 돌려 여러 신호를 함께 봅니다.

```sql
SELECT
  c.CHANNEL_NAME,
  c.SERVICE_STATE AS io_state,
  a.SERVICE_STATE AS sql_state,
  a.REMAINING_DELAY,
  a.COUNT_TRANSACTIONS_RETRIES AS total_retries,
  TIMESTAMPDIFF(SECOND, c.LAST_HEARTBEAT_TIMESTAMP, NOW()) AS heartbeat_age_sec,
  (SELECT MAX(TIMESTAMPDIFF(SECOND, w.APPLYING_TRANSACTION_ORIGINAL_COMMIT_TIMESTAMP, NOW()))
     FROM performance_schema.replication_applier_status_by_worker AS w
    WHERE w.CHANNEL_NAME = c.CHANNEL_NAME) AS max_worker_lag_sec,
  (SELECT COUNT(*)
     FROM performance_schema.replication_applier_status_by_worker AS w
    WHERE w.CHANNEL_NAME = c.CHANNEL_NAME
      AND w.APPLYING_TRANSACTION IS NOT NULL) AS busy_workers,
  c.LAST_ERROR_NUMBER AS io_errno,
  c.LAST_ERROR_MESSAGE AS io_error
FROM performance_schema.replication_connection_status AS c
JOIN performance_schema.replication_applier_status AS a
  ON a.CHANNEL_NAME = c.CHANNEL_NAME;
```

알림 규칙은 신호별로 나누는 것이 좋습니다.

| 신호 | 조건 예시 | 첫 조치 |
|---|---|---|
| 수신 스레드 이상 | `io_state`가 `ON`이 아니거나 `Replica_IO_Running`이 `Yes`가 아님 | `Last_IO_Error`, 네트워크, source 상태 확인 |
| 적용 스레드 중단 | `sql_state`가 `OFF` 또는 `Replica_SQL_Running=No` | 워커별 `LAST_ERROR_MESSAGE` 확인 후 5.6절 |
| 적용 지연 | `max_worker_lag_sec` 또는 `Seconds_Behind_Source`가 임계값을 2회 연속 초과 | 3.3절 순서로 수신·적용 구분 |
| 재시도 증가 | `total_retries`가 일정 시간 동안 증가 | 데드락·잠금 대기 원인 확인 |
| 연결 생존 | `heartbeat_age_sec`가 `replica_net_timeout`보다 큼 | 연결·source 확인 |
| relay log 적체 | `Relay_Log_Space`가 계속 증가 | 적용 지연 원인 확인, 디스크 여유 확인 |
| 공간 제한 대기 | `Replica_IO_State`에 `free enough relay log space` 포함 | `relay_log_space_limit` 조정 |
| 지연 복제 제외 | `DESIRED_DELAY`가 0보다 큼 | 이 채널은 별도 기준으로 알림 |

`max_worker_lag_sec`는 워커가 유휴이면 NULL이 되어 MAX에서 무시되므로, "지금 아무것도 적용하지 않는 replica"는 0으로 잡히지 않고 NULL로 나옵니다. 그 상태는 지연이 아니라 `io_state`와 `heartbeat_age_sec`, 남은 GTID로 판단합니다.

### 6.3 애플리케이션에서 읽기 정합성 다루기

지연 자체를 0으로 만들 수 없다면, 애플리케이션이 지연을 견디는 방법이 필요합니다.

- **쓰기 직후 꼭 필요한 읽기만 source로 보냅니다.** 마이페이지처럼 방금 바꾼 값을 바로 보여 줘야 하는 화면은 source에서 읽고, 목록·검색처럼 약간 늦어도 되는 읽기는 replica로 보냅니다.
- **GTID로 반영을 기다립니다.** replica에서 읽어야 하는데 최신 반영이 꼭 필요하다면, source에서 마지막 GTID를 받아 replica에 `WAIT_FOR_EXECUTED_GTID_SET`으로 기다립니다.

```java
// 설명용 예시: 쓰기 직후 replica에서 읽어야 할 때
String sourceGtid = sourceJdbc.queryForObject(
    "SELECT @@GLOBAL.gtid_executed", String.class);

Integer timedOut = replicaJdbc.queryForObject(
    "SELECT WAIT_FOR_EXECUTED_GTID_SET(?, 1)", Integer.class, sourceGtid);

if (timedOut != null && timedOut == 1) {
    // 1초 안에 반영되지 않음: source에서 읽거나, 오래된 값을 반환하지 않도록 처리합니다
    throw new RetryableReadException("replica behind source gtid");
}
```

이 함수는 매뉴얼 기준으로 지정한 GTID 집합이 실행될 때까지 기다리고, `timeout`초 안에 끝나지 않으면 1을 돌려줍니다. **모든 읽기에 이 대기를 붙이면 지연이 그대로 응답 시간이 되므로, 정합성이 꼭 필요한 경로에만, 짧은 timeout과 함께 씁니다.**
- **읽기 라우팅과 재시도 정책을 분리합니다.** replica의 지연이 임계값을 넘으면 특정 읽기를 잠시 source로 돌리는 스위치를 두면 장애 전파를 줄일 수 있습니다.

### 6.4 지연 발생 시 대응 런북

1. replica에서 `SHOW REPLICA STATUS\G`로 `Replica_IO_Running`, `Replica_SQL_Running`, `Seconds_Behind_Source`, `Replica_SQL_Running_State`, `Last_SQL_Error`를 확인합니다. 적용 스레드가 멈췄으면 지연이 아니라 중단으로 분류하고 5.6절로 갑니다.
2. source에서 현재 binary log 위치(`SHOW BINARY LOG STATUS`, 8.0은 `SHOW MASTER STATUS`)와 `SHOW REPLICAS`를 확인합니다. replica의 `Source_Log_File`/`Read_Source_Log_Pos`가 source보다 한참 뒤면 수신 지연, 수신은 가까운데 `Exec_Source_Log_Pos`가 뒤면 적용 지연입니다.
3. GTID 환경이면 `GTID_SUBTRACT(RECEIVED_TRANSACTION_SET, @@GLOBAL.gtid_executed)`와 `Retrieved_Gtid_Set`/`Executed_Gtid_Set`으로 밀린 트랜잭션이 있는지 확인합니다.
4. Performance Schema에서 `replication_connection_status`의 heartbeat와 오류, `replication_applier_status_by_worker`의 워커별 `APPLYING_TRANSACTION`, 경과 시간, 재시도 카운트를 봅니다.
5. 한 워커만 오래 붙잡고 있으면 실행 시간이 긴 트랜잭션(배치 UPDATE/DELETE, DDL, 큰 LOAD DATA)을 찾습니다. source의 binary log를 `mysqlbinlog`로 구간 확인하거나 애플리케이션 배치 로그와 시각을 맞춰 봅니다.
6. replica의 CPU, 디스크 지연, 열린 트랜잭션(`information_schema.innodb_trx`), 오래 도는 조회(`SHOW PROCESSLIST`)를 확인합니다. 긴 조회가 DDL 적용을 막고 있거나 읽기 부하가 적용과 경쟁하고 있는지 봅니다.
7. 단기 대응으로 쓰기 트래픽을 조절하거나 배치를 멈추고, 필요하면 읽기를 source나 다른 replica로 돌립니다. 그사이 적용이 따라잡는지 `Exec_Source_Log_Pos`와 `relay log 적체`가 줄어드는지로 확인합니다.
8. 원인이 확인되면 5장의 처방(배치 분할, 기본 키 추가, 워커·큐 한도·의존성 조정, replica 자원 증설)을 적용하고, 같은 패턴이 다시 나오지 않도록 6.2절의 알림에 신호를 추가합니다.

### 6.5 자주 하는 실수

- `Seconds_Behind_Source` 하나만 알림 기준으로 삼는다. 0인데 밀려 있는 경우와 의도된 지연을 걸러 내지 못합니다.
- `Seconds_Behind_Source=0`을 "source와 완전히 같은 상태"로 읽는다. 처리 중인 이벤트가 없을 때도 0입니다.
- 지연 복제용 replica를 일반 지연 알림에 포함한다. `SQL_Delay`, `DESIRED_DELAY`를 확인하지 않습니다.
- `relay_log_space_limit`을 작게 걸어 두고 적용 지연이 수신까지 멈추게 한다.
- 워커 수만 올리고 기본 키 없는 테이블, DDL, 의존성 정보를 확인하지 않는다. 워커는 늘었는데 병렬로 돌지 않습니다.
- `replica_preserve_commit_order`를 지연의 원인이라는 이유만으로 끈다. 끄면 순서 갭과 복구 복잡성이 생깁니다.
- 큰 `ALTER TABLE`을 online DDL로 돌리면 replica 부담도 사라진다고 생각한다. online DDL은 source의 쓰기를 막지 않을 뿐 replica 적용 시간은 그대로입니다.
- replica에서 긴 리포팅 조회나 열린 트랜잭션을 방치한다. DDL 적용을 막고 purge를 밀리게 합니다.
- 8.4에서 `Seconds_Behind_Source`가 NULL인 것을 0이나 오류로 처리하는 모니터링 스크립트를 쓴다. 적용 스레드가 멈춘 상태를 따로 잡아야 합니다.
- `GTID_ONLY=1` 채널의 재시작 직후 `INVALID`와 0을 지연으로 오해한다.

---

## 7. 정리

> 복제 지연은 숫자 하나가 아니라 경로의 문제입니다. `Seconds_Behind_Source`는 방향을 알려 주는 근사치일 뿐이고, 실제 진단은 수신 위치(`Read_Source_Log_Pos`, `Retrieved_Gtid_Set`)와 적용 위치(`Exec_Source_Log_Pos`, `Executed_Gtid_Set`), relay log 적체, Performance Schema의 워커 타임스탬프와 재시도 카운트를 나란히 놓고 해야 합니다. 적용 지연이라면 큰 트랜잭션과 DDL, 기본 키 없는 테이블에 의한 직렬화, `replica_pending_jobs_size_max`와 `replica_preserve_commit_order`의 대기, 재시도, replica 디스크와 읽기 부하를 차례로 확인하고, 수신 지연이라면 네트워크와 패킷 크기, `relay_log_space_limit`, heartbeat를 봅니다. 지연이 0에 가까워도 heartbeat와 남은 GTID로 별도 확인하고, 꼭 필요한 읽기만 `WAIT_FOR_EXECUTED_GTID_SET`이나 source 라우팅으로 정합성을 보장하는 것이 안전합니다.

---

## 참고 자료

- MySQL 8.4 Reference Manual, 15.7.7.35 SHOW REPLICA STATUS Statement: https://dev.mysql.com/doc/refman/8.4/en/show-replica-status.html
- MySQL 8.4 Reference Manual, 19.1.7.1 Checking Replication Status: https://dev.mysql.com/doc/refman/8.4/en/replication-administration-status.html
- MySQL 8.4 Reference Manual, 19.1.6.3 Replica Server Options and Variables: https://dev.mysql.com/doc/refman/8.4/en/replication-options-replica.html
- MySQL 8.4 Reference Manual, 19.1.6.4 Binary Logging Options and Variables: https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html
- MySQL 8.4 Reference Manual, 19.2.3.2 Monitoring Replication Applier Worker Threads: https://dev.mysql.com/doc/refman/8.4/en/replication-threads-monitor-worker.html
- MySQL 8.4 Reference Manual, 19.2.4.1 The Relay Log: https://dev.mysql.com/doc/refman/8.4/en/replica-logs-relaylog.html
- MySQL 8.4 Reference Manual, 29.12.11 Performance Schema Replication Tables: https://dev.mysql.com/doc/refman/8.4/en/performance-schema-replication-tables.html
- MySQL 8.4 Reference Manual, 29.12.11.5 The replication_applier_status Table: https://dev.mysql.com/doc/refman/8.4/en/performance-schema-replication-applier-status-table.html
- MySQL 8.4 Reference Manual, 29.12.11.7 The replication_applier_status_by_worker Table: https://dev.mysql.com/doc/refman/8.4/en/performance-schema-replication-applier-status-by-worker-table.html
- MySQL 8.4 Reference Manual, 29.12.11.13 The replication_connection_status Table: https://dev.mysql.com/doc/refman/8.4/en/performance-schema-replication-connection-status-table.html
- MySQL 8.4 Reference Manual, 10.14.5 Replication I/O (Receiver) Thread States: https://dev.mysql.com/doc/refman/8.4/en/replica-io-thread-states.html
- MySQL 8.4 Reference Manual, 10.14.6 Replication SQL Thread States: https://dev.mysql.com/doc/refman/8.4/en/replica-sql-thread-states.html
- MySQL 8.4 Reference Manual, 19.5.1.32 Replication Retries and Timeouts: https://dev.mysql.com/doc/refman/8.4/en/replication-features-timeout.html
- MySQL 8.4 Reference Manual, 19.5.1.20 Replication and max_allowed_packet: https://dev.mysql.com/doc/refman/8.4/en/replication-features-max-allowed-packet.html
- MySQL 8.4 Reference Manual, 19.5.1.34 Replication and Transaction Inconsistencies: https://dev.mysql.com/doc/refman/8.4/en/replication-features-transaction-inconsistencies.html
- MySQL 8.4 Reference Manual, 19.5.1.28 Replication and Source or Replica Shutdowns: https://dev.mysql.com/doc/refman/8.4/en/replication-features-shutdowns.html
- MySQL 8.4 Reference Manual, 19.4.11 Delayed Replication: https://dev.mysql.com/doc/refman/8.4/en/replication-delayed.html
- MySQL 8.4 Reference Manual, 1.4 What Is New in MySQL 8.4 since MySQL 8.0: https://dev.mysql.com/doc/refman/8.4/en/mysql-nutshell.html
- MySQL 8.4 Release Notes, Changes in MySQL 8.4.0: https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-0.html
- MySQL 8.0 Reference Manual, 19.1.6.4 Binary Logging Options and Variables: https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html
- MySQL 8.0 Reference Manual, 25.7.11 NDB Cluster Replication Using the Multithreaded Applier: https://dev.mysql.com/doc/refman/8.0/en/mysql-cluster-replication-mta.html
- MySQL Worklog WL#9556, Writeset-based MTS dependency tracking on master: https://dev.mysql.com/worklog/task/?id=9556
- Amazon Aurora MySQL User Guide, Troubleshooting binary log replication lag: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-mysql-troubleshooting-replication-lag.html
