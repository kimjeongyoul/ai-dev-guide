# [백엔드 심화] OpenTelemetry 분산 추적 — Kafka를 건너도 끊기지 않는 Trace Context 전파

HTTP 요청 하나는 게이트웨이에서 주문 서비스까지 한 trace로 이어집니다. 그런데 주문 서비스가 Kafka에 이벤트를 보내는 순간 trace는 거기서 끝나고, 컨슈머가 그 이벤트를 처리한 일은 아무 부모 없는 새 trace로 기록됩니다. 장애가 나면 "주문은 받았는데 재고 차감은 왜 안 됐지?"를 두 개의 남남인 trace를 눈으로 맞춰 보며 추적해야 합니다.

원인은 단순합니다. HTTP는 헤더로 컨텍스트를 나르지만 Kafka는 레코드에 "요청 헤더"가 따로 없고, 프로듀서와 컨슈머는 서로를 모른 채 시간차를 두고 동작합니다. 본 아티클에서는 W3C Trace Context(`traceparent`)를 Kafka 레코드 헤더에 실어 프로듀서와 컨슈머를 잇는 방법, 수동 계측에서의 Producer/Consumer Interceptor, Spring Boot와 Micrometer Tracing·OpenTelemetry Java Agent 연동, 배치 컨슈머에서의 Span Link와 부모-자식 선택, 샘플링·카디널리티 주의사항을 분석합니다.

근거는 W3C Trace Context Recommendation(2021-11-23), OpenTelemetry Messaging/Kafka 의미 규약(semantic conventions), Spring for Apache Kafka의 Micrometer Observation 문서, OpenTelemetry Java 계측 문서입니다. 코드는 Java 21, Spring Boot 3.x, spring-kafka 3.x, OpenTelemetry Java API/SDK 기준의 개념 구현이며, Kafka 브로커에 붙여 직접 실행하거나 성능을 측정해 검증하지 않았습니다. `toJson`, `orderService.handle`처럼 흐름과 무관한 코드는 본문을 생략했습니다.

---

## 1. Kafka 경계에서 trace가 끊기는 이유

### 1.1 HTTP에서는 헤더가 자동으로 따라간다

HTTP 기반 분산 추적은 오래전에 자리를 잡았습니다. 클라이언트나 서버 계측기가 요청 헤더에 `traceparent` 한 줄을 넣고, 다음 서비스는 그 값을 읽어 자기 스팬의 부모로 삼습니다. 개발자가 특별히 한 일은 없습니다. HTTP 클라이언트와 서버 라이브러리를 계측기가 감싸고 있기 때문입니다.

Kafka는 이 구조가 아닙니다. 프로듀서는 레코드를 토픽에 append하고 끝납니다. 컨슈머는 나중에 — 그것도 다른 프로세스, 다른 스레드, 어쩌면 다른 시간대에 — 그 레코드를 꺼냅니다. 요청-응답의 연결이 없으니 "헤더에 실어 보내면 다음 요청이 읽는다"는 전제가 성립하지 않습니다.

### 1.2 Kafka에는 레코드 헤더(Record Headers)가 그 자리다

Kafka 레코드는 키, 값, 타임스탬프와 함께 **헤더**를 가집니다. `org.apache.kafka.common.header.Headers`가 `key`-`value` 쌍의 목록을 들고 있고, 각 값은 바이트 배열입니다. 값(페이로드)을 건드리지 않고 메타데이터를 싣는 용도라서, trace 컨텍스트를 넣기에 정확히 맞는 자리입니다.

OpenTelemetry 계측기는 여기에 W3C Trace Context 헤더를 그대로 넣습니다. 키 이름은 HTTP와 같은 `traceparent`, `tracestate`, 그리고 Baggage를 쓰면 `baggage`입니다. 즉 Kafka에서의 전파는 새 규약이 아니라, HTTP에서 쓰던 W3C 헤더를 "레코드 헤더"라는 다른 운반체에 싣는 일입니다.

| 항목 | HTTP 요청 | Kafka 레코드 |
|---|---|---|
| 전파 운반체 | 요청 헤더 | 레코드 헤더(`Headers`, key/value 바이트 배열) |
| 헤더 키 | `traceparent`, `tracestate`, `baggage` | 동일 (`traceparent`, `tracestate`, `baggage`) |
| 관계의 방향 | 호출자 → 응답자, 1:1 | 프로듀서 1 → 컨슈머 N(컨슈머 그룹마다 다른 서비스가 소비) |
| 시간 간격 | 요청이 끝날 때까지 같은 호출 | 프로듀서 응답과 무관, 분·시간 단위 지연 가능 |
| 전달 횟수 | 보통 1회 | 적어도 한 번(at-least-once) 재전달 가능 |

### 1.3 끊긴 trace가 운영에서 보이는 모습

전파가 없는 시스템에서는 이런 증상이 나타납니다.

- **이벤트 생산과 소비가 다른 trace가 된다.** 주문 API trace에는 `send order.events` 스팬이 있지만, 소비 쪽 `process order.events` 스팬은 trace ID가 다른 별도의 루트 스팬으로 저장됩니다.
- **로그의 traceId가 서로 맞지 않는다.** 주문 생성 로그와 재고 차감 로그를 traceId로 묶을 수 없습니다.
- **장애의 원인이 지연 어디에 있는지 알 수 없다.** 컨슈머에서 예외가 났을 때 "이 메시지를 만든 요청이 어떤 것이었는지"를 역추적할 수 없습니다.
- **지연의 분해가 안 된다.** 컨슈머 랙이 3초인지, 처리 로직이 3초인지, 어느 요청에서 시작된 폭주인지 트레이스 그래프로 설명할 수 없습니다.

---

## 2. W3C Trace Context: traceparent와 tracestate

### 2.1 traceparent 한 줄의 구조

W3C Trace Context는 `traceparent`와 `tracestate` 두 필드를 정의합니다. `traceparent`는 추적 도구가 어디에서나 같은 형식으로 읽을 수 있도록 **고정 길이**로 설계됐습니다.

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                │                │
             │  │                                │                └ trace-flags (2 hex)
             │  │                                └ parent-id (16 hex, 이 요청을 만든 스팬 ID)
             │  └ trace-id (32 hex, 전체 추적 숲의 식별자)
             └ version (2 hex, 현재 00)
```

| 필드 | 길이(hex) | 규칙 | 위반 시 |
|---|---|---|---|
| version | 2 | 현재 `00`. `ff`는 금지 | 해석 불가 |
| trace-id | 32 | 16바이트 식별자. 모두 0(`00…00`)은 무효 | `traceparent` 전체를 무시 |
| parent-id | 16 | 8바이트 식별자. 모두 0은 무효, 소문자 hex만 허용 | `traceparent` 전체를 무시 |
| trace-flags | 2 | 8비트 플래그. 현재 version 00은 bit 0만 사용(Sampled) | 잘못된 플래그는 무시하고 상위 비트만 마스킹 |

주의할 점은 `trace-flags`를 16진수 숫자로 통째로 해석하면 안 된다는 것입니다. 플래그는 비트 필드이므로 `(flags & 0x01) == 0x01`처럼 마스킹해서 Sampled 비트를 읽어야 합니다. 스펙 예제도 `FLAG_SAMPLED = 1` 상수를 정의한 뒤 비트 AND로 판정합니다.

또 하나, 헤더 이름은 대소문자를 가리지 않아야 하며 전송할 때는 소문자 `traceparent`를 권장합니다. `tracestate`는 공백이나 대문자를 허용하지 않으므로 파싱 전에 정규화하지 말고 스펙 그대로 검증하는 편이 안전합니다.

### 2.2 tracestate와 Baggage는 역할이 다르다

`tracestate`는 벤더별 정보를 위한 확장 필드입니다. `key=value` 목록을 쉼표로 이어 붙이고, 가장 왼쪽 항목이 현재 `traceparent`를 쓴 도구의 것이다. 받은 서비스는 기존 항목을 오른쪽으로 밀고 자기 항목을 왼쪽에 추가합니다. 목적은 서로 다른 추적 벤더가 한 trace를 거쳐 갈 때 서로의 데이터를 잃지 않게 하는 것입니다.

Baggage는 trace 컨텍스트가 아니라 **애플리케이션 데이터를 요청을 따라 전파하는 별도 W3C 명세**입니다. `baggage: tenant=acme,region=kr`처럼 키-값을 나릅니다. 분산 추적에서 "이 요청은 누구의 것인지" 같은 문맥을 유지할 때 편리하지만, 신뢰할 수 없는 클라이언트가 임의로 넣을 수 있는 값이고 모든 하위 호출로 그대로 전달되므로 비밀번호, 토큰, 주민번호, 이메일 같은 민감 정보는 절대 넣지 않습니다. 크기 제한도 두십시오. 헤더와 Baggage는 Kafka 레코드 크기의 일부를 차지하고, 하위 서비스로 복제되기 때문입니다.

### 2.3 Kafka 레코드 헤더에 싣는 규칙

OpenTelemetry에서는 `TextMapPropagator`가 이 일을 합니다. W3C 구현체는 `W3CTraceContextPropagator`(traceparent/tracestate)와 `W3CBaggagePropagator`(baggage)이고, 기본 전역 전파기는 이 둘을 합친 것입니다. HTTP에서 쓰는 전파기와 **같은 전파기**를 Kafka `Headers`에 적용하는 것이 핵심입니다.

```text
record: key=ord-1042, topic=order.events, partition=2, offset=5177
  header traceparent = 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
  header tracestate  = ot=… (벤더 항목이 있을 때만)
  header baggage     = tenant=acme (사용할 때만)
```

레코드 헤더는 레코드마다 따로 있습니다. 같은 토픽에 여러 메시지를 배치로 보내면 헤더도 메시지마다 각각 들어가야 합니다. 그리고 프로듀서가 재시도로 같은 객체를 다시 보낼 수 있으므로, 주입 전에 같은 키의 기존 헤더를 지우고 하나만 남기는 편이 안전합니다.

---

## 3. Span 구조 설계: Span Kind와 Span Link

### 3.1 Kafka 의미 규약이 정한 스팬 구조

OpenTelemetry의 Messaging/Kafka 의미 규약은 메시징 스팬을 operation type으로 나누고, 각각의 Span Kind와 부모·링크 관계를 표로 정해 둡니다. Kafka 기준으로 정리하면 다음과 같습니다.

| 스팬 | Span Kind | 부모(Parent) | 링크(Links) | 하는 일 |
|---|---|---|---|---|
| `send {topic}` | `PRODUCER` | 없음(새 trace의 루트이거나 호출 스팬의 자식) | 메시지 생성 컨텍스트가 따로 있으면 그것 | 레코드를 브로커로 보내는 클라이언트 호출 |
| `poll {topic}` (receive) | `CLIENT` | 현재 앰비언트 컨텍스트 | 보낸 쪽 스팬들(레코드마다) | 컨슈머가 레코드를 꺼내는 pull 동작 |
| `process {topic}` | `CONSUMER` | (선택) 단일 메시지일 때만 `send` 스팬 | 보낸 쪽 스팬들(레코드마다) | 리스너/핸들러가 메시지를 처리하는 구간 |
| `commit {topic}` (settle) | `CLIENT` | `process` 스팬 | (선택) 보낸 쪽 스팬 | 오프셋 커밋 등 정산 동작 |

여기서 눈여겨볼 점이 셋 있습니다.

- **receive와 process는 다른 스팬입니다.** `poll`은 "레코드를 꺼내 온 순간"이고 `process`는 "애플리케이션이 그 메시지를 다룬 구간"입니다. Pull 기반 컨슈머에서 둘 다 만드는 것을 규약이 허용합니다.
- **send의 부모는 없다.** 프로듀서 스팬은 보통 주문 API 스팬의 자식이고, 그 스팬의 컨텍스트가 레코드 헤더로 주입됩니다. 즉 경계를 넘는 컨텍스트는 "프로듀서가 보낸 스팬의 컨텍스트"입니다.
- **process의 부모-자식은 선택이고, 기본은 링크입니다.** 다음 절에서 다룹니다.

참고로 이 의미 규약 문서는 아직 Development 상태로 이름이 개정되는 중입니다. 계측기 버전에 따라 속성 이름(`messaging.system` 대 `messaging.system.name`, `messaging.operation` 대 `messaging.operation.type`)이 다르게 보일 수 있습니다. Span Kind와 링크 관계는 위 표를 기준으로 이해하면 됩니다.

### 3.2 Span Link와 부모-자식은 무엇이 다른가

분산 추적의 스팬은 부모를 **하나만** 가질 수 있습니다. 반면 Span Link는 "이 스팬과 관련 있는 다른 스팬"을 여러 개 가리킬 수 있는 참조입니다. 둘의 차이는 운영에서 꽤 큽니다.

| 구분 | 부모-자식(Parent) | Span Link |
|---|---|---|
| 관계의 의미 | "내가 이 스팬에서 시작됐다"는 호출 트리 | "이 스팬과 관련이 있다"는 참조 |
| 개수 | 스팬당 최대 1개 | 여러 개 가능 |
| traceId | 부모와 같은 trace에 속한다 | 다른 trace의 스팬도 가리킬 수 있다 |
| 배치 처리 | 불가능 (한 배치에 trace가 여러 개면 하나만 부모가 된다) | 배치 레코드마다 링크를 걸 수 있다 |
| 처리 중 다른 스팬이 있을 때 | 앰비언트 컨텍스트(예: HTTP 서버 스팬)의 부모를 포기해야 한다 | 앰비언트 컨텍스트를 부모로 유지하고 링크를 추가한다 |
| 백엔드 UI | 하나의 나무로 이어진다 | "연결된 스팬"으로 표시되며, 링크 대상을 눌러 건너간다 |
| 샘플링 | 부모의 샘플 결정을 따르기 쉽다 | 링크는 샘플링 결정을 강제하지 않는다 |

의미 규약은 **링크를 기본 상관 수단으로** 정하고 있습니다. 이유는 문서에 명시되어 있습니다. 메시징 시스템은 모델이 워낙 다양해서 링크가 유일하게 보장되는 구조이고, 배치에서는 스팬이 부모를 하나만 가질 수 있어 링크가 유일한 선택이며, HTTP 요청 처리 중에 컨슈머가 도는 것처럼 다른 앰비언트 컨텍스트 안에서 소비가 일어날 때도 링크만이 그 문맥을 훼손하지 않기 때문입니다.

부모-자식은 **단일 메시지 시나리오에 한해서만** 허용됩니다. 규약은 `process` 스팬이 메시지 생성 컨텍스트를 부모로 삼는 것을 MAY로 두되, 처리 작업이 다른 스팬의 범위 안에서 일어난다면 기본으로는 쓰지 말라고 합니다. 그 경우 부모를 메시지 생성 컨텍스트로 바꾸면 앰비언트 스팬과의 연결이 끊기므로, 앰비언트 컨텍스트를 링크로 따로 남겨야 합니다.

### 3.3 그래서 Kafka 소비에서 링크가 기본이다

Kafka의 특성상 부모-자식을 기본으로 삼기 어려운 이유가 분명합니다.

- **배치**: `poll` 한 번에 레코드 500건이 오고, 그중에는 서로 다른 50개 요청이 만든 이벤트가 섞입니다. 스팬 하나에 부모는 하나뿐이므로 나머지 49개 trace는 잇지 못합니다.
- **다중 컨슈머**: 같은 토픽을 주문 서비스와 알림 서비스가 각자의 컨슈머 그룹으로 소비합니다. 프로듀서 스팬 하나에 자식이 여러 서비스에 걸쳐 생기면 "호출 트리"라는 의미가 깨집니다.
- **재전달**: 적어도 한 번 전달이므로 같은 레코드가 다시 와서 `process` 스팬이 두 번 생깁니다. 둘 다 보낸 쪽에 붙여야 하는데, 부모-자식이면 두 번째 스팬이 첫 번째 스팬의 자식처럼 보이거나 루트가 될 수 있습니다.
- **앰비언트 컨텍스트**: 스케줄러나 HTTP 요청 처리 안에서 컨슈머를 돌리는 경우가 있습니다.

그래서 실무 기본값은 이렇습니다. **프로듀서는 `PRODUCER` 스팬을 만들고 컨텍스트를 레코드 헤더에 주입한다. 컨슈머는 `CONSUMER` 스팬을 만들고, 레코드마다 추출한 보낸 쪽 스팬 컨텍스트를 링크로 붙인다.** UI에서는 링크를 눌러 원래 요청의 trace로 건너가는 형태가 된다.

---

## 4. 직접 계측: TextMapPropagator로 헤더에 싣고 꺼내기

계측기를 쓰지 않고 OpenTelemetry API로 직접 처리할 때의 기본기를 정리합니다. 이 코드는 HTTP와 Kafka에 같은 전파기를 쓴다는 점이 중요합니다.

### 4.1 Kafka Headers용 Getter와 Setter

`TextMapPropagator`는 운반체가 무엇이든 `TextMapGetter`/`TextMapSetter`만 주면 동작합니다. Kafka `Headers`용 구현은 다음과 같습니다.

```java
import io.opentelemetry.context.Context;
import io.opentelemetry.context.propagation.TextMapGetter;
import io.opentelemetry.context.propagation.TextMapPropagator;
import io.opentelemetry.context.propagation.TextMapSetter;
import org.apache.kafka.common.header.Header;
import org.apache.kafka.common.header.Headers;

import java.nio.charset.StandardCharsets;

final class KafkaHeaderGetter implements TextMapGetter<Headers> {
    static final KafkaHeaderGetter INSTANCE = new KafkaHeaderGetter();

    @Override
    public Iterable<String> keys(Headers headers) {
        return () -> headers.iterator().hasNext()
                ? java.util.stream.StreamSupport.stream(
                        java.util.Spliterators.spliteratorUnknownSize(headers.iterator(), 0), false)
                        .map(Header::key).iterator()
                : java.util.List.<String>of().iterator();
    }

    @Override
    public String get(Headers headers, String key) {
        Header header = headers.lastHeader(key);   // 같은 키가 여러 개면 마지막 값
        return header == null ? null : new String(header.value(), StandardCharsets.UTF_8);
    }
}

final class KafkaHeaderSetter implements TextMapSetter<Headers> {
    static final KafkaHeaderSetter INSTANCE = new KafkaHeaderSetter();

    @Override
    public void set(Headers headers, String key, String value) {
        headers.remove(key);    // 재시도로 남은 이전 값을 지우고 하나만 유지
        headers.add(key, value.getBytes(StandardCharsets.UTF_8));
    }
}
```

전파기는 전역 설정을 그대로 쓰거나 명시적으로 만듭니다.

```java
// 애플리케이션 설정(OTEL_PROPAGATORS 등)을 따른다. 기본값은 tracecontext,baggage
TextMapPropagator propagator = GlobalOpenTelemetry.getPropagators().getTextMapPropagator();

// 코드에서 직접 지정할 때
TextMapPropagator w3c = TextMapPropagator.composite(
        W3CTraceContextPropagator.getInstance(),
        W3CBaggagePropagator.getInstance());
```

### 4.2 프로듀서: 스팬을 시작하고 헤더에 주입한 뒤 보낸다

프로듀서 쪽에서 스팬의 수명은 "레코드를 보내는 호출"입니다. 스팬을 `makeCurrent()`한 상태에서 컨텍스트를 주입해야 `traceparent`의 `parent-id`가 방금 만든 프로듀서 스팬의 ID가 됩니다. `KafkaTemplate.send`는 비동기이므로 결과가 오면 스팬을 닫습니다.

```java
@Service
class OrderEventPublisher {
    private final KafkaTemplate<String, String> kafkaTemplate;
    private final Tracer tracer;
    private final TextMapPropagator propagator;

    OrderEventPublisher(KafkaTemplate<String, String> kafkaTemplate, Tracer tracer) {
        this.kafkaTemplate = kafkaTemplate;
        this.tracer = tracer;
        this.propagator = GlobalOpenTelemetry.getPropagators().getTextMapPropagator();
    }

    void publishOrderCreated(Order order) {
        ProducerRecord<String, String> record =
                new ProducerRecord<>("order.events", order.id(), toJson(order));

        Span span = tracer.spanBuilder("send order.events")
                .setSpanKind(SpanKind.PRODUCER)
                .setAttribute("messaging.system", "kafka")
                .setAttribute("messaging.destination.name", "order.events")
                .setAttribute("messaging.operation", "send")
                .setAttribute("kafka.message.key", order.id())
                .startSpan();

        try (Scope ignored = span.makeCurrent()) {
            propagator.inject(Context.current(), record.headers(), KafkaHeaderSetter.INSTANCE);
            kafkaTemplate.send(record).whenComplete((result, ex) -> {
                if (ex != null) {
                    span.recordException(ex);
                    span.setStatus(StatusCode.ERROR, ex.getClass().getSimpleName());
                }
                span.end();
            });
        }
    }
}
```

여기서 자주 하는 실수가 두 가지 있습니다. 첫째, `span.makeCurrent()` 밖에서 주입하면 헤더에는 **부모 스팬**(예: 주문 API 서버 스팬)의 컨텍스트가 실려서 프로듀서 스팬이 trace 그래프에서 누락됩니다. 둘째, `kafkaTemplate.send`를 기다리지 않고 스팬을 바로 끝내면 브로커 응답을 기다린 시간이 사라집니다. 비동기 콜백에서 `end()`를 호출하면 전송 실패도 `recordException`으로 남길 수 있습니다.

### 4.3 컨슈머: 단일 레코드는 부모로, 배치는 링크로

단일 레코드 리스너에서 부모-자식 방식은 코드가 가장 짧습니다. 다만 이 방식은 처리 구간에 다른 앰비언트 스팬이 없을 때만 씁니다.

```java
@KafkaListener(topics = "order.events", groupId = "order-service")
void onOrderEvent(ConsumerRecord<String, String> record) {
    // 레코드 헤더에서 보낸 쪽 trace 컨텍스트를 꺼낸다. Context.root()에서 시작해 앰비언트와 섞지 않는다.
    Context messageContext = propagator.extract(
            Context.root(), record.headers(), KafkaHeaderGetter.INSTANCE);

    Span span = tracer.spanBuilder("process order.events")
            .setSpanKind(SpanKind.CONSUMER)
            .setParent(messageContext)          // 단일 메시지: 보낸 스팬의 자식
            .setAttribute("messaging.system", "kafka")
            .setAttribute("messaging.operation", "process")
            .startSpan();

    try (Scope ignored = span.makeCurrent()) {
        orderService.handle(readJson(record.value()));
    } catch (RuntimeException e) {
        span.recordException(e);
        span.setStatus(StatusCode.ERROR);
        throw e;
    } finally {
        span.end();
    }
}
```

기본 권장안인 링크 방식으로 쓰려면 `setParent(messageContext)` 대신 링크를 건다. 이때 부모는 현재 앰비언트 컨텍스트(없으면 루트)가 그대로 유지됩니다.

```java
Context messageContext = propagator.extract(
        Context.root(), record.headers(), KafkaHeaderGetter.INSTANCE);
SpanContext producerSpan = Span.fromContext(messageContext).getSpanContext();

SpanBuilder builder = tracer.spanBuilder("process order.events")
        .setSpanKind(SpanKind.CONSUMER)
        .setAttribute("messaging.system", "kafka")
        .setAttribute("messaging.operation", "process");

if (producerSpan.isValid()) {               // 헤더가 없거나 깨졌으면 링크를 걸지 않는다
    builder.addLink(producerSpan);
}

Span span = builder.startSpan();
try (Scope ignored = span.makeCurrent()) {
    orderService.handle(readJson(record.value()));
} finally {
    span.end();
}
```

`propagator.extract`에 `Context.current()`가 아니라 `Context.root()`를 넘기는 이유는, 컨슈머가 도는 중에 이미 다른 스팬이 current로 떠 있을 때 레코드 헤더가 없는 경우 엉뚱한 부모를 물려받지 않게 하기 위해서입니다. 링크 대상은 추출 결과에서 꺼내고, 부모는 `startSpan()`이 자동으로 현재 컨텍스트에서 잡게 둡니다.

배치 리스너에서는 레코드마다 링크를 모아 스팬을 시작합니다.

```java
@KafkaListener(topics = "order.events", groupId = "order-service")
void onOrderEvents(List<ConsumerRecord<String, String>> records) {
    SpanBuilder builder = tracer.spanBuilder("process order.events")
            .setSpanKind(SpanKind.CONSUMER)
            .setAttribute("messaging.operation", "process")
            .setAttribute("messaging.batch.message_count", records.size());

    for (ConsumerRecord<String, String> record : records) {
        Context messageContext = propagator.extract(
                Context.root(), record.headers(), KafkaHeaderGetter.INSTANCE);
        SpanContext producerSpan = Span.fromContext(messageContext).getSpanContext();
        if (producerSpan.isValid()) {
            builder.addLink(producerSpan);
        }
    }

    Span span = builder.startSpan();
    try (Scope ignored = span.makeCurrent()) {
        orderService.handleBatch(records);
    } finally {
        span.end();
    }
}
```

배치 스팬 하나에 링크가 500개 붙을 수 있습니다. 링크가 너무 많으면 저장 비용과 UI 가독성이 나빠지므로, 운영에서는 배치 크기를 조절하거나 앞서 본 의미 규약의 배치 예시처럼 `process` 스팬을 레코드 단위로 만들어 링크를 하나씩 거는 편도 고려합니다.

### 4.4 ProducerInterceptor와 ConsumerInterceptor로 감싸기

기존 코드에 `KafkaTemplate` 호출이 많아 서비스 코드를 모두 고치기 어렵다면 Kafka 클라이언트가 제공하는 인터셉터를 쓸 수 있습니다. 다만 인터셉터의 수명 주기는 스팬 수명과 정확히 맞지 않는다는 점을 알고 써야 합니다.

**주입만 인터셉터에 맡기는 방식**은 안전합니다. 스팬은 호출부(또는 observation)가 만들고, 인터셉터는 `onSend`에서 현재 컨텍스트를 헤더에 쓰기만 합니다.

```java
public class TraceContextInjectingProducerInterceptor
        implements ProducerInterceptor<String, String> {
    private TextMapPropagator propagator;

    @Override
    public void configure(Map<String, ?> configs) {
        this.propagator = GlobalOpenTelemetry.getPropagators().getTextMapPropagator();
    }

    @Override
    public ProducerRecord<String, String> onSend(ProducerRecord<String, String> record) {
        propagator.inject(Context.current(), record.headers(), KafkaHeaderSetter.INSTANCE);
        return record;
    }

    @Override public void onAcknowledgement(RecordMetadata metadata, Exception exception) { }
    @Override public void close() { }
}
```

```properties
spring.kafka.producer.properties.interceptor.classes=\
  com.example.tracing.TraceContextInjectingProducerInterceptor
```

`onSend`는 브로커로 보내기 직전에 호출되고 `ProducerRecord`의 헤더를 수정할 수 있습니다. 반면 `onAcknowledgement`에는 헤더가 있는 레코드 객체가 오지 않고 `RecordMetadata`만 오기 때문에, 인터셉터 안에서 "보내기 시작한 스팬"을 열고 응답에서 닫는 짝을 안정적으로 맞추기 어렵습니다. OpenTelemetry의 Kafka 클라이언트 라이브러리 문서도 이 한계를 명시합니다. 인터셉터는 전송·수신 중 발생한 오류를 잡지 못하고, 브로커 호출 전체를 감싸지 못해 타이밍이 부정확하며, 클라이언트 동작 시간 메트릭을 기록하지 못합니다. 그래서 라이브러리는 스팬과 오류까지 필요하면 클라이언트 자체를 계측하는 방법을 권합니다.

OpenTelemetry Kafka 클라이언트 라이브러리를 쓰면 인터셉터 설정을 바로 얻을 수 있습니다.

```java
KafkaTelemetry telemetry = KafkaTelemetry.create(GlobalOpenTelemetry.get());

Map<String, Object> producerProps = new HashMap<>();
producerProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
producerProps.putAll(telemetry.producerInterceptorConfigProperties());

Map<String, Object> consumerProps = new HashMap<>();
consumerProps.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
consumerProps.put(ConsumerConfig.GROUP_ID_CONFIG, "order-service");
consumerProps.putAll(telemetry.consumerInterceptorConfigProperties());
```

같은 라이브러리로 클라이언트를 직접 감쌀 수도 있습니다. 이쪽이 오류와 지연 시간까지 기록할 수 있어 더 정확합니다.

```java
KafkaTelemetry telemetry = KafkaTelemetry.create(GlobalOpenTelemetry.get());
Producer<String, String> tracingProducer = telemetry.instrument(producer);
Consumer<String, String> tracingConsumer = telemetry.instrument(consumer);
```

---

## 5. Spring Boot 연동: Micrometer Tracing과 Java Agent

### 5.1 세 가지 계측 경로 비교

Spring Boot에서 Kafka를 추적하는 방법은 크게 셋입니다. 같은 Kafka 구간에 두 경로를 동시에 켜면 스팬이 두 벌 생기므로 하나를 고르는 것이 원칙입니다.

| 항목 | Micrometer Tracing + Spring Kafka observation | OpenTelemetry Java Agent | 수동 OpenTelemetry API |
|---|---|---|---|
| 코드 변경 | 설정과 의존성만 | JVM 실행 옵션만 | 서비스 코드 수정 |
| 헤더 주입·추출 | Spring Kafka가 observation으로 처리 | `kafka-clients` 계측이 자동 처리 | `TextMapPropagator` 직접 호출 |
| 스팬 이름 | `spring.kafka.template`, `spring.kafka.listener` | `send {topic}`, `poll {topic}`, `process {topic}` | 직접 지정 |
| Span Kind | observation이 정한 기본값 | 규약에 따라 `PRODUCER`/`CLIENT`/`CONSUMER` | 직접 지정 |
| 배치 처리 | 기본은 배치 전체 1개 observation(첫 레코드의 태그 사용). `recordObservationsInBatch=true`면 레코드별 observation | 배치 `poll` 스팬 + `process` 스팬이 레코드별로 링크 | 링크를 직접 구성 |
| 장점 | Spring 생태계(Actuator, Micrometer 메트릭)와 자연스럽게 통합 | 기존 앱에 무코드로 적용, 라이브러리 폭이 넓음 | 스팬 구조와 속성을 완전히 통제 |
| 유의점 | Kafka observation이 기본 비활성이라 명시적으로 켜야 함 | 다른 계측과 중복되지 않게 조율 필요 | 누락 지점이 생기기 쉬움 |

### 5.2 Micrometer Tracing으로 Kafka observation 켜기

Spring Boot 3.x에서는 `micrometer-tracing-bridge-otel`과 OTLP exporter를 넣고, Kafka observation을 켜면 프로듀서와 컨슈머가 같은 trace에 이어집니다. 의존성 버전은 Spring Boot BOM이 관리합니다.

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
  <groupId>io.opentelemetry</groupId>
  <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

```properties
# KafkaTemplate과 @KafkaListener의 Micrometer observation을 켠다 (기본값 false)
spring.kafka.template.observation-enabled=true
spring.kafka.listener.observation-enabled=true

# 샘플링 비율. Spring Boot 기본값은 0.1이다
management.tracing.sampling.probability=1.0
```

Kafka observation은 Spring Kafka 3.0부터 지원되지만 **기본이 꺼져 있습니다**. Spring Boot 이슈에서도 "모든 기술의 observation을 기본으로 켜지 않는 것은 성능 영향을 우려한 의도"라고 밝히고 있어서, 설정을 켜지 않으면 스팬이 생기지 않습니다. 켜면 타이머 메트릭은 observation이 관리하게 되고, 스팬 이름은 프로듀서가 `spring.kafka.template`, 컨슈머가 `spring.kafka.listener`로 기록됩니다.

전파는 observation 컨텍스트가 운반체를 들고 있는 구조로 이뤄집니다. Spring Kafka는 `KafkaRecordSenderContext`와 `KafkaRecordReceiverContext`를 쓰는데, 이 둘은 Micrometer observation의 sender/receiver 컨텍스트이고, Micrometer Tracing의 전파 핸들러가 레코드 헤더에 컨텍스트를 주입하고 다시 꺼내 스팬의 부모로 삼습니다. Spring Kafka의 공식 샘플(sample-08)은 이 설정만으로 프로듀서 스팬과 컨슈머 스팬이 **같은 trace id**에 속하고 전체 스팬이 두 개라는 것을 테스트로 검증합니다.

배치 리스너에서는 동작을 알고 써야 합니다. `observation-enabled=true`이고 `recordObservationsInBatch`가 기본값 `false`이면, 컨테이너는 **배치 전체에 observation 하나**를 만들고 메시지 태그는 첫 번째 레코드에서 가져옵니다. 레코드마다 observation이 필요하면 컨테이너 팩토리에서 이 속성을 켭니다.

```java
@Bean
ConcurrentKafkaListenerContainerFactory<?, ?> kafkaListenerContainerFactory(
        ConcurrentKafkaListenerContainerFactoryConfigurer configurer,
        ConsumerFactory<Object, Object> kafkaConsumerFactory) {
    ConcurrentKafkaListenerContainerFactory<Object, Object> factory =
            new ConcurrentKafkaListenerContainerFactory<>();
    configurer.configure(factory, kafkaConsumerFactory);
    factory.getContainerProperties().setRecordObservationsInBatch(true);
    return factory;
}
```

다만 문서가 명시하듯 이 설정을 켜도 **레코드별 observation은 리스너 메서드로 전파되지 않습니다**. 레코드마다 짧게 관찰만 하고, 배치 리스너 본문은 그 바깥에서 실행됩니다. 배치 안에서 레코드별로 다른 trace의 부모를 잇는 작업은 리스너 본문에서 직접 해야 합니다(4.3절의 링크 방식).

### 5.3 OpenTelemetry Java Agent로 무코드 계측

Java Agent는 바이트코드를 조작해 `kafka-clients`를 자동으로 계측합니다. 애플리케이션 코드는 그대로 두고 JVM 옵션만 추가합니다.

```bash
java -javaagent:opentelemetry-javaagent.jar \
     -Dotel.service.name=order-service \
     -Dotel.exporter.otlp.endpoint=http://otel-collector:4317 \
     -jar order-service.jar
```

에이전트의 기본 전파기는 W3C `tracecontext`와 `baggage`라서, Kafka 레코드 헤더에도 같은 이름으로 컨텍스트가 들어갑니다. Kafka 계측 관련 설정은 문서에 다음과 같이 정리되어 있습니다.

| 시스템 속성 | 기본값 | 의미 |
|---|---|---|
| `otel.instrumentation.kafka.producer-propagation.enabled` | `true` | 프로듀서가 보낸 메시지에 컨텍스트를 전파 |
| `otel.instrumentation.kafka.experimental-span-attributes` | `false` | 실험적 스팬 속성 수집 |
| `otel.instrumentation.kafka-clients-metrics.enabled` | `false` | Kafka 클라이언트 자체 메트릭 브리지 |

에이전트는 프로듀서에서 `send` 스팬을 만들고, 컨슈머에서 `poll`(receive) 스팬과 `process` 스팬을 만듭니다. 배치 `process` 스팬은 배치에 들어 있는 **레코드마다 링크**를 겁니다. 링크에 레코드별 속성이 붙는 것은 안정된 메시징 의미 규약을 선택했을 때의 동작으로, 최근 계측기 변경에서 링크마다 토픽·파티션·오프셋·키가 실리도록 정비됐습니다.

Spring Kafka나 Micrometer Tracing을 이미 쓰는 애플리케이션에 에이전트까지 함께 붙이면 Kafka 구간에 스팬이 두 벌 생깁니다. 같은 구간 스팬이 겹쳐 보이면 두 계측이 모두 켜진 것이므로, 한쪽 Kafka 계측만 남기도록 설정한다.

---

## 6. 배치 컨슈머와 비동기 처리의 함정

### 6.1 배치 한 번에 trace가 여러 개 섞인다

배치 리스너에서 가장 흔한 실수는 첫 번째 레코드의 부모를 스팬 하나의 부모로 삼는 것입니다. 나머지 레코드의 요청은 잇지 못하고, 잘못된 trace에 붙습니다. Spring Kafka의 배치 observation 기본 동작도 첫 레코드의 태그를 쓰는 것이라, 이때 스팬 하나만 보고 "배치 전체가 한 요청에서 왔다"고 해석하면 안 됩니다. 레코드마다 링크를 모아 배치 스팬에 붙이거나, 레코드 단위로 `process` 스팬을 만드는 편이 정확합니다.

### 6.2 리스너 안에서 스레드 풀로 넘기면 컨텍스트가 끊긴다

컨슈머 스레드에서 처리하지 않고 `ExecutorService`나 `CompletableFuture`로 넘기면, 그 순간 OpenTelemetry의 현재 컨텍스트가 사라집니다. 새 스레드에서 만든 스팬은 부모가 없는 루트 스팬이 되고, 로그에도 traceId가 붙지 않습니다.

해결은 전파할 작업을 감싸는 것입니다.

```java
@KafkaListener(topics = "order.events", groupId = "order-service")
void onOrderEvent(ConsumerRecord<String, String> record) {
    // Context.current()를 지금 캡처해서 작업이 도는 스레드에서 복원한다
    executor.execute(Context.current().wrap(
            () -> orderService.handle(readJson(record.value()))));
}
```

`@Async`도 같은 문제를 일으킵니다. 별도 `TaskDecorator`로 컨텍스트를 옮기지 않는 한 전파되지 않습니다. REST 클라이언트 호출이나 DB 호출처럼 스레드를 바꾸는 지점마다 컨텍스트를 넘기는지 확인하십시오.

### 6.3 재시도·DLT·재처리에서 생기는 중복 스팬

Kafka는 적어도 한 번 전달을 기본으로 합니다. 처리에 실패해 재시도 토픽이나 DLT로 넘어가면 같은 메시지에 대해 `process` 스팬이 여러 번 생깁니다. 모두 같은 `send` 스팬을 링크로 가리키므로 trace 그래프에는 보낸 쪽에서 여러 갈래로 뻗은 링크가 보입니다. 이는 정상이고, 오히려 "이 메시지가 몇 번 처리 시도됐는지"를 보여 주는 단서입니다. 다만 재시도 토픽으로 옮길 때 헤더를 그대로 복사해야 원래 trace와의 연결이 유지됩니다. DLT 프로듀서가 새 헤더를 만들며 기존 `traceparent`를 덮어쓰면 연결이 끊깁니다.

트랜잭션 프로듀서나 `send` 후 즉시 커밋을 기다리지 않는 코드에서는, 스팬의 종료 시점과 실제로 메시지가 보이는 시점이 다를 수 있습니다. 트랜잭션 커밋이 끝나야 레코드가 컨슈머에게 보이므로, 커밋 전에 스팬을 닫아도 지연 시간이 왜곡될 뿐 trace 연결 자체는 헤더에 있으므로 유지됩니다. 커밋의 지연까지 보고 싶다면 커밋 구간을 별도 스팬으로 만듭니다.

---

## 7. 샘플링과 카디널리티

### 7.1 trace-flags의 sampled 비트는 "권고"다

`traceparent`의 마지막 필드 `trace-flags`의 bit 0이 Sampled 비트입니다. 스펙은 이 값을 "호출자가 기록했다고 알려 주는 권고"로 설명합니다. 신뢰 문제, 호출자의 버그, 서비스마다 다른 부하 때문에 받는 쪽이 이 결정을 따르지 않을 수도 있다는 것입니다.

일반적인 계측기는 헤드 기반 샘플링을 씁니다. 루트 스팬을 만들 때 결정하고 그 결정을 하위로 전파합니다. OpenTelemetry SDK의 기본 샘플러는 `parentbased_always_on`이라 부모가 없으면 모두 기록하고, 부모가 있으면 그 결정을 따릅니다. 일부만 기록하려면 비율 샘플러(`parentbased_traceidratio`)를 쓰고 비율은 `OTEL_TRACES_SAMPLER_ARG`로 줍니다. Spring Boot는 `management.tracing.sampling.probability`로 이 비율을 정하며 기본값은 0.1입니다.

중요한 점은 **샘플링 여부와 무관하게 trace 컨텍스트 자체는 계속 전파된다**는 것입니다. 기록하지 않기로 한 요청도 `traceparent`는 flags `00`으로 다음 서비스에 전달되므로, 같은 trace ID 아래 군데군데 기록된 스팬이 남을 수 있습니다.

### 7.2 프로듀서에서 드롭된 trace는 컨슈머에서 되살릴 수 없다

헤드 기반 샘플링에서는 프로듀서가 루트에서 기록하지 않기로 결정하면, 컨슈머도 그 결정을 이어받아 기록하지 않습니다. 에러가 났는데 그 요청이 드롭됐다면 컨슈머 쪽 스팬도 없습니다. "에러가 난 것만 보고 싶다"는 요구는 SDK 안에서 해결되지 않습니다. 그 경우에는 SDK에서 100%로 내보내고 OpenTelemetry Collector의 tail sampling 프로세서에서 뒤에 걸러내는 구성이 필요합니다. 이미 SDK에서 버린 스팬은 나중에 되살릴 수 없습니다.

링크에도 샘플링의 제약이 있습니다. 링크는 스팬 ID를 가리킬 뿐이므로, 링크 대상 스팬이 샘플링되어 저장되지 않았다면 백엔드에는 "가리키는 스팬이 없는 링크"가 됩니다. 링크가 있어도 대상 trace를 강제로 기록하지는 않습니다.

### 7.3 카디널리티와 민감 정보

메시징 스팬은 속성이 많아지기 쉬워 카디널리티와 비용을 특히 조심해야 합니다.

- **스팬 이름에 가변 값 금지**: `process order.events`처럼 operation과 토픽까지가 이름입니다. 주문 번호나 사용자 ID를 이름에 넣으면 백엔드에서 스팬 종류가 무한히 늘어납니다.
- **메트릭 태그와 스팬 속성 구분**: `messaging.kafka.message.offset`처럼 레코드마다 달라지는 값은 스팬 속성으로는 의미가 있지만 메트릭 태그로 쓰면 시계열이 폭발합니다. Spring Kafka의 observation도 낮은 카디널리티 키와 스팬 전용 태그를 나눠 정의하고 있습니다.
- **메시지 키와 페이로드**: 의미 규약은 `kafka.message.key`를 스팬 속성으로 권장하지만, 실제 애플리케이션에서 키로 주문 번호나 이메일을 쓰면 그대로 고카디널리티·민감 정보가 됩니다. 페이로드 본문은 스팬에 넣지 않습니다. 크기 속성(`messaging.message.body.size`)은 옵트인 항목입니다.
- **Baggage에 비밀 금지**: 앞서 말한 대로 Baggage는 클라이언트가 임의로 넣을 수 있고 모든 하위 호출과 Kafka 레코드 헤더로 복제됩니다. 인증 토큰, 개인정보를 넣지 말고 크기 상한을 두십시오.

---

## 8. 운영 체크리스트

- **헤더 이름과 형식**: Kafka 레코드 헤더에 `traceparent`, `tracestate`, 필요하면 `baggage`가 들어가는지 소비하는 쪽에서 한 번 덤프해 확인합니다. W3C 규칙대로 trace-id·parent-id가 모두 0이 아니고 소문자 hex인지 검증합니다.
- **끊김 지점 추적**: HTTP → 프로듀서 → 컨슈머 → 다음 HTTP 호출까지 전 구간이 한 trace에 이어지는지 확인합니다. 프로듀서 스팬이 없는 구간, 컨슈머가 루트인 구간이 있으면 주입 또는 추출이 빠진 것입니다.
- **배치 리스너**: 레코드마다 링크가 붙는지, 첫 레코드의 부모만 상속하지 않는지 확인합니다.
- **비동기 경계**: 스레드 풀, `@Async`, `CompletableFuture`로 넘기는 곳마다 컨텍스트를 감싸 넘기는지 확인합니다.
- **중복 계측**: 같은 Kafka 구간에 스팬이 두 벌 생기지 않도록 Micrometer observation과 Java Agent 계측 중 하나만 켭니다.
- **재시도·DLT**: 헤더를 복사해 재전달하는지, DLT 프로듀서가 기존 `traceparent`를 덮어쓰지 않는지 확인합니다.
- **샘플링 비율**: 운영 트래픽에서 무리한 비율이 아닌지, 에러만 보려는 요구가 있다면 Collector의 tail sampling으로 가는지 점검합니다.
- **카디널리티**: 스팬 이름과 메트릭 태그에 주문 번호, 이메일 같은 가변 값이 들어가지 않았는지 확인합니다.

---

## 9. 마무리: 전파는 헤더 하나, 구조는 링크 하나

Kafka를 건너 trace를 잇는 일은 마법이 아닙니다. 프로듀서가 W3C `traceparent`를 레코드 헤더에 싣고, 컨슈머가 그 헤더를 꺼내 자기 스팬에 연결하면 됩니다. HTTP에서 쓰던 전파기를 같은 방식으로 Kafka `Headers`에 적용하는 것이 전부이고, Spring Boot에서는 observation 설정 두 줄 또는 Java Agent 옵션 하나로 끝납니다.

어려운 부분은 그다음입니다. 프로듀서 스팬은 `PRODUCER`, 컨슈머 처리 스팬은 `CONSUMER`로 두고, 배치나 여러 컨슈머가 얽히는 구간에서는 부모-자식 대신 **Span Link**를 기본으로 삼는 설계가 필요합니다. 배치 첫 레코드의 부모를 전체에 물려주거나, 스레드 풀로 넘기며 컨텍스트를 잃거나, 두 계측기를 동시에 켜는 실수가 운영에서 가장 흔히 trace를 망가뜨립니다. 이 세 가지를 피하면 Kafka를 넘나드는 요청도 하나의 trace로 설명할 수 있습니다.

### 참고 문서

- W3C Trace Context, W3C Recommendation (2021-11-23): `https://www.w3.org/TR/trace-context/`
- OpenTelemetry Semantic Conventions for Messaging Spans: `https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/`
- OpenTelemetry Semantic Conventions for Kafka: `https://opentelemetry.io/docs/specs/semconv/messaging/kafka/`
- Spring for Apache Kafka — Monitoring (Micrometer Observation): `https://docs.spring.io/spring-kafka/reference/kafka/micrometer.html`
- OpenTelemetry Java Instrumentation — Kafka 클라이언트 라이브러리: `https://github.com/open-telemetry/opentelemetry-java-instrumentation/tree/main/instrumentation/kafka`
- Spring Kafka sample-08 (observation 전파 예제): `https://github.com/spring-projects/spring-kafka/blob/main/samples/sample-08/README.adoc`
