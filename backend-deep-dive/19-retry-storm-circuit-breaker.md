# [백엔드 심화] 재시도 폭주(Retry Storm)와 서킷 브레이커: exponential backoff, jitter, 상태 전이 설계

결제 API가 느려지기 시작하면 타임아웃이 늘고, 클라이언트는 실패한 요청을 같은 순간에 다시 보냅니다. 재시도 한 겹은 일시적 실패를 가려 주지만, 여러 계층에 걸쳐 겹치면 트래픽이 몇 배에서 수백 배로 불어나 아직 살아 있던 의존 서비스를 완전히 무너뜨립니다. 장애가 시작될 때는 재시도가 도움이 되지만, 장애가 길어지면 같은 재시도가 회복을 막는 주범이 됩니다.

본 아티클에서는 재시도가 장애를 증폭시키는 경로를 시작으로, exponential backoff와 jitter의 수식과 구현체별 기본값, 재시도 총량을 제한하는 retry budget, 서킷 브레이커의 상태 전이(CLOSED, OPEN, HALF_OPEN) 설계와 재시도와의 조합 순서까지 분석합니다. 이 글에 나오는 기본값과 공식은 2027-01-01 기준 공식 문서와 소스 코드(Resilience4j v2.4.0, Envoy 1.41 문서, gRPC A6 제안, AWS SDK 문서, AWS Builders' Library, HotOS 2021 논문)에서 확인했으며, 직접 부하 실험이나 벤치마크를 돌린 결과는 없습니다. 전파 배수와 토큰 계산은 문서에 적힌 공식을 그대로 적용한 산수입니다.

> 이 글은 이전 글 [레이어별 재시도 설계](https://find-marshmello.tistory.com/183)와 [Retry Backoff 알고리즘 예제](https://find-marshmello.tistory.com/115)의 다음 단계입니다. 그 글들이 "어디에, 어떤 간격으로 재시도를 걸 것인가"를 다뤘다면, 여기서는 "재시도가 왜 장애를 키우는가, 총량을 어떻게 제한하는가, 서킷 브레이커를 어떤 조건으로 열고 닫는가"를 다룹니다. 서킷 브레이커의 기본 개념만 필요하다면 [서킷 브레이커 패턴](https://find-marshmello.tistory.com/166)과 [Spring Cloud Circuit Breaker](https://find-marshmello.tistory.com/168)를 먼저 보셔도 좋습니다.

---

## 1. 재시도 폭주는 어떻게 장애를 만드는가

### 1.1 재시도는 계층마다 곱해진다

재시도는 "내 요청을 조금 더 중요한 요청으로 취급해 달라"는 주장입니다. AWS Builders' Library의 글 "Timeouts, retries, and backoff with jitter"는 이 표현을 빌려 재시도를 **이기적인(selfish)** 동작이라고 부릅니다. 실패가 드물 때는 문제가 없지만, 실패 원인이 과부하일 때는 재시도가 걸어 둔 서버의 시간을 더 많이 쓰게 만들고, 원래 장애가 끝난 뒤에도 부하를 높게 유지해 회복을 늦춥니다.

가장 단순한 계산이 재시도 증폭(retry amplification)입니다. AWS 글은 다섯 계층짜리 호출 스택에서 각 계층이 세 번씩 시도하면 데이터베이스 부하가 **243배**로 커진다고 설명합니다. 맨 아래 데이터베이스가 느려지기 시작하면 그 위의 각 계층이 실패를 재시도하고, 한 계층의 세 번 시도가 다음 계층에서는 아홉 번, 다시 스물일곱 번으로 불어납니다.

| 호출 계층 수 | 계층당 시도 3회일 때 최하단 도달 요청 | 계층당 시도 2회일 때 최하단 도달 요청 |
|---|---|---|
| 1 | 3 | 2 |
| 2 | 9 | 4 |
| 3 | 27 | 8 |
| 4 | 81 | 16 |
| 5 | 243 | 32 |

표만 보면 "그럼 재시도를 맨 위 한 곳에만 걸면 되겠네"로 끝나지만, 현실의 마이크로서비스는 게이트웨이, 서비스 메시, HTTP 클라이언트 라이브러리, SDK, 비동기 큐 컨슈머처럼 여러 계층에 각각 재시도 정책이 들어가기 쉽습니다. 그래서 AWS 글의 권고는 낮은 비용의 제어 평면·데이터 평면 호출에서는 **한 지점에서만 재시도**하라는 것입니다. 남는 계층의 재시도는 꺼야 한다는 뜻입니다.

> 재시도를 설계할 때 첫 질문은 "몇 번 재시도할까"가 아니라 "이 호출 경로에서 재시도가 몇 겹으로 겹치는가"입니다. 겹친 재시도는 설정을 더하는 것이 아니라 곱하는 것입니다.

### 1.2 캡된 지수 백오프만으로는 동기화를 깨지 못한다

재시도 간격을 지수로 늘리면 상대적으로 안전해 보이지만, AWS Architecture Blog의 "Exponential Backoff and Jitter"(2015)는 캡된 지수 백오프(capped exponential backoff)만으로는 부족하다고 보여 줍니다. 모든 클라이언트가 같은 간격 공식을 쓰면, 실패한 호출들이 여전히 같은 시각에 뭉쳐서 다시 경쟁합니다. 지수 백오프는 호출 사이에 아무도 경쟁하지 않는 빈 시간을 만든 것뿐이고, 경쟁 자체를 줄이지 못합니다.

해법은 jitter, 즉 **무작위 편차**입니다. AWS는 낙관적 동시성 제어(OCC) 경합을 단순 시뮬레이션(네트워크 지연 평균 10ms, 분산 4ms)으로 돌려 100개 클라이언트가 같은 행을 갱신하는 상황에서 jitter를 넣으면 호출 수가 절반 이상 줄었다고 보고합니다. 이 시뮬레이션은 AWS가 자기 모델로 돌린 결과이고, 우리 시스템의 수치가 아닙니다.

같은 원리가 캐시에도 있습니다. TTL이 같은 캐시가 동시에 만료되면 요청이 한꺼번에 DB로 몰리는 캐시 스탬피드가 됩니다. [Cache Stampede 방어 전략](https://find-marshmello.blogspot.com/2026/12/cache-stampede-db.html)에서 TTL에 무작위 편차를 더하는 것과, 여기서 재시도 간격에 jitter를 더하는 것은 같은 문제를 푸는 같은 도구입니다.

### 1.3 메타스테이블 실패: 트리거가 사라져도 복구되지 않는다

재시도가 가장 무서운 형태는 잠깐의 장애가 **끝난 뒤에도 시스템이 나쁜 상태에 머무는** 경우입니다. HotOS 2021 논문 "Metastable Failures in Distributed Systems"(Bronson 등)는 이런 실패 모드를 메타스테이블 실패라 부르고, 트리거(계기)와 유지 효과(sustaining effect)를 구분합니다. 트리거는 네트워크 순단이나 배포처럼 한 번 지나가는 사건이고, 유지 효과는 사건이 끝난 뒤에도 부하를 높게 붙잡아 두는 피드백 루프입니다. 논문은 요청 재시도를 가장 흔한 유지 효과로 꼽습니다.

논문이 든 예를 따라가 보겠습니다.

- 데이터베이스는 초당 300건(QPS) 미만이면 100ms 안에 응답하지만, 그 이상이면 지연이 한 자릿수 배로 늘어납니다.
- 웹 애플리케이션은 정상 상태에서 초당 280건을 데이터베이스로 보내고, 1초 안에 응답이 없으면 한 번 더 재시도합니다.
- 애플리케이션과 데이터베이스 사이 스위치에 10초 장애가 생겼다가 복구되면, 그동안 손실된 패킷과 재시도가 한꺼번에 도착합니다.
- 데이터베이스 지연이 1초를 넘는 순간부터 모든 요청이 재시도되므로, 부하는 초당 560건으로 두 배가 됩니다. 데이터베이스는 300건 아래로 내려가야 지연이 회복되는데, 부하가 내려가지 않으니 영원히 회복하지 못합니다.
- 논문의 모델에서 이 상태를 벗어나려면 부하를 초당 150건 아래로 줄이거나, 재시도를 초당 20건 미만으로 제한해야 했습니다.

여기서 중요한 것은 데이터베이스가 잘못된 것도 아니고 트리거가 계속되는 것도 아니라는 점입니다. **재시도 정책 자체가 회복 조건을 막고 있습니다.** 그래서 장애 대응 중에 "일단 재시도를 끈다" 또는 "호출을 차단한다"는 조치가 실제로 회복을 앞당기는 경우가 많습니다.

### 1.4 다시 보내면 안 되는 실패와 멱등성

재시도 폭풍을 줄이는 가장 값싼 방법은 **재시도할 필요가 없는 실패를 재시도하지 않는 것**입니다. HTTP는 4xx(클라이언트 오류)와 5xx(서버 오류)를 구분하며, RFC 9110의 9.2.2절은 GET, PUT, DELETE처럼 멱등(idempotent)한 메서드를 따로 정의합니다. 400, 401, 403, 404, 422처럼 요청 자체가 잘못된 실패는 다시 보내도 같은 결과가 나오므로 즉시 실패로 돌려야 합니다. 반대로 429와 503은 시간이 지나면 풀릴 수 있고, 502, 504, 연결 리셋, 타임아웃은 재시도 가치가 있습니다.

멱등하지 않은 작업은 재시도 자체가 위험합니다. 주문 생성이나 결제 승인은 타임아웃이 났다고 해서 서버에서 처리되지 않았다는 보장이 없습니다. 이 경우 재시도하려면 [멱등성 키(Idempotency-Key) API](https://find-marshmello.tistory.com/300)처럼 같은 요청을 두 번 보내도 결과가 한 번만 반영되게 만드는 장치가 먼저 있어야 합니다. [SAP OData 연동 패턴](https://find-marshmello.tistory.com/309)의 6.3절에서도 재시도·서킷 브레이커·벌크헤드를 함께 다루며, 타임아웃으로 실패한 쓰기 요청을 그대로 재시도하면 ERP에 전표가 두 장 생긴다고 경고합니다.

정리하면 재시도 가능 여부는 다음 세 질문으로 결정됩니다.

- 이 작업은 같은 요청을 두 번 처리해도 결과가 같은가(멱등성 또는 멱등성 키가 있는가)?
- 이 실패는 시간이 지나면 풀리는 종류인가(일시적 오류인가)?
- 지금 이 의존 서비스는 과부하 상태인가(재시도가 도움이 아니라 부담이 되는가)?

세 번째 질문에 대한 판단을 코드로 옮긴 것이 다음 장의 backoff와 jitter, 그리고 3장의 retry budget입니다.

---

## 2. Backoff와 jitter 설계

### 2.1 Capped exponential backoff

가장 기본이 되는 공식은 시도가 늘어날수록 대기 시간을 지수로 늘리되, 상한(cap)을 두는 것입니다. 구현체마다 시도 번호를 0부터 세느냐 1부터 세느냐가 달라서 지수 표기가 조금씩 다르지만, 의미는 "첫 대기는 base, 실패할 때마다 배수만큼 늘리고 cap에서 자른다"로 같습니다.

```text
sleep(attempt) = min(cap, base * multiplier^(attempt - 1))

base = 200ms, multiplier = 2, cap = 5s 일 때
attempt 1: 200ms
attempt 2: 400ms
attempt 3: 800ms
attempt 4: 1,600ms
attempt 5: 3,200ms
attempt 6: 5,000ms (cap)
attempt 7: 5,000ms (cap)
```

이 공식만 쓰면 두 가지 문제가 남습니다. 첫째, cap에 닿은 뒤에는 모두 같은 간격으로 계속 재시도하므로 "고정 간격 재시도"로 돌아갑니다. 둘째, 처음 몇 번의 대기 값이 모든 클라이언트에 똑같습니다. 그래서 cap에 닿기 전에도, 닿은 뒤에도 동기화가 생깁니다. 그래서 AWS 글은 "재시도 횟수를 제한하고, cap에 닿으면 포기하라"고 말하지만, 그 포기를 여러 계층이 각자 하면 1.1절의 곱셈이 다시 시작됩니다.

### 2.2 jitter 알고리즘 세 가지

AWS Architecture Blog(2015)는 지수 백오프에 무작위성을 섞는 세 가지 방식을 제시했고, 이 이름들이 사실상 업계 표준이 됐습니다.

```text
1) Full Jitter
   sleep = random_between(0, min(cap, base * 2^attempt))

2) Equal Jitter
   temp  = min(cap, base * 2^attempt)
   sleep = temp / 2 + random_between(0, temp / 2)

3) Decorrelated Jitter
   sleep = min(cap, random_between(base, sleep * 3))
   (sleep은 직전에 실제로 잔 시간)
```

| 알고리즘 | 대기 범위 | 장점 | 주의점 |
|---|---|---|---|
| Full Jitter | 0 ~ cap | 재시도를 가장 넓게 분산 | 0ms에 가까운 재시도가 나올 수 있음 |
| Equal Jitter | cap/2 ~ cap | 최소 대기 시간을 보장 | 상한 근처에 뭉치는 경향이 남음 |
| Decorrelated Jitter | base ~ cap | 직전 대기에 비례해 상한이 커짐 | 상한이 빠르게 cap에 붙음 |

AWS가 공개한 시뮬레이션 결과는 이렇습니다. Full Jitter와 Equal Jitter는 전체 작업량이 비슷하지만 Equal Jitter가 완료까지 더 오래 걸렸고, Decorrelated Jitter는 Full Jitter보다 작업량이 많았습니다. Full Jitter와 Decorrelated Jitter 사이의 우열은 뚜렷하지 않았고, 어떤 방식도 작업량이 경합의 제곱으로 늘어나는 구조 자체를 바꾸지는 못했습니다. 즉 jitter는 부하의 모양을 고르게 펴는 도구이지, 부하 총량을 줄이는 도구가 아닙니다. 총량을 줄이는 것은 3장의 retry budget이 맡습니다.

### 2.3 구현체별 기본값 비교

같은 "exponential backoff with jitter"라도 라이브러리마다 공식, 기본값, 상한이 다릅니다. 2027-01-01 기준으로 공식 문서와 소스에서 확인한 값을 정리했습니다.

| 구현체 | 기본 알고리즘 | 문서에 적힌 기본값 | 비고 |
|---|---|---|---|
| AWS SDK | Full Jitter | 시도 3회(기본), 백오프 상한 20초 | 오류 유형별 base가 다름 |
| gRPC | 지수 백오프 + ±20% | initialBackoff, maxBackoff, multiplier를 서비스 설정에 지정 | maxAttempts 상한 5 |
| Envoy | Full Jitter | base 25ms, 상한은 base의 10배(250ms) | 재시도 횟수 기본 1회 |
| Resilience4j Retry | 고정 500ms가 기본 | ofExponentialBackoff: 500ms, 배수 1.5 | 랜덤은 별도 함수 |
| Spring Retry | @Backoff 기본 1,000ms 고정 | multiplier 지정 시 지수, random으로 랜덤화 | 저장소가 spring-attic에 보관됨 |

각 구현체의 공식을 조금 더 풀어 보겠습니다.

**AWS SDK.** AWS SDK 공식 문서의 2026년 새 재시도 동작은 오류 유형마다 base를 다르게 둡니다. 일시적 오류(HTTP 500, 502, 503, 504, 연결 실패, 타임아웃 등)는 base 50ms, 스로틀링 오류(Throttling, TooManyRequestsException 등)는 base 1,000ms입니다. 지연은 다음 공식으로 계산합니다.

```text
delay = random(0, 1) * min(20,000ms, base_delay * 2^retry)
```

즉 전 구간에 균등 난수를 곱하는 Full Jitter이고, 개별 대기는 20초를 넘지 않습니다. 기본 max_attempts는 3이고 DynamoDB만 4입니다. 다만 이 문서는 새 동작이 환경 변수 `AWS_NEW_RETRIES_2026=true`로 옵트인한다고 안내하므로, 그 이전 동작을 쓰는 SDK는 대기 시간과 쿼터 비용이 다를 수 있습니다.

**gRPC.** gRPC 클라이언트 재시도 설계 문서(A6 제안, 2024-08-23 최종 수정)는 서비스 설정(service config)에 `retryPolicy`를 두고 지연을 계산합니다. n번째 재시도 대기는 다음과 같습니다.

```text
delay(n) = min(initialBackoff * backoffMultiplier^(n-1), maxBackoff)
           * random(0.8, 1.2)
```

양방향 ±20%의 jitter를 곱하므로, 문서는 대기 시간이 initialBackoff보다 조금 짧거나 maxBackoff보다 조금 길 수 있다고 명시합니다. maxAttempts가 5를 넘으면 오류 없이 5로 취급합니다. 재시도 가능한 상태 코드 집합을 서비스 소유자가 지정하게 되어 있어, "UNAVAILABLE만 재시도"처럼 보수적으로 시작할 수 있습니다.

**Envoy.** Envoy 라우터 문서는 기본 백오프가 Full Jitter 지수 백오프이고, base 간격 25ms에서 N번째 재시도 지연이 `[0, (2^N - 1) * B)` 범위에 들어간다고 설명합니다. 예를 들어 기본값에서 첫 재시도는 0~24ms, 두 번째는 0~74ms, 세 번째는 0~174ms 사이에서 무작위로 정해집니다. 최대 간격은 기본적으로 base의 10배인 250ms입니다. 프록시 계층의 짧은 재시도에는 이 값이 맞지만, 수 초 단위로 기다려야 하는 의존 서비스라면 `retry_back_off`의 base_interval과 max_interval을 직접 올려야 합니다.

**Resilience4j.** RetryConfig의 기본값은 maxAttempts 3, waitDuration 500ms(고정 간격)입니다. 간격 함수 `IntervalFunction`에는 지수 백오프(`ofExponentialBackoff`)와 지수 + 랜덤(`ofExponentialRandomBackoff`)이 있고, 소스에 정의된 기본 상수는 초기 간격 500ms, 배수 1.5, 랜덤화 계수 0.5입니다. `ofExponentialBackoff()`만 쓰면 랜덤이 **없다**는 점이 함정입니다. 랜덤을 넣으려면 `ofExponentialRandomBackoff()`를 골라야 합니다. 이 함수의 랜덤화는 Full Jitter가 아니라 현재 간격의 ±50%를 더하는 대칭 편차입니다(계수가 0.5일 때).

**Spring Retry.** `@Backoff`는 아무것도 지정하지 않으면 1,000ms 고정 지연입니다. `multiplier`를 1보다 크게 주면 지수 백오프가 되고, `random=true`를 함께 주면 배수를 매번 무작위로 골라 `ExponentialRandomBackOffPolicy`를 씁니다. 다만 Spring Retry 저장소는 2026-07-27 마지막 푸시를 끝으로 spring-attic으로 옮겨져 아카이브 상태이므로, 새 코드에서는 Resilience4j나 클라이언트 자체 재시도 정책을 우선 고려하는 편이 좋습니다.

### 2.4 전체 시간 예산과 per-try timeout

재시도 설계에서 backoff만큼 자주 빠뜨리는 것이 **전체 시간 예산**입니다. Envoy 문서는 재시도가 라우트 타임아웃 안에 모두 들어가야 한다고 명시합니다. 타임아웃이 3초이고 첫 시도가 2.7초를 썼다면, 남은 재시도는 백오프까지 포함해 0.3초 안에 끝나야 합니다. gRPC도 호출 deadline이 모든 재시도에 걸쳐 적용된다고 문서에 적혀 있습니다. 이 규칙이 없으면 클라이언트는 이미 타임아웃으로 포기한 요청을 서버가 계속 처리하는 "유령 요청"이 쌓입니다.

또 하나는 시도별 타임아웃(per-try timeout)입니다. Envoy에서 전체 라우트 타임아웃만 있고 `per_try_timeout`이 없으면, 5xx 기반 재시도 정책에서 타임아웃으로 실패한 요청은 전체 예산을 이미 다 쓴 것으로 판단되어 재시도되지 않습니다. 그래서 "시도당 1초, 전체 4초, 최대 3회"처럼 두 값을 따로 정해야 합니다.

| 설정 | 뜻 | 정하는 기준 |
|---|---|---|
| 연결 타임아웃 | TCP/TLS 연결 수립까지 | 의존 서비스의 정상 연결 지연 상위 백분위 |
| 시도당 타임아웃 | 요청 한 번의 최대 대기 | 정상 응답 지연의 p99.9 수준 + 여유 |
| 전체 예산 | 재시도와 백오프를 모두 포함 | 사용자 요청 SLA에서 남은 시간 |
| 최대 시도 횟수 | 전체 예산 안에서 허용할 시도 수 | 예산 / (시도당 타임아웃 + 평균 백오프) |

표의 마지막 줄처럼, 최대 시도 횟수는 전체 예산과 시도당 타임아웃에서 거꾸로 나오는 값입니다. "3회"를 먼저 정하고 예산을 나중에 맞추면, 늦게 성공한 재시도가 사용자에게는 이미 실패한 요청이 됩니다.

### 2.5 Retry-After와 서버 주도 backoff

클라이언트가 자기 공식만으로 대기 시간을 정하면 서버가 "지금은 바쁘니 이만큼 뒤에 오라"고 말할 기회가 없습니다. 그래서 서버의 지시를 우선하는 경로를 함께 설계합니다.

- HTTP 503과 429 Too Many Requests(RFC 6585)는 `Retry-After` 헤더(RFC 9110 10.2.3)로 대기 시간을 알려 줄 수 있습니다. 클라이언트는 이 값이 있으면 자기 백오프보다 우선합니다.
- gRPC는 A6 제안의 pushback 절에서 서버가 메타데이터로 "이만큼 뒤에 재시도" 또는 "재시도하지 말라"를 보내는 방식을 정의합니다. 이 지시가 오면 클라이언트는 자기 정책 대신 그 값을 따릅니다.
- Envoy는 `rate_limited_retry_back_off`를 켜면 `Retry-After`나 `X-RateLimit-Reset` 헤더가 있는 응답에서 그 값을 백오프로 쓰고, 헤더가 없거나 파싱에 실패하면 기본 지수 백오프로 돌아갑니다. 업스트림이 `x-envoy-overloaded` 헤더를 붙여 응답하면 Envoy는 재시도를 시도합니다.
- AWS SDK는 서비스가 `x-amz-retry-after` 헤더(밀리초)를 주면 계산된 백오프와 계산된 백오프 + 5초 사이로 값을 자르고 jitter를 다시 얹지 않습니다. 서비스가 이미 jitter를 넣어 보낸다고 보기 때문입니다.

이 규칙들은 공통점이 하나 있습니다. 서버가 준 지시를 **상한과 하한 사이로 자르는 것**입니다. 서버가 0초를 보냈다고 즉시 재시도하면 Retry-After가 있어도 폭주가 나고, 서버가 1시간을 보냈다고 그대로 기다리면 사용자 요청 예산을 넘습니다. "서버 지시를 존중하되 전체 예산 안에서"가 원칙입니다.

---
## 3. Retry budget: 재시도 총량을 제한한다

### 3.1 maxAttempts만으로는 총량을 막을 수 없다

각 클라이언트가 "최대 3회 시도"를 지켜도 전체 트래픽은 3배까지 늘어날 수 있습니다. 클라이언트 1,000개가 각자 정상 요청의 2배를 재시도하면, 개별 클라이언트 입장에서는 예의를 지킨 것이지만 의존 서비스 입장에서는 정상 부하의 세 배가 됩니다. 게다가 모든 클라이언트가 같은 순간에 실패하면 그 곱셈은 동시에 일어납니다.

그래서 "재시도는 하되, 전체 실패가 심해지면 재시도 자체를 멈춘다"는 장치가 필요합니다. 이를 retry budget 또는 retry throttling이라 부르고, 대표적인 구현이 세 가지 있습니다.

### 3.2 토큰 버킷 방식 세 가지

| 방식 | 상태 | 재시도할 때 | 성공할 때 | 재시도 중단 조건 |
|---|---|---|---|---|
| AWS SDK 재시도 쿼터 | 토큰 500개로 시작 | 일시적 재시도 14개, 스로틀링 재시도 5개 차감 | 첫 시도 성공 +1, 재시도 성공 시 직전 차감분 환급 | 잔량 0이면 재시도 없이 오류 반환 |
| gRPC 스로틀링 | maxTokens로 시작(최대 1,000) | 실패 RPC마다 1 차감 | 성공 RPC마다 tokenRatio 비율로 가산 | maxTokens/2 이하이면 재시도 중단 |
| Envoy retry budget | 설정 없음 | 활성 재시도 수로 계산 | 해당 없음 | 활성 재시도가 활성·대기 요청의 20%(기본) 또는 최소 3건(기본)을 넘으면 차단 |

세 방식의 철학이 조금씩 다릅니다.

**AWS SDK retry quota**는 "실패가 지속되는 동안에는 재시도를 접는다"는 쪽입니다. 공식 문서에 따르면 기본 max_attempts 3 기준으로, 일시적 실패가 요청의 약 22%를 넘어 지속되거나 스로틀링이 약 32%를 넘어 지속되면 쿼터가 소진되기 시작합니다. 쿼터는 SDK 클라이언트 인스턴스 단위로 유지되며 프로세스나 호스트 사이에 공유되지 않습니다. 재시도가 성공하면 그 재시도에 쓴 토큰만 돌려받고, 같은 요청의 이전 실패분은 돌려받지 못합니다.

**gRPC retryThrottling**은 "성공 대비 실패 비율"을 봅니다. 실패한 RPC가 토큰을 1개씩 깎고 성공한 RPC가 tokenRatio만큼 채우므로, 길게 보면 성공 1건당 실패 1건이면 tokenRatio만큼만 채워집니다. tokenRatio를 0.1로 두면 실패 1건을 상쇄하려면 성공 10건이 필요하고, 이는 대략 실패 비율 9% 부근에서 균형이 맞는 구조입니다. 스로틀링은 서버 이름(server name) 단위로만 설정할 수 있고, 메서드나 서비스 단위로는 나눌 수 없습니다. 재시도 가능한 상태 코드로 실패한 RPC와 pushback 응답만 실패로 셉니다. `INVALID_ARGUMENT`처럼 잘못된 요청으로 인한 실패는 세지 않습니다.

**Envoy retry_budget**은 "동시에 진행 중인 재시도의 비율"을 제한합니다. 예를 들어 활성 요청이 100건이고 budget_percent가 25이면 활성 재시도는 25건까지 허용됩니다. 기본값은 20%이고, 최소 재시도 동시성(min_retry_concurrency) 기본값은 3이라서 트래픽이 적을 때도 재시도 몇 건은 허용됩니다. budget_interval을 주면 완료된 요청도 일정 시간 동안 분모에 포함되어 계산이 조금 더 보수적으로 바뀝니다. retry_budget을 설정하면 같은 클러스터에 설정한 max_retries 서킷 브레이커보다 우선합니다. Envoy 문서는 정적 상한(max_retries)을 쓰기보다 retry budget을 권장하고, `x-envoy-overloaded` 응답을 받으면 재시도를 시도하되 retry budget이나 max_retries로 폭주를 막으라고 안내합니다.

### 3.3 예산 크기 계산

retry budget의 크기는 "재시도로 허용할 최대 부하 증폭"을 정하는 일입니다. Envoy처럼 활성 요청 대비 백분율로 제한하면 최대 부하는 대략 다음처럼 계산됩니다.

| budget_percent | 활성 요청 100건일 때 허용 재시도 | 재시도 포함 최대 부하 |
|---|---|---|
| 10% | 10건 | 약 1.1배 |
| 20%(기본) | 20건 | 약 1.2배 |
| 25% | 25건 | 약 1.25배 |
| 50% | 50건 | 약 1.5배 |

gRPC 방식은 조금 다르게 계산합니다. tokenRatio가 0.1이면 성공 1건당 0.1토큰이 쌓이므로, 지속 가능한 실패:성공 비율은 1:10입니다. 전체 요청 중 실패 비중으로 바꾸면 10/110으로 약 9.1%입니다. 이 비율을 넘는 실패가 지속되면 토큰이 마르고 재시도가 멈춥니다.

어느 값을 고르든 중요한 것은 **정상 상태에서는 아무 영향이 없어야 한다**는 점입니다. 정상 상태에서 재시도 비율이 1% 미만이라면 10% 예산만으로 충분합니다. 예산이 평소에도 소진된다면 그것은 예산이 작은 것이 아니라 의존 서비스가 이미 불안정하다는 신호입니다.

### 3.4 gRPC retryThrottling을 숫자로 따라가기

A6 제안 문서의 예시 설정(maxTokens 10, tokenRatio 0.1)을 그대로 따라가 보겠습니다.

- 처음 token_count는 10이고, 재시도 중단 기준은 maxTokens / 2인 5입니다.
- 재시도 가능한 실패 RPC가 연달아 들어오면 1씩 줄어 9, 8, 7, 6, 5가 됩니다. 다섯 번째 실패에서 기준에 닿아 이후 RPC는 재시도되지 않고 실패가 그대로 클라이언트로 돌아갑니다.
- 그 뒤 성공 RPC가 들어올 때마다 0.1씩 오릅니다. 5를 넘어서려면 성공이 10건 필요합니다.
- token_count가 5를 넘으면 재시도가 다시 허용됩니다.

이 구조는 "한 번 막히면 쉽게 풀리지 않는다"는 특징이 있습니다. 의존 서비스가 회복되는 동안 성공 요청이 쌓여야 재시도가 재개되므로, 회복 초기의 재시도 폭주를 자연스럽게 늦춥니다. 대신 회복이 느린 서비스에서는 재시도가 너무 늦게 돌아올 수 있으므로, maxTokens를 조금 크게(예: 100) 두어 짧은 장애에는 완충을 주고 지속 장애에서만 차단되게 조정합니다.

### 3.5 클라이언트 쿼터의 한계와 서버 측 압력

토큰 버킷은 클라이언트 인스턴스마다 따로 동작합니다. 파드가 100개라면 쿼터도 100개이고, 각 파드가 조금씩만 재시도해도 합계는 큽니다. 전체 합계를 제한하는 곳은 결국 다음 세 곳입니다.

- **프록시 계층**: Envoy의 retry_budget과 max_retries로 클러스터 단위 재시도 동시성을 제한합니다.
- **서버의 명시적 거절**: 429와 503에 `Retry-After`를 붙여 클라이언트가 스스로 속도를 줄이게 합니다. [Rate Limiting 알고리즘 비교](https://find-marshmello.blogspot.com/2026/12/rate-limiting.html)에서 다룬 토큰 버킷·슬라이딩 윈도가 서버 쪽 압력 신호를 만드는 역할입니다.
- **호출부의 격리**: 벌크헤드(동시 호출 수 제한)로 한 의존 서비스가 스레드 풀 전체를 잡아먹지 못하게 합니다. Resilience4j Bulkhead가 이 역할을 합니다.

---

## 4. 서킷 브레이커 상태 전이 설계

### 4.1 상태 다섯 가지와 기본 전이

서킷 브레이커는 유한 상태 기계(finite state machine)입니다. Resilience4j CircuitBreaker 문서는 정상 상태 세 가지(CLOSED, OPEN, HALF_OPEN)와 특수 상태 세 가지(METRICS_ONLY, DISABLED, FORCED_OPEN)를 정의합니다.

| 상태 | 호출 처리 | 지표 기록 | 다음 전이 |
|---|---|---|---|
| CLOSED | 모두 통과 | 기록 | 창에서 임계치 초과 시 OPEN |
| OPEN | 즉시 거절(`CallNotPermittedException`) | 거절만 집계 | 대기 시간 경과 후 호출이 오면 HALF_OPEN |
| HALF_OPEN | 허용 수만큼만 통과, 나머지 거절 | 기록 | 판정 결과에 따라 CLOSED 또는 OPEN |
| DISABLED | 모두 통과 | 기록 안 함 | 수동 전이 또는 reset |
| FORCED_OPEN | 모두 거절 | 기록 안 함 | 수동 전이 또는 reset |
| METRICS_ONLY | 모두 통과 | 기록 | 임계치를 넘어도 열리지 않음 |

DISABLED와 METRICS_ONLY는 운영 도구입니다. 새 의존 서비스에 브레이커를 붙일 때 METRICS_ONLY로 먼저 돌려 실제 실패율과 느린 호출 비율을 측정하고, 임계치를 정한 뒤 CLOSED로 바꾸는 방식이 안전합니다. FORCED_OPEN은 의존 서비스가 점검 중일 때 호출을 미리 차단해 두는 용도입니다.

> 상태와 창 갱신은 스레드에 안전하지만, 브레이커는 함수 호출 자체를 임계 구역에 넣지 않습니다. 그래서 CLOSED 상태에서 동시에 20개 스레드가 허용을 요청하면 창 크기가 15여도 20개 모두 통과합니다. 동시 호출 수 제한은 브레이커가 아니라 벌크헤드의 몫입니다. (Resilience4j CircuitBreaker 문서)

### 4.2 OPEN 진입 조건: 창과 임계치

Resilience4j CircuitBreakerConfig의 기본값은 문서와 소스에서 다음과 같습니다.

| 설정 | 기본값 | 의미 |
|---|---|---|
| failureRateThreshold | 50% | 실패율이 이 값 이상이면 OPEN |
| slowCallRateThreshold | 100% | 느린 호출 비율이 이 값 이상이면 OPEN |
| slowCallDurationThreshold | 60,000ms | 이 시간을 넘긴 호출을 느린 호출로 분류 |
| slidingWindowType | COUNT_BASED | 최근 N회 호출 또는 최근 N초를 집계 |
| slidingWindowSize | 100 | 창의 크기(횟수 또는 초) |
| minimumNumberOfCalls | 100 | 판정에 필요한 최소 호출 수 |
| permittedNumberOfCallsInHalfOpenState | 10 | HALF_OPEN에서 허용할 탐침 수 |
| waitDurationInOpenState | 60,000ms | OPEN 유지 시간 |
| maxWaitDurationInHalfOpenState | 0ms | 0이면 탐침이 끝날 때까지 무한 대기 |
| 자동 전이 플래그 | false | true면 스케줄러가 자동으로 HALF_OPEN 전이 |

표의 마지막 행(자동 전이 플래그)의 정확한 프로퍼티 이름은 `automaticTransitionFromOpenToHalfOpenEnabled`입니다.

**창(window) 선택.** COUNT_BASED는 최근 N개 호출의 결과를 원형 배열에 저장하고, TIME_BASED는 최근 N초를 초 단위 버킷으로 나눠 집계합니다. 트래픽이 일정하면 COUNT_BASED가 예측 가능하고, 트래픽이 몰렸다가 비는 서비스라면 시간이 지나면 오래된 실패가 자연스럽게 빠지는 TIME_BASED가 맞습니다. Resilience4j는 두 방식 모두 스냅샷 조회가 O(1)이고 메모리는 창 크기에 비례합니다.

**최소 호출 수(minimumNumberOfCalls).** 문서는 예를 들어 최소 호출 수가 10이면 9개가 모두 실패해도 OPEN으로 가지 않는다고 설명합니다. 저트래픽 서비스에서 이 값이 100이면 브레이커가 사실상 동작하지 않습니다. 초당 5건짜리 서비스라면 100건을 채우는 데 20초가 걸립니다. 반대로 트래픽이 많은 서비스에서 이 값이 5면 순간적인 실패 3건에 바로 열립니다. 창 크기와 최소 호출 수는 QPS와 장애 감지 목표 시간에서 거꾸로 계산해야 합니다.

**느린 호출(slow call).** 의존 서비스가 죽지는 않았지만 5초씩 걸리는 상태는 실패율 0%로 보입니다. slowCallRateThreshold를 함께 낮춰 두면(예: 50%, slowCallDurationThreshold 2초) 서비스가 완전히 응답 불능이 되기 전에 브레이커가 먼저 열립니다. 기본값 100%는 "모든 호출이 느릴 때만"이라는 뜻이므로, 실무에서는 사실상 기본으로 두지 말고 조정하는 값이라고 보는 편이 맞습니다.

### 4.3 HALF_OPEN 탐침 설계

HALF_OPEN은 브레이커 설계에서 가장 자주 틀리는 부분입니다. Resilience4j 소스(`CircuitBreakerStateMachine`, `CircuitBreakerMetrics`)에서 확인한 동작을 순서대로 정리합니다.

1. **진입.** `automaticTransitionFromOpenToHalfOpenEnabled`가 false(기본)이면, OPEN 유지 시간이 지난 뒤 **호출이 들어올 때** 상태가 HALF_OPEN으로 바뀌고 그 호출이 첫 탐침이 됩니다. true면 스케줄러가 시간 경과 시점에 상태만 먼저 바꿉니다. false일 때는 백그라운드 스레드가 없어 비용이 적은 대신, 트래픽이 없으면 OPEN 상태로 남습니다.
2. **허용 수.** HALF_OPEN에 들어올 때 허용 카운터가 `permittedNumberOfCallsInHalfOpenState`로 시작합니다. 호출이 들어올 때마다 1씩 차감되고, 0이 되면 이후 호출은 `CallNotPermittedException`으로 거절됩니다. 카운터는 성공·실패와 무관하게 소진되며, `ignoreExceptions`로 무시된 예외일 때만 반환됩니다.
3. **판정 창.** HALF_OPEN의 지표 창은 COUNT_BASED이고 크기는 허용 수와 같습니다. 그리고 최소 호출 수는 `min(설정된 minimumNumberOfCalls, 창 크기)`로 계산됩니다. 기본값(허용 10, 최소 100)이면 최소 호출 수가 10이 되어, 탐침 10개의 결과가 모두 쌓여야 판정합니다.
4. **판정.** 쌓인 호출이 최소 수 이상일 때 실패율 또는 느린 호출 비율이 임계치 이상이면 OPEN으로 돌아가고, 둘 다 아래이면 CLOSED로 돌아갑니다. 판정이 끝난 뒤에 도착하는 호출은 다시 `CallNotPermittedException`으로 거절됩니다.
5. **탐침이 멈출 때.** 허용된 탐침이 타임아웃 없이 영원히 붙잡혀 있으면 판정이 나지 않습니다. `maxWaitDurationInHalfOpenState`를 0보다 크게 두면 그 시간 뒤 `transitionToStateAfterWaitDuration`(기본 OPEN)로 강제 전이합니다.

여기서 자주 놓치는 결과가 하나 있습니다. **기본 설정에서는 HALF_OPEN의 첫 탐침이 실패해도 즉시 OPEN으로 돌아가지 않습니다.** 최소 호출 수 10이 채워질 때까지 상태가 유지됩니다. Azure Architecture Center의 Circuit Breaker 패턴 문서는 Half-Open에서 요청이 하나라도 실패하면 즉시 Open으로 돌아가고 연속 성공 수가 차면 Closed가 된다고 설명하는데, Resilience4j는 "탐침 창의 비율"로 판정하는 방식이라 다릅니다.

| 설계 관점 | 즉시 재개방(Azure 문서 방식) | 비율 판정(Resilience4j 기본) |
|---|---|---|
| 재개방 조건 | 탐침 1건 실패 | 최소 탐침 수를 채운 뒤 임계치 초과 |
| 장점 | 불안정한 서비스에 부하를 거의 안 준다 | 한 번의 우연한 실패로 닫히지 않는다 |
| 단점 | 일시적 실패 1건에도 다시 대기 | 불안정한 서비스에 탐침 10건을 보낸다 |
| 조정 방법 | 허용 수 1~2, 또는 min 호출 수를 허용 수와 같게 | min 호출 수를 허용 수보다 작게 두면 더 일찍 재개방 |

불안정한 의존 서비스에는 허용 수를 1~3으로 줄이고 최소 호출 수를 허용 수와 같게 두어 "한 건이라도 실패하면 다시 닫히는" 쪽이 안전합니다. 반대로 간헐적으로 실패하는 서비스에는 기본값처럼 여러 건을 모아 판정하는 쪽이 불필요한 재개방을 줄입니다.

> HALF_OPEN에서 CLOSED로 돌아가는 순간, 그동안 거절되던 모든 트래픽이 한꺼번에 허용됩니다. 의존 서비스가 아직 회복 중이라면 이 순간 다시 넘어질 수 있습니다. 브레이커 뒤에 RateLimiter나 Bulkhead를 두어 복구 직후의 유입을 제한하고, 탐침 수를 작게 유지하는 것이 안전합니다.

### 4.4 재오픈 대기 시간 늘리기

의존 서비스가 몇 분씩 죽어 있는 상황에서 60초마다 같은 간격으로 탐침을 보내면, 회복 초반에 다시 닫히는 일이 반복됩니다. Resilience4j는 OPEN 유지 시간을 `waitIntervalFunctionInOpenState`로 계산하며, OPEN으로 전이할 때마다 `attempts`가 1씩 늘어납니다. 즉 CLOSED에서 처음 열릴 때 1이고, HALF_OPEN에서 다시 열리면 2, 3으로 계속 늘어납니다.

Spring Boot 설정만으로도 이 지수 증가를 켤 수 있습니다.

| 프로퍼티 | 뜻 |
|---|---|
| resilience4j.circuitbreaker.instances.<이름>.enable-exponential-backoff | OPEN 유지 시간을 지수로 늘림 |
| resilience4j.circuitbreaker.instances.<이름>.exponential-backoff-multiplier | 배수 |
| resilience4j.circuitbreaker.instances.<이름>.exponential-max-wait-duration-in-open-state | 상한 |
| resilience4j.circuitbreaker.instances.<이름>.enable-randomized-wait | OPEN 유지 시간에 무작위 편차를 더함 |
| resilience4j.circuitbreaker.instances.<이름>.randomized-wait-factor | 편차 계수 |

`waitDurationInOpenState` 10초, 배수 2, 상한 60초로 설정하면 재개방 대기는 10초, 20초, 40초, 60초, 60초로 늘어납니다.

소스에서 확인한 주의점이 두 가지 있습니다.

- CircuitBreaker 설정에서는 `enable-exponential-backoff`와 `enable-randomized-wait`를 **동시에 true로 두면 예외**가 납니다. 둘 중 하나만 고르거나, 지수 + 랜덤을 함께 쓰려면 코드에서 `IntervalFunction.ofExponentialRandomBackoff(...)`로 `waitIntervalFunctionInOpenState`를 직접 지정해야 합니다.
- Spring Boot의 CircuitBreaker 지수 백오프는 `ofExponentialBackoff`를 쓰므로 **jitter가 없습니다**. OPEN 유지 시간에도 랜덤이 필요하면 위처럼 코드로 지정합니다. Retry 쪽은 반대로 두 프로퍼티를 모두 true로 두면 `ofExponentialRandomBackoff`가 적용됩니다.

### 4.5 무엇을 실패로 셀 것인가

브레이커의 정확도는 임계치가 아니라 **무엇을 실패로 세는가**에서 갈립니다. Resilience4j는 기본적으로 모든 예외를 실패로 기록하며, 다음 설정으로 대상을 조정합니다.

| 설정 | 동작 |
|---|---|
| recordExceptions | 지정한 예외(하위 클래스 포함)만 실패로 기록하고, 나머지 예외는 성공으로 계산 |
| ignoreExceptions | 지정한 예외는 실패도 성공도 아닌 무시로 계산 |
| recordFailurePredicate | 예외를 받아 실패 여부를 판정하는 함수 |
| ignoreExceptionPredicate | 예외를 받아 무시 여부를 판정하는 함수 |
| recordResultPredicate | 예외가 아니라 반환값을 보고 실패 여부를 판정(2.x의 결과 기반 기록) |

실무에서 자주 나오는 실수는 두 가지입니다.

- **4xx 비즈니스 예외를 실패로 세는 것.** 존재하지 않는 주문 조회(404)나 잘못된 입력(400)이 실패율에 섞이면, 한 명의 잘못된 클라이언트가 전체 사용자의 브레이커를 열 수 있습니다. 이런 예외는 `ignoreExceptions`로 빼야 합니다.
- **5xx를 예외가 아니라 반환값으로 받는데 기록하지 않는 것.** `RestTemplate`은 5xx에서 예외를 던지지만 `WebClient`나 `RestClient`의 설정에 따라 5xx가 정상 객체로 돌아올 수 있습니다. 이때는 `recordResultPredicate`로 상태 코드를 보거나, 재시도·브레이커 데코레이터 앞에서 예외로 바꿔 주어야 합니다. 그렇지 않으면 의존 서비스가 500을 계속 반환하는데도 브레이커는 0% 실패율을 봅니다.

---
## 5. 재시도와 서킷 브레이커를 조합하기

### 5.1 데코레이터 순서와 그 결과

재시도와 서킷 브레이커를 함께 붙일 때 먼저 정할 것이 **어느 것이 바깥에 오는가**입니다. Resilience4j 문서와 소스(Spring Boot 애스펙트 기본 순서)는 다음 순서를 기본값이자 권장 순서로 둡니다.

```text
Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( Function ) ) ) ) )
```

RetryAspect의 order는 `LOWEST_PRECEDENCE - 5`, CircuitBreakerAspect는 `LOWEST_PRECEDENCE - 4`로, 숫자가 작을수록 바깥입니다. 그래서 Retry가 가장 바깥에 놓입니다. 이 순서가 만드는 결과를 알아야 설정을 고칠 수 있습니다.

| 순서 | 결과 | 대응 |
|---|---|---|
| Retry가 바깥 | 시도 하나하나가 브레이커에게 별개의 호출로 기록된다 | 창과 최소 호출 수를 요청 수가 아니라 시도 수 기준으로 잡는다 |
| Retry가 바깥 | 재시도 도중 브레이커가 열리면 다음 시도는 즉시 거절된다 | Retry의 ignore 목록에 `CallNotPermittedException`을 넣는다 |
| RateLimiter가 브레이커 안쪽 | 실제 시도마다 허용 토큰을 하나씩 소비한다 | 의존 서비스 보호에는 유리, 재시도가 많으면 토큰 소비 증가 |
| Bulkhead가 가장 안쪽 | 호출이 실행되는 동안만 허용을 쥐고, 백오프로 자는 동안에는 놓아 준다 | 대기 중인 재시도가 동시 호출 슬롯을 낭비하지 않는다 |
| TimeLimiter가 Retry 안쪽 | 시도마다 별도의 제한 시간이 걸린다 | 비동기 반환 타입에서만 동작 |
| Fallback은 가장 바깥 | 재시도가 모두 소진된 뒤에만 대체 응답이 나온다 | Fallback을 브레이커에 붙이면 Retry가 실패를 못 보고 재시도가 멈춘다 |

특히 두 번째 줄이 실무에서 자주 터집니다. 브레이커가 열린 상태에서 다음 시도가 `CallNotPermittedException`을 던지는데, Retry의 예외 필터가 이를 걸러내지 않으면 남은 시도 횟수를 "즉시 거절"에 낭비합니다. Logback 설정이 아니라 Retry 설정의 ignore 목록에서 이 예외를 빼야 합니다.

또 하나는 지표의 의미가 달라진다는 점입니다. Retry가 바깥이면 실패한 요청 1건이 시도 3회로 기록되어 브레이커 창에 실패 3건이 쌓입니다. 그래서 창 크기 100과 최소 호출 수 100은 "요청 약 34건"에 해당합니다. 요청 수 기준으로 임계치를 잡고 싶다면 순서를 뒤집을 수도 있지만, 그러면 호출 시간에 백오프 대기까지 포함되어 느린 호출 판정이 왜곡되고 진행 중인 재시도를 브레이커가 끊지 못합니다. 문서의 권장 순서를 유지하고 창을 시도 수 기준으로 잡는 편이 안전합니다.

### 5.2 Resilience4j Spring Boot 설정 예시

Resilience4j 2.4.0과 Spring Boot 3(또는 4) 기준 설정 예시입니다. 결제 서비스 호출 하나를 보호한다고 가정합니다.

```yaml
resilience4j:
  retry:
    instances:
      payment:
        max-attempts: 3
        wait-duration: 200ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        exponential-max-wait-duration: 2s
        enable-randomized-wait: true
        randomized-wait-factor: 0.5
        retry-exceptions:
          - org.springframework.web.client.ResourceAccessException
          - java.util.concurrent.TimeoutException
          - org.springframework.web.client.HttpServerErrorException
        ignore-exceptions:
          - io.github.resilience4j.circuitbreaker.CallNotPermittedException
          - com.example.payment.InvalidPaymentRequestException
  circuitbreaker:
    instances:
      payment:
        sliding-window-type: TIME_BASED
        sliding-window-size: 30
        minimum-number-of-calls: 20
        failure-rate-threshold: 50
        slow-call-rate-threshold: 70
        slow-call-duration-threshold: 1s
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 5
        automatic-transition-from-open-to-half-open-enabled: true
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        exponential-max-wait-duration-in-open-state: 60s
        record-exceptions:
          - org.springframework.web.client.ResourceAccessException
          - java.util.concurrent.TimeoutException
          - org.springframework.web.client.HttpServerErrorException
        ignore-exceptions:
          - com.example.payment.InvalidPaymentRequestException
```

이 설정을 숫자로 읽으면 이렇습니다.

- 재시도는 최대 3회 시도(첫 호출 + 재시도 2회)이고, 간격은 200ms에서 시작해 배수 2, 상한 2초, 편차 ±50%로 계산됩니다.
- 브레이커는 최근 30초 창에서 최소 20건이 쌓여야 판정하고, 실패율 50% 이상이거나 1초를 넘긴 호출이 70% 이상이면 엽니다.
- OPEN 유지 시간은 10초에서 시작해 다시 열릴 때마다 2배(최대 60초)로 늘어납니다.
- HALF_OPEN에서는 5건까지 통과시키고, 최소 호출 수는 min(20, 5)인 5건이라 5건 결과가 모이면 판정합니다. 불안정한 서비스에는 이 조합(허용 수와 최소 호출 수를 같게)이 "한 번에 다시 닫히는" 쪽에 가깝습니다.
- CircuitBreaker 쪽에는 `enable-randomized-wait`를 넣지 않았습니다. 함께 true로 두면 예외가 나기 때문이며, OPEN 유지 시간에 jitter까지 넣으려면 아래 코드처럼 직접 지정합니다.

```java
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
    .slidingWindowType(CircuitBreakerConfig.SlidingWindowType.TIME_BASED)
    .slidingWindowSize(30)
    .minimumNumberOfCalls(20)
    .failureRateThreshold(50f)
    .slowCallRateThreshold(70f)
    .slowCallDurationThreshold(Duration.ofSeconds(1))
    .permittedNumberOfCallsInHalfOpenState(5)
    .automaticTransitionFromOpenToHalfOpenEnabled(true)
    .waitIntervalFunctionInOpenState(
        IntervalFunction.ofExponentialRandomBackoff(
            Duration.ofSeconds(10), 2.0, 0.2, Duration.ofSeconds(60)))
    .recordExceptions(ResourceAccessException.class, TimeoutException.class,
        HttpServerErrorException.class)
    .ignoreExceptions(InvalidPaymentRequestException.class)
    .build();
```

`automatic-transition-from-open-to-half-open-enabled`를 true로 두면 스케줄러 스레드가 상태를 감시해 시간이 지나면 HALF_OPEN으로 옮깁니다. 트래픽이 끊겼다가 갑자기 몰리는 서비스에서는 유용하지만, 상태 변경 스레드가 늘어나는 대가가 있습니다. 기본값 false는 호출이 들어올 때 전이하므로 스레드가 없습니다.

### 5.3 애노테이션과 프로그래매틱 사용

애노테이션으로는 같은 이름의 인스턴스를 붙입니다.

```java
@Retry(name = "payment")
@CircuitBreaker(name = "payment", fallbackMethod = "chargeFallback")
public PaymentResult charge(PaymentCommand command) {
    return paymentClient.charge(command);
}

PaymentResult chargeFallback(PaymentCommand command, Throwable t) {
    if (t instanceof CallNotPermittedException) {
        return PaymentResult.unavailable("결제 서비스 점검 중입니다");
    }
    return PaymentResult.unavailable("잠시 후 다시 시도해 주세요");
}
```

애노테이션은 앞서 본 기본 순서대로 쌓이고, Fallback은 바깥의 Retry가 포기한 뒤에 실행됩니다. 호출마다 순서를 바꿔야 한다면 Decorators를 씁니다. Decorators는 체인에 붙인 순서대로 감싸므로, CircuitBreaker를 먼저, Retry를 다음에, Fallback을 마지막에 붙이면 `Fallback(Retry(CircuitBreaker(Supplier)))`가 됩니다.

```java
Supplier<PaymentResult> decorated = Decorators
    .ofSupplier(() -> paymentClient.charge(command))
    .withCircuitBreaker(circuitBreaker)
    .withRetry(retry)
    .withFallback(CallNotPermittedException.class, e -> PaymentResult.unavailable("점검 중"))
    .withFallback(Throwable.class, e -> PaymentResult.unavailable("잠시 후 재시도"))
    .decorate();

PaymentResult result = decorated.get();
```

### 5.4 자주 하는 실수 요약

| 실수 | 결과 | 해결 |
|---|---|---|
| 지수 백오프에 jitter가 없음 | 재시도가 같은 시각에 몰린다 | Full Jitter 등으로 편차를 넣는다 |
| cap이 너무 작음(예: 250ms) | 사실상 고정 간격과 같다 | base와 cap을 의존 서비스 회복 시간에 맞게 올린다 |
| 전체 deadline 없음 | 이미 포기한 요청이 계속 처리된다 | 시도당 타임아웃과 전체 예산을 둔다 |
| 모든 예외를 재시도 | 4xx 요청이 3배가 된다 | 재시도 예외는 허용 목록으로 좁힌다 |
| Retry가 브레이커 거절을 재시도 | 열린 브레이커에 시도 횟수를 낭비 | `CallNotPermittedException`을 ignore |
| 브레이커 창을 요청 수 기준으로 계산 | 재시도가 겹치면 의도보다 빨리 열린다 | 시도 수 기준으로 창과 최소 호출 수를 잡는다 |
| 5xx 반환값을 기록하지 않음 | 브레이커가 0% 실패율을 본다 | `recordResultPredicate` 또는 예외 변환 |
| OPEN 유지 시간이 고정 | 장기 장애에서 탐침이 잦다 | 재개방 대기를 지수로 늘린다 |

---

## 6. 관측, 운영, 체크리스트

### 6.1 메트릭과 로그

브레이커와 재시도는 설정만으로는 검증할 수 없으므로, 상태와 거절을 지표로 남겨야 합니다. Resilience4j Micrometer 통합이 내보내는 주요 지표 이름은 소스에서 확인한 다음과 같습니다.

| 지표 이름 | 종류 | 보는 것 |
|---|---|---|
| resilience4j.circuitbreaker.state | 게이지 | state 태그(closed, open, half_open 등)별 1/0 |
| resilience4j.circuitbreaker.calls | 타이머 | kind 태그(successful, failed, ignored, not_permitted)별 호출 시간 |
| resilience4j.circuitbreaker.failure.rate | 게이지 | 현재 창의 실패율 |
| resilience4j.circuitbreaker.slow.call.rate | 게이지 | 현재 창의 느린 호출 비율 |
| resilience4j.circuitbreaker.buffered.calls | 게이지 | 창에 쌓인 호출 수 |
| resilience4j.circuitbreaker.not.permitted.calls | 카운터 | 브레이커가 거절한 호출 수 |
| resilience4j.retry.calls | 카운터 | kind 태그(successful_without_retry, successful_with_retry, failed_with_retry, failed_without_retry)별 |

알림은 "OPEN에 들어갔을 때" 하나만 걸지 말고, 다음 세 가지를 함께 봅니다.

- 같은 이름의 `state` 게이지가 open이 된 순간(그리고 half_open에서 closed로 돌아온 순간).
- `not.permitted.calls` 증가율. 사용자 응답이 빠르게 실패로 바뀌는 구간을 보여 줍니다.
- 재시도 호출 수 대비 전체 호출 수 비율. 이 비율이 예산(3장)에 가까워지면 의존 서비스가 이미 과부하입니다.

재시도가 몇 번째 시도에서 성공했는지 추적해야 한다면 [OpenTelemetry 분산 추적](https://find-marshmello.tistory.com/301)으로 스팬에 시도 번호와 결과를 붙이는 방법이 있습니다. [Spring Boot Actuator 노출 점검](https://find-marshmello.tistory.com/315)에서 다룬 것처럼 Actuator 엔드포인트로 브레이커 상태를 노출할 때는 인증과 노출 범위를 함께 확인해야 합니다.

### 6.2 장애 중 대응과 복구 직후의 폭풍

브레이커가 OPEN이라는 사실은 원인이 아니라 결과입니다. OPEN 알림을 받았을 때 확인할 순서는 다음과 같습니다.

1. 의존 서비스의 상태(헬스 체크, 오류율, 지연)와 우리 쪽 재시도 비율을 함께 봅니다. 재시도 비율이 평소보다 몇 배로 올라 있으면 1.3절의 메타스테이블 상태를 의심합니다.
2. 재시도가 회복을 막고 있다고 판단되면, 재시도 정책을 임시로 끄거나 시도 횟수를 1로 줄입니다. 클라이언트나 게이트웨이에 재시도 비활성화 스위치를 미리 만들어 두면 이때 쓸 수 있습니다.
3. 브레이커를 수동으로 CLOSED로 닫지 않습니다. 의존 서비스가 아직 못 버티는 상태라면 곧바로 다시 열리고, 그 사이 요청이 전부 의존 서비스로 몰립니다. 점검이 필요하면 FORCED_OPEN으로 두고, 회복이 확인되면 reset으로 닫습니다.
4. 복구 직후에는 HALF_OPEN 탐침 수와 RateLimiter로 유입을 제한합니다. 브레이커가 CLOSED로 돌아가는 순간 쌓여 있던 트래픽이 한꺼번에 들어오므로, 이 순간을 견딜 수 있는지 확인합니다.

### 6.3 설계 체크리스트

- 호출 경로를 따라가며 재시도가 겹치는 계층을 세었는가? 겹치면 한 지점만 남겼는가?
- 모든 재시도 간격에 jitter가 있는가? 라이브러리 기본값이 고정 간격은 아닌가?
- 시도당 타임아웃과 전체 예산이 있고, 최대 시도 횟수가 그 예산 안에서 계산되었는가?
- 재시도 예외를 허용 목록으로 좁혔는가? 4xx와 비즈니스 예외는 빠졌는가?
- 멱등하지 않은 작업에 멱등성 키나 중복 방지가 있는가?
- 재시도 총량 예산(토큰 버킷, Envoy retry_budget 등)이 있는가?
- 서버의 429, 503, Retry-After를 존중하는가?
- 브레이커의 창 크기와 최소 호출 수가 QPS와 시도 수 기준으로 계산되었는가?
- 느린 호출 기준(slowCallRateThreshold, slowCallDurationThreshold)을 켰는가?
- HALF_OPEN 허용 수와 최소 호출 수 조합이 의도한 재개방 속도를 내는가?
- OPEN 유지 시간이 재개방마다 늘어나며, jitter가 들어 있는가?
- Retry가 브레이커의 거절 예외를 재시도하지 않도록 ignore 목록을 두었는가?
- 브레이커 상태 전이, 거절 수, 재시도 비율에 알림이 있는가?
- 장애 중 재시도를 끌 수 있는 스위치와, FORCED_OPEN·METRICS_ONLY 같은 운영 상태를 쓸 준비가 되어 있는가?

### 6.4 정리

재시도 폭주는 재시도 횟수를 하나 줄이는 것으로 막히지 않습니다. 계층마다 곱해지는 구조(1장)를 끊고, 간격을 지수로 늘리되 jitter로 동기화를 깨고(2장), 토큰 버킷이나 retry budget으로 전체 재시도량을 제한하고(3장), 서킷 브레이커의 창·임계치·HALF_OPEN 탐침·재개방 대기를 트래픽에 맞게 설계하고(4장), 재시도와 브레이커의 순서와 예외 처리를 맞추는(5장) 일이 함께 가야 합니다.

> 가장 먼저 할 일은 재시도 정책을 새로 만드는 것이 아니라, 지금 호출 경로에 이미 몇 겹의 재시도가 숨어 있는지 세는 것입니다. 그다음 jitter와 전체 예산을 맞추고, 마지막으로 서킷 브레이커의 상태 전이를 지표로 검증합니다.

---

## 참고 문서

- [AWS Architecture Blog, Exponential Backoff and Jitter (2015)](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [AWS Builders' Library, Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [AWS SDKs and Tools Reference, Retry behavior](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html)
- [gRPC Proposal A6: Client Retries](https://github.com/grpc/proposal/blob/master/A6-client-retries.md)
- [Envoy, Router filter (x-envoy-retry-on, x-envoy-max-retries)](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/router_filter.html)
- [Envoy, Circuit breaking](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking)
- [Envoy API, CircuitBreakers proto (retry_budget)](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/circuit_breaker.proto)
- [Envoy API, Route components (RetryPolicy, retry_back_off)](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto.html)
- [Resilience4j Documentation, CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker)
- [Resilience4j Documentation, Retry](https://resilience4j.readme.io/docs/retry)
- [Resilience4j 소스, CircuitBreakerStateMachine.java](https://github.com/resilience4j/resilience4j/blob/master/resilience4j-circuitbreaker/src/main/java/io/github/resilience4j/circuitbreaker/internal/CircuitBreakerStateMachine.java)
- [Resilience4j 소스, CircuitBreakerMetrics.java](https://github.com/resilience4j/resilience4j/blob/master/resilience4j-circuitbreaker/src/main/java/io/github/resilience4j/circuitbreaker/internal/CircuitBreakerMetrics.java)
- [Resilience4j 소스, IntervalFunction.java](https://github.com/resilience4j/resilience4j/blob/master/resilience4j-core/src/main/java/io/github/resilience4j/core/IntervalFunction.java)
- [Resilience4j 소스, CommonCircuitBreakerConfigurationProperties.java](https://github.com/resilience4j/resilience4j/blob/master/resilience4j-framework-common/src/main/java/io/github/resilience4j/common/circuitbreaker/configuration/CommonCircuitBreakerConfigurationProperties.java)
- [Resilience4j 소스, CommonRetryConfigurationProperties.java](https://github.com/resilience4j/resilience4j/blob/master/resilience4j-framework-common/src/main/java/io/github/resilience4j/common/retry/configuration/CommonRetryConfigurationProperties.java)
- [Resilience4j 소스, Decorators.java](https://github.com/resilience4j/resilience4j/blob/master/resilience4j-all/src/main/java/io/github/resilience4j/decorators/Decorators.java)
- [Resilience4j Releases (v2.4.0, 2026-03-14)](https://github.com/resilience4j/resilience4j/releases)
- [Microsoft Learn, Circuit Breaker pattern (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
- [Metastable Failures in Distributed Systems (HotOS 2021)](https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf)
- [Spring Retry API, @Backoff](https://docs.spring.io/spring-retry/docs/1.1.2.RELEASE/apidocs/org/springframework/retry/annotation/Backoff.html)
- [RFC 9110, HTTP Semantics (Retry-After 10.2.3, Idempotent Methods 9.2.2)](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 6585, Additional HTTP Status Codes (429 Too Many Requests)](https://www.rfc-editor.org/rfc/rfc6585)
- [티스토리, 레이어별 재시도 설계](https://find-marshmello.tistory.com/183)
- [티스토리, Retry Backoff 알고리즘 예제](https://find-marshmello.tistory.com/115)
- [티스토리, 서킷 브레이커 패턴](https://find-marshmello.tistory.com/166)
- [티스토리, 서킷 브레이커 패턴을 지원하는 여러 라이브러리나 프레임워크](https://find-marshmello.tistory.com/167)
- [티스토리, Spring Cloud Circuit Breaker](https://find-marshmello.tistory.com/168)
- [티스토리, RetryTemplate 과 CircuitBreaker](https://find-marshmello.tistory.com/105)
- [티스토리, 멱등성 키(Idempotency-Key) API](https://find-marshmello.tistory.com/300)
- [티스토리, SAP OData와 REST API 연동 패턴](https://find-marshmello.tistory.com/309)
- [티스토리, OpenTelemetry 분산 추적](https://find-marshmello.tistory.com/301)
- [티스토리, Spring Boot Actuator 노출 점검](https://find-marshmello.tistory.com/315)
- [개발 블로그, Cache Stampede 방어 전략](https://find-marshmello.blogspot.com/2026/12/cache-stampede-db.html)
- [개발 블로그, Rate Limiting 알고리즘 비교](https://find-marshmello.blogspot.com/2026/12/rate-limiting.html)
