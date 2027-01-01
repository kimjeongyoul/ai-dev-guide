# [AI 서빙 8편] OpenAI API 429 rate_limit_exceeded·529 overloaded 해결: retry-after, exponential backoff, 토큰 사용량 점검

새벽 배치가 OpenAI API를 호출하는데, 어느 날부터 `openai.RateLimitError: Error code: 429`가 쏟아지기 시작합니다. 응답 본문에는 `rate_limit_exceeded`가 찍혀 있고, 급한 마음에 바깥에 재시도 루프를 하나 더 붙였더니 1분 뒤에는 429가 더 자주 나옵니다. 그런데 콘솔의 한도 화면을 열면 TPM은 그렇게까지 차 보이지 않고, 어떤 요청은 `503 server_is_overloaded`나 `529 overloaded`로 떨어집니다.

HTTP 429는 원인의 이름이 아니라 상태 코드일 뿐입니다. 같은 429 안에 분당 요청·토큰 한도(`rate_limit_exceeded`), 짧은 시간의 트래픽 급증(`slow_down`), 선불 잔액이나 지출 한도 소진이 함께 들어 있고, 재시도로 풀리는 것은 앞의 둘뿐입니다. 503과 529는 내 한도와 무관하게 모델 용량이 부족하다는 신호이며, OpenAI SDK는 이런 응답도 자기 방식으로 이미 재시도합니다. SDK가 무엇을 얼마나 기다리며 다시 보내는지 모른 채 재시도 루프를 겹치면 한 번의 작업이 몇 배의 요청으로 불어납니다.

본 아티클에서는 429 응답의 `error.code`로 원인을 가르는 법, 메시지의 `Limit`·`Used`·`Requested`를 읽는 법, openai-python v3.77.0과 openai-node v7.83.0이 실제로 구현한 재시도 대상과 백오프·`Retry-After` 처리, 직접 재시도 루프를 만들 때의 deadline과 jitter 설계, 503·529 과부하 대응, 그리고 응답 `usage`·스트리밍 사용량·`x-ratelimit-*` 헤더·Usage API로 토큰 사용량을 점검하는 방법을 분석합니다.

이 글의 근거는 2027-01-01에 확인한 OpenAI 공식 문서(Rate limits, Error codes, Troubleshooting API rate limits and 429 errors, Token counting, Prompt caching, Production best practices, API Reference의 Responses·Chat Completions·Usage·Costs)와 두 공식 SDK의 소스(openai-python v3.77.0의 `_base_client.py`·`_constants.py`·`_retry.py`, openai-node v7.83.0의 `client.ts`), Anthropic 오류 문서와 OpenAI Developer Community의 2026-09 스레드입니다. 필자가 실제 API 한도에 부딪히는 부하 실험이나 벤치마크를 돌려 수치를 측정한 것은 아니며, 본문의 응답 본문·헤더·로그는 형식을 설명하기 위한 예시입니다.

---

## 1. 429는 하나의 오류가 아니다: error.code로 원인을 가른다

### 1.1 상태 코드가 아니라 error.code를 먼저 본다

OpenAI API의 오류 응답 본문은 `message`, `type`, `param`, `code` 네 필드를 가진 `error` 객체입니다. SDK 예외 클래스는 429를 모두 `RateLimitError`로 묶지만, 그 안에는 다시 보내면 풀리는 것과 아무리 기다려도 풀리지 않는 것이 함께 들어 있습니다. 그래서 429를 받으면 상태 코드나 예외 클래스 이름에서 멈추지 말고 **응답 본문의 `error.code`까지 읽어야 합니다**.

아래는 TPM 한도에 걸렸을 때의 응답 본문 형식입니다. 조직 ID와 숫자는 예시입니다.

```json
{
  "error": {
    "message": "Rate limit reached for gpt-6-sol in organization org-xxx on tokens per min (TPM): Limit 30000, Used 28400, Requested 4200. Please try again in 5.2s.",
    "type": "tokens",
    "param": null,
    "code": "rate_limit_exceeded"
  }
}
```

`code` 값에 따라 대응이 갈립니다. 다시 시도해 볼 수 있는 429는 두 종류입니다.

| error.code | 의미 | 재시도 방법 |
| --- | --- | --- |
| `rate_limit_exceeded` | RPM·TPM·RPD·TPD 같은 한도 초과 | `Retry-After` 또는 백오프 후 재시도 |
| `slow_down` | 짧은 시간에 요청률이 너무 빨리 올라감 | 요청 속도를 낮추고 천천히 재시도 |

나머지 429는 재시도로 풀리지 않습니다. 공식 문서는 이런 코드를 `insufficient_quota`라는 넓은 `error.type` 아래에 둘 수 있다고 설명하므로, `type`만 보고 판단하면 안 됩니다.

- `credit_balance_exhausted`: 이 요청이 쓰는 선불 잔액이 소진됐습니다. 잔액을 채우기 전에는 재시도해도 소용없습니다.
- `organization_spend_limit_exceeded`: 조직의 월 하드 지출 한도에 도달했습니다. 한도를 조정하거나 월 초기화를 기다립니다.
- `project_spend_limit_exceeded`: 프로젝트에 설정한 지출 한도에 도달했습니다. 프로젝트 설정에서 한도를 바꿉니다.
- `api_key_spend_limit_exceeded`: 해당 API 키의 월 하드 지출 한도에 도달했습니다. 키 설정에서 한도를 바꿉니다.
- `organization_usage_limit_exceeded`: OpenAI가 조직에 배정한 승인 사용 한도에 도달했습니다. 지출 한도를 바꿔도 오르지 않으므로 사용 한도 상향을 요청해야 합니다.

공식 문서는 "과금·지출·쿼터 오류를 재시도해도 API 접근이 되살아나지 않는다"고 못 박습니다. 반대로 `rate_limit_exceeded`와 `slow_down`은 시간이 지나면 풀립니다. `slow_down`은 RPM·TPM 한도 안에 있어도 발생할 수 있는데, 한도를 다 써서가 아니라 트래픽이 너무 빠르게 늘었다는 뜻이기 때문입니다. 문서의 경험칙은 입력 토큰이 분당 100만 TPM에 이른 뒤에는 15분마다 50%를 넘게 늘리지 말라는 것입니다.

> 429를 만났을 때 첫 질문은 "얼마나 기다릴까"가 아니라 **"이 429가 기다리면 풀리는 종류인가"**입니다. `error.code`가 지출·잔액·사용 한도 코드라면 대기는 답이 아니고, 재시도 루프는 장애를 로그로만 남긴 채 시간을 버립니다.

### 1.2 메시지의 Limit, Used, Requested를 읽는 법

`rate_limit_exceeded` 메시지는 보통 어떤 한도에 걸렸는지와 현재 상태를 숫자로 보여 줍니다. 위 예시를 그대로 읽으면 TPM 한도가 30,000이고 이미 28,400을 썼으며 이 요청이 4,200을 요구해 한도를 넘었으니 5.2초 뒤에 다시 보라고 안내하는 것입니다. 같은 형식이 요청 한도에도 쓰입니다.

```text
Rate limit reached for organization org-xxx on requests per min (RPM): Limit 3000, Used 3000, Requested 1. Please try again in 20ms.
```

메시지의 단위 문구로 어느 한도인지 먼저 가릅니다.

| 메시지의 문구 | 한도 | 주로 줄이는 방법 |
| --- | --- | --- |
| `on requests per min (RPM)` | 분당 요청 수 | 동시 요청 수와 호출 빈도 |
| `on tokens per min (TPM)` | 분당 토큰 수 | 프롬프트 길이와 출력 토큰 상한 |
| `on requests per day (RPD)` | 하루 요청 수 | 작업 분산, 티어 상향 |
| `on tokens per day (TPD)` | 하루 토큰 수 | 작업 분산, 입력·출력 축소 |
| `images per minute (IPM)` | 분당 이미지 수 | 이미지 요청 동시성 |
| `Request too large for` | 한 요청이 한도 자체보다 큼 | 대기가 아니라 요청 크기 축소 |

마지막 줄이 중요합니다. `Request too large for ...`로 시작하는 429는 한 요청이 분당 한도를 통째로 넘어설 수 있다는 뜻이라, **아무리 기다려도 성공하지 않습니다**. 공식 문서도 `rate_limit_exceeded` 뒤의 조치로 "한 요청이 한도 전체를 넘으면 입력이나 출력 토큰 상한을 줄이라"고 안내합니다. 출력 상한을 실제 응답 크기보다 훨씬 크게 잡아 두면 쓰지 않을 토큰까지 한도 계산에 끼어들 수 있다는 점도 문서가 직접 경고합니다. Responses API는 `max_output_tokens`, Chat Completions는 `max_completion_tokens`가 그 상한이며, 추론 모델은 보이는 답변뿐 아니라 추론 토큰까지 함께 들어갑니다.

메시지 끝의 "Please try again in 5.2s"는 참고용 안내입니다. 클라이언트가 구현할 값은 응답 헤더의 `Retry-After`(또는 `retry-after-ms`)이고, 헤더가 없을 때만 자기 백오프로 넘어가는 것이 공식 문서의 순서입니다.

### 1.3 한도는 조직과 프로젝트에 걸리고, 더 짧은 창으로도 집행된다

콘솔의 TPM이 여유 있어 보이는데 429가 나는 일은 흔합니다. 공식 문서가 밝히는 한도의 성질은 다음과 같습니다.

- 한도는 사용자 개인이나 API 키가 아니라 조직과 프로젝트에 걸립니다. 같은 프로젝트에서 새 키를 만들어도 한도가 늘지 않습니다.
- 모델마다 한도가 다르고, 모델군이 한도를 공유하는 경우가 있습니다. 공유 한도에 묶인 모델은 어느 쪽을 호출해도 같은 TPM을 씁니다.
- GPT-5.5 같은 롱 컨텍스트 모델은 롱 컨텍스트 요청에 별도 한도가 있습니다.
- Batch API와 완료 창이 2시간 또는 8시간인 Background 요청은 일반 요청·토큰 한도와 별개로 "모델에 대기 중인 입력 토큰" 상한을 씁니다. 입력 토큰은 제출 시점에 계산되고 배치가 끝나면 한도에서 빠집니다. 기본 `soonest` 창의 Background 요청은 일반 한도를 씁니다.
- 한도는 표시된 간격보다 짧은 창으로도 집행됩니다. 지원 문서는 "분당 60회 한도가 1초 단위 창으로도 집행될 수 있어, 평균은 한도 아래여도 짧은 버스트가 429를 부릅니다"라고 설명합니다.
- **실패한 요청도 분당 한도에 포함됩니다**. 429를 받고 곧바로 다시 보내는 루프가 상황을 더 악화시키는 이유입니다.

한도 자체는 사용 등급(티어)에 따라 달라집니다. 2027-01-01 문서 기준 티어는 Free, Build, Launch, Grow 네 단계이고, 누적 크레딧 구매액에 따라 자동으로 올라갑니다.

| 티어 | 자격 | 월 사용 한도 |
| --- | --- | --- |
| Free | 허용 국가의 사용자 | 100달러 |
| Build | 누적 크레딧 구매 5달러 | 500달러 |
| Launch | 누적 크레딧 구매 100달러 | 5,000달러 |
| Grow | 누적 크레딧 구매 500달러 | 200,000달러 |

이 문서의 표준 한도 예시를 보면 Build 티어의 Astra·Sol·Terra 모델이 5,000 RPM, 1,000,000 TPM이고, Launch는 10,000 RPM, 4,000,000 TPM, Grow는 15,000 RPM, 40,000,000 TPM입니다. 실제 적용값은 모델과 시점에 따라 다르므로 Settings의 Organization > Limits 화면에서 확인해야 합니다. 월 사용 한도와 지출 한도는 별개이며, 지출 알림은 경고만 보내고 하드 지출 한도에 닿으면 해당 요청이 429로 거절됩니다.

> **한도는 키가 아니라 조직과 프로젝트에 걸리고, 실패한 요청도 한도에 포함된다.** 이 두 문장만 기억해도 "키를 새로 발급한다"거나 "429에서 바로 재시도한다"는 식의 대응이 왜 통하지 않는지 정리됩니다.

### 1.4 503 server_is_overloaded와 529 overloaded는 내 한도 문제가 아니다

과부하 응답은 429와 원인이 다릅니다. 2027-01-01 기준 OpenAI 오류 코드 문서는 모델 과부하를 `503`과 `service_unavailable_error` 타입, `server_is_overloaded` 코드로 정의합니다. 문서는 최근 응답 코드가 바뀌었다고 설명합니다. 예전에는 두 상황 모두 `503`과 `slow_down` 코드로 오던 엔드포인트가 있었는데, 이제는 트래픽 급증이 `429`와 `slow_down`으로, 모델 과부하는 `503`과 `server_is_overloaded`로 나뉜다는 것입니다. 비디오 요청도 과부하 시 예전에는 429였지만 지금은 503이라고 적혀 있습니다. 앱이 이전 응답 코드도 받을 수 있는 기간에는 두 코드를 모두 처리해야 합니다.

그렇다면 529는 무엇일까요. **2027-01-01 기준 OpenAI 공식 오류 코드 표에는 529가 없습니다.** Anthropic API는 과부하를 공식적으로 `529`와 `overloaded_error`로 문서화하고 있고, OpenAI Developer Community의 2026-09 스레드에는 Codex CLI 사용자가 `HTTP 529: service_unavailable_error: Our servers are currently overloaded`라는 응답을 받은 사례가 올라와 있습니다. OpenAI 지원 담당자는 그 스레드에서 모델이 일시적으로 과부하된 상태라며 공식 오류 코드 문서를 가리켰습니다. OpenAI 호환 게이트웨이나 프록시가 업스트림의 529를 그대로 전달하거나 529를 내는 경우도 있습니다. 정리하면 529는 "내가 한도를 넘었다"가 아니라 "지금 모델을 받을 용량이 없다"는 신호이고, `503 server_is_overloaded`와 같은 줄에 놓고 다루면 됩니다.

SDK 예외 클래스도 두 응답을 다르게 매핑합니다. 공식 문서에 따르면 Python은 429에 `RateLimitError`, 503에 `InternalServerError`를 던지고, Java는 `RateLimitException`과 `InternalServerException`을 씁니다. TypeScript와 Ruby도 429는 `RateLimitError`, 503은 `InternalServerError`입니다. 429만 잡는 예외 핸들러를 쓰고 있었다면 **503 과부하는 핸들러 밖으로 빠져나갑니다**. 5xx를 공통으로 받는지, 그리고 `error.code`를 읽는지 확인해야 합니다.

> 429 `rate_limit_exceeded`는 내 요청 속도를 줄이면 풀리고, **`503 server_is_overloaded`와 529는 내가 조용히 있어도 풀리지 않는 모델 용량 문제**입니다. 후자는 대기 시간을 늘리고, 대체 모델이나 Batch·서비스 티어를 검토하는 쪽이 맞습니다.

---

## 2. OpenAI SDK는 이미 재시도한다: 기본값과 실제 대기 시간

### 2.1 재시도 대상과 중단 신호

공식 SDK는 408, 409, 429, 500 이상 응답을 자동으로 재시도합니다. openai-python v3.77.0의 `_base_client.py`는 `_http_stop_reason`에서 `x-should-retry: false`면 중단, `true`면 재시도, 그다음으로 상태 코드가 408·409·429이거나 500 이상이면 재시도, 나머지는 중단으로 판정합니다. openai-node v7.83.0의 `shouldRetry`도 같은 순서입니다. 즉 **`503`과 `529`, `500`, `502`, `504`도 SDK 기본 재시도에 들어갑니다**.

**`x-should-retry` 헤더는 SDK 설정보다 우선합니다.** 429에도 이 헤더가 붙을 수 있고, 값이 `false`면 응답에 대기 시간이 적혀 있어도 SDK는 재시도하지 않고 오류와 요청 ID를 돌려줍니다. 다만 공식 문서는 "모든 과금 오류에 이 헤더가 붙는다고 가정하지 말라"고 합니다. .NET 2.15.0의 기본 재시도 정책은 이 헤더를 존중하지 않는다고 문서에 적혀 있습니다.

| SDK | 기본 재시도 횟수 | 설정 이름 |
| --- | --- | --- |
| Python | 2 | `max_retries` |
| TypeScript | 2 | `maxRetries` |
| Go | 2 | `option.WithMaxRetries` |
| Java | 2 | `maxRetries` |
| Ruby | 2 | `max_retries` |
| .NET | 3 | `ClientRetryPolicy` |

재시도 2회는 최초 시도를 포함해 최대 3번의 시도를 뜻합니다. 공식 문서는 이때 "성공하지 못한 요청도 분당 한도에 포함될 수 있다"고 다시 강조합니다.

### 2.2 백오프 공식은 0.5초에서 시작해 8초에서 멈춘다

`Retry-After` 헤더가 없을 때 SDK가 계산하는 대기 시간은 Python과 Node가 같습니다. openai-python의 `_constants.py`에는 `INITIAL_RETRY_DELAY = 0.5`, `MAX_RETRY_DELAY = 8.0`, `MAX_RETRY_AFTER_DELAY = 2 * 60`이 정의되어 있고, `_calculate_retry_timeout`은 다음처럼 계산합니다.

```python
# openai-python v3.77.0, _base_client.py (요약)
retry_after = self._parse_retry_after_header(response_headers)
if retry_after is not None and math.isfinite(retry_after) and 0 < retry_after <= MAX_RETRY_AFTER_DELAY:
    return retry_after

nb_retries = min(max_retries - remaining_retries, 1000)
sleep_seconds = min(INITIAL_RETRY_DELAY * pow(2.0, nb_retries), MAX_RETRY_DELAY)
jitter = 1 - 0.25 * random()
return sleep_seconds * jitter
```

openai-node의 `calculateDefaultRetryTimeoutMillis`도 `0.5 * 2^n`을 8초에서 자르고 `1 - Math.random() * 0.25`를 곱하는 같은 식입니다. 즉 지터는 계산값을 0%에서 25%까지 줄이는 방향으로만 붙습니다. 널리 쓰이는 full jitter(`0`에서 계산값 사이의 균등 분포)와는 다릅니다.

| 재시도 차수 | 계산값 `0.5 * 2^n` | 상한 적용 | 지터 적용 후 실제 대기 |
| --- | --- | --- | --- |
| 1회차 | 0.5초 | 0.5초 | 0.375초에서 0.5초 |
| 2회차 | 1.0초 | 1.0초 | 0.75초에서 1.0초 |
| 3회차 | 2.0초 | 2.0초 | 1.5초에서 2.0초 |
| 4회차 | 4.0초 | 4.0초 | 3.0초에서 4.0초 |
| 5회차 이후 | 8.0초 이상 | 8.0초 | 6.0초에서 8.0초 |

이 표에서 읽어야 할 점은 **기본 재시도 2회로는 총 대기가 1.1초에서 1.5초 수준**이라는 것입니다. TPM 한도가 꽉 차서 몇 초 뒤에 풀리는 상황이면 이 정도로는 부족할 수 있고, 그래서 SDK는 `Retry-After`가 오면 그 값을 우선합니다. **백오프는 어디까지나 서버가 대기 시간을 알려 주지 않았을 때의 안전판**입니다. 그리고 이 상한 8초는 `Retry-After`를 받을 때가 아니라 백오프를 계산할 때의 상한입니다.

### 2.3 Retry-After는 SDK마다 받아들이는 상한이 다르다

`Retry-After` 헤더는 초 단위 숫자나 HTTP 날짜 형식이고, OpenAI는 밀리초 단위의 `retry-after-ms` 헤더도 함께 줄 수 있습니다. 두 SDK 모두 `retry-after-ms`를 먼저 읽고, 없거나 쓸 수 없으면 `Retry-After`를 읽습니다. Python은 소수점이 있는 초 값도 받아들이고, 숫자가 아니면 HTTP 날짜로 해석합니다.

문제는 서버가 준 대기를 얼마나 받아들이느냐가 SDK마다 다르다는 것입니다. 공식 문서가 밝히는 내용은 다음과 같습니다.

| SDK | 서버 대기 허용 범위 | 범위를 넘는 `Retry-After`를 받으면 |
| --- | --- | --- |
| Python 3.74.1 이상 | 2분(120초) 이하 | 재시도하지 않고 오류 반환 |
| TypeScript 7.80.0 | 60초 이하 | 서버 값을 무시하고 자기 백오프로 대체 |
| Java 5.10.0 | 8초 (문서 예시) | 8초 뒤 재시도 |
| Ruby 1.18.0 | 8초 (문서 예시) | 8초 뒤 재시도 |
| Go 4.15.0 | 2분 이하 | 오류 반환 |
| .NET 2.15.0 | - | `x-should-retry` 헤더를 존중하지 않음 |

문서는 구체적인 예로 "`Retry-After: 90`일 때 TypeScript 7.80.0은 1초 안에 재시도할 수 있고, Java 5.10.0과 Ruby 1.18.0은 8초 뒤에 재시도하며, Python 3.74.1과 Go 4.15.0은 기본 설정에서 2분을 넘는 대기면 오류를 반환한다"고 적습니다. openai-node v7.83.0 소스에서도 `timeoutMillis > 60 * 1000`이면 서버 값을 버리고 계산된 백오프를 쓰는 것을 확인할 수 있습니다.

또 하나, 공식 문서는 **`x-ratelimit-reset-*` 헤더를 재시도 예약에 쓰지 말라고 명시합니다**. 그 헤더는 한도가 초기화되는 시점을 알려 줄 뿐, 재시도를 언제 보내도 되는지 알려 주는 값이 아니기 때문입니다. 재시도는 `x-should-retry`, `retry-after-ms`, `Retry-After` 순으로 판단하고, 없을 때만 백오프와 지터를 씁니다. 그리고 `x-should-retry: false`는 대기 시간보다 우선합니다.

> 서버가 90초를 달라고 했는데 TypeScript SDK가 1초 안에 다시 보낸다면 설정 문제가 아니라 **SDK의 60초 상한 때문**입니다. 긴 `Retry-After`가 자주 오는 환경이라면 SDK 재시도를 꺼 두고, 요청의 전체 deadline 안에서 대기 예산을 직접 관리하는 편이 낫습니다.

### 2.4 SDK 재시도와 내 루프가 겹치면 시도가 곱해진다

공식 문서는 직접 예를 듭니다. "워커가 3번 시도하고 각 시도마다 SDK가 2번 재시도하면, **하나의 작업이 9번의 요청**을 보낼 수 있다"는 것입니다. 여기에 재시도 실패 요청도 분당 한도에 포함된다는 성질이 겹치면, 429가 시작된 순간부터 재시도가 한도를 더 빨리 소진합니다. 공식 문서는 바깥 루프가 재시도를 관리한다면 첫 전송 전에 SDK 재시도를 꺼 두라고 안내합니다.

```python
from openai import OpenAI

client = OpenAI(max_retries=0)          # 모든 호출에 적용
client2 = client.with_options(max_retries=0)  # 특정 호출에만 적용
```

```typescript
import OpenAI from "openai";

const client = new OpenAI({ maxRetries: 0 });
// 또는 호출마다: client.responses.create({...}, { maxRetries: 0 })
```

반대로 SDK의 기본 재시도에 맡기기로 했다면 바깥에 비슷한 루프를 만들지 않는 편이 좋습니다. 공식 문서는 "대부분의 애플리케이션은 SDK 기본값을 그대로 쓰면 되고, 그래도 실패하면 다시 보내기 전에 오류 코드를 확인하라"고 적습니다.

### 2.5 실제로 얼마나 기다렸는지 콜백으로 확인한다

SDK의 재시도가 실제로 몇 번 일어났는지, 얼마를 기다렸는지는 콜백으로 볼 수 있습니다. Python 3.69.0 이상은 클라이언트를 만들 때 `on_retry`와 `on_call_finished`를 받고, TypeScript 7.74.0 이상은 `onRetry`와 요청별 `onCallFinished`를 받습니다. 보여 주는 값도 비슷합니다.

```python
from openai import OpenAI, RetryEvent, CallFinishedEvent

def on_retry(event: RetryEvent) -> None:
    print(
        f"HTTP {event.status_code} attempt {event.attempt} -> {event.next_attempt}/{event.max_attempts} "
        f"wait {event.planned_delay:.3f}s ({event.delay_source}) request_id={event.request_id}"
    )

def on_call_finished(event: CallFinishedEvent) -> None:
    print(
        f"{event.outcome} attempts={event.attempts_sent} retries={event.retries_sent} "
        f"waited={event.total_wait:.3f}s elapsed={event.elapsed:.3f}s"
    )

client = OpenAI(on_retry=on_retry, on_call_finished=on_call_finished)
```

`RetryEvent`에는 `status_code`, `attempt`, `next_attempt`, `max_attempts`, `server_delay`, `planned_delay`, `delay_source`(`retry-after-ms`, `retry-after`, `backoff` 중 하나), `request_id`가 들어 있습니다. `CallFinishedEvent`에는 `attempts_sent`, `retries_sent`, `total_wait`, `elapsed`, `outcome`, `stop_reason`이 들어 있습니다. 공식 문서는 "**각 HTTP 시도마다 요청 ID가 따로 있을 수 있다**"고 하므로, 로그에는 최종 요청 ID 하나만이 아니라 시도별 요청 ID를 남기는 편이 좋습니다. 스트림은 SDK가 스트림을 넘겨줄 때 성공으로 보고하므로, 스트림의 종료 이벤트를 확인한 뒤에 작업 완료로 세어야 합니다.

---

## 3. 직접 재시도 루프를 만든다면: Retry-After 우선, deadline, jitter

### 3.1 공식 문서가 정한 429 처리 순서

OpenAI Rate limits 문서는 워커가 직접 재시도를 관리할 때 각 HTTP 429에 대해 다음 순서를 적용하라고 적습니다.

1. 호출자가 취소했거나 시도 한도에 닿았거나, 요청을 안전하게 다시 보낼 수 없으면 멈춥니다. 이미 읽기 시작한 스트림은 절대 다시 보내지 않습니다.
2. `x-should-retry: false`면 대기 시간이 있어도 멈추고 오류와 요청 ID를 반환합니다. `true`는 취소·재전송 안전성·시도 한도를 덮어쓰지 못합니다.
3. 일시적 실패라면 유효한 `retry-after-ms`를 먼저, 그다음 `Retry-After`(초 또는 HTTP 날짜)를 씁니다. 둘 다 유효하지 않으면 상한이 있는 지수 백오프에 지터를 더합니다. 대기 값이 없다고 재시도 불가로 단정하지는 말고, `x-ratelimit-reset-*`는 재시도 예약에 쓰지 않습니다.
4. 대기가 deadline에 닿거나 넘으면 오류를 반환하거나 작업을 미룹니다. 예를 들어 남은 시간이 10초인데 서버가 90초를 요구하면, 일찍 재시도하지 말고 실패로 돌려줍니다.

이 순서에서 SDK 기본 동작과 다른 부분은 3번과 4번입니다. SDK는 3번의 헤더 우선 규칙을 따르지만, 4번의 "요청 전체 deadline"은 호출자가 정해 주어야 합니다. 공식 문서도 "**시도별 타임아웃은 작업 전체의 시간을 제한하지 않는다**"고 못 박습니다. Python SDK의 기본 타임아웃이 10분(연결 5초)이라는 점을 생각하면, 429가 이어지는 동안 한 요청이 몇 분씩 붙잡고 있을 수 있습니다.

### 3.2 Retry-After 파싱: 밀리초, 초, HTTP 날짜

직접 루프를 만든다면 헤더 파싱부터 정확해야 합니다. `retry-after-ms`는 밀리초 단위 숫자이고, `Retry-After`는 초 단위 숫자이거나 `Wed, 21 Oct 2026 07:28:00 GMT` 같은 HTTP 날짜입니다. 빈 문자열, 음수, `NaN`, `Infinity`, 숫자처럼 보이는 이상한 문자열을 걸러야 합니다.

```python
import email.utils
import math
import time


def parse_retry_after(headers) -> float | None:
    """retry-after-ms(밀리초)를 먼저, 없으면 Retry-After(초 또는 HTTP-date)를 읽는다."""
    raw_ms = headers.get("retry-after-ms")
    if raw_ms is not None:
        try:
            ms = float(raw_ms.strip())
            if math.isfinite(ms) and ms >= 0:
                return ms / 1000.0
        except ValueError:
            pass

    raw = headers.get("retry-after")
    if raw is None:
        return None
    raw = raw.strip()
    try:
        sec = float(raw)
        if math.isfinite(sec) and sec >= 0:
            return sec
    except ValueError:
        pass
    try:
        dt = email.utils.parsedate_to_datetime(raw)
    except (TypeError, ValueError):
        return None
    if dt.tzinfo is None:
        return None
    return max(0.0, dt.timestamp() - time.time())
```

HTTP 날짜 형식은 시간이 흐르는 동안 남은 시간이 줄어듭니다. 날짜를 파싱한 뒤 `timestamp() - time.time()`으로 남은 초를 다시 계산하면, 긴 대기를 여러 번 나눠 자는 사이에도 목표 시각이 흔들리지 않습니다. 반대로 숫자 초는 파싱한 시점의 상대 시간이므로, 자는 동안 다른 작업이 끼어들었다면 남은 시간을 줄여서 계산해야 합니다.

### 3.3 내 루프의 백오프와 지터 설계

`Retry-After`가 없을 때의 백오프는 다음 네 가지를 정하면 끝납니다. 시작값, 배수, 상한, 지터 방식입니다. SDK 기본값은 시작 0.5초, 배수 2, 상한 8초, 하향 지터 0%에서 25%입니다. 직접 만드는 워커라면 SDK보다 조금 더 길게 잡는 편이 안전합니다.

| 파라미터 | 권장 시작값 | 이유 |
| --- | --- | --- |
| 시작값 base | 0.5초에서 1초 | 짧은 혼잡은 빨리 회복하되, 첫 재시도가 폭주하지 않게 |
| 배수 factor | 2 | 지수 백오프의 표준 |
| 상한 cap | 8초에서 30초 | 분당 한도는 대개 수십 초 안에 회복 |
| 지터 | full 또는 equal jitter | 여러 워커가 같은 시각에 다시 몰리지 않게 |
| 최대 시도 | 3회에서 5회 | 시도 자체가 한도를 소모하는 비용 |
| 전체 deadline | 30초에서 60초 | 사용자 요청과 배치 작업의 지연 상한 |

지터 공식은 크게 세 가지로 정리됩니다.

| 방식 | 공식과 특징 |
| --- | --- |
| SDK 방식(하향) | `sleep * (1 - 0.25 * random())`, 계산값의 75%에서 100% 사이 |
| Equal jitter | `sleep * random.uniform(0.5, 1.0)`, 절반은 고정, 절반만 흔들림 |
| Full jitter | `random.uniform(0, sleep)`, 대기 시간이 0까지 내려갈 수 있음 |

어느 쪽이든 지터가 없을 때보다 워커들이 같은 순간에 다시 요청하는 정도가 줄어듭니다. SDK의 하향 지터는 계산값을 조금 줄이는 정도라서, 수십 개 워커가 동시에 429를 받은 상황에서는 재시도 시각이 여전히 서로 비슷합니다. [재시도 폭주(Retry Storm)와 서킷 브레이커](https://find-marshmello.tistory.com/321)에서 다룬 것처럼, 재시도가 장애를 키우는 경로는 대부분 "같은 시각에 같은 크기로 몰리는 트래픽"에서 나옵니다. **워커가 직접 루프를 만든다면 full jitter나 equal jitter로 흩어 두는 편이 좋습니다.**

### 3.4 deadline이 지나면 재시도하지 않고 실패를 돌려준다

재시도 루프에서 자주 빠지는 부분이 전체 deadline입니다. 시도마다 타임아웃을 10초로 걸었다고 해서 작업 전체가 10초 안에 끝나는 것이 아니라, 3번 시도하고 2번 기다리면 30초가 넘을 수도 있습니다. 공식 문서의 예처럼 **남은 시간이 10초인데 서버가 90초를 기다리라고 하면, 그 요청은 지금 실패로 돌려주거나 큐에 미뤄야 합니다**. 90초를 10초로 줄여 "일찍" 재시도하면 한도에 다시 부딪히고 요청 ID만 하나 더 쌓입니다.

```text
예: 전체 예산 30초, 최대 3회 시도
- 1차 시도: 즉시
- 429, Retry-After 2초: 남은 28초 > 2초이므로 2초 대기 후 2차 시도
- 429, Retry-After 없음: backoff 1초 * 지터 = 약 0.8초, 남은 25초이므로 대기 후 3차 시도
- 429, Retry-After 25초: 남은 시간보다 크므로 재시도하지 않고 오류와 요청 ID 반환
```

이때 오류와 함께 남겨야 할 값은 `x-request-id`, `error.code`, 마지막 `Retry-After`, 남은 deadline입니다. 고객 지원이나 OpenAI 지원 문의에 요청 ID가 필요하고, 사후 집계에서 어느 코드가 얼마나 났는지 볼 수 있습니다.

### 3.5 완성된 파이썬 재시도 래퍼

아래는 SDK 재시도를 끄고(`max_retries=0`) 직접 예산을 관리하는 예시입니다. 429의 지출·잔액 코드는 재시도하지 않고, `x-should-retry: false`면 즉시 멈추며, `Retry-After`가 있으면 그 값을 우선합니다. 5xx는 과부하를 포함해 재시도하지만, 스트림을 읽기 시작한 뒤에는 이 래퍼를 쓰지 않습니다.

```python
import logging
import random
import time

from openai import APIStatusError

log = logging.getLogger("openai.retry")

NON_RETRYABLE_429 = {
    "credit_balance_exhausted",
    "project_spend_limit_exceeded",
    "organization_spend_limit_exceeded",
    "api_key_spend_limit_exceeded",
    "organization_usage_limit_exceeded",
}
RETRYABLE_STATUS = {408, 409, 429}


def call_with_retry(
    fn,
    *,
    max_attempts: int = 3,
    total_budget: float = 30.0,
    base: float = 0.5,
    cap: float = 8.0,
):
    deadline = time.monotonic() + total_budget
    for attempt in range(1, max_attempts + 1):
        try:
            return fn()
        except APIStatusError as err:
            headers = err.response.headers
            if headers.get("x-should-retry") == "false":
                raise
            retryable = err.status_code in RETRYABLE_STATUS or err.status_code >= 500
            if not retryable:
                raise
            if err.status_code == 429 and err.code in NON_RETRYABLE_429:
                raise
            remaining = deadline - time.monotonic()
            if attempt >= max_attempts or remaining <= 0:
                raise
            server_delay = parse_retry_after(headers)
            if server_delay is not None:
                delay = server_delay
                source = "retry-after"
            else:
                sleep = min(cap, base * (2 ** (attempt - 1)))
                delay = sleep * random.uniform(0.5, 1.0)
                source = "backoff"
            if delay >= remaining:
                log.warning(
                    "deadline exceeded: need %.2fs, left %.2fs, status=%s code=%s request_id=%s",
                    delay, remaining, err.status_code, err.code, err.request_id,
                )
                raise
            log.warning(
                "openai retry attempt=%d status=%s code=%s delay=%.2fs source=%s request_id=%s",
                attempt, err.status_code, err.code, delay, source, err.request_id,
            )
            time.sleep(delay)
    raise RuntimeError("unreachable")
```

사용할 때는 SDK 재시도를 꺼 둔 클라이언트를 넘깁니다.

```python
client = OpenAI(max_retries=0)
response = call_with_retry(
    lambda: client.responses.create(
        model="gpt-6-luna",
        input="주문 요약을 한 문장으로 정리해 주세요.",
        max_output_tokens=300,
    ),
    max_attempts=3,
    total_budget=30.0,
)
```

여기서 한 가지 주의할 점이 있습니다. `client.responses.create(...)`를 감싸는 것은 응답을 받을 때까지이고, `stream=True`로 받은 뒤 스트림을 소비하는 동안에는 이 래퍼가 다시 보내지 않습니다. **스트리밍은 스트림을 읽기 시작하기 전의 HTTP 오류만 재시도 대상으로 삼아야 합니다.** 또한 타임아웃으로 "결과 미상"이 된 쓰기 요청은 다시 보내기 전에 결과를 확인해야 합니다. Responses API에는 공식 문서에 Idempotency-Key 헤더가 없으므로, 응답을 받기 전에 연결이 끊기면 같은 요청을 다시 보냈을 때 응답이 두 개 만들어지고 토큰도 두 번 과금될 수 있습니다. Background 모드(`background: true`)로 보냈다면 `GET /v1/responses/{id}`로 상태를 확인하는 편이 안전합니다.

---

## 4. 과부하(503 server_is_overloaded, 529)와 스트리밍 오류

### 4.1 503과 529는 재시도보다 재전송 안전성이 먼저다

공식 오류 코드 문서는 `503 server_is_overloaded`에 대해 다음 순서를 안내합니다.

1. 재전송해도 안전한 요청일 때만 재시도합니다. `x-should-retry: false`거나 호출자가 취소했으면 멈추고, 시도가 계속됐을 수 있는데 결과를 모르면 작업 기록을 확인합니다. **결과가 불확실할 때는 재시도하지 않습니다.**
2. 작업 하나에 deadline과 시도 한도가 있는 재시도 루프를 하나만 두고, 최초 전송과 모든 재시도를 그 안에 셉니다. 애플리케이션이 재시도를 예약한다면 첫 전송 전에 SDK 재시도를 꺼 둡니다.
3. `Retry-After-Ms`를 먼저 보고, 없거나 잘못됐으면 `Retry-After`(초 또는 HTTP 날짜)를 봅니다. 둘 다 유효하지 않으면 지수 백오프와 지터를 씁니다. 다음 시도가 deadline이나 시도 한도를 넘으면 멈추고, 그렇지 않으면 안내된 대기 시간을 온전히 기다립니다.
4. 오류가 계속되면 상태 페이지에서 진행 중인 장애가 있는지 확인합니다.

`x-should-retry: true`가 와도 취소, 재전송 안전성, 시도 한도는 그대로입니다. SDK가 `true`를 받았다고 해서 이미 읽은 스트림을 다시 보내거나, 결과가 불확실한 쓰기를 재전송해서는 안 됩니다.

### 4.2 대체 경로: 대체 모델, 서비스 티어, Batch API

503과 529는 내 요청 속도를 줄인다고 바로 풀리지 않습니다. 공식 문서가 제시하는 완화 수단은 다음과 같습니다.

- 대체 모델: 요청한 모델이 과부하면 다른 모델로 잠시 우회합니다. 응답 본문의 모델명과 오류 코드를 보고 자동 폴백을 둘 수 있습니다.
- 서비스 티어: `service_tier`에는 `default`, `flex`, `priority` 등이 있고, 프로젝트에서 허용된 티어만 선택할 수 있습니다. `flex`는 임시 용량 제약 때 `flex_unavailable` 코드를 돌려줄 수 있어 별도 처리가 필요합니다. 티어 선택이 프로젝트 제한에 걸리면 400 `invalid_request_error`가 납니다.
- Batch API: 즉시 응답이 필요 없는 대량 작업은 Batch API로 보내면 동기 요청 한도와 분리됩니다. 공식 문서는 "즉시 응답이 필요 없으면 Batch API로 대량 요청을 보내 동기 요청 한도에 영향을 주지 않게 하라"고 안내합니다.
- Background 모드: 완료 창이 2시간 또는 8시간인 Background 요청은 일반 요청·토큰 한도와 별도의 대기 입력 토큰 한도를 씁니다. 기본 `soonest` 창은 일반 한도를 그대로 씁니다.
- Enterprise 고객은 Scale Tier나 Reserved Tier를 검토할 수 있습니다. 이는 요청 단위 완화책이 아니라 용량 계약이므로, 위 1번에서 4번의 복구 절차를 대신하지 않습니다.

429와 503을 같은 재시도 루프에 넣을 때는 코드가 다르다는 점을 잊지 않아야 합니다. **429의 `rate_limit_exceeded`는 속도 문제라 대체 모델로 우회할 필요가 없고, 503의 `server_is_overloaded`는 다른 모델로 우회하는 것이 의미가 있습니다.** 루프 안에서 `error.code`를 보고 분기하면 두 응답을 같은 코드로 다루지 않게 됩니다.

### 4.3 스트리밍은 시작 전 오류만 재시도한다

공식 Rate limits 문서는 스트리밍 요청에 대해 "이 HTTP 오류 응답들은 스트림이 시작되기 전에 적용된다. 스트리밍이 시작된 뒤의 오류는 스트림 이벤트로 도착할 수 있으므로, **출력을 소비한 뒤에는 자동으로 요청을 재전송하지 말라**"고 적습니다. SDK 문서도 "이미 읽기 시작한 스트림은 절대 다시 보내지 말라"고 합니다.

이 말은 재시도 정책을 두 지점으로 나눠야 한다는 뜻입니다.

| 시점 | 재시도 가능 여부 | 판단 방법 |
| --- | --- | --- |
| 스트림 시작 전 HTTP 응답 | 가능 | status 429·5xx, `x-should-retry`, `Retry-After` 확인 |
| 스트림 시작 후 이벤트 오류 | 원칙적으로 불가 | 스트림 이벤트의 오류와 종료 상태 확인 |
| 사용자 취소 | 불가 | `x-should-retry: true`도 덮어쓰지 못함 |

스트림 이벤트로 오류를 받았을 때는, 이미 사용자 화면에 중간 결과가 나갔을 수 있으므로 같은 요청을 다시 보내면 사용자에게 같은 답변이 두 번 가거나 과금이 두 번 됩니다. 이 경우에는 사용자에게 재시도 버튼을 보여 주거나, 실패한 도구 호출을 별도 작업으로 남기는 편이 안전합니다. 공식 문서는 "스트림은 SDK가 스트림을 넘겨줄 때 성공으로 보고하므로 종료 이벤트까지 확인하라"고도 합니다.

### 4.4 동시성과 큐로 429를 만나기 전에 속도를 줄인다

레이트 리밋은 서버 쪽에서 공유되는 버킷이므로, 클라이언트 쪽에서도 보내는 양을 조절해야 합니다. 공식 문서는 워커들이 함께 쓰는 요청·토큰 한도 안에 머물도록 요청 속도를 조절하라고 안내합니다.

- 동시성 제한: 프로세스 안에서 세마포어나 워커 풀 크기로 동시 요청 수를 묶습니다. RPM이 60이면 초당 1건 수준이고, 순간 버스트가 1초 창 집행에 걸릴 수 있으므로 **평균보다 조금 낮게 잡습니다**.
- 토큰 예산: 평균 입력·출력 토큰에 동시 요청 수를 곱해 분당 토큰 예상치를 만들고, TPM 한도의 70%에서 80% 아래로 유지합니다.
- 큐와 순차 처리: 외부 API 호출을 하나의 큐로 모으면 레이트 리밋 상태를 한 곳에서 보고 페이싱할 수 있습니다.
- 작업 분류: 대화형 요청은 `priority`, 즉시 응답이 필요 없는 작업은 `flex`나 Batch로 보내 동기 한도 경쟁을 줄입니다.

계산은 단순한 산수입니다. 예를 들어 TPM 한도가 30,000이고 요청 하나가 입력 1,500과 출력 상한 500을 합쳐 2,000 토큰을 쓴다고 가정하면, 이론적으로 분당 15건입니다. 여기서 출력이 실제로 짧은데 상한만 2,000으로 잡혀 있으면 계산이 달라집니다. 이 숫자는 공식 한도가 아니라 대략치이므로, 실제 운영에서는 5.6절의 Usage API로 실측하고 응답 헤더의 남은 토큰으로 보정하는 편이 낫습니다.

### 4.5 재시도 폭주와 서킷 브레이커

429와 503이 섞여 쏟아질 때는 개별 요청의 재시도를 아무리 정교하게 만들어도 부족할 수 있습니다. 재시도가 늘어날수록 실패 요청이 한도를 더 갉아먹고, 503 비율이 높아지면 다른 모델로 우회하는 트래픽까지 겹치기 때문입니다. 이때는 **재시도 총량을 제한하는 재시도 예산(retry budget)과 서킷 브레이커를 함께 두는 편이 좋습니다**.

- 재시도 예산: 전체 요청 중 재시도가 차지하는 비율을 정합니다. 예를 들어 최근 1분 재시도가 원 요청의 10%를 넘으면 재시도를 줄입니다.
- 서킷 브레이커: 503·529·타임아웃 비율이 임계치를 넘으면 일정 시간 호출을 차단하고, 절반 열림 상태에서 조금씩 흘려보내 회복을 확인합니다.
- 폴백: 대체 모델이 있으면 서킷이 열린 동안 그쪽으로 보내고, 폴백도 실패하면 큐에 넣거나 사용자에게 지연을 알립니다.

이 두 패턴의 상태 전이와 수식은 [재시도 폭주(Retry Storm)와 서킷 브레이커](https://find-marshmello.tistory.com/321)에서 자세히 다뤘고, 서버 쪽 토큰 버킷·슬라이딩 윈도는 개발 블로그의 [Rate Limiting 알고리즘 비교](https://find-marshmello.blogspot.com/2026/12/rate-limiting.html)에서 정리했습니다. 이 글에서는 LLM API의 429·503·529에 맞춘 응답 코드 해석과 재시도 예산 연결만 짚습니다.

---

## 5. 토큰 사용량 점검: TPM 429의 절반은 사용량을 안 보고 보낸 요청에서 나온다

### 5.1 응답 usage 필드부터 읽는다

429의 메시지가 TPM을 가리킨다면, 다음에 볼 것은 실제로 요청이 얼마나 많은 토큰을 썼는지입니다. OpenAI는 모든 완료 응답에 `usage` 객체를 붙입니다. Responses API와 Chat Completions API는 `usage` 아래 필드 이름이 조금 다를 뿐 구조는 대응됩니다.

| 항목 | Responses API | Chat Completions API |
| --- | --- | --- |
| 입력 토큰 | `input_tokens` | `prompt_tokens` |
| 출력 토큰 | `output_tokens` | `completion_tokens` |
| 합계 | `total_tokens` | `total_tokens` |

세부 항목은 이름이 조금 깁니다. Responses API는 입력 상세로 `usage.input_tokens_details.cached_tokens`(캐시 읽기)와 `usage.input_tokens_details.cache_write_tokens`(캐시 쓰기), 출력 상세로 `usage.output_tokens_details.reasoning_tokens`를 가집니다. Chat Completions는 `usage.prompt_tokens_details.cached_tokens`, `usage.prompt_tokens_details.cache_write_tokens`, `usage.completion_tokens_details.reasoning_tokens`입니다.

읽을 때 주의할 점이 있습니다. **추론 토큰은 출력 토큰 안에 이미 포함된 값**이라 `output_tokens`에 `reasoning_tokens`를 더하면 안 됩니다. **캐시 토큰도 입력 토큰 안에 포함된 값**입니다. 공식 Usage API 문서는 `input_tokens`를 "캐시와 캐시 쓰기 토큰을 포함한 값"이라고 설명합니다. 즉 캐시 히트로 비용이 할인돼도 사용량 집계에는 그대로 입력 토큰으로 잡힙니다. 그래서 응답의 `usage`를 보면 실제 소비를, 청구서를 보면 할인된 금액을 보게 되는 차이가 생깁니다. `usage`는 응답이 아직 진행 중이거나 대기 중이면 `null`일 수 있습니다.

```json
{
  "usage": {
    "input_tokens": 36,
    "input_tokens_details": { "cached_tokens": 0, "cache_write_tokens": 0 },
    "output_tokens": 16,
    "output_tokens_details": { "reasoning_tokens": 0 },
    "total_tokens": 52
  }
}
```

### 5.2 스트리밍에서는 include_usage를 켜야 usage가 온다

Chat Completions를 `stream: true`로 호출하면 기본적으로 마지막 응답에도 `usage`가 오지 않습니다. 공식 API Reference는 `stream_options`에 `include_usage: true`를 주면 `data: [DONE]` 직전에 청크 하나를 더 보내고, **그 마지막 청크 하나에만 전체 요청의 토큰 통계가 담기며** `choices`는 항상 빈 배열이라고 설명합니다. 나머지 청크에도 `usage` 필드는 있지만 값은 `null`입니다.

```python
stream = client.chat.completions.create(
    model="gpt-6-luna",
    messages=[{"role": "user", "content": "이 로그의 원인을 요약해 주세요."}],
    stream=True,
    stream_options={"include_usage": True},
)

usage = None
for chunk in stream:
    if chunk.choices:
        delta = chunk.choices[0].delta.content
        if delta:
            print(delta, end="")
    elif chunk.usage is not None:
        usage = chunk.usage          # 마지막 청크: choices가 비어 있고 usage가 채워진다

print("\n", usage)
```

공식 문서는 스트림이 중단되거나 취소되면 전체 사용량이 담긴 마지막 usage 청크를 받지 못할 수 있다고 경고합니다. 스트리밍에서 토큰을 집계하려면 이 경우를 "0"이 아니라 "미상"으로 기록해 두어야 합니다. Responses API 스트리밍은 종료 이벤트인 `response.completed`의 응답 객체에 들어 있는 `usage`를 읽습니다.

### 5.3 보내기 전에 토큰을 세는 법: responses.input_tokens.count

프롬프트를 조립한 뒤 `characters / 4` 같은 어림짐작으로 토큰을 세면, 한국어처럼 문자 대비 토큰 비율이 다른 텍스트나 이미지·파일·도구 정의가 섞인 요청에서 크게 틀립니다. OpenAI는 **입력 토큰을 미리 정확히 세는 엔드포인트를 제공합니다**. `POST /v1/responses/input_tokens`이고, SDK에서는 `client.responses.input_tokens.count(...)`로 부릅니다.

```python
count = client.responses.input_tokens.count(
    model="gpt-6.3-astra",
    instructions="당신은 주문 로그를 요약하는 도우미입니다.",
    input=[{"role": "user", "content": "다음 주문 로그를 한 문단으로 요약해 주세요."}],
)
print(count.input_tokens)
```

공식 문서에 따르면 이 엔드포인트는 Responses API와 같은 입력 형식을 받아 텍스트, 메시지, 이미지, 파일, 도구, 대화 전체를 셀 수 있고, 메시지 역할과 경계 같은 형식 토큰까지 포함합니다. 로컬 토크나이저(tiktoken)는 이미지·파일을 지원하지 않고 도구 정의와 스키마가 더하는 토큰을 놓치므로, 정확한 값이 필요하면 이 API를 쓰라고 안내합니다. 입력 토큰을 셀 때는 `responses.create`와 같은 모델, 같은 입력을 쓰고 `instructions`나 도구 정의도 양쪽에 모두 넣어야 합니다. `max_output_tokens`는 세는 엔드포인트가 받지 않으므로 `responses.create`에만 넘깁니다. 구한 입력 토큰에 예상 출력 토큰을 더한 값이 모델의 컨텍스트 창 안에 들어와야 합니다.

### 5.4 출력 상한은 한도와 비용을 함께 예약한다

앞의 1.2절에서 본 것처럼, 출력 토큰 상한이 실제 응답보다 훨씬 크면 한도 계산에서 손해를 봅니다. 공식 문서는 "**출력 상한이 너무 높으면 레이트 리밋 오류가 날 수 있다**"고 적고, 지원 문서는 "긴 프롬프트와 불필요하게 큰 출력 토큰 허용치도 토큰 레이트 오류에 기여할 수 있다"고 설명합니다.

| 파라미터 | 사용하는 API | 포함 범위 |
| --- | --- | --- |
| `max_output_tokens` | Responses | 보이는 출력과 추론 토큰 |
| `max_completion_tokens` | Chat Completions | 보이는 출력과 추론 토큰 |
| `max_tokens` | 레거시 Completions | 출력 토큰 |

429 메시지의 `Requested` 값과 실제 `usage.output_tokens`를 비교해 보면 상한이 얼마나 과하게 잡혀 있는지 알 수 있습니다. 예를 들어 요청마다 `Requested`가 4,200인데 실제 출력이 평균 300토큰이라면, 상한을 낮추는 것만으로 같은 TPM에서 더 많은 요청을 처리할 수 있습니다. 추론 모델은 보이는 답이 짧아도 추론 토큰이 출력에 포함되므로 `reasoning_tokens`를 함께 보고 상한을 정해야 합니다.

### 5.5 응답 헤더로 남은 한도를 읽는다

응답 헤더에는 현재 한도 상태가 들어 있습니다. 공식 문서가 정리한 헤더는 다음과 같습니다.

- `x-ratelimit-limit-requests`(예: 60), `x-ratelimit-remaining-requests`(59), `x-ratelimit-reset-requests`(1s): 요청 한도, 남은 요청 수, 요청 한도 초기화까지 남은 시간입니다.
- `x-ratelimit-limit-tokens`(150000), `x-ratelimit-remaining-tokens`(149984), `x-ratelimit-reset-tokens`(6m0s): 토큰 한도, 남은 토큰, 토큰 한도 초기화까지 남은 시간입니다.
- `x-ratelimit-limit-project-tokens`(60000), `x-ratelimit-remaining-project-tokens`(57000), `x-ratelimit-reset-project-tokens`(3s): 프로젝트 단위 토큰 한도가 적용될 때 함께 옵니다.
- `x-should-retry`(false), `retry-after-ms`(56000), `Retry-After`(56): 재시도 중단 신호와 재시도까지의 대기 시간입니다. `Retry-After`는 초 숫자나 HTTP 날짜입니다.

**`x-ratelimit-reset-*` 값은 숫자가 아니라 `1s`, `6m0s` 같은 문자열입니다.** 남은 한도가 낮을 때 새 요청을 잠시 미루는 페이싱에는 쓸 수 있지만, 429를 받은 뒤 재시도 시각을 정하는 데는 쓰지 말라고 공식 문서가 명시합니다. `Retry-After`는 429 중 일시적인 레이트 리밋과 503 중 일시적인 모델 과부하에 붙을 수 있고, 쿼터나 과금처럼 사용자가 조치해야 하는 오류는 재시도로 풀리지 않는다는 점도 문서가 덧붙입니다.

SDK에서 원시 응답 헤더를 읽는 방법은 다음과 같습니다.

```python
raw = client.responses.with_raw_response.create(
    model="gpt-6-luna",
    input="다음 문장을 20자 이내로 요약해 주세요: ...",
    max_output_tokens=200,
)
print(raw.headers.get("x-ratelimit-remaining-tokens"))
print(raw.headers.get("x-ratelimit-reset-tokens"))
response = raw.parse()
print(response.usage)
```

### 5.6 조직·프로젝트 사용량은 Usage API와 Costs API로 본다

응답 하나의 `usage`는 그 요청의 사용량만 보여 줍니다. 프로젝트나 조직 전체에서 어느 모델·키·사용자가 한도를 소비하는지 보려면 Usage API를 씁니다. `GET /v1/organization/usage/completions`는 `start_time`(유닉스 초, 필수)부터의 사용량을 버킷 단위로 돌려줍니다.

- `bucket_width`는 `1m`, `1h`, `1d`를 지원하고 기본값은 `1d`입니다. `limit`은 버킷 수이며 `1d`는 기본 7 최대 31, `1h`는 기본 24 최대 168, `1m`은 기본 60 최대 1440입니다.
- `group_by`로 `project_id`, `user_id`, `api_key_id`, `model`, `batch`, `service_tier`, `api_source`, `completion_window`를 지정할 수 있습니다.
- 결과에는 `input_tokens`(캐시와 캐시 쓰기 포함), `output_tokens`, `num_model_requests`가 있고, `input_cached_tokens`, `input_cache_write_tokens`, `output_text_tokens` 같은 세부 필드도 함께 옵니다.

```bash
curl -s "https://api.openai.com/v1/organization/usage/completions?start_time=1798732800&bucket_width=1h&group_by=model&limit=24" \
  -H "Authorization: Bearer $OPENAI_ADMIN_KEY"
```

비용은 `GET /v1/organization/costs`로 봅니다. `bucket_width`는 `1d`만 지원하고, `group_by`로 `project_id`, `user_id`, `line_item`, `api_key_id`, `model_family`, `api_source`, `completion_window`을 지정할 수 있습니다. 결과의 `amount`에는 금액과 통화가, `line_item`에는 `gpt-6.3-astra, input_tokens` 같은 이름이 들어갑니다. 두 API 모두 조직 관리 키(`OPENAI_ADMIN_KEY`)로 호출합니다.

**Usage API는 집계용이라는 점을 기억해야 합니다.** 지금 막 보낸 요청이 한도에 얼마나 영향을 줬는지는 응답 헤더가 더 빠르게 보여 주고, 어제 어느 프로젝트가 한도를 태웠는지는 Usage API가 더 잘 보여 줍니다. 실시간 페이싱은 응답 헤더와 자체 로그로, 분석과 청구 대사는 Usage·Costs API로 나눠 쓰는 편이 낫습니다.

### 5.7 요청 하나하나에 usage를 붙여 로그를 남긴다

429를 해결하려면 "언제, 어떤 모델이, 어떤 코드로, 얼마나 기다렸고, 얼마나 썼는지"가 한 줄로 보여야 합니다. 최소한 다음 필드를 남깁니다.

| 필드 | 값 예시 | 쓰는 곳 |
| --- | --- | --- |
| 시각 | 2027-01-01T03:05:12Z | 대시보드, 한도 창과 맞춤 |
| 요청 ID | `req_abc123` | 지원 문의, 시도별 추적 |
| 모델 | `gpt-6-luna` | 모델별 한도 비교 |
| 시도와 대기 | 2회차, `retry-after` | SDK와 내 루프의 실제 동작 확인 |
| 상태와 코드 | `429`, `rate_limit_exceeded` | 원인 분류 |
| 입력과 캐시 토큰 | `input_tokens` 1820, 캐시 0 | TPM 429 분석 |
| 출력과 추론 토큰 | `output_tokens` 310, 추론 0 | 출력 상한 적정성 |
| 남은 한도 | 12400, reset 6m0s | 페이싱 보정 |

```json
{
  "ts": "2027-01-01T03:05:12Z",
  "request_id": "req_abc123",
  "model": "gpt-6-luna",
  "attempt": 2,
  "status": 429,
  "code": "rate_limit_exceeded",
  "delay_source": "retry-after",
  "delay_ms": 5200,
  "usage": {"input_tokens": 1820, "cached_tokens": 0, "output_tokens": 310, "reasoning_tokens": 0},
  "x_ratelimit_remaining_tokens": "12400",
  "x_ratelimit_reset_tokens": "6m0s"
}
```

**같은 요청을 재시도하면 HTTP 시도마다 요청 ID가 새로 붙을 수 있으므로**, `request_id`는 최종 한 건이 아니라 시도마다 남깁니다. 그리고 이 로그에서 "429 중 `rate_limit_exceeded`의 비율", "429 요청의 평균 입력 토큰", "재시도 후 성공까지 걸린 시간"을 뽑으면, 한도를 늘려야 하는지 코드를 고쳐야 하는지가 숫자로 갈립니다.

### 5.8 토큰을 줄이는 순서

토큰 사용량을 줄이는 일은 429 해결과 비용 절감이 같은 방향입니다. 공식 문서가 제시하는 순서대로 정리하면 다음과 같습니다.

1. 입력 정리: 반복 지시, 중복 예시, 쓰지 않는 컨텍스트를 덜어냅니다. 지원 문서는 "불필요한 지시와 반복 컨텍스트, 예시를 프롬프트에서 제거하라"고 안내합니다.
2. 출력 상한 조정: 실제 응답 크기에 맞게 `max_output_tokens`나 `max_completion_tokens`를 낮춥니다. 추론 모델은 추론 토큰까지 계산합니다.
3. 프롬프트 캐싱: 반복되는 프리픽스를 캐시하면 비용과 지연이 줄어듭니다. 다만 캐시에서 읽은 토큰도 `input_tokens`에 포함되는 사용량이라 TPM 자체가 줄어드는 것은 아닙니다.
4. 모델과 추론 강도 조정: 작업에 맞는 더 작은 모델이나 낮은 추론 강도(`reasoning.effort`)를 쓰면 같은 일에 더 적은 토큰을 씁니다.
5. Batch와 Background: 급하지 않은 작업은 Batch API나 완료 창이 긴 Background 요청으로 보내 동기 한도와 분리합니다.
6. 큰 입력의 분할: 한 요청이 한도를 넘는 `Request too large`라면 입력을 나누거나 요약한 뒤 보냅니다.

특히 3번은 오해하기 쉽습니다. **프롬프트 캐싱은 비용을 크게 줄이지만**(대부분 모델의 캐시 읽기 0.1배, 일부 GPT-6 계열 0.05배) 사용량의 `input_tokens`에는 캐시 토큰이 포함되므로, **TPM 한도 계산에서는 캐시 히트도 입력 토큰으로 잡힙니다**. 캐싱으로 latency와 비용을 줄이고, TPM은 출력 상한과 동시성으로 줄이는 식으로 나눠 접근해야 합니다.

---

## 6. 진단 절차와 체크리스트

### 6.1 5분 진단 순서

429나 503, 529를 만났을 때는 다음 순서로 봅니다.

1. 응답의 `status`, `error.type`, `error.code`, `x-request-id`, `x-should-retry`, `Retry-After`를 기록합니다. **상태 코드 하나만 로그에 남기지 않습니다.**
2. `error.code`가 `rate_limit_exceeded`나 `slow_down`인지, 지출·잔액·사용 한도 코드인지 가릅니다. 후자면 재시도 루프를 멈추고 결제나 한도 설정을 봅니다.
3. 메시지의 `Limit`, `Used`, `Requested`와 단위 문구로 RPM인지 TPM인지 판별합니다. `Request too large`면 요청 크기부터 줄입니다.
4. 응답 헤더의 `x-ratelimit-remaining-*`와 `x-ratelimit-reset-*`을 보고, Settings의 Organization > Limits에서 현재 티어와 모델별 한도를 확인합니다. 한도를 공유하는 모델이 있는지도 봅니다.
5. SDK 설정(`max_retries`, `maxRetries`)과 내 재시도 루프가 겹치는지 확인합니다. 콜백이나 로그에서 시도 횟수와 `delay_source`를 봅니다.
6. 응답 `usage`와 출력 상한, `responses.input_tokens.count` 결과를 비교해 한 요청이 예상보다 큰지 확인합니다. 추론 토큰과 캐시 토큰을 포함해 셉니다.
7. 503이나 529라면 상태 페이지에서 장애를 확인하고, 재전송해도 안전한 요청인지 먼저 판단한 뒤 대체 모델·서비스 티어·Batch를 검토합니다.

### 6.2 코드와 설정 체크리스트

- 429를 잡을 때 `error.code`까지 확인하는가? 지출·잔액·사용 한도 코드는 재시도하지 않는가?
- 503과 529를 처리하는가? Python에서 `InternalServerError`를 잡는가?
- SDK 재시도와 애플리케이션 재시도 중 하나만 쓰는가? 바깥 루프를 쓴다면 `max_retries=0`인가?
- `x-should-retry: false`를 대기 시간보다 먼저 보는가?
- `retry-after-ms`를 `Retry-After`보다 먼저 읽는가? HTTP 날짜 형식도 파싱하는가?
- 요청 전체의 deadline이 있는가? 남은 시간보다 긴 대기는 기다리지 않고 실패로 돌려주는가?
- 지터로 여러 워커의 재시도 시각을 흩는가?
- 이미 읽기 시작한 스트림을 다시 보내지 않는가? 스트리밍 오류는 스트림 시작 전과 후를 나눠 처리하는가?
- 타임아웃으로 결과가 불확실한 쓰기 요청을 확인 없이 다시 보내지 않는가?
- 스트리밍에서 `stream_options.include_usage`를 켜서 usage를 수집하는가?
- 출력 상한을 실제 응답 크기에 맞췄는가? 추론 토큰을 포함해 계산했는가?
- 요청별 로그에 요청 ID, 시도 횟수, `delay_source`, usage를 남기는가?

### 6.3 자주 하는 실수

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 429가 나서 재시도했더니 더 잦아짐 | 실패 요청도 한도에 포함되고 시도가 곱해짐 | SDK와 내 루프 중 하나만, 지터와 deadline 적용 |
| 잔액·지출 한도인데 계속 재시도 | `error.code`를 보지 않고 429를 모두 재시도 | 지출·잔액 코드는 즉시 실패 처리 |
| `Retry-After: 90`인데 1초 뒤 재시도 | TypeScript SDK의 60초 상한 | `maxRetries: 0`으로 두고 직접 예산 관리 |
| `x-ratelimit-reset` 시각에 맞춰 재시도 | 리셋 시각은 재시도 가능 시각이 아님 | `Retry-After`나 백오프 사용 |
| TPM은 남았는데 429 | 짧은 창 집행, 공유 한도, `slow_down`, 실패 요청 포함 | RPM·버스트·공유 모델 확인 |
| `Request too large`가 반복 | 한 요청이 한도보다 큼 | 입력 분할, 출력 상한 축소 |
| 스트림 중간 오류 후 중복 응답 | 이미 소비한 스트림을 재전송 | 스트림 시작 전 오류만 재시도 |
| 스트리밍 사용량이 비어 있음 | `include_usage` 미설정, 스트림 중단 | 옵션 켜기, 중단은 미상으로 기록 |
| 캐시를 켰는데 TPM이 그대로 | 캐시 토큰도 `input_tokens`에 포함 | 출력 상한과 동시성으로 TPM 관리 |

### 6.4 검증 범위

이 글의 수식과 기본값은 2027-01-01에 확인한 공식 문서와 SDK 소스에서 그대로 가져왔습니다. 비율과 산수 예시(예: TPM 30,000에서 요청당 2,000토큰이면 분당 15건)는 설명을 위한 계산이며 실제 한도나 측정값이 아닙니다. 필자는 실제 API 한도를 소진시키는 부하 실험이나 지연 벤치마크를 수행하지 않았으므로, "실측으로 얼마나 빨리 풀린다"는 식의 수치는 이 글에 없습니다. 실제 한도 값, 티어, 모델별 제한은 계정의 Limits 화면과 공식 문서에서 다시 확인해야 합니다.

---

## 7. 참고 문서

- [OpenAI, Rate limits](https://developers.openai.com/api/docs/guides/rate-limits): RPM·RPD·TPM·TPD·IPM, 티어, 헤더 표, 재시도 순서, `slow_down`과 `server_is_overloaded`
- [OpenAI, Error codes](https://developers.openai.com/api/docs/guides/error-codes): 429 코드 목록, 503 모델 과부하, Python 예외 타입 매핑
- [OpenAI Help Center, Troubleshooting API rate limits and 429 errors](https://help.openai.com/en/articles/5955604-troubleshooting-api-rate-limits-and-429-errors): 429 원인 분류, 짧은 창 집행, 재시도 지침
- [OpenAI, Token counting](https://developers.openai.com/api/docs/guides/token-counting): `responses.input_tokens.count`와 `POST /v1/responses/input_tokens`
- [OpenAI, Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching): 캐시 읽기·쓰기 요금, `cached_tokens`와 `cache_write_tokens`
- [OpenAI, Production best practices](https://developers.openai.com/api/docs/guides/production-best-practices): API 키, 지출 한도, 레이트 리밋 관리
- [OpenAI, Spend limits](https://developers.openai.com/api/docs/guides/spend-limits): 지출 알림과 하드 지출 한도
- [OpenAI, Flex processing](https://developers.openai.com/api/docs/guides/flex-processing): `flex_unavailable`와 임시 용량 제한
- [OpenAI, Batch API](https://developers.openai.com/api/docs/guides/batch): 동기 요청 한도와 분리되는 배치 처리
- [OpenAI, Background mode](https://developers.openai.com/api/docs/guides/background): 2h·8h 완료 창과 `soonest`
- [OpenAI API Reference, API Overview](https://developers.openai.com/api/reference/overview/): 디버깅 헤더와 레이트 리밋 헤더
- [OpenAI API Reference, Create a model response](https://developers.openai.com/api/reference/resources/responses/methods/create): Responses `usage` 구조
- [OpenAI API Reference, Create chat completion](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create): `stream_options.include_usage`, `prompt_tokens`·`completion_tokens`
- [OpenAI API Reference, Chat Completions streaming events](https://developers.openai.com/api/reference/resources/chat/subresources/completions/streaming-events/): `ChatCompletionChunk`와 `usage`
- [OpenAI API Reference, Usage API Completions](https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/usage/methods/completions): `/organization/usage/completions` 파라미터와 반환 필드
- [OpenAI API Reference, Costs API](https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/usage/methods/costs/): `/organization/costs`, `line_item`, `amount`
- [openai-python v3.77.0, _base_client.py](https://github.com/openai/openai-python/blob/v3.77.0/src/openai/_base_client.py): `_should_retry`, `_http_stop_reason`, `_calculate_retry_timeout`, `_retry_hint`
- [openai-python v3.77.0, _constants.py](https://github.com/openai/openai-python/blob/v3.77.0/src/openai/_constants.py): `DEFAULT_MAX_RETRIES=2`, `INITIAL_RETRY_DELAY=0.5`, `MAX_RETRY_DELAY=8.0`, `MAX_RETRY_AFTER_DELAY=120`
- [openai-python v3.77.0, _retry.py](https://github.com/openai/openai-python/blob/v3.77.0/src/openai/_retry.py): `RetryEvent`, `CallFinishedEvent`, `rate_limit_retry_budget`
- [openai-python v3.77.0, retries 예제](https://github.com/openai/openai-python/blob/v3.77.0/examples/retries.py): `on_retry`, `on_call_finished` 사용 예
- [openai-node v7.83.0, client.ts](https://github.com/openai/openai-node/blob/v7.83.0/src/client.ts): `shouldRetry`, `retryRequest`, `calculateDefaultRetryTimeoutMillis`
- [openai-node v7.83.0, retries 예제](https://github.com/openai/openai-node/blob/v7.83.0/examples/client/retries.ts): `onRetry`, `onCallFinished`
- [Anthropic, Errors](https://platform.claude.com/docs/en/api/errors): 529 `overloaded_error` 문서
- [OpenAI Developer Community, Service_unavailable_error](https://community.openai.com/t/service-unavailable-error/1395725): Codex CLI의 HTTP 529 `service_unavailable_error` 사례
- [OpenAI Status](https://status.openai.com/): 진행 중인 장애 확인
- [AI 서빙 7편, vLLM CUDA out of memory 해결](https://find-marshmello.tistory.com/314)
- [AI 서빙 6편, Speculative Decoding](https://find-marshmello.tistory.com/302)
- [AI 서빙 1편, vLLM과 PagedAttention](https://find-marshmello.tistory.com/286)
- [백엔드 심화, 재시도 폭주(Retry Storm)와 서킷 브레이커](https://find-marshmello.tistory.com/321)
- [Rate Limiting 알고리즘 비교, 토큰 버킷부터 슬라이딩 윈도까지](https://find-marshmello.blogspot.com/2026/12/rate-limiting.html)
