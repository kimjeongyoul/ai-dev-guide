# [백엔드 심화] Kafka 컨슈머 max.poll.interval.ms 초과와 리밸런싱 폭풍: 처리 지연이 장애로 번지는 경로

주문 컨슈머 세 대가 같은 그룹으로 돌고, 각자 파티션 네 개씩을 나눠 처리하고 있습니다. 어느 날 한 대의 외부 결제 API가 느려지자 몇 분 뒤부터 세 대가 번갈아 리밸런싱을 반복하고, 로그에는 `consumer poll timeout has expired` 경고와 `CommitFailedException`이 섞여 나옵니다. 컨슈머 프로세스는 멀쩡히 떠 있는데도 그룹은 계속 흔들립니다.

본 아티클에서는 `max.poll.interval.ms`가 `session.timeout.ms`, `heartbeat.interval.ms`와 어떻게 다른지, 이 값이 초과될 때 클라이언트와 그룹 코디네이터 안에서 어떤 순서로 리밸런스가 진행되는지, 한 대의 처리 지연이 그룹 전체의 리밸런싱 폭풍으로 번지는 경로를 분석합니다. 이어서 로그와 지표에서 원인을 구분하는 법, Spring Kafka와 Spring Boot에서 배치 크기, 커밋 시점, 재시도, 일시정지로 poll 주기를 지키는 설정을 다룹니다.

이 글의 근거는 Apache Kafka 4.4 공식 문서(Consumer Configs, Broker Configs, Monitoring), KIP-62, KIP-345, KIP-429, KIP-735, KIP-848, Kafka 클라이언트와 그룹 코디네이터 소스(`AbstractCoordinator`, `ConsumerCoordinator`, `GroupRebalanceConfig`, `GroupMetadataManager`, `ClassicGroup`), Spring for Apache Kafka와 Spring Boot 공식 문서이며 2026-12-31 기준으로 확인했습니다. 필자가 별도 서버에서 부하 실험이나 벤치마크를 직접 수행해 수치를 측정한 것은 아니며, 본문의 처리 시간 산술 예시와 로그, 명령 출력은 동작을 설명하기 위한 예시입니다.

---

## 1. max.poll.interval.ms는 무엇을 재는 시계인가

### 1.1 컨슈머 그룹에는 시계가 세 개 있다

Kafka 컨슈머 그룹은 멤버의 상태를 세 가지 서로 다른 설정으로 판정합니다. `heartbeat.interval.ms`, `session.timeout.ms`, `max.poll.interval.ms`입니다. 이름이 비슷해 보이지만 감지하는 대상이 다르고, 만료됐을 때 일어나는 일도 다릅니다.

컨슈머는 `poll()`을 호출할 때마다 `max.poll.records`(기본 500) 개수만큼 레코드를 받아 애플리케이션에 넘깁니다. 애플리케이션이 그 배치를 처리하는 동안, KIP-62부터는 별도의 백그라운드 하트비트 스레드가 `heartbeat.interval.ms`마다 코디네이터에 하트비트를 보내 `session.timeout.ms`를 갱신합니다. 그래서 처리 중에도 프로세스가 살아 있다면 세션은 끊기지 않습니다. 대신 클라이언트는 `poll()` 호출 간격 자체를 `max.poll.interval.ms`로 제한합니다.

**표 1.1 세 타임아웃 비교**

| 설정 | 기본값 | 감지 대상 | 만료 시 동작 |
|---|---|---|---|
| `heartbeat.interval.ms` | 3000ms | 감지 대상이 아니라 클라이언트가 코디네이터로 보내는 하트비트 주기 | 클래식 프로토콜에서 다음 하트비트 전송 |
| `session.timeout.ms` | 45000ms | 프로세스 다운, 네트워크 단절처럼 하트비트 자체가 끊긴 상태 | 코디네이터가 멤버를 그룹에서 제거하고 리밸런스 시작 |
| `max.poll.interval.ms` | 300000ms (5분) | 프로세스는 살아 있으나 `poll()` 호출이 오래 지연되는 상태(livelock) | 클라이언트가 하트비트를 멈추고 `LeaveGroup`을 보내 리밸런스 유발. 클래식 프로토콜에서는 리밸런스 타임아웃으로도 사용 |

`session.timeout.ms`는 **프로세스 다운과 네트워크 단절**을, `max.poll.interval.ms`는 **살아 있지만 진행이 느린 컨슈머**를 잡아냅니다.

`session.timeout.ms`의 기본값 45000ms는 KIP-735로 10초에서 45초로 올라간 값입니다. 브로커는 `group.min.session.timeout.ms`(6000ms)와 `group.max.session.timeout.ms`(1800000ms) 범위 밖의 값을 받지 않습니다. `heartbeat.interval.ms`는 `session.timeout.ms`보다 작아야 하며, 문서는 보통 그 값의 3분의 1을 넘지 않게 두라고 권합니다.

Kafka 4.x에서 `group.protocol`을 `consumer`로 바꾸면(KIP-848, 서버 측 할당 프로토콜) 클라이언트의 `session.timeout.ms`와 `heartbeat.interval.ms` 설정은 지원되지 않고, 브로커 설정 `group.consumer.session.timeout.ms`(45000ms)와 `group.consumer.heartbeat.interval.ms`(5000ms)가 그 역할을 맡습니다. 다만 `group.protocol`의 기본값은 여전히 `classic`입니다.

> `session.timeout.ms`는 "프로세스가 죽었는가"를 보고, `max.poll.interval.ms`는 "살아 있더라도 일이 진행되고 있는가"를 봅니다. 전자는 코디네이터가, 후자는 클라이언트의 하트비트 스레드가 판정합니다.

### 1.2 KIP-62가 처리 시간을 멤버십에서 떼어냈다

KIP-62 이전(0.10.1.0 미만)에는 하트비트도 `poll()` 스레드에서 보냈습니다. 그래서 한 배치를 처리하는 시간이 `session.timeout.ms`를 넘으면 컨슈머가 그룹에서 제거됐고, 처리 중이던 레코드의 오프셋 커밋이 실패해 리밸런스 뒤에 같은 메시지를 다시 처리해야 했습니다. KIP-62는 이 문제의 원인을 "세션 타임아웃 하나가 실패 감지, 배치 처리 최대 시간, 리밸런스 완료 최대 시간이라는 세 가지 역할을 겸하는 것"으로 설명합니다.

KIP-62는 세 가지를 분리했습니다. 하트비트를 백그라운드 스레드로 옮기고, `poll()` 호출 간격을 제한하는 `max.poll.interval.ms`(KIP에서는 "process timeout"이라고 부릅니다)를 새로 두었으며, 리밸런스 타임아웃을 JoinGroup 요청에 별도 필드로 넘기게 했습니다. Java 클라이언트는 이 리밸런스 타임아웃 값으로 `max.poll.interval.ms`를 그대로 씁니다.

KafkaConsumer의 Javadoc은 이 설정의 목적을 livelock 감지로 설명합니다. 하트비트를 계속 보내지만 실제로는 진행을 못 하는 컨슈머가 파티션을 무한정 붙잡지 못하게 하려는 장치라는 것입니다. 문서는 `max.poll.interval.ms`보다 드물게 `poll()`을 호출하면 클라이언트가 스스로 그룹에서 나가고, 그 결과 `commitSync()`에서 `CommitFailedException`이 날 수 있다고 적고 있습니다. "그룹의 활성 멤버만 오프셋을 커밋할 수 있다"를 보장하는 안전장치라는 설명도 함께 붙습니다.

> KIP-62 이후로는 하트비트가 끊기지 않아도, `poll()`을 제때 호출하지 않으면 컨슈머는 그룹에서 나갑니다. **처리 시간이 곧 멤버십 유지 시간**입니다.

### 1.3 타임아웃은 하트비트 스레드가 감지한다

클라이언트 소스 `AbstractCoordinator`의 `HeartbeatThread`는 반복문 안에서 `heartbeat.pollTimeoutExpired(now)`를 확인합니다. 참이면 `handlePollTimeoutExpiry()`를 호출해 경고 로그를 남기고, `maybeLeaveGroup(..., "consumer poll timeout has expired.")`로 `LeaveGroup` 요청을 보냅니다.

다음은 그때 남는 로그의 형식입니다. 클래스 이름과 스레드 이름은 실제 이름이고, 클라이언트 ID와 멤버 ID는 설명을 위한 값입니다.

```
[kafka-coordinator-heartbeat-thread | order-consumer] WARN  org.apache.kafka.clients.consumer.internals.AbstractCoordinator - [Consumer clientId=consumer-order-consumer-1, groupId=order-consumer] consumer poll timeout has expired. This means the time between subsequent calls to poll() was longer than the configured max.poll.interval.ms, which typically implies that the poll loop is spending too much time processing messages. You can address this either by increasing max.poll.interval.ms or by reducing the maximum size of batches returned in poll() with max.poll.records.
[kafka-coordinator-heartbeat-thread | order-consumer] INFO  org.apache.kafka.clients.consumer.internals.AbstractCoordinator - [Consumer clientId=consumer-order-consumer-1, groupId=order-consumer] Member consumer-order-consumer-1-6f2c1e3a sending LeaveGroup request to coordinator kafka-2:9092 (id: 2147483645 rack: null) due to consumer poll timeout has expired.
```

이 경고 한 줄이 있으면 원인은 사실상 확정입니다. **`poll()`을 호출한 시각의 간격이 `max.poll.interval.ms`를 넘었다**는 뜻이고, 이때 코디네이터가 세션 만료로 멤버를 쫓아낸 것이 아닙니다.

한 가지 예외가 있습니다. `group.instance.id`를 설정한 정적 멤버는 이 타임아웃에 닿아도 `LeaveGroup`을 보내지 않습니다. Kafka 4.4 문서는 정적 멤버가 이 타임아웃에 도달하면 파티션이 즉시 재할당되지 않고, 컨슈머가 하트비트를 멈춘 뒤 `session.timeout.ms`가 지나야 파티션이 재할당된다고 설명합니다. 프로세스가 정상 종료된 정적 멤버와 같은 동작입니다. 또 클래식 컨슈머에서는 `connections.max.idle.ms`를 `max.poll.interval.ms` 이상으로 두어야 리밸런스가 진행되는 동안 코디네이터 연결이 유휴 연결 정리로 끊기지 않습니다. 기본값은 540000ms(9분)라 5분 기본 설정과는 충돌하지 않습니다.

### 1.4 클래식 프로토콜에서는 리밸런스 타임아웃이기도 하다

`GroupRebalanceConfig`는 컨슈머 프로토콜 타입일 때 `rebalanceTimeoutMs`를 `max.poll.interval.ms`로 채웁니다. 이 값은 JoinGroup 요청에 실려 코디네이터로 갑니다. 코디네이터의 `ClassicGroup.rebalanceTimeoutMs()`는 그룹 안 멤버들의 값 중 최댓값을 고릅니다. 리밸런스가 시작되면 코디네이터는 모든 멤버가 다시 JoinGroup을 보내거나 이 리밸런스 타임아웃이 끝날 때까지 기다리고, 그 시점까지 돌아오지 않은 동적 멤버는 그룹에서 제거합니다.

그래서 `max.poll.interval.ms`를 키우면 부작용이 따라옵니다. 느린 멤버가 `poll()`을 호출할 때까지 그룹 전체의 리밸런스가 그만큼 늦게 끝날 수 있습니다. KafkaConsumer Javadoc도 "이 값을 키우면 컨슈머가 리밸런스에 참여할 때까지 기다려야 하므로 그룹 리밸런스를 지연시킬 수 있다"고 명시합니다. KIP-848의 새 프로토콜도 멤버가 조인할 때 리밸런스 타임아웃으로 클라이언트의 max poll interval 값을 쓰지만, 파티션 회수는 멤버별로 점진적으로 처리해 전체 정지 시간을 줄입니다.

> `max.poll.interval.ms`를 키우면 느린 처리를 기다려 주는 대신, 리밸런스가 그만큼 오래 걸리고 그 사이 그룹의 소비가 멈춥니다. **이 값은 성능 설정이 아니라 안전 한도로 다뤄야 합니다.**

---

## 2. 리밸런스 한 번의 비용

### 2.1 poll() 한 번에 처리해야 하는 레코드 수

`max.poll.records`의 기본값은 500입니다. Kafka 문서는 이 설정이 실제 fetch 동작을 바꾸지는 않는다고 설명합니다. 컨슈머는 fetch 요청으로 받은 레코드를 캐시해 두고, `poll()`을 호출할 때마다 그중 일부를 나눠 돌려줍니다. 즉 `poll()` 간격은 컨슈머가 한 번에 돌려준 레코드를 다 처리하는 시간에 달려 있습니다.

간격에는 처리 시간 말고도 리스너 안의 대기, 에러 핸들러의 백오프, 리밸런스 콜백, `poll(Duration)`의 타임아웃이 모두 포함됩니다. 예를 들어 레코드 하나를 처리하는 데 600ms가 걸리고 `max.poll.records`가 500이면 배치 하나에 300초가 걸립니다. 기본 `max.poll.interval.ms`가 300초이므로 아무 여유도 없는 상태이고, 여기에 재시도 대기나 `idleBetweenPolls` 같은 값이 조금만 더해져도 한도를 넘습니다. Spring Kafka 문서도 `idleBetweenPolls`에 대해 "배치 처리 시간에 이 값을 더한 값이 `max.poll.interval.ms`보다 작아야 한다"고 적고 있습니다. 이 숫자들은 동작을 설명하기 위한 산술 예시입니다.

### 2.2 eager 할당과 cooperative 할당

클래식 프로토콜의 리밸런스는 JoinGroup과 SyncGroup 두 단계로 진행됩니다. 모든 멤버가 자신의 구독 정보를 JoinGroup으로 보내면 코디네이터가 리더를 고르고, 리더가 멤버별 파티션 할당을 계산해 SyncGroup으로 돌려줍니다. 문제는 할당 방식입니다. eager 할당자는 리밸런스가 일어날 때마다 멤버가 가진 모든 파티션을 반납합니다. 반납이 끝나야 새 할당이 시작되므로 그 시간 동안 그룹 전체가 소비를 멈춥니다.

Kafka 4.4 문서 기준 `partition.assignment.strategy`의 기본값은 `RangeAssignor`와 `CooperativeStickyAssignor`의 목록입니다. 문서는 이 목록이 기본적으로 `RangeAssignor`를 쓰고, 목록에서 `RangeAssignor`를 빼는 한 번의 롤링 재기동으로 `CooperativeStickyAssignor`로 올릴 수 있다고 설명합니다. 즉 **별도 설정이 없으면 eager 방식으로 동작합니다.**

KIP-429가 도입한 cooperative 리밸런스는 멤버가 계속 소유할 파티션은 건드리지 않고, 다른 멤버로 옮겨야 하는 파티션만 먼저 반납하게 합니다. 회수된 파티션은 다음 리밸런스에서 새 소유자에게 할당되므로, 파티션이 이동할 때는 리밸런스가 두 번 일어납니다. 이 때문에 cooperative에서는 `onPartitionsRevoked`가 실제로 회수되는 파티션이 있을 때만 호출되고, 아예 호출되지 않을 수도 있습니다. 반면 `onPartitionsAssigned`는 항상 호출됩니다.

**표 2.1 할당 방식과 리밸런스 특성**

| 방식 | 리밸런스 중 소비 | 회수 범위 | 비고 |
|---|---|---|---|
| `RangeAssignor` (기본 목록의 첫 번째, eager) | 그룹 전체가 모든 파티션을 반납할 때까지 중단 | 멤버가 가진 전체 파티션 | 목록에서 빼지 않으면 기본으로 사용됨 |
| `CooperativeStickyAssignor` (KIP-429, 2.4.0) | 소유가 유지되는 파티션은 계속 소비 | 다른 멤버로 이동하는 파티션만 | 이동 시 2차 리밸런스 발생 |
| 정적 멤버십 `group.instance.id` (KIP-345) | 재시작 후 같은 할당을 재사용해 리밸런스 회피 | 없음(세션 타임아웃 안에 복귀한 경우) | 인스턴스마다 고유한 값 필요 |
| consumer 프로토콜 `group.protocol=consumer` (KIP-848, 4.0 GA) | 서버 측 할당자가 멤버별로 점진 갱신 | 이동하는 파티션만 | 기본값은 여전히 classic |

정적 멤버십은 파드 재시작이나 롤링 배포가 만드는 불필요한 리밸런스를 줄여 줍니다. KIP-345는 상태가 무거운 애플리케이션에서 리밸런스마다 파티션이 옮겨 다니며 상태를 다시 채우는 비용이 크다는 점을 동기로 들었습니다. 같은 `group.instance.id`로 복귀하면 코디네이터가 기존 할당을 그대로 돌려줍니다. 다만 `max.poll.interval.ms` 초과 자체를 막아 주지는 않는다는 점이 1.3절의 예외 설명과 이어집니다.

### 2.3 리밸런스 콜백과 커밋도 poll() 스레드에서 돈다

리밸런스가 시작되면 `ConsumerCoordinator.onJoinPrepare`가 그룹에 다시 합류하기 전에 리밸런스 리스너 콜백과 자동 커밋을 처리합니다. 소스는 이 작업에 `rebalanceTimeoutMs`만큼의 타이머를 걸어 두고, 그 안에 끝내지 못하면 커밋을 포기하고 리밸런스에 참여합니다. `onPartitionsRevoked`에서 외부 시스템을 정리하거나 동기 HTTP 호출을 하는 코드가 있다면 그 시간이 그대로 `poll()` 간격과 리밸런스 완료 시간에 더해집니다.

Spring Kafka는 `ContainerProperties`에 `consumerRebalanceListener`를 지정하지 않으면 리밸런스 이벤트를 INFO 레벨로 기록하는 리스너를 기본으로 붙입니다. `ConsumerAwareRebalanceListener`를 쓰면 콜백 안에서 컨슈머 객체에 접근할 수 있습니다. Spring Kafka 3.1.2부터는 컨테이너를 통해 `enforceRebalance`를 호출해 다음 `poll()`에서 강제 리밸런스를 일으킬 수도 있습니다. 다만 이는 이미 진행 중인 리밸런스가 있으면 아무 일도 하지 않으므로, 장애 대응용으로 반복 호출하는 용도로 쓰기에는 맞지 않습니다.

### 2.4 그룹이 비면 첫 리밸런스에는 지연이 더 붙는다

클래식 그룹이 비어 있는 상태에서 첫 리밸런스를 시작하면 코디네이터는 `group.initial.rebalance.delay.ms`(기본 3000ms)만큼 새 멤버가 더 합류하기를 기다립니다. 새 그룹을 만들 때 여러 멤버가 한꺼번에 붙어 리밸런스를 한 번에 끝내도록 하려는 장치입니다. 리밸런싱 폭풍이 그룹을 완전히 비운 뒤 다시 멤버가 붙는 경우, 이 초기 지연까지 더해져 복구가 한 박자 늦어집니다.

---

## 3. 처리 지연이 리밸런싱 폭풍으로 번지는 경로

### 3.1 1단계: 배치 처리 시간이 한도를 넘는다

`max.poll.interval.ms` 초과는 대개 다음 중 하나로 시작합니다.

- 레코드마다 동기 외부 호출(결제 API, HTTP, DB)을 하는데 그 응답이 평소보다 느려졌다.
- 리스너 안에서 예외를 잡고 재시도와 백오프를 직접 돌리거나, 에러 핸들러의 긴 백오프를 그대로 기다린다.
- 한 배치에 무거운 레코드가 몰렸다. `max.poll.records`가 500이라 배치가 클수록 편차도 커진다.
- JVM의 긴 stop-the-world GC 일시정지가 `poll()` 간격에 끼어든다.
- 파티션 수가 늘거나 다른 컨슈머가 빠지면서 한 컨슈머가 맡는 파티션과 배치가 커졌다.

2.1절의 산술 예시처럼 500건을 300초에 처리하던 컨슈머는 이 중 하나만 더해져도 한도를 넘습니다. 그 순간부터 그룹은 정상 상태가 아닙니다.

### 3.2 2단계: poll 타임아웃, LeaveGroup, 리밸런스

한 컨슈머가 `max.poll.interval.ms`를 넘기면 다음 순서로 진행됩니다.

1. 클라이언트의 하트비트 스레드가 `pollTimeoutExpired`를 감지해 1.3절의 경고를 남기고 `LeaveGroup` 요청을 보낸다.
2. 코디네이터는 이 멤버를 그룹에서 제거하고 그룹을 `PreparingRebalance` 상태로 옮긴다. 남은 멤버들의 다음 하트비트에는 `REBALANCE_IN_PROGRESS`가 돌아간다.
3. 남은 멤버들은 다음 `poll()`을 호출할 때 비로소 JoinGroup으로 리밸런스에 참여한다. eager 할당자라면 이 시점에 가진 파티션을 모두 반납한다.
4. 코디네이터는 모든 멤버가 JoinGroup을 보내거나 리밸런스 타임아웃(`max.poll.interval.ms`의 최댓값)에 도달하면 join 단계를 마치고, 그때까지 돌아오지 않은 동적 멤버를 제거한다.
5. 새 세대로 할당이 확정되고, 남은 멤버들이 파티션을 나눠 맡는다.

다음은 코디네이터 로그에 남는 줄의 형식입니다. 3.2절 1번에서 5번까지의 흐름이 순서대로 드러납니다. 멤버 ID와 세대 번호, 그룹 이름은 예시입니다.

```
[GroupId order-consumer] Member consumer-order-consumer-1-6f2c1e3a has left group through explicit `LeaveGroup` request; client reason: consumer poll timeout has expired.
[GroupId order-consumer] Preparing to rebalance the group in state STABLE with old generation 42 (reason: explicit `LeaveGroup` request for (consumer-order-consumer-1-6f2c1e3a) members.).
[GroupId order-consumer] Removed dynamic members who haven't joined: [consumer-order-consumer-1-6f2c1e3a]
[GroupId order-consumer] Stabilized group generation 43 with 2 members.
```

여기서 `reason` 값이 중요한 단서입니다. 새 멤버가 들어왔다는 이유라면 `Adding new member ...`, 배포로 멤버가 빠졌다면 `explicit LeaveGroup request ...`가 찍힙니다. 반면 **`client reason: consumer poll timeout has expired.`가 그대로 보인다면, 그 리밸런스의 방아쇠는 멤버 변동이 아니라 처리 지연입니다.**

### 3.3 3단계: 커밋 실패와 중복 처리

그룹에서 밀려난 컨슈머는 그 사실을 모른 채 하던 처리를 마칩니다. 그리고 오프셋을 커밋하려 할 때 실패를 만납니다. 클라이언트 코드에는 상황별로 다른 `CommitFailedException` 메시지가 있습니다.

```
Commit cannot be completed since the group has already rebalanced and assigned the partitions to another member. This means that the time between subsequent calls to poll() was longer than the configured max.poll.interval.ms, which typically implies that the poll loop is spending too much time message processing. You can address this either by increasing max.poll.interval.ms or by reducing the maximum size of batches returned in poll() with max.poll.records.

Offset commit cannot be completed since the consumer is not part of an active group for auto partition assignment; it is likely that the consumer was kicked out of the group.

Offset commit cannot be completed since the consumer is undergoing a rebalance for auto partition assignment. You can try completing the rebalance by calling poll() and then retry the operation.
```

첫 번째는 기본 `CommitFailedException` 메시지이고, 두 번째는 이미 그룹에서 쫓겨난 멤버가 커밋할 때, 세 번째는 리밸런스 중 커밋할 때 나오는 `RebalanceInProgressException` 메시지입니다. 세 번째는 `poll()`로 리밸런스를 끝낸 뒤 다시 시도할 수 있지만, 첫 번째와 두 번째는 같은 파티션이 이미 다른 멤버에게 갔을 수 있어 재시도가 통하지 않습니다.

**결과는 중복 처리입니다.** 처리한 레코드의 오프셋이 커밋되지 않았으므로 새 소유자는 마지막으로 커밋된 오프셋부터 다시 읽습니다. 컨슈머의 전달 보장이 최소 한 번(at-least-once)인 구조에서는 정상 동작이지만, 리스너의 부수 효과가 멱등하지 않으면 주문이 두 번 결제되는 식의 사고가 됩니다. KafkaConsumer Javadoc이 "이 안전장치는 그룹의 활성 멤버만 오프셋을 커밋할 수 있다는 것을 보장한다"고 설명하는 부분이 바로 이 지점입니다.

### 3.4 4단계: 남은 멤버로 부하가 몰려 연쇄 타임아웃

한 번의 제거가 끝이 아닐 수 있습니다. 컨슈머 세 대가 파티션 12개를 4개씩 나눠 맡고, 파티션 4개를 처리하는 데 약 4분이 걸리는 상태를 가정해 봅시다. 기본 한도 5분에는 여유가 있습니다. 한 대가 쫓겨나면 남은 두 대가 6개씩 맡습니다. 같은 처리 속도라면 6분이 되어 5분을 넘습니다. **이제 남은 두 대도 연달아 쫓겨나고, 그룹은 비어 버립니다.**

리밸런스 자체도 이 악순환을 키웁니다. 리밸런스가 도는 동안에는 `poll()` 안에서 JoinGroup과 SyncGroup을 기다리고, eager 할당자는 파티션을 반납하고 다시 받으며, 커밋과 상태 초기화도 다시 해야 합니다. 한도에 근접해 있던 컨슈머에게 이 추가 시간은 정확히 한도를 넘기는 마지막 몫이 됩니다. cooperative 할당자는 이동하는 파티션이 있을 때 두 번 리밸런스를 하므로, 한 번의 변경으로 poll 간격이 두 번 늘어날 수 있습니다.

**표 3.1 리밸런싱 폭풍을 키우는 요인**

| 요인 | 메커니즘 | 완화 방향 |
|---|---|---|
| 큰 배치(`max.poll.records` 500) | 처리 시간이 배치 크기에 비례해 poll 간격이 길어짐 | 한도 안에 확실히 들어오도록 배치 크기 축소 |
| 처리 시간 편차 | 한 대가 빠지면 남은 멤버의 파티션과 배치가 커져 한도를 넘음 | 파티션 수와 인스턴스 수, 처리량 구조 재점검 |
| eager 할당 | 리밸런스마다 전 멤버가 반납하고 소비를 멈춤 | `CooperativeStickyAssignor`로 전환 |
| 빈번한 재시작과 배포 | 재기동마다 새 멤버 합류로 리밸런스 발생 | `group.instance.id` 정적 멤버십 |
| 리스너 안의 긴 백오프 | poll 스레드가 그 시간만큼 `poll()`을 못 호출 | `ContainerPausingBackOffHandler` 또는 비동기 처리 |
| 동적 스케일링 | 멤버 증감 자체가 리밸런스를 유발 | 스케일링 시점과 한도 여유를 함께 관리 |

### 3.5 리밸런스 폭풍인지 어떻게 아는가

정상적인 리밸런스는 배포, 스케일링, 토픽 변경처럼 멤버나 구독이 바뀔 때 한 번 일어나고 끝납니다. 폭풍은 그렇지 않습니다. 멤버 구성이 그대로인데도 같은 그룹에서 리밸런스가 짧은 간격으로 반복되고, 매번 `CommitFailedException`과 재처리, 컨슈머 랙의 톱니바퀴 같은 상승이 따라붙습니다. 코디네이터 로그에서는 같은 그룹에 대해 `Preparing to rebalance`와 `Stabilized group generation`이 번갈아 찍히고, 심하면 `Group with generation N is now empty.`까지 나옵니다.

> 같은 그룹의 리밸런스가 반복되고 `rebalance-latency-max`가 `max.poll.interval.ms`에 가깝다면, 원인은 새 멤버나 배포가 아니라 `poll()` 사이에 끼어든 처리 시간입니다.

---

## 4. 로그와 지표로 원인 좁히기

### 4.1 클라이언트 로그의 결정적 단서

**표 4.1 클라이언트 로그 메시지와 의미**

| 로그 메시지 | 의미 |
|---|---|
| `consumer poll timeout has expired...` (WARN, `AbstractCoordinator`) | `poll()` 호출 간격이 `max.poll.interval.ms`를 넘어 하트비트 스레드가 클라이언트를 그룹에서 이탈시킴 |
| `Member ... sending LeaveGroup request to coordinator ... due to consumer poll timeout has expired.` (INFO) | 위 타임아웃으로 클라이언트가 보낸 `LeaveGroup` 요청 |
| `Commit cannot be completed since the group has already rebalanced and assigned the partitions to another member...` (`CommitFailedException`) | 리밸런스가 끝난 뒤 옛 멤버가 커밋 시도 |
| `Offset commit cannot be completed since the consumer is not part of an active group for auto partition assignment...` (`CommitFailedException`) | 이미 그룹에서 쫓겨난 멤버가 커밋 시도 |
| `Offset commit cannot be completed since the consumer is undergoing a rebalance...` (`RebalanceInProgressException`) | 리밸런스 도중 커밋 시도. `poll()`로 리밸런스를 끝낸 뒤 재시도 가능 |

첫 줄이 있고 없고가 진단의 출발점입니다. **있다면 3장의 처리 지연 경로를 보고, 없는데도 멤버가 빠졌다면 프로세스 정지나 네트워크, 세션 타임아웃 쪽을 봐야 합니다.**

### 4.2 코디네이터 로그

브로커의 그룹 코디네이터 로그는 리밸런스가 왜 시작됐는지를 `reason` 필드에 남깁니다.

**표 4.2 코디네이터 로그 메시지와 의미**

| 로그 메시지 | 의미 |
|---|---|
| `Preparing to rebalance the group in state STABLE with old generation N (reason: ...)` | 리밸런스 시작. 괄호 안 `reason`이 방아쇠 |
| `Member ... has left group through explicit LeaveGroup request; client reason: consumer poll timeout has expired.` | 클라이언트가 poll 타임아웃으로 자진 이탈 |
| `Member ... has failed, removing it from the group.` | 하트비트가 끊겨 세션 타임아웃으로 제거 |
| `Removed dynamic members who haven't joined: [...]` | 리밸런스 join 단계가 끝날 때까지 돌아오지 못한 동적 멤버 정리 |
| `Stabilized group generation N with M members.` | 리밸런스 완료 |
| `Group with generation N is now empty.` | 그룹에 남은 멤버가 없음 |

`reason`이 `Adding new member ...`이면 새 컨슈머 합류, `explicit LeaveGroup request`이면 멤버 이탈, `client reason: consumer poll timeout has expired.`이면 처리 지연이 원인입니다. 로그가 많을 때는 이 세 값만 세어 봐도 방향이 잡힙니다.

### 4.3 그룹 상태와 멤버 할당 확인

운영 중에는 `kafka-consumer-groups.sh`로 그룹 상태와 멤버별 파티션 수를 바로 볼 수 있습니다. `--state`는 할당 전략과 그룹 상태를, `--members`는 활성 멤버와 멤버별 파티션 수를 보여 줍니다.

```bash
# 그룹 상태와 할당 전략 확인 (Stable, PreparingRebalance 등)
bin/kafka-consumer-groups.sh --bootstrap-server kafka-1:9092 --describe --group order-consumer --state

# 활성 멤버와 멤버별 파티션 수 확인
bin/kafka-consumer-groups.sh --bootstrap-server kafka-1:9092 --describe --group order-consumer --members

# 파티션별 현재 오프셋과 랙 확인
bin/kafka-consumer-groups.sh --bootstrap-server kafka-1:9092 --describe --group order-consumer --offsets
```

출력은 다음 같은 형태입니다. 값은 예시입니다.

```
COORDINATOR (ID)          ASSIGNMENT-STRATEGY  STATE   #MEMBERS
kafka-1:9092 (0)          range                Stable  3

CONSUMER-ID                            HOST        CLIENT-ID   #PARTITIONS
consumer-order-1-6f2c1e3a              /10.0.1.11  order-1     4
consumer-order-2-8b19d7c4              /10.0.1.12  order-2     4
consumer-order-3-1c55a9e0              /10.0.1.13  order-3     4
```

상태가 `Stable`과 `PreparingRebalance`를 오가고, 멤버별 파티션 수가 4개에서 6개로 바뀌는 식이라면 3.4절의 연쇄 타임아웃을 의심할 수 있습니다. `ASSIGNMENT-STRATEGY`가 `range`로 보이면 eager 할당자로 동작 중이라는 뜻입니다.

### 4.4 지표와 조기 경보

컨슈머 클라이언트는 JMX의 `kafka.consumer:type=consumer-coordinator-metrics,client-id=...` 아래에 리밸런스 지표를 노출합니다. Kafka 4.4 Monitoring 문서에 정의된 이름은 다음과 같습니다.

**표 4.3 리밸런스 관련 지표**

| 지표 | 의미 | 볼 때 주의할 조건 |
|---|---|---|
| `rebalance-total` | 컨슈머가 참여한 전체 리밸런스 횟수 | 서비스 요청량이 일정한데도 계속 증가 |
| `rebalance-rate-per-hour` | 시간당 리밸런스 참여 횟수 | 배포나 스케일링이 없는데도 0이 아님 |
| `rebalance-latency-avg`, `rebalance-latency-max` | 리밸런스에 걸린 평균, 최대 시간 | 최댓값이 `max.poll.interval.ms`에 근접 |
| `rebalance-latency-total` | 지금까지 리밸런스에 쓴 전체 시간 | 누적 소비 중단 시간 추정 |
| `failed-rebalance-total` | 실패한 리밸런스 횟수 | 0이 아니면 리밸런스가 정상 종료되지 않음 |
| `last-rebalance-seconds-ago` | 마지막 리밸런스 이후 지난 초 | 0에 가깝게 반복해서 줄어듦 |

랙은 같은 클라이언트의 `kafka.consumer:type=consumer-fetch-manager-metrics` 아래 `records-lag-max`(컨슈머가 프로듀서보다 뒤처진 레코드 수의 최댓값)로 봅니다. 브로커의 그룹 코디네이터에는 클래식 그룹의 완료된 리밸런스 비율과 횟수(`group-completed-rebalance-rate`, `group-completed-rebalance-count`), consumer 프로토콜 그룹의 리밸런스 비율과 횟수(`consumer-group-rebalance-rate`, `consumer-group-rebalance-count`)가 있습니다.

Spring Kafka를 쓰면 `max.poll.interval.ms`(기본 5분)에 닿기 훨씬 전에 이상을 잡을 수 있습니다. `ContainerProperties`의 `noPollThreshold`(기본 3.0)와 `pollTimeout`(기본 5000ms)을 곱한 시간, 즉 15초 동안 `poll`이 응답하지 않으면 **`NonResponsiveConsumerEvent`**를 발행하고, `monitorInterval`(기본 30초)마다 다시 확인합니다. 이 이벤트를 받아 경보를 걸어 두면 폭풍이 시작되기 전에 느린 컨슈머를 찾을 수 있습니다.

```java
@Component
public class ConsumerHealthLogger {

    private static final Logger log = LoggerFactory.getLogger(ConsumerHealthLogger.class);

    @EventListener
    public void onNonResponsive(NonResponsiveConsumerEvent event) {
        log.warn("consumer poll 응답 지연: listenerId={}, timeSinceLastPoll={}ms, partitions={}",
                event.getListenerId(), event.getTimeSinceLastPoll(), event.getTopicPartitions());
    }
}
```

### 4.5 증상 조합으로 원인 구분하기

**표 4.4 증상과 의심 원인**

| 관찰한 것 | 의심 원인 | 다음 확인 |
|---|---|---|
| `consumer poll timeout has expired` WARN 있음 | 배치 처리 시간이 `max.poll.interval.ms` 초과 | `max.poll.records`, 리스너 처리 시간, 외부 호출 지연 |
| 위 WARN 없이 멤버가 제거됨 | 프로세스 정지, 네트워크 단절, 세션 타임아웃 | 파드 재시작, GC 정지, 네트워크 상태 |
| `Preparing to rebalance`의 `reason`이 새 멤버 합류 | 배포나 스케일링에 의한 정상 리밸런스 | 배포 이력, 오토스케일 설정 |
| 리밸런스는 반복되는데 멤버 변화가 없음 | 한도에 근접한 컨슈머가 리밸런스 비용으로 한도를 넘음 | `rebalance-latency-max`, 파티션당 처리 시간 |
| `CommitFailedException`만 보임 | 이미 지나간 리밸런스의 뒷정리 | 그 직전의 poll 타임아웃 로그 |

---

## 5. Spring Kafka와 Spring Boot에서의 대응

### 5.1 Spring Boot 설정으로 한도와 배치를 조정한다

Spring Boot는 `spring.kafka.consumer.*`와 `spring.kafka.listener.*`로 컨슈머와 컨테이너의 주요 값을 직접 노출합니다. `max-poll-interval`(Duration), `max-poll-records`, `heartbeat-interval`, `enable-auto-commit`, `group-id`가 대표적이고, 전용 키가 없는 `session.timeout.ms`나 `partition.assignment.strategy`, `group.instance.id`는 `spring.kafka.consumer.properties.*`로 넘깁니다.

```yaml
spring:
  kafka:
    bootstrap-servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
    consumer:
      group-id: order-consumer
      auto-offset-reset: earliest
      enable-auto-commit: false
      max-poll-records: 200
      max-poll-interval: 5m
      heartbeat-interval: 3s
      properties:
        session.timeout.ms: 45000
        partition.assignment.strategy: org.apache.kafka.clients.consumer.CooperativeStickyAssignor
        group.instance.id: ${HOSTNAME}
    listener:
      ack-mode: RECORD
      concurrency: 3
      poll-timeout: 5s
      no-poll-threshold: 3.0
      monitor-interval: 30s
```

여기서 주의할 점은 **`max-poll-interval`을 키우는 것을 첫 번째 해법으로 삼지 않는 것**입니다. 1.4절에서 봤듯이 이 값을 키우면 느린 멤버 때문에 그룹 리밸런스가 멈춰 있는 시간도 길어집니다. 먼저 5.2절의 배치 크기와 5.3절의 커밋 시점으로 `poll()` 간격을 한도 안에 넣고, 그래도 부득이하면 부작용을 감수하고 올리는 순서가 맞습니다.

### 5.2 배치 크기(max.poll.records)를 줄인다

`max.poll.records`를 줄이면 **`poll()` 한 번이 돌려주는 레코드가 줄고, 처리 시간에 비례해 `poll()` 간격이 짧아집니다.** Spring Kafka에서 배치 크기는 소비자 설정이므로 `spring.kafka.consumer.max-poll-records` 또는 `ConsumerConfig.MAX_POLL_RECORDS_CONFIG`로 정합니다. 대신 `poll()` 호출과 커밋이 더 자주 일어나므로, 처리 시간 편차가 큰 컨슈머에서는 한 배치의 최악 처리 시간이 `max.poll.interval.ms`의 절반을 넘지 않도록 잡는 식으로 여유를 두는 것이 안전합니다. 이 기준은 공식 권고 수치가 아니라 현장에서 쓰기 좋은 실무 기준입니다.

```properties
# 처리 시간 편차가 큰 컨슈머를 위한 설정 예시
max.poll.records=50
max.poll.interval.ms=300000
enable.auto.commit=false
```

Kafka 문서에서 `max.poll.records`는 "`poll()` 한 번에 돌려주는 레코드 수의 최대치"이고, 실제 fetch 동작에는 영향을 주지 않습니다. `fetch.max.bytes`나 `max.partition.fetch.bytes`(기본 1MiB)를 줄여도 `poll()`이 돌려주는 레코드 수 자체는 `max.poll.records`가 정한다는 점을 구분해야 합니다.

### 5.3 커밋 시점을 앞당긴다: AckMode와 수동 커밋

Spring Kafka 컨테이너의 기본 `AckMode`는 `BATCH`입니다. `enable.auto.commit`은 2.3부터 별도로 명시하지 않으면 프레임워크가 false로 맞춥니다. `BATCH`는 `poll()`이 돌려준 레코드 전체를 처리한 뒤에야 오프셋을 커밋하므로, 배치 하나가 한도를 넘기면 커밋도 통째로 날아가 재처리 범위가 배치 전체가 됩니다.

**표 5.1 Spring Kafka AckMode별 커밋 시점**

| AckMode | 커밋 시점 |
|---|---|
| `RECORD` | 리스너가 레코드 하나를 처리하고 돌아올 때마다 |
| `BATCH` (기본값) | `poll()`이 돌려준 레코드 전체를 처리한 뒤 |
| `TIME` | 배치 처리를 마치고 마지막 커밋 이후 `ackTime`이 지났을 때 |
| `COUNT` | 배치 처리를 마치고 `ackCount`만큼 받았을 때 |
| `COUNT_TIME` | `TIME`과 `COUNT` 중 하나라도 참이면 |
| `MANUAL` | 리스너가 `Acknowledgment.acknowledge()`를 호출하면, 이후 `BATCH`와 같은 의미로 처리 |
| `MANUAL_IMMEDIATE` | 리스너가 `acknowledge()`를 호출한 즉시 커밋 |

**긴 배치를 처리하면서 중복 처리 범위를 줄이려면 `RECORD`나 `MANUAL_IMMEDIATE`가 낫습니다.** 다음은 배치 리스너(`setBatchListener(true)`)로 받은 레코드를 하나씩 처리하면서 `acknowledge(int index)`(Spring Kafka 3.0.10부터)로 그 레코드까지의 오프셋을 즉시 커밋하는 예시입니다. `MANUAL_IMMEDIATE`에서는 `acknowledge(i)` 호출 시점에 커밋이 나가므로, 예외가 난 레코드 이후의 오프셋은 커밋되지 않습니다.

```java
@Configuration
public class OrderConsumerConfig {

    @Bean
    public ConsumerFactory<String, String> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka-1:9092");
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "order-consumer");
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);
        props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, 200);
        props.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG, 300_000);
        props.put(ConsumerConfig.SESSION_TIMEOUT_MS_CONFIG, 45_000);
        props.put(ConsumerConfig.HEARTBEAT_INTERVAL_MS_CONFIG, 3_000);
        props.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
                List.of(CooperativeStickyAssignor.class));
        return new DefaultKafkaConsumerFactory<>(props);
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, String> kafkaListenerContainerFactory(
            ConsumerFactory<String, String> consumerFactory) {
        ConcurrentKafkaListenerContainerFactory<String, String> factory =
                new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory);
        factory.setConcurrency(3);
        factory.setBatchListener(true);
        factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL_IMMEDIATE);
        return factory;
    }
}

@Component
public class OrderListener {

    @KafkaListener(id = "order-listener", topics = "orders")
    public void listen(List<ConsumerRecord<String, String>> records, Acknowledgment ack) {
        for (int i = 0; i < records.size(); i++) {
            process(records.get(i));
            ack.acknowledge(i);
        }
    }
}
```

### 5.4 긴 백오프와 재시도가 poll 스레드를 붙잡지 않게

`DefaultErrorHandler`의 기본 백오프 처리기는 대기 시간 동안 리스너 스레드를 그대로 멈춥니다. 재시도를 여러 번 하거나 최대 대기 시간이 길면, 그 대기 시간이 전부 `poll()` 간격에 얹혀 `max.poll.interval.ms`를 넘기기 쉽습니다. Spring Kafka 문서는 이 경우를 위해 2.9부터 **`ContainerPausingBackOffHandler`**를 제공합니다. 백오프 시간 동안 컨테이너를 일시정지하고 그 사이에도 계속 `poll()`을 호출해 리밸런스를 피하는 방식이고, 문서는 "지연이 `max.poll.interval.ms`보다 길 때 유용하다"고 설명합니다. 실제 백오프 시간은 컨테이너의 `pollTimeout` 설정에 영향을 받습니다.

```java
@Bean
public DefaultErrorHandler errorHandler(DeadLetterPublishingRecoverer recoverer,
                                        KafkaListenerEndpointRegistry registry,
                                        TaskScheduler scheduler) {
    ExponentialBackOff backOff = new ExponentialBackOff(1000L, 2.0);
    backOff.setMaxElapsedTime(120_000L);
    BackOffHandler backOffHandler = new ContainerPausingBackOffHandler(
            new ListenerContainerPauseService(registry, scheduler));
    return new DefaultErrorHandler(recoverer, backOff, backOffHandler);
}
```

배치 리스너가 `BatchListenerFailedException`이 아닌 예외를 던지면 `DefaultErrorHandler`는 메모리 안의 배치를 다시 시도합니다. 이 경로에서는 문서가 "긴 재시도 중 리밸런스를 피하기 위해 에러 핸들러가 컨슈머를 일시정지하고, 백오프로 잠들기 전에 매번 `poll()`을 호출한 뒤 리스너를 다시 호출한다"고 설명합니다. 배치 리스너를 쓴다면 이 동작을 전제로 대기 시간을 설계해야 합니다.

### 5.5 처리 자체를 poll 스레드 밖으로 옮긴다

KafkaConsumer Javadoc은 처리 시간이 예측하기 어려운 경우의 권장 방법을 직접 적어 두었습니다. **처리를 다른 스레드로 옮겨 컨슈머가 계속 `poll()`을 호출하게 하고**, 자동 커밋을 끈 뒤 처리한 레코드의 오프셋만 수동으로 커밋하고, 처리하는 동안 새 레코드가 들어오지 않도록 파티션을 `pause()`하는 것입니다.

Spring Kafka에는 같은 목적의 기능이 있습니다. 2.1.3부터 리스너 컨테이너에 `pause()`와 `resume()`이 있어, 컨테이너가 일시정지된 동안에도 `poll()`은 계속 호출해 그룹 리밸런스를 피합니다. 일시정지 중에는 레코드를 가져오지 않으며, `pollTimeoutWhilePaused`(기본 100ms)로 poll 타임아웃을 짧게 잡습니다. 2.7부터는 파티션 단위로 `pausePartition()`과 `resumePartition()`을 쓸 수 있습니다. 처리량 자체를 늘려야 한다면 `concurrency`로 컨슈머 스레드 수를 늘리고, 토픽 파티션 수가 컨슈머 수 이상인지 확인하는 것이 기본입니다.

### 5.6 정적 멤버십과 cooperative 할당, 그리고 리밸런스 확인

정적 멤버십은 `group.instance.id`를 컨슈머마다 고유하게 설정하면 켜집니다. 파드 재시작이나 롤링 배포가 잦은 환경에서 리밸런스 횟수를 줄이는 데 효과가 있습니다. KIP-345는 같은 ID의 인스턴스가 동시에 둘 있으면 `FENCED_INSTANCE_ID`로 거절하므로, 호스트 이름이나 파드 이름처럼 인스턴스마다 유일한 값을 써야 합니다.

cooperative 할당은 `partition.assignment.strategy`에서 `RangeAssignor`를 빼고 `CooperativeStickyAssignor`만 남겨야 실제로 쓰입니다. 기본 목록을 그대로 두면 `RangeAssignor`가 먼저 선택됩니다. 설정을 바꿀 때는 롤링 재기동으로 멤버를 하나씩 옮기는 방법이 Kafka 문서에 안내되어 있습니다.

Spring Kafka는 리밸런스가 일어날 때 `ConsumerRebalanceListener`로 알려 줍니다. 기본 로깅 리스너가 INFO 레벨로 남기므로, 어떤 파티션이 어느 멤버로 이동하는지 로그에서 바로 확인할 수 있습니다.

---

## 6. 정리

- **`max.poll.interval.ms`(기본 300000ms)는 `poll()` 호출 간격의 상한입니다.** `session.timeout.ms`(기본 45000ms)가 하트비트가 끊긴 프로세스를 감지하는 것과 달리, 이 값은 살아 있지만 진행이 느린 컨슈머를 그룹에서 내보냅니다.
- 초과되면 클라이언트의 하트비트 스레드가 `consumer poll timeout has expired`를 남기고 `LeaveGroup`을 보내며, 코디네이터가 리밸런스를 시작합니다. 클래식 프로토콜에서는 같은 값이 리밸런스 타임아웃으로도 쓰여 느린 멤버가 그룹 전체의 리밸런스를 늦춥니다.
- 한 대가 빠지면 남은 멤버의 파티션과 배치가 커지고, 리밸런스 부하까지 겹쳐 남은 멤버도 한도를 넘습니다. **커밋은 실패하고 오프셋이 남지 않아 같은 메시지가 다시 처리됩니다.**
- 진단은 클라이언트의 `consumer poll timeout has expired` 경고, 코디네이터의 `reason` 필드, `rebalance-latency-max`와 `rebalance-total`, Spring Kafka의 `NonResponsiveConsumerEvent`로 합니다. 로그의 `reason`이 새 멤버 합류인지 poll 타임아웃인지 가르는 것이 첫 단계입니다.
- 대응은 `max.poll.interval.ms`를 키우기 전에 배치 크기(`max.poll.records`)를 줄이고, 커밋 시점(`RECORD`, `MANUAL_IMMEDIATE`)을 앞당기고, 긴 백오프는 `ContainerPausingBackOffHandler`나 비동기 처리로 poll 스레드 밖으로 빼는 순서가 맞습니다. cooperative 할당과 정적 멤버십은 리밸런스의 횟수와 범위를 줄여 줍니다.

> 진단 순서를 한 줄로 줄이면 이렇습니다. 클라이언트 로그에서 poll 타임아웃 경고를 찾고, 코디네이터 로그의 `reason`으로 방아쇠를 확인한 뒤, 배치 처리 시간을 `max.poll.interval.ms` 안으로 줄입니다. 한도 상향은 마지막 수단입니다.

### 참고 문서

- Apache Kafka 4.4 Documentation, Consumer Configs (`max.poll.interval.ms`, `session.timeout.ms`, `heartbeat.interval.ms`, `max.poll.records`, `partition.assignment.strategy`, `group.instance.id`, `group.protocol`): `https://kafka.apache.org/44/configuration/consumer-configs/`
- Apache Kafka 4.4 Documentation, Broker Configs (`group.initial.rebalance.delay.ms`, `group.min.session.timeout.ms`, `group.max.session.timeout.ms`, `group.consumer.session.timeout.ms`, `group.consumer.heartbeat.interval.ms`): `https://kafka.apache.org/44/configuration/broker-configs/`
- Apache Kafka 4.4 Documentation, Monitoring (consumer-coordinator-metrics, consumer-fetch-manager-metrics, group-coordinator-metrics): `https://kafka.apache.org/44/operations/monitoring/`
- Apache Kafka 4.4 Documentation, Basic Kafka Operations (`kafka-consumer-groups.sh --state`, `--members`, `--offsets`): `https://kafka.apache.org/44/operations/basic-kafka-operations/`
- KIP-62: Allow consumer to send heartbeats from a background thread: `https://cwiki.apache.org/confluence/spaces/KAFKA/pages/63406974/KIP-62+Allow+consumer+to+send+heartbeats+from+a+background+thread`
- KIP-345: Introduce static membership protocol to reduce consumer rebalances: `https://cwiki.apache.org/confluence/spaces/KAFKA/pages/87300241/KIP-345+Introduce+static+membership+protocol+to+reduce+consumer+rebalances`
- KIP-429: Kafka Consumer Incremental Rebalance Protocol: `https://cwiki.apache.org/confluence/display/KAFKA/KIP-429%3A+Kafka+Consumer+Incremental+Rebalance+Protocol`
- KIP-735: Increase default consumer session timeout: `https://cwiki.apache.org/confluence/display/KAFKA/KIP-735%3A+Increase+default+consumer+session+timeout`
- KIP-848: The Next Generation of the Consumer Rebalance Protocol: `https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol`
- Apache Kafka source, `AbstractCoordinator.java` (HeartbeatThread, handlePollTimeoutExpiry, poll timeout 경고): `https://github.com/apache/kafka/blob/trunk/clients/src/main/java/org/apache/kafka/clients/consumer/internals/AbstractCoordinator.java`
- Apache Kafka source, `ConsumerCoordinator.java` (onJoinPrepare 타임아웃, 커밋 실패 예외 메시지): `https://github.com/apache/kafka/blob/trunk/clients/src/main/java/org/apache/kafka/clients/consumer/internals/ConsumerCoordinator.java`
- Apache Kafka source, `GroupRebalanceConfig.java` (rebalanceTimeoutMs = max.poll.interval.ms): `https://github.com/apache/kafka/blob/trunk/clients/src/main/java/org/apache/kafka/clients/GroupRebalanceConfig.java`
- Apache Kafka source, `KafkaConsumer.java` (Detecting Consumer Failures, pause): `https://github.com/apache/kafka/blob/trunk/clients/src/main/java/org/apache/kafka/clients/consumer/KafkaConsumer.java`
- Apache Kafka source, `CommitFailedException.java`: `https://github.com/apache/kafka/blob/trunk/clients/src/main/java/org/apache/kafka/clients/consumer/CommitFailedException.java`
- Apache Kafka source, `GroupMetadataManager.java` (prepareRebalance, 동적 멤버 정리, 하트비트 만료): `https://github.com/apache/kafka/blob/trunk/group-coordinator/src/main/java/org/apache/kafka/coordinator/group/GroupMetadataManager.java`
- Apache Kafka source, `ClassicGroup.java` (rebalanceTimeoutMs 계산): `https://github.com/apache/kafka/blob/trunk/group-coordinator/src/main/java/org/apache/kafka/coordinator/group/classic/ClassicGroup.java`
- Spring for Apache Kafka Reference, Message Listener Containers (Committing Offsets, `idleBetweenPolls`): `https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/message-listener-container.html`
- Spring for Apache Kafka Reference, Container Properties (`noPollThreshold`, `pollTimeout`, `pollTimeoutWhilePaused`, `idleBetweenPolls`): `https://docs.spring.io/spring-kafka/reference/kafka/container-props.html`
- Spring for Apache Kafka Reference, Handling Exceptions (`ContainerPausingBackOffHandler`, `DefaultErrorHandler`, 배치 재시도): `https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html`
- Spring for Apache Kafka Reference, Pausing and Resuming Listener Containers: `https://docs.spring.io/spring-kafka/reference/kafka/pause-resume.html`
- Spring for Apache Kafka Reference, Pausing and Resuming Partitions on Listener Containers: `https://docs.spring.io/spring-kafka/reference/kafka/pause-resume-partitions.html`
- Spring for Apache Kafka Reference, Application Events (`NonResponsiveConsumerEvent`): `https://docs.spring.io/spring-kafka/reference/kafka/events.html`
- Spring for Apache Kafka Reference, Rebalancing Listeners: `https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/rebalance-listeners.html`
- Spring for Apache Kafka Reference, Enforcing Consumer Rebalance: `https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/enforced-rebalance.html`
- Spring Boot Application Properties (`spring.kafka.consumer.*`, `spring.kafka.listener.*`): `https://docs.spring.io/spring-boot/appendix/application-properties/index.html`
- Spring Kafka source, `ContainerPausingBackOffHandler.java`: `https://github.com/spring-projects/spring-kafka/blob/main/spring-kafka/src/main/java/org/springframework/kafka/listener/ContainerPausingBackOffHandler.java`
- Spring Kafka source, `DefaultErrorHandler.java`: `https://github.com/spring-projects/spring-kafka/blob/main/spring-kafka/src/main/java/org/springframework/kafka/listener/DefaultErrorHandler.java`
- Spring Kafka source, `ContainerProperties.java`: `https://github.com/spring-projects/spring-kafka/blob/main/spring-kafka/src/main/java/org/springframework/kafka/listener/ContainerProperties.java`
- 관련 글: 백엔드 심화 OpenTelemetry 분산 추적, Kafka를 건너도 끊기지 않는 Trace Context 전파: `https://find-marshmello.tistory.com/301`
- 관련 글: 백엔드 심화 Transactional Outbox 패턴: `https://find-marshmello.tistory.com/299`
- 관련 글: 백엔드 심화 멱등성 키(Idempotency-Key) API: `https://find-marshmello.tistory.com/300`
- 관련 글: 백엔드 1편 Kafka의 Zero-copy 전송: `https://find-marshmello.tistory.com/291`
