# [로그 심화] Fluentd와 구조화 로그(JSON) 파이프라인 — 장애 추적 속도를 높이는 수집 설계

장애 알림이 울린 뒤 평문 로그 파일에서 요청 ID를 grep하고, 여러 줄로 찍힌 스택트레이스가 수집 단계에서 낱개 이벤트로 쪼개져 검색되지 않는 상황을 한 번쯤 겪습니다. 로그 양이 늘수록 "무엇이, 언제, 어느 요청에서, 어느 서비스에서 실패했는가"를 사람이 다시 조합해야 하고, 그 시간이 곧 장애 복구 시간(MTTR)이 됩니다.

구조화 로그(structured logging)는 로그 한 줄을 사람이 읽는 문장이 아니라 필드와 값의 집합, 즉 JSON 객체로 남기는 방식입니다. 애플리케이션이 JSON을 한 줄씩(JSON Lines) 내보내고 Fluentd나 Fluent Bit가 그 줄을 필드 단위로 파싱해 보강·버퍼링·전달하면, 필드 검색과 집계, 트레이스 상관관계 분석을 수집기 설정만으로 맞출 수 있습니다. 반대로 필드 이름과 타임스탬프 형식이 애플리케이션과 수집기 사이에서 어긋나면, JSON을 쓰면서도 평문 로그보다 더 조용하게 데이터를 잃습니다.

본 아티클에서는 OpenTelemetry Logs Data Model과 Spring Boot의 구조화 로깅을 기준으로 장애 추적에 필요한 필드 셋을 정하고, Fluentd의 `in_tail`·`json` 파서·`filter_parser`·`record_transformer`로 수집 파이프라인을 구성하는 방법, Kubernetes에서 Fluent Bit의 `kubernetes` 필터로 메타데이터를 붙이는 방법, 그리고 버퍼·재시도·백프레셔 설정에서 로그를 잃지 않기 위한 기본값과 함정을 분석합니다.

이 글의 근거는 2026-12-31에 확인한 Fluentd 공식 문서(docs.fluentd.org, Fluentd v1.20.x 계열, 최신 릴리스 v1.20.1), Fluent Bit 공식 문서(docs.fluentbit.io manual, 최신 릴리스 v5.2.2), OpenTelemetry Logs Data Model(Status: Stable), Spring Boot 4.2.1 레퍼런스 문서입니다. 필자가 별도의 부하 테스트나 장애 재현 실험을 수행한 결과는 없으며, 본문의 수치는 모두 문서에 적힌 기본값입니다. 설정 예시는 문서에 정의된 파라미터를 바탕으로 한 설명용 예시이므로, 운영에 적용하기 전에 대상 버전에서 동작을 확인해야 합니다.

이 블로그에는 Fluentd 입문·설치·기본 예제 글([Fluentd 시작하기](https://find-marshmello.tistory.com/14), [Windows 설치 가이드](https://find-marshmello.tistory.com/15), [Linux 설치 가이드](https://find-marshmello.tistory.com/16), [Fluentd 예제](https://find-marshmello.tistory.com/18))이 이미 있습니다. 이 글은 그 입문 단계 이후, 구조화 로그를 장애 추적이 가능한 형태로 수집·전달하는 설계를 다룹니다. 기존 글은 수정하지 않았습니다.

---

## 1. 구조화 로그와 장애 추적 — 무엇을 남겨야 빨리 찾는가

### 1.1 평문 로그와 구조화 로그의 차이

평문 로그는 사람이 읽기에는 좋지만 기계가 활용하려면 매번 정규식으로 다시 해석해야 합니다. 메시지 문구가 한 글자만 바뀌어도 파서가 깨지고, 필드별 집계나 추적 상관은 사실상 불가능합니다.

| 관점 | 평문(텍스트) 로그 | 구조화(JSON Lines) 로그 |
|---|---|---|
| 필드 추출 | 정규식으로 파싱, 메시지 형식이 바뀌면 패턴이 깨짐 | 파서가 키-값을 그대로 읽음 |
| 검색·집계 | 부분 문자열 검색 중심, 필드별 집계가 어려움 | `level=ERROR`, `service=order-api` 같은 필드 질의 |
| 추적 상관 | 메시지 안에서 요청 ID를 찾아야 함 | `trace_id`·`span_id` 필드로 트레이스와 바로 연결 |
| 스키마 변경 | 정규식·대시보드·알림 규칙을 모두 수정 | 리네임·제외 설정으로 흡수 가능 |
| 운영 리스크 | 가독성에 의존 | 필드 이름·타임스탬프 불일치 시 조용한 유실 |

구조화 로그의 장점은 "JSON이어서"가 아니라, 수집기와 검색 엔진이 같은 필드 이름을 공유하기 때문에 나옵니다. 그래서 JSON 형식보다 먼저 정해야 하는 것은 필드 이름과 타입입니다.

### 1.2 추적에 필요한 최소 필드 — OpenTelemetry Logs Data Model 기준

OpenTelemetry Logs Data Model은 상태가 Stable인 공개 데이터 모델로, 로그 레코드를 물리적 형식과 무관한 논리 모델로 정의합니다. 레코드는 이름이 고정된 최상위 필드와 속성(Attributes) 컬렉션으로 나뉘며, 장애 추적에 필요한 표준 필드는 다음과 같습니다.

| 필드 | OTel Logs Data Model | 장애 추적에서의 역할 |
|---|---|---|
| 발생 시각 | Timestamp (원본 시계 기준) | 사건이 실제로 일어난 시각. 수집 시각과 구분 |
| 수집 시각 | ObservedTimestamp | 수집 시스템이 관측한 시각. 지연 측정에 사용 |
| 추적 ID | TraceId (W3C Trace Context) | 요청 하나의 트레이스와 로그를 연결 |
| 스팬 ID | SpanId | 트레이스 안 어느 구간의 로그인지 식별 |
| 추적 플래그 | TraceFlags | W3C Trace Context의 샘플링 플래그 |
| 레벨 | SeverityText, SeverityNumber | 레벨 문자열과 표준 숫자 값 |
| 본문 | Body (AnyValue) | 사람이 읽는 메시지 또는 구조화 값 |
| 출처 | Resource | 서비스·인스턴스·컨테이너 등 로그 발생 주체 |
| 추가 정보 | Attributes | 요청 ID, 사용자 ID, 에러 코드, 지연 시간 등 |
| 이벤트 이름 | EventName | 이벤트 구조(스키마)를 식별하는 이름 |

이 중 SeverityNumber는 1~24 범위로 정규화되며, 9~12가 INFO, 13~16이 WARN, 17~20이 ERROR, 21~24가 FATAL입니다. 문서는 SeverityNumber가 17(ERROR) 이상이면 오류 상황으로 해석한다고 명시합니다. 즉 검색 엔진에서 "ERROR 이상"을 필터링하려면 레벨 문자열이 아니라 이 숫자 필드가 있어야 합니다.

또한 문서는 Body가 AnyValue를 지원해야 구조화 로그의 의미를 보존할 수 있다고 규정합니다. JSON 로그에서 Body는 `message` 같은 문자열 필드가 되고, 구조화된 값은 Attributes로 펼쳐지는 경우가 많습니다.

### 1.3 필드 이름은 파이프라인 전체의 계약이다

OpenTelemetry 모델은 "무엇을 남길 것인가"의 기준이지만 JSON 속 필드 이름을 하나로 강제하지는 않습니다. Spring Boot 4.x는 구조화 로깅 형식으로 Elastic Common Schema(ECS), GELF, Logstash JSON 세 가지를 기본 제공합니다. 세 형식 모두 JSON 기반이며, MDC에 담긴 키-값 쌍을 JSON 객체에 추가합니다.

| 형식 | 대표 필드(문서 예시 기준) | 특징 |
|---|---|---|
| ECS | `@timestamp`, `log.level`, `log.logger`, `process.pid`, `service.name`, `message`, `ecs.version` | Elastic 생태계와 이름이 맞춰져 있음 |
| GELF | Graylog용 JSON | `logging.structured.gelf.host` 등으로 커스터마이즈 |
| Logstash | Logstash JSON 형식 | 마커를 쓰면 `tags` 문자열 배열로 출력 |

문제는 ECS의 시각 필드가 `@timestamp`이고 서비스 이름이 `service.name`처럼 중첩 객체로 표현된다는 점입니다. Fluentd의 `json` 파서는 기본적으로 이벤트 시각을 `time`이라는 필드에서 읽으므로, 이름이 다르면 시각을 버리고 수집 시각으로 대체합니다. 3.3절에서 이 함정을 구체적으로 다룹니다.

정리하면, 필드 이름은 애플리케이션·수집기·검색 엔진의 계약입니다. 어느 한쪽 표준을 고르고, 다른 쪽과 이름이 다르면 수집기 입구에서 변환하도록 문서화하는 것이 안전합니다.

---

## 2. 애플리케이션에서 JSON 로그 만들기 — Spring Boot 4.x 예시

### 2.1 내장 구조화 로깅 켜기

Spring Boot 4.2.1 문서 기준으로, 콘솔과 파일 출력의 형식을 다음 속성만으로 바꿀 수 있습니다.

```properties
logging.structured.format.console=ecs
logging.structured.format.file=ecs
logging.structured.ecs.service.name=order-api
logging.structured.ecs.service.version=1.4.0
logging.structured.ecs.service.environment=production
```

이 설정으로 콘솔에 나오는 한 줄은 문서의 예시와 같은 ECS JSON이 됩니다.

```json
{"@timestamp":"2024-01-01T10:15:00.067462556Z","log":{"level":"INFO","logger":"org.example.Application"},"process":{"pid":39599,"thread":{"name":"main"}},"service":{"name":"simple"},"message":"No active profile set, falling back to 1 default profile: \"default\"","ecs":{"version":"8.11"}}
```

문서는 이 형식이 MDC에 담긴 모든 키-값 쌍을 JSON 객체에 추가한다고 설명합니다. SLF4J의 fluent logging API로 `addKeyValue`를 호출해 필드를 더할 수도 있습니다.

한 가지 주의할 점은 ECS 형식에서 `service.name`이 최상위 `service` 문자열이 아니라 중첩된 `service.name` 객체로 출력된다는 사실입니다. Fluentd의 `record_transformer`에서 이 값을 쓰려면 `record_accessor` 문법(`$.service.name`)으로 접근해야 합니다.

### 2.2 traceId·spanId를 로그에 심기

Spring Boot의 Tracing 문서는 Micrometer Tracing을 쓰면 기본적으로 로그에 correlation ID가 들어간다고 설명합니다. 기본 correlation ID는 MDC의 `traceId`와 `spanId` 값으로 만들어지며, 예를 들어 `traceId`가 `803B448A0489F84084905D3093480352`, `spanId`가 `3425F23BB2432450`이면 로그 출력에 `[803B448A0489F84084905D3093480352-3425F23BB2432450]`가 붙습니다.

구조화 로깅에서는 이 MDC 키-값이 JSON의 필드로 함께 나가므로, 검색 엔진에서 `traceId` 한 번으로 해당 요청의 모든 서비스 로그를 모을 수 있습니다. 추적 시스템에서 본 트레이스의 스팬 ID와 로그의 `spanId`를 대조하면 순서대로 무슨 일이 있었는지 바로 확인할 수 있습니다.

문서 기준으로 MDC에 어떤 키가 들어가는지는 트레이서와 설정에 따라 달라질 수 있으므로, 실제 출력 JSON을 한 번 확인하고 검색 인덱스 매핑과 필드 이름을 맞추는 편이 안전합니다.

### 2.3 필드 이름과 스택트레이스 다듬기

Spring Boot는 구조화 JSON의 이름을 세밀하게 조정하는 속성을 제공합니다.

| 속성 | 용도 |
|---|---|
| `logging.structured.json.include` / `exclude` | JSON에서 특정 경로를 포함·제외 |
| `logging.structured.json.rename` | 특정 멤버 이름 변경 (예: `process.id` → `procid`) |
| `logging.structured.json.add` | 고정 멤버 추가 (예: `corpname=mycorp`) |
| `logging.structured.json.customizer` | `StructuredLoggingJsonMembersCustomizer` 구현 참조 |

예외가 함께 로깅되면 JSON에 전체 스택트레이스가 포함됩니다. 문서는 수집 시스템의 처리 비용이 클 수 있으므로 다음과 같은 조정 속성을 제공한다고 설명합니다.

| 속성 | 의미 |
|---|---|
| `logging.structured.json.stacktrace.root` | 루트 원인을 마지막(`last`) 또는 처음(`first`)에 출력 |
| `logging.structured.json.stacktrace.max-length` | 스택트레이스 문자열 최대 길이 |
| `logging.structured.json.stacktrace.max-throwable-depth` | 스택트레이스당 최대 프레임 수 |
| `logging.structured.json.stacktrace.include-common-frames` | 공통 프레임 포함 여부 |
| `logging.structured.json.stacktrace.include-hashes` | 스택트레이스 해시 포함 여부 |

`include-hashes`는 같은 예외를 묶어 집계할 때 특히 유용합니다. 해시가 필드로 있으면 "같은 오류가 몇 번 발생했는가"를 필드 집계로 바로 구할 수 있습니다. 문서에 따르면 이보다 세밀한 제어가 필요하면 `logging.structured.json.stacktrace.printer`에 `StackTracePrinter` 구현 이름을 지정하거나, `logging-system`으로 일반 로깅 시스템의 스택트레이스 출력을 강제할 수 있습니다.

### 2.4 애플리케이션 단계에서 생기는 함정

- **JSON을 여러 줄로 예쁘게 출력하지 않습니다.** Fluentd의 `json` 파서 문서는 "한 줄에 JSON 맵 하나"(One JSON map per line)를 전제로 합니다. 개발 편의를 위해 pretty-print를 켜면 운영에서 줄 단위 파서가 첫 줄조차 읽지 못하고, 스택트레이스도 여러 이벤트로 쪼개집니다.
- **시각 필드 이름을 미리 정합니다.** Spring Boot ECS는 `@timestamp`, Logstash 형식은 다른 필드 이름을 쓸 수 있습니다. 수집기 파서의 `time_key`를 여기에 맞춰야 합니다.
- **MDC 키가 자동으로 JSON에 들어갑니다.** 요청 컨텍스트에 민감한 값을 넣으면 그대로 로그가 됩니다. 무엇이 MDC에 들어가는지 목록으로 관리해야 합니다.
- **예외 스택트레이스 크기를 제한합니다.** 문서는 전체 스택트레이스가 JSON에 포함된다고 명시합니다. `max-length`와 `max-throwable-depth`로 수집 비용을 통제하지 않으면 한 줄 이벤트가 버퍼 청크 한도를 넘길 수 있습니다.

---

## 3. Fluentd 수집 — JSON 한 줄이 이벤트가 되기까지

### 3.1 Fluentd 이벤트 구조와 라우팅

Fluentd 문서는 이벤트를 세 요소로 정의합니다. `tag`는 이벤트 출처를 나타내며 라우팅에 쓰이고, `time`은 나노초 해상도의 발생 시각, `record`는 실제 로그인 JSON 객체입니다. 입력 플러그인이 원천 데이터에서 이벤트를 만들고, 필터가 통과·변형시키고, `match`가 출력 플러그인으로 보냅니다.

| 단계 | 설정 | 역할 |
|---|---|---|
| 입력 | `<source>` | 파일·HTTP·forward 등에서 이벤트 생성 |
| 필터 | `<filter 패턴>` | 조건에 맞는 이벤트를 통과·변형·차단 |
| 출력 | `<match 패턴>` | 이벤트를 목적지로 전달 |
| 라벨 | `<label @이름>` | 위 순서를 건너뛰고 다른 라우팅 섹션으로 이동 |

이벤트는 설정 파일에 위에서 아래로 나온 순서대로 필터를 거칩니다. 오류 격리용 `@ERROR` 라벨도 같은 라벨 문법으로 만듭니다.

### 3.2 in_tail로 JSON Lines 읽기

`in_tail`은 `tail -F`처럼 파일 끝을 따라 읽는 입력 플러그인입니다. 처음 설정하면 파일 끝에서 읽기 시작하고, 재시작하면 `pos_file`에 기록된 마지막 위치부터 이어 읽습니다. 로그 로테이션 뒤에는 새 파일을 처음부터 읽으며 inode를 추적합니다.

```xml
<source>
  @type tail
  path /var/log/app/order-api.json
  pos_file /var/fluentd/pos/order-api.pos
  tag app.order-api
  follow_inodes true
  path_key source_file
  emit_unmatched_lines true
  <parse>
    @type json
    time_key @timestamp
    time_type string
    time_format %Y-%m-%dT%H:%M:%S.%N%z
    keep_time_key true
  </parse>
</source>
```

각 파라미터의 의미는 문서 기준으로 다음과 같습니다.

| 파라미터 | 문서 기준 동작 | 운영 팁 |
|---|---|---|
| `pos_file` | 마지막 읽기 위치 저장, 재시작 시 이어 읽기 | 하나의 `pos_file`을 여러 source가 공유하면 안 됨 |
| `follow_inodes true` | `*`나 strftime 경로에서 로테이션 중복 읽기 방지 | 경로에 `*`를 쓰면 반드시 함께 검토 |
| `path_key` | 읽은 파일 경로를 지정한 필드에 추가 | 출처 추적용. 파일 경로가 많으면 카디널리티 주의 |
| `emit_unmatched_lines true` | 파싱 안 된 줄을 `{"unmatched_line": "..."}`로 방출 | 기본값은 false이며, 그대로 두면 JSON 아닌 줄이 발행되지 않음 |
| `read_lines_limit` | 한 번의 I/O에서 읽는 줄 수, 기본 1000 | 청크 한도 초과 오류가 나면 줄 수를 낮춤 |
| `max_line_size` | 이보다 긴 줄은 건너뜀 (기본 제한 없음) | 비정상적으로 긴 줄을 버릴 때 지정 |

`<parse>`의 `json` 파서는 한 줄에 JSON 맵 하나를 읽습니다. `time_key`로 지정한 필드를 이벤트 시각으로 꺼내며, 이 예시처럼 ISO-8601 문자열이면 `time_type string`과 `time_format`을 명시해야 합니다. 문서는 초 단위 이하 정밀도에 `%N`을 쓰라고 안내합니다(`%3N`, `%6N`, `%9N`, `%L`은 strptime이 지원하지 않음).

### 3.3 타임스탬프 파싱에서 조용히 어긋나는 지점

Fluentd `json` 파서 문서는 파서의 기본값을 두 가지로 명시합니다. 첫째, `time_type`의 기본값이 `float`입니다. 둘째, Parse Section 문서에 따르면 `json`·`ltsv`·`regexp` 파서는 `time_key`의 기본값을 `time`으로 덮어씁니다.

이 두 기본값 때문에 다음과 같은 일이 벌어집니다.

- 애플리케이션 JSON에 `time` 필드가 없으면, 이벤트 시각은 현재 시각으로 채워집니다(Parse Section의 `estimate_current_event` 기본값 true). 로그 발생 시각과 수집 시각이 섞입니다.
- JSON에 `"time": "2024-01-01T10:15:00.067462556Z"`처럼 문자열이 들어 있는데 `time_type string`과 `time_format`을 주지 않으면 파싱 오류입니다. `filter_parser`는 이 레코드를 오류로 처리합니다.
- `keep_time_key` 기본값은 false라서, 파싱에 성공해도 원본 시각 필드는 레코드에서 사라집니다. 원문 필드를 남기고 싶으면 true로 설정합니다.
- 여러 형식의 시각이 섞여 들어오면 `time_type mixed`와 `time_format_fallbacks`를 쓸 수 있지만, 문서는 최악의 경우 N배 느려지는 성능 페널티를 명시합니다.

따라서 "애플리케이션 JSON의 어떤 필드가 시각인가"를 먼저 정하고, `time_key`·`time_type`·`time_format`·`keep_time_key`를 명시적으로 적는 편이 안전합니다.

### 3.4 파싱 실패 라인은 버리지 말고 격리한다

`in_tail` 입구에서 바로 `json` 파서를 쓰지 않고, 문자열 `log` 필드 안에 JSON이 들어 있는 형태(도커·CRI 로그 래퍼 등)라면 `filter_parser`로 나중에 파싱할 수 있습니다.

```xml
<filter app.**>
  @type parser
  key_name log
  reserve_data true
  remove_key_name_field true
  emit_invalid_record_to_error true
  <parse>
    @type json
    time_key time
    time_type string
    time_format %Y-%m-%dT%H:%M:%S.%N%z
  </parse>
</filter>
```

`filter_parser` 문서는 파싱에 실패한 레코드의 운명을 `reserve_data` 설정에 따라 다음처럼 설명합니다.

| 실패 유형 | `reserve_data false` (기본) | `reserve_data true` |
|---|---|---|
| `key_name` 필드가 없음 | 레코드 폐기 | 원본 레코드 통과 |
| 형식이 맞지 않음 | 레코드 폐기 | 파싱되지 않은 원본 통과 |
| 예상치 못한 오류 | 레코드 폐기 | 레코드 폐기 |

`emit_invalid_record_to_error`의 기본값은 true이며, 실패한 레코드는 `@ERROR` 라벨로 보내져 별도 저장소에 쌓을 수 있습니다. 다만 문서는 `reserve_data true`이면 파싱 실패 레코드가 다음 필터로도 통과하면서 동시에 `@ERROR`로도 복사된다는 점, `emit_invalid_record_to_error false`로 두면 오류 이벤트 없이 조용히 통과 또는 폐기된다는 점을 강조합니다. "조용히 사라지는 로그"를 막으려면 `@ERROR` 라벨에 파일 출력이라도 붙여 실패 원문을 남기는 것이 좋습니다.

```xml
<label @ERROR>
  <match **>
    @type file
    path /var/log/fluentd/failed/app
    append true
    <format>
      @type json
    </format>
  </match>
</label>
```

또한 문서는 `filter_parser`가 이미 쪼개진 이벤트를 받기 때문에 여러 줄을 한 레코드로 합칠 수 없다고 명시합니다. 멀티라인 처리는 3.6절처럼 입력 단계에서 해야 합니다.

### 3.5 필드 보강과 정리 — record_transformer

검색과 알림에 필요한 `service_name`, `env` 같은 필드를 수집기에서 붙이고, 필요 없는 메타데이터는 지울 수 있습니다. `filter_record_transformer`는 코어에 포함된 필터로, 문서는 레코드를 추가·삭제·수정할 때 가장 먼저 검토하라고 안내합니다.

```xml
<filter app.**>
  @type record_transformer
  <record>
    service_name ${tag_parts[1]}
    cluster_region ap-northeast-2
    log_schema_version v1
  </record>
  remove_keys host, $.kubernetes.pod_id
</filter>
```

| 문법 | 문서 기준 의미 |
|---|---|
| `${tag}` | 이벤트 태그 전체 |
| `${tag_parts[N]}` | 태그를 점으로 나눈 N번째 조각(0부터 시작) |
| `${record["key"]}` | 레코드 필드 값. 큰따옴표만 지원 |
| `remove_keys` | 삭제할 키 목록. `$.kubernetes.pod_id`처럼 중첩 필드 가능(v1.1.0+) |

문서가 경고하는 함정도 있습니다. `auto_typecast`(기본 true)는 값이 단일 플레이스홀더일 때만 원래 타입을 유지하므로 `${record["a"]}${record["b"]}`처럼 붙여 쓰면 문자열이 됩니다. `enable_ruby true`는 루비 표현식을 쓸 수 있지만 문서는 "역사적 이유로 너무 느리다"고 적으며 `record_modifier` 필터를 대안으로 안내합니다. 중첩 필드가 없을 수 있으면 `${record["top"]["nest"]}` 대신 `${record.dig("top", "nest")}`를 쓰라고 권고합니다(없으면 오류 대신 nil).

### 3.6 멀티라인 스택트레이스와 JSON Lines의 충돌

구조화 로그의 기본 단위는 "한 줄에 JSON 하나"입니다. 그런데 예외 스택트레이스는 여러 줄입니다. Spring Boot의 구조화 로깅은 스택트레이스를 JSON 문자열 필드 안에 이스케이프해 넣기 때문에 줄이 늘어나지 않습니다. 반면 레거시 텍스트 로그를 수집할 때는 다음 중 하나를 골라야 합니다.

- 텍스트 로그는 `in_tail`의 멀티라인 파서(`@type multiline`)로 먼저 합친 뒤, `filter_parser`로 `log` 필드를 JSON으로 파싱합니다. `in_tail` 문서는 `@type`에 `multiline`이 들어가면 멀티라인 모드로 동작하고, `multiline_flush_interval`로 마지막 방출 후 버퍼를 비우는 시간을 정한다고 설명합니다.
- 또는 애플리케이션에서 스택트레이스를 한 줄 문자열(예: `\n`을 이스케이프)로 내보내도록 바꿉니다. 구조화 로그를 새로 도입한다면 이쪽이 파이프라인을 단순하게 만듭니다.

JSON을 pretty-print하는 순간 멀티라인 문제가 JSON 파서 안으로 들어옵니다. 운영 환경에서는 JSON Lines를 지키는 것이 가장 저렴한 해법입니다.

---

## 4. Kubernetes 환경 — Fluent Bit로 수집하고 메타데이터 붙이기

### 4.1 Fluent Bit의 데이터 파이프라인

Fluent Bit 공식 문서는 자신을 "CNCF graduated 프로젝트이자 Fluentd 산하"라고 소개하며, 로그·메트릭·트레이스·프로파일을 처리하는 텔레메트리 에이전트로, 제약된 환경부터 복잡한 클라우드 인프라까지 다루고 네이티브 OpenTelemetry(OTLP) 수집·전달을 지원한다고 설명합니다. 노드의 에지 에이전트로도, 중앙 집계기로도 배포할 수 있습니다.

파이프라인은 문서 기준으로 `Input → Processors → Parser → Filter → Buffer → Routing → Output` 순서로 흐릅니다. Processors는 개별 입력·출력 플러그인에 붙어 태그 매칭 없이 동작하고 같은 스레드에서 실행되므로 필터보다 오버헤드가 작다고 문서는 설명합니다. 다만 프로세서는 YAML 설정에서만 구성할 수 있습니다.

### 4.2 tail 입력과 컨테이너 런타임 멀티라인

Kubernetes 노드에서는 `/var/log/containers/*.log`를 `tail` 입력으로 읽고, 컨테이너 런타임이 잘라 놓은 로그 조각을 멀티라인 파서로 이어 붙입니다. 문서에 따르면 `cri` 파서는 CRI-O 로그의 `_p` 필드가 완전한 줄(`F`)인지 부분 줄(`P`)인지 보고 이어 붙이며, `docker` 파서는 줄 끝 `\n` 유무로 완전·부분을 구분합니다.

```yaml
service:
  flush: 1
  log_level: info
  storage.path: /var/log/flb-storage/
  storage.type: filesystem
  storage.max_chunks_up: 128
  storage.backlog.mem_limit: 5M

pipeline:
  inputs:
    - name: tail
      tag: kube.*
      path: /var/log/containers/*.log
      multiline.parser: docker, cri
      db: /var/log/flb-storage/tail.db
      path_key: filename
      storage.type: filesystem

  filters:
    - name: kubernetes
      match: kube.*
      kube_url: https://kubernetes.default.svc:443
      merge_log: on
      merge_log_key: log_processed
```

`db` 파라미터는 모니터링 중인 파일과 오프셋을 SQLite 데이터베이스에 저장해 재시작 후 이어 읽게 하며, 플러그인마다 고유한 파일을 쓸 것을 권장합니다. `read_from_head` 기본값은 false이고, `refresh_interval` 기본값은 60초입니다. `buffer_max_size`를 넘는 긴 줄은 기본적으로 해당 파일 모니터링을 멈추므로, 긴 줄을 건너뛰고 계속 읽으려면 `skip_long_lines`를 켭니다.

### 4.3 kubernetes 필터 — Merge_Log가 하는 일

`kubernetes` 필터는 태그나 파일 경로에서 `pod_name`, `namespace_name`, `container_name`을 얻어 Kubernetes API(또는 kubelet)에서 메타데이터를 조회해 레코드에 붙입니다. 문서에 따르면 첫 레코드에서 API를 호출하고 결과를 `namespace`+`pod_name` 키의 메모리 캐시에 저장해 이후 같은 파드의 레코드는 캐시를 재사용합니다.

JSON 로그를 다룰 때 핵심은 `Merge_Log`입니다. 문서는 `Merge_Log`가 켜져 있을 때 `log` 필드 내용이 JSON 문자열 맵인지 확인해 맵 필드를 로그 구조에 펼친다고 설명합니다. 처리 순서는 다음 중 하나만 시도하며 연쇄 적용하지 않습니다.

| 순서 | 조건 | 동작 |
|---|---|---|
| 1 | 파드가 파서를 제안함 (`fluentbit.io/parser` 어노테이션, `k8s-logging.parser` 활성화 시) | 제안된 파서로 `log` 처리 |
| 2 | `merge_parser`가 설정됨 | 지정 파서로 `log` 처리 |
| 3 | 위 둘 다 없음 | `log` 내용을 JSON으로 시도 |

JSON 처리에 실패하면 `log` 값은 그대로 남습니다. `merge_log_key`를 지정하면 펼친 필드를 최상위가 아니라 지정한 키 아래에 넣습니다. `merge_log` 기본값은 Off, `labels` 기본값은 On이므로, JSON 로그를 필드로 검색하려면 `Merge_Log On`을 명시해야 합니다. 참고로 문서는 `log` 키 처리 전에 데이터 타입 충돌을 피하려고 Elasticsearch 출력에서 디코더(`Decode_Field_As`)를 쓰지 말라고 안내합니다.

### 4.4 Fluentd와 Fluent Bit — 무엇을 어디에 둘까

두 프로젝트는 경쟁 관계가 아니라 같은 생태계의 다른 층으로 문서에 소개됩니다. Fluent Bit 문서는 자신이 "Fluentd의 드롭인 대체가 아니라 관측성 전략을 보강한다"고 명시합니다.

| 관점 | Fluentd | Fluent Bit |
|---|---|---|
| 공식 소개 | CNCF 산하 오픈소스 로그 수집기, Ruby gem·패키지로 설치 | CNCF graduated, Fluentd 산하 텔레메트리 에이전트 |
| 강점 | 풍부한 코어 필터(`record_transformer`, `parser`, `grep` 등), 라벨 기반 라우팅 | 경량, 로그·메트릭·트레이스·프로파일, 네이티브 OTLP |
| 버퍼 | memory / file 버퍼 플러그인, 청크 키·재시도·secondary | memory / filesystem / 메모리 링 버퍼(`memrb`) |
| 전형적 배치 | 중앙 집계기, 복잡한 변환·라우팅 | 노드 에지 에이전트, 제약 환경, 클러스터 수집기 |

정답은 환경에 따라 다르지만, 문서를 기준으로 보면 "노드에서 가볍게 모아 Kubernetes 메타데이터를 붙이고, 중앙에서 스키마 보강·라우팅·보관을 한다"는 역할 분리가 두 문서가 설명하는 구조에 잘 맞습니다.

### 4.5 Fluent Bit의 버퍼링 모드와 백프레셔

Fluent Bit는 입력 레코드를 청크로 묶어 버퍼링하며, 문서 기준 평균 청크 크기는 약 2MB입니다. 버퍼링 모드는 입력 플러그인별로 정할 수 있습니다.

| 모드 | 저장 위치 | 데이터 손실 위험 | 특징 |
|---|---|---|---|
| `memory` | 메모리만 | 높음 | 가장 빠르고 오버헤드가 작음 |
| `filesystem` | 파일시스템(mmap) + 가능하면 메모리 사본 | 낮음 | `up`/`down` 청크, 느리고 오버헤드 큼 |
| `memrb` | 고정 크기 메모리 링 버퍼 | 중간 | 가득 차면 가장 오래된 청크를 버리고 새 데이터 수용 |

백프레셔가 걸렸을 때의 동작도 모드마다 다릅니다. 문서에 따르면 `memory` 모드에서 `mem_buf_limit`에 도달하면 입력 플러그인이 일시정지되고 `paused (mem buf overlimit)` 경고가 로그에 남습니다. `filesystem` 모드에서는 전역 `storage.max_chunks_up`에 도달하면 새 청크를 메모리로 올리지 않으며, 입력별 `storage.pause_on_chunks_overlimit`이 `on`이면 파일시스템 버퍼링까지 멈춥니다. 출력별 `storage.total_limit_size`에 도달하면 해당 출력 큐에서 가장 오래된 청크가 버려집니다. `memrb` 모드에서는 버린 청크 수와 바이트를 `memrb_dropped_chunks`, `memrb_dropped_bytes` 메트릭으로 추적할 수 있습니다.

또한 문서는 HTTP 계열 입력(`http`, `opentelemetry` 등)이 일시정지되면 연결을 받고 바로 닫아 클라이언트가 성공 응답을 받지 못하므로, 송신 쪽이 연결 실패 시 재시도하도록 설정해야 데이터가 유실되지 않는다고 경고합니다.

---

## 5. Fluentd 버퍼·재시도 — 로그를 잃지 않게 하는 설정

### 5.1 청크와 청크 키

Fluentd의 버퍼는 이벤트를 청크(chunk)로 묶어 flush합니다. `<buffer>`의 인자로 주는 청크 키가 묶는 기준을 정합니다.

| 청크 키 | 묶는 기준 | 주의점 |
|---|---|---|
| 없음 | 모든 이벤트를 한 청크에 | 단순 스트림 전송에 적합 |
| `tag` | 태그별 | 태그 수가 많아지면 청크가 많아짐 |
| `time` | `timekey` 구간별 (`timekey` 필수) | `timekey_wait` 기본값은 600초(10분) |
| 레코드 필드 | 필드 값별 | 키 종류가 너무 많으면 I/O 성능 저하 |

문서는 청크 키의 종류에 하드 리밋은 없지만 너무 많은 청크 키는 I/O 성능을 떨어뜨리고 자원 사용을 늘린다고 경고합니다. 또한 v1.19.3부터 `path` 같은 파라미터에 `${tag}`·`${key}` 플레이스홀더로 치환되는 값이 `../`나 `/`로 시작하면 `Fluent::UnrecoverableError`로 거부한다고 명시합니다. 태그나 레코드 값으로 파일 경로를 만드는 설정이라면 이 검증이 오히려 안전장치가 됩니다.

### 5.2 주요 버퍼 파라미터 기본값

Fluentd Buffer Section 문서에 적힌 기본값은 다음과 같습니다. 기본값을 모르고 설정을 비우면 장애 때 예상 못 한 동작이 나옵니다.

| 파라미터 | 기본값 | 의미 |
|---|---|---|
| `@type` | 출력 플러그인에 따라 memory 또는 file | 문서는 일반 워크로드에 file 버퍼를 권장 |
| `chunk_limit_size` | 8MB(memory) / 256MB(file) | 청크 하나의 최대 크기 |
| `total_limit_size` | 512MB(memory) / 64GB(file) | 버퍼 인스턴스 전체 한도 |
| `chunk_full_threshold` | 0.95 | `chunk_limit_size`의 95%에서 flush |
| `queued_chunks_limit_size` | 1 (`flush_thread_count`와 동일) | 대기 청크 수 제한 |
| `flush_mode` | time 키가 있으면 lazy, 아니면 interval | flush 시점 결정 |
| `flush_interval` | 60s | flush 확인 주기 |
| `flush_thread_count` | 1 | 병렬 flush 스레드 수 |
| `flush_at_shutdown` | file 버퍼는 false, memory 버퍼는 true | 종료 시 강제 flush 여부 |
| `compress` | text(무압축), gzip/zstd 선택 가능 | 청크 압축 |
| `overflow_action` | throw_exception | 버퍼가 꽉 찼을 때 동작 |
| `retry_timeout` | 72h | 실패 청크 재시도 최대 시간 |
| `retry_forever` | false | true면 재시도 한도 무시 |
| `retry_type` | exponential_backoff | 지수 백오프(기본 base 2, `retry_wait` 1s) |
| `retry_randomize` | true | 재시도 시각 무작위화로 동시 폭주 방지 |

지수 백오프 공식은 문서에 따르면 `c + c*b^1 + ... + c*b^(k-1) = c*(b^k - 1)/(b - 1)`이며, 기본값(`c=1s`, `b=2`)에서는 `2^k - 1`초가 됩니다. `retry_max_interval`을 주면 백오프 상한을 제한할 수 있습니다.

### 5.3 overflow_action 세 가지 비교

`total_limit_size`에 도달했을 때의 동작은 세 가지입니다. "로그를 절대 잃지 않는다"는 목표와 "수집기가 멈추지 않는다"는 목표가 정면으로 충돌하는 지점입니다.

| 값 | 동작 | 적합한 상황 | 리스크 |
|---|---|---|---|
| `throw_exception` (기본) | `BufferOverflowError`, 이벤트를 버퍼에 쓰지 않음. `@ERROR` 라벨이 있으면 그쪽으로 라우팅 | 상위 입력이 재시도·유실을 책임질 수 있을 때 | 입력 플러그인에 따라 이벤트 유실 |
| `block` | 버퍼에 공간이 생길 때까지 대기 후 재시도 | 배치성 작업, 유실이 곤란할 때 | 입력이 멈춤. 문서는 처리량 향상용으로 쓰지 말라고 명시 |
| `drop_oldest_chunk` | 가장 오래된 청크를 버리고 새 이벤트 수용 | 최신 로그가 더 중요할 때 | 오래된 로그 유실, 버린 청크는 복구 불가 |

문서는 `block`이 버퍼가 가득 찬 상태에서 종료되면 대기를 멈추고 `BufferOverflowError`를 낸다고 설명합니다. 어떤 값을 고르든, 버퍼가 꽉 찼다는 사실을 모니터링으로 알아야 대응할 수 있습니다.

### 5.4 out_forward의 전달 보장 — 기본값은 at-most-once다

Fluentd 노드 사이를 잇는 `out_forward` 플러그인 문서는 at-most-once와 at-least-once 의미론을 지원하며 **기본은 at-most-once**라고 명시합니다. 즉 기본 설정에서는 전달 중 손실이 허용됩니다. at-least-once로 바꾸려면 `require_ack_response true`를 설정해 목적지 `in_forward`의 ack를 기다리게 해야 합니다. 이때 `ack_response_timeout` 기본값은 190초입니다.

`out_forward`는 φ(phi) 누적 실패 감지기로 서버 장애를 판정하며, 장애 서버가 복구되면 몇 초 뒤 자동으로 다시 사용합니다. `<server>`에 `standby`를 붙이면 active-standby 구성이 되고, `weight`로 부하 분산 비율을 정합니다(기본 60). `<secondary>`를 두면 전달 실패 이벤트를 다른 목적지(예: 파일)로 보낼 수 있습니다.

```xml
<match app.**>
  @type forward
  require_ack_response true
  ack_response_timeout 190s
  send_timeout 60s
  recover_wait 10s
  hard_timeout 60s
  <server>
    name aggregator-a
    host 10.0.10.11
    port 24224
  </server>
  <server>
    name aggregator-b
    host 10.0.10.12
    port 24224
    standby
  </server>
  <secondary>
    @type file
    path /var/log/fluentd/forward-failed
    append true
  </secondary>
</match>
```

### 5.5 장애 시나리오별 결과

Fluentd의 Failure Scenarios 문서는 버퍼 설정에 따른 결과를 표로 정리합니다.

| 상황 | `buf_memory` | `buf_file` |
|---|---|---|
| Fluentd 프로세스가 죽음 | 버퍼 데이터 전부 유실 | 디스크에 남아 복구 후 재전송 시도 |
| 디스크 가득 참 / I/O 오류 | 해당 없음 | 버퍼 파일이 깨지거나 공간이 없으면 유실 |
| 출력 목적지 장애 | 버퍼 한도까지 받다가 새 로그 거부 | 디스크가 찰 때까지 계속 수용 후 재시도 |
| 재시도 한도 초과 | `retry_timeout`(기본 72h) 후 폐기 | 같음. `retry_forever true`면 무한 재시도 |

문서는 `buf_memory`가 성능이 좋은 대신 프로세스가 죽으면 데이터가 완전히 사라지는 트레이드오프를 갖는다고 명시합니다. 장애 추적용 로그라면 최소한 노드 로컬 전달 구간에 file 버퍼를 두는 편이 안전합니다.

### 5.6 완성 예시 — 노드 forwarder와 중앙 aggregator

앞의 내용을 합치면 다음 구조가 됩니다. 노드의 Fluentd는 JSON 파일을 읽어 필드를 보강하고 ack를 요구하며 중앙으로 보내고, 중앙의 Fluentd는 받은 이벤트를 일별 파일로 보관합니다.

```xml
# 노드 forwarder (fluent.conf)
<source>
  @type tail
  path /var/log/app/order-api.json
  pos_file /var/fluentd/pos/order-api.pos
  tag app.order-api
  follow_inodes true
  path_key source_file
  emit_unmatched_lines true
  <parse>
    @type json
    time_key @timestamp
    time_type string
    time_format %Y-%m-%dT%H:%M:%S.%N%z
    keep_time_key true
  </parse>
</source>

<filter app.**>
  @type record_transformer
  <record>
    service_name ${tag_parts[1]}
    env production
  </record>
</filter>

<match app.**>
  @type forward
  require_ack_response true
  <server>
    name aggregator-a
    host 10.0.10.11
    port 24224
  </server>
  <buffer tag>
    @type file
    path /var/fluentd/buffer/forward
    flush_mode interval
    flush_interval 5s
    flush_thread_count 2
    chunk_limit_size 8MB
    total_limit_size 4GB
    compress gzip
    overflow_action block
    retry_timeout 72h
    retry_max_interval 300s
  </buffer>
  <secondary>
    @type file
    path /var/log/fluentd/forward-failed
    append true
  </secondary>
</match>

<label @ERROR>
  <match **>
    @type file
    path /var/log/fluentd/failed/app
    append true
  </match>
</label>
```

```xml
# 중앙 aggregator (fluent.conf)
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>

<match app.**>
  @type file
  path /data/logs/${tag}/%Y%m%d
  append true
  <buffer tag,time>
    timekey 1h
    timekey_wait 5m
    timekey_use_utc true
  </buffer>
  <format>
    @type json
  </format>
</match>
```

`out_file` 문서에 따르면 `path`에 `${tag}`나 `%Y%m%d` 같은 플레이스홀더를 쓰려면 그 값을 청크 키(`<buffer tag,time>`)에 포함해야 합니다. 기본 `append`는 false라서 청크마다 별도 파일(`..._0`, `..._1`)이 만들어지고, 시간당 하나의 파일로 모으려면 위처럼 `append true`를 줍니다.

---

## 6. 운영 체크리스트 — 장애 추적이 빨라지는지 점검하는 질문

### 6.1 스키마

- 애플리케이션 로그에 시각·레벨·서비스·메시지·traceId·spanId가 필드로 존재하는가
- 레벨은 문자열과 숫자(SeverityNumber) 중 무엇으로 검색·정렬하는지 약속했는가
- ECS·GELF·Logstash·OTel 중 어느 필드 이름을 계약으로 삼았고, 중첩 필드 경로(`$.service.name` 등)를 수집기가 알고 있는가
- 예외 스택트레이스가 JSON 한 줄 안에 들어가는가, 크기 제한(`max-length`, `max-throwable-depth`)이 있는가
- MDC·Attributes에 민감 정보가 섞이지 않는가

### 6.2 파싱

- JSON Lines를 지키는가(pretty-print 금지)
- `time_key`·`time_type`·`time_format`·`keep_time_key`를 명시했는가. 기본 `time_key=time`, `time_type=float`에 기대고 있지 않은가
- `emit_unmatched_lines`와 `filter_parser`의 `emit_invalid_record_to_error`로 파싱 실패 라인이 격리되는가
- `@ERROR` 라벨의 실패 로그를 누군가 보고 있는가
- 로테이션 경로(`*`)에 `follow_inodes true`를 줬는가. `pos_file`을 여러 source가 공유하지 않는가

### 6.3 버퍼·전달

- 노드 로컬 버퍼가 file 타입인가, `total_limit_size`와 `overflow_action`을 의식적으로 골랐는가
- `out_forward`에 `require_ack_response`를 켰는가(기본 at-most-once)
- `retry_timeout`(기본 72h)이 지난 뒤 청크가 버려진다는 사실을 아는가. `retry_forever`·secondary가 필요한가
- 버퍼가 가득 찬 상태에서 `block`을 쓰면 입력이 멈춘다는 점을 감수했는가
- Fluent Bit를 쓴다면 `storage.max_chunks_up`·`storage.pause_on_chunks_overlimit`·`storage.total_limit_size`의 동작 차이를 알고 있는가

### 6.4 보안·비용

- 태그·레코드 값을 경로로 쓰는 설정이 v1.19.3+의 경로 검증에 걸리지 않는가
- `path_key`·`kubernetes.labels`처럼 카디널리티가 높은 필드를 검색 인덱스에 그대로 넣지 않는가
- `compress gzip`으로 버퍼·전송 크기를 줄였는가
- 청크 키 종류가 지나치게 많아 I/O 성능이 떨어지지 않는가

### 6.5 증상별 점검 표

| 증상 | 흔한 원인 | 먼저 볼 것 |
|---|---|---|
| JSON 로그인데 필드 검색이 안 됨 | `Merge_Log`가 꺼져 있거나 JSON이 문자열 `log` 안에 있음 | Fluent Bit `merge_log`, Fluentd `filter_parser` |
| 시각이 모두 수집 시각으로 보임 | `time_key`가 실제 필드명과 다름 | `<parse>`의 `time_key`·`time_type`·`time_format` |
| 일부 로그가 아예 안 보임 | 파싱 실패 줄이 기본 동작으로 폐기 | `emit_unmatched_lines`, `@ERROR` 라벨 |
| 장애 후 오래된 로그가 사라짐 | 버퍼 한도 초과·재시도 한도 초과 | `total_limit_size`, `overflow_action`, `retry_timeout` |
| 로그가 중복으로 보임 | `*` 경로 + 로테이션인데 `follow_inodes` 미설정 | in_tail `follow_inodes` |
| 수집기가 멈춘 듯 뒤처짐 | 백프레셔로 입력 일시정지 | Fluentd `block`/버퍼 크기, Fluent Bit `mem_buf_limit`·`storage.max_chunks_up` |

---

## 7. 마무리

구조화 로그는 필드 이름과 시각 형식을 파이프라인 전체에서 맞추는 일에서 시작합니다. OpenTelemetry Logs Data Model의 Timestamp·TraceId·SpanId·SeverityNumber를 기준으로 필드 셋을 정하고, Spring Boot의 내장 구조화 로깅으로 JSON Lines를 내보낸 뒤, Fluentd의 `json` 파서와 `time_key`를 그 필드에 맞추고, 파싱 실패는 `@ERROR`로 격리하고, file 버퍼와 `require_ack_response`로 전달 구간의 유실을 줄이면 장애 추적에 필요한 재료가 갖춰집니다.

반대로 기본값에 기대면 조용히 어긋납니다. `json` 파서의 기본 `time_key`는 `time`, `time_type`은 `float`, `out_forward`의 기본 의미론은 at-most-once, `overflow_action`의 기본은 예외, `retry_timeout`은 72시간입니다. 이 다섯 가지 기본값을 알고 설정에 명시적으로 적는 것만으로 "JSON으로 바꿨는데 로그가 더 안 보인다"는 상황의 대부분은 피할 수 있습니다.

---

## 참고 문서

- Fluentd 공식 문서 — Config File Syntax: `https://docs.fluentd.org/configuration/config-file`
- Fluentd 공식 문서 — Config: Parse Section: `https://docs.fluentd.org/configuration/parse-section`
- Fluentd 공식 문서 — Config: Buffer Section: `https://docs.fluentd.org/configuration/buffer-section`
- Fluentd 공식 문서 — Life of a Fluentd event: `https://docs.fluentd.org/quickstart/life-of-a-fluentd-event`
- Fluentd 공식 문서 — Parser json: `https://docs.fluentd.org/parser/json`
- Fluentd 공식 문서 — Input tail: `https://docs.fluentd.org/input/tail`
- Fluentd 공식 문서 — Filter parser: `https://docs.fluentd.org/filter/parser`
- Fluentd 공식 문서 — Filter record_transformer: `https://docs.fluentd.org/filter/record_transformer`
- Fluentd 공식 문서 — Output forward: `https://docs.fluentd.org/output/forward`
- Fluentd 공식 문서 — Output file: `https://docs.fluentd.org/output/file`
- Fluentd 공식 문서 — Failure Scenarios: `https://docs.fluentd.org/deployment/failure-scenarios`
- Fluent Bit 공식 문서 — What's Fluent Bit?: `https://docs.fluentbit.io/manual/about/what-is-fluent-bit`
- Fluent Bit 공식 문서 — Data pipeline: `https://docs.fluentbit.io/manual/data-pipeline`
- Fluent Bit 공식 문서 — Buffering: `https://docs.fluentbit.io/manual/data-pipeline/buffering`
- Fluent Bit 공식 문서 — Backpressure: `https://docs.fluentbit.io/manual/administration/backpressure`
- Fluent Bit 공식 문서 — Tail: `https://docs.fluentbit.io/manual/data-pipeline/inputs/tail`
- Fluent Bit 공식 문서 — Multiline parsing: `https://docs.fluentbit.io/manual/data-pipeline/parsers/multiline-parsing`
- Fluent Bit 공식 문서 — Kubernetes filter: `https://docs.fluentbit.io/manual/data-pipeline/filters/kubernetes`
- OpenTelemetry — Logs Data Model: `https://opentelemetry.io/docs/specs/otel/logs/data-model/`
- Spring Boot Reference — Logging: `https://docs.spring.io/spring-boot/reference/features/logging.html`
- Spring Boot Reference — Tracing: `https://docs.spring.io/spring-boot/reference/actuator/tracing.html`

---

Fluentd, FluentBit, 구조화로그, JSON로그, OpenTelemetry, SpringBoot, 로그파이프라인
