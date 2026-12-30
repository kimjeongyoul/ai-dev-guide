# [백엔드 심화] Transactional Outbox 패턴 — DB 커밋과 Kafka 발행 사이에서 메시지를 잃지 않으려면?

[백엔드 6편]에서 Saga 패턴을 다루며 Transactional Outbox를 한 문단으로 소개했습니다. DB의 같은 트랜잭션 안에 메시지를 함께 저장하고, 별도의 릴레이가 메시지 큐로 전달한다는 내용이었습니다.

원리는 한 문단이면 충분하지만 막상 구현하면 결정할 것이 많습니다. 릴레이가 주문 INSERT를 막아 세우기도 하고, 서버를 두 대로 늘리는 순간 메시지 순서가 뒤집히기도 합니다. 본 아티클에서는 주문 서비스를 예로 들어 Outbox 테이블, 릴레이, Consumer를 차례로 구현하고 각 단계에서 놓치기 쉬운 함정을 분석합니다.

Java와 SQL 예제는 Java 21, Spring Boot 4.2.1, MySQL 8.0.46(InnoDB) 환경에서 실행해 확인했습니다. 5장의 Debezium 예제는 커넥터를 실제로 띄우지 않고 설정만 확인했습니다. `insertOrder`, `rowMapper`, `decreaseStock`처럼 흐름과 무관한 코드는 본문을 생략했습니다.

---

## 1. 이중 쓰기(Dual Write) 문제

주문을 저장하고 이벤트를 발행하는 코드는 보통 이렇게 시작합니다.

```java
@Transactional
public void place(Order order) {
    orderRepository.save(order);
    kafkaTemplate.send("order.events", toJson(order));
}
```

한 메서드 안에 있지만 DB와 Kafka는 서로 다른 시스템입니다. `@Transactional`이 되돌릴 수 있는 것은 DB뿐입니다.

- **유령 이벤트**: Kafka 전송은 끝났는데 그 뒤에 예외가 나면 주문은 롤백됩니다. 존재하지 않는 주문의 이벤트만 남아 재고가 차감됩니다.
- **이벤트 유실**: 순서를 바꿔 커밋 후에 전송하면, 커밋과 전송 사이에 프로세스가 죽었을 때 주문만 남고 이벤트는 사라집니다.

`@TransactionalEventListener(phase = AFTER_COMMIT)`은 유령 이벤트는 막아 주지만 두 번째 문제는 그대로 남습니다. 어느 쪽을 먼저 실행하든 두 시스템 사이의 틈은 사라지지 않습니다.

---

## 2. Outbox 테이블: 보낼 메시지를 먼저 DB에 남긴다

해법은 쓰기를 한 곳으로 모으는 것입니다. 메시지도 행(Row)으로 저장하면 주문과 같은 트랜잭션으로 묶입니다.

```sql
CREATE TABLE outbox_event (
    seq            BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    event_id       CHAR(36)     NOT NULL,
    aggregate_type VARCHAR(50)  NOT NULL,
    aggregate_id   VARCHAR(64)  NOT NULL,
    event_type     VARCHAR(100) NOT NULL,
    payload        JSON         NOT NULL,
    created_at     DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    published_at   DATETIME(6)  NULL,
    UNIQUE KEY uk_event_id (event_id),
    KEY idx_unpublished (published_at, seq)
);
```

- **event_id**: Consumer가 중복을 걸러낼 때 쓰는 식별자입니다.
- **aggregate_id**: Kafka 메시지 키가 됩니다. 같은 주문의 이벤트를 같은 파티션으로 보내 순서를 지킵니다.
- **published_at**: 아직 보내지 않은 행은 NULL입니다.

주문 서비스는 이제 Kafka를 알 필요가 없습니다.

```java
@Transactional
public long place(long productId, int quantity) {
    long orderId = insertOrder(productId, quantity);

    jdbc.update("""
        INSERT INTO outbox_event (event_id, aggregate_type, aggregate_id, event_type, payload)
        VALUES (?, 'order', ?, 'OrderPlaced',
                JSON_OBJECT('orderId', ?, 'productId', ?, 'quantity', ?))
        """,
        UUID.randomUUID().toString(), String.valueOf(orderId),
        orderId, productId, quantity);
    return orderId;
}
```

주문이 롤백되면 메시지도 함께 사라지고, 커밋되면 메시지도 반드시 남습니다. Kafka가 잠시 멈춰 있어도 주문은 정상적으로 받을 수 있습니다.

---

## 3. 폴링 릴레이 구현

릴레이는 보내지 않은 행을 주기적으로 읽어 Kafka로 전송합니다. 스케줄러를 쓰려면 설정 클래스에 `@EnableScheduling`이 필요합니다.

```java
@Scheduled(fixedDelay = 500)
@Transactional(isolation = Isolation.READ_COMMITTED)
public void relay() {
    List<Row> rows = jdbc.query("""
        SELECT seq, event_id, aggregate_type, aggregate_id, event_type, payload
          FROM outbox_event
         WHERE published_at IS NULL
         ORDER BY seq
         LIMIT 100
           FOR UPDATE SKIP LOCKED
        """, rowMapper);

    for (Row row : rows) {
        var record = new ProducerRecord<>(
            row.aggregateType() + ".events", row.aggregateId(), row.payload());
        record.headers()
            .add("event-id", row.eventId().getBytes(StandardCharsets.UTF_8))
            .add("event-type", row.eventType().getBytes(StandardCharsets.UTF_8));

        try {
            kafka.send(record).get(10, TimeUnit.SECONDS);   // 브로커 응답까지 확인한다
        } catch (Exception e) {
            log.warn("outbox 전송 실패, seq={}", row.seq(), e);
            return;   // 뒤 메시지가 앞지르지 않게 멈춘다. 앞서 성공한 행은 커밋된다.
        }
        jdbc.update("UPDATE outbox_event SET published_at = NOW(6) WHERE seq = ?", row.seq());
    }
}
```

`send()`는 비동기이므로 반환된 Future를 확인하지 않고 `published_at`을 채우면 유실이 다시 생깁니다. 또한 Producer의 `delivery.timeout.ms` 기본값은 2분입니다. 위 코드처럼 10초만 기다린다면, 포기한 뒤에 Producer가 뒤늦게 전송에 성공할 수 있습니다. 이 값은 대기 시간보다 짧게 맞추는 편이 안전합니다.

```properties
spring.kafka.producer.properties[delivery.timeout.ms]=8000
spring.kafka.producer.properties[request.timeout.ms]=5000
```

짧은 코드지만 여기에는 세 가지 함정이 숨어 있습니다.

### 3.1 함정 1: 마지막 seq를 기억하는 방식은 메시지를 빠뜨린다

`published_at` 없이 "마지막으로 보낸 seq보다 큰 행"만 읽으면 더 단순해 보입니다. 하지만 AUTO_INCREMENT 번호는 INSERT 시점에 정해지고, 커밋 순서는 이와 다를 수 있습니다.

| 순서 | 트랜잭션 A | 트랜잭션 B | 릴레이 |
|---|---|---|---|
| 1 | INSERT (seq 1) | | |
| 2 | | INSERT (seq 2), 커밋 | |
| 3 | | | seq 2를 전송하고 위치를 2로 저장 |
| 4 | 커밋 | | |
| 5 | | | seq > 2만 조회, seq 1은 영영 전송되지 않음 |

발행 여부를 행마다 표시하면 늦게 커밋된 seq 1도 다음 조회에서 잡힙니다.

### 3.2 함정 2: 기본 격리 수준에서는 릴레이가 주문을 막는다

InnoDB의 기본 격리 수준은 REPEATABLE READ입니다. 이 수준에서 위 조회처럼 인덱스 구간을 `FOR UPDATE`로 읽으면 행뿐 아니라 행 사이의 간격(Gap)까지 잠급니다. `SKIP LOCKED`는 이미 잠긴 행을 건너뛸 뿐, 자신이 간격을 잠그는 것까지 막아 주지는 않습니다.

남은 행이 LIMIT보다 적으면 조회는 `published_at IS NULL` 범위의 끝까지 읽습니다. 새 이벤트가 들어갈 자리가 바로 그곳입니다. 결국 릴레이가 Kafka 응답을 기다리는 동안 주문 트랜잭션의 Outbox INSERT가 함께 대기하고, 길어지면 `Lock wait timeout exceeded`로 실패합니다. 유실을 막으려고 넣은 장치가 주문을 막는 셈입니다.

릴레이 트랜잭션만 READ COMMITTED로 낮추면 간격 잠금이 사라져 INSERT가 바로 통과합니다. 이 격리 수준은 행 기반 바이너리 로그(`binlog_format=ROW`)를 전제로 합니다.

### 3.3 함정 3: 릴레이를 늘리면 순서가 깨진다

`SKIP LOCKED`를 쓰면 릴레이 여러 대가 서로 기다리지 않고 일을 나눠 갖습니다. 문제는 같은 주문의 이벤트도 나뉜다는 점입니다. 1번 릴레이가 '주문 생성'을, 2번 릴레이가 '주문 취소'를 집었다면 취소가 먼저 도착할 수 있습니다. 메시지 키가 같아도 Kafka는 도착한 순서만 지켜 줍니다.

- **순서가 필요 없다면**: 그대로 여러 대를 운영해도 됩니다.
- **순서가 필요하다면**: 릴레이를 한 대만 활성화하거나, `MOD(CRC32(aggregate_id), 4) = 0`처럼 aggregate 기준으로 담당 구역을 나눕니다. 구역마다 동시에 도는 릴레이는 하나여야 합니다. 이때는 `FOR UPDATE SKIP LOCKED`를 빼고 일반 SELECT로 읽습니다. 그대로 두면 옆 릴레이가 조건을 검사하느라 잠깐 잠근 내 구역의 행까지 건너뛰어 순서가 다시 어긋날 수 있습니다.

---

## 4. Consumer의 멱등성: 중복은 반드시 온다

전송에 성공한 직후, `published_at`이 커밋되기 전에 릴레이가 죽으면 다음 실행에서 같은 메시지가 다시 나갑니다. Outbox가 보장하는 것은 '정확히 한 번'이 아니라 '적어도 한 번'입니다.

Kafka Producer의 멱등성 설정(`enable.idempotence`)은 이 중복을 막지 못합니다. 이 기능은 한 Producer 세션 안에서 일어나는 내부 재시도의 중복만 제거하며, 애플리케이션이 다시 보낸 메시지는 새 메시지로 취급합니다. 따라서 마지막 방어선은 Consumer입니다.

```sql
CREATE TABLE processed_event (
    consumer     VARCHAR(50) NOT NULL,
    event_id     CHAR(36)    NOT NULL,
    processed_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    PRIMARY KEY (consumer, event_id)
);
```

```java
@KafkaListener(topics = "order.events", groupId = "stock")
@Transactional
public void on(@Payload String payload, @Header("event-id") String eventId) {
    try {
        jdbc.update("INSERT INTO processed_event (consumer, event_id) VALUES ('stock', ?)", eventId);
    } catch (DuplicateKeyException e) {
        return;   // 이미 처리한 이벤트
    }
    decreaseStock(payload);
}
```

핵심은 처리 기록과 재고 차감을 같은 트랜잭션에 넣는 것입니다. 기록만 먼저 커밋하면 차감에 실패했을 때 재시도가 '이미 처리됨'으로 끝나 버립니다. SELECT로 먼저 확인하는 방식도 두 Consumer가 동시에 통과할 수 있으므로 유니크 제약에 판단을 맡겨야 합니다.

PostgreSQL은 제약 위반이 나면 트랜잭션 전체가 중단 상태가 되므로, 예외를 잡는 대신 `INSERT ... ON CONFLICT DO NOTHING`의 결과 행 수로 판단해야 합니다.

---

## 5. 폴링의 대안: Debezium과 Spring Modulith

폴링은 단순하지만 주기만큼 지연이 생기고, 한 건씩 응답을 기다리므로 처리량에도 한계가 있습니다. Debezium은 테이블을 조회하는 대신 MySQL의 바이너리 로그를 읽어 Kafka로 전달합니다. Outbox Event Router 변환을 쓰면 앞의 테이블을 그대로 연결할 수 있습니다.

```json
{
  "table.include.list": "shop.outbox_event",
  "key.converter": "org.apache.kafka.connect.storage.StringConverter",
  "value.converter": "org.apache.kafka.connect.storage.StringConverter",
  "transforms": "outbox",
  "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
  "transforms.outbox.table.field.event.id": "event_id",
  "transforms.outbox.table.field.event.key": "aggregate_id",
  "transforms.outbox.route.by.field": "aggregate_type",
  "transforms.outbox.route.topic.replacement": "${routedByValue}.events",
  "transforms.outbox.table.fields.additional.placement": "event_id:header:event-id,event_type:header:event-type"
}
```

이 방식에서는 INSERT만 의미가 있습니다. DELETE는 자동으로 걸러지고 UPDATE는 경고를 남기므로 `published_at`을 갱신할 필요가 없습니다. 재시작 과정에서 중복이 생길 수 있다는 점은 같으므로 Consumer의 멱등성은 여전히 필요합니다.

Spring을 쓴다면 Spring Modulith도 후보입니다. 이벤트 발행 기록을 비즈니스 트랜잭션 안에서 저장하고, `@Externalized`를 붙인 이벤트를 Kafka로 내보냅니다. 2.1부터는 Outbox 방식의 외부 발행 모드도 제공합니다.

| 방식 | 장점 | 부담 | 어울리는 상황 |
|---|---|---|---|
| 직접 만든 폴링 | 추가 인프라가 없고 동작이 눈에 보임 | 폴링 지연, 순서와 잠금을 직접 관리 | 이벤트가 많지 않은 서비스 |
| Spring Modulith | 릴레이 코드를 줄일 수 있음 | Spring에 묶임, 버전별 동작 확인 필요 | Spring 단일 스택 |
| Debezium | 테이블 폴링이 없고 지연이 짧음 | Kafka Connect와 바이너리 로그 운영 | 이벤트가 많고 플랫폼 운영이 가능한 조직 |

---

## 6. 운영 체크리스트

- **적체 감시**: 가장 오래된 미발행 행의 나이(`TIMESTAMPDIFF(SECOND, MIN(created_at), NOW())`)를 지표로 두고 알림을 겁니다. 건수보다 지연을 더 직접적으로 보여 줍니다.
- **독이 든 메시지**: 앞의 릴레이는 실패한 행에서 멈추므로, 크기 제한을 넘은 메시지 하나가 전체를 막을 수 있습니다. 시도 횟수를 기록하고 한도를 넘으면 별도 테이블로 옮긴 뒤 알림을 보내야 합니다.
- **테이블 정리**: 발행이 끝난 행은 보관 기간이 지나면 조금씩 나누어 삭제합니다.
- **처리 기록 보관**: `processed_event`는 메시지가 다시 올 수 있는 기간보다 오래 남겨야 합니다. 토픽을 처음부터 다시 읽을 계획이 있다면 토픽 보관 기간이 기준이 됩니다.

---

## 7. 결론: Outbox는 유실을 중복으로 바꾸는 패턴

Outbox는 메시지 문제를 없애지 않습니다. 찾아내기 어려운 '유실'을, 식별자로 걸러낼 수 있는 '중복'으로 바꿔 줍니다. 그래서 Outbox 테이블과 멱등한 Consumer는 늘 한 쌍으로 설계해야 합니다.

처음 도입한다면 릴레이 한 대와 폴링으로 시작하는 구성을 권합니다. 이벤트를 저장하는 쪽의 코드는 그대로 두고, 지연이나 처리량이 실제로 문제가 될 때 릴레이만 Debezium으로 바꿀 수 있습니다.

TransactionalOutbox, 이중쓰기, Kafka, SpringBoot, 멱등성, Debezium, 백엔드설계
