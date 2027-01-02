# [AI 서빙 9편] LLM 서빙 TTFT·ITL 지연 시간 진단: Prefix Caching, Chunked Prefill, max_num_seqs 튜닝 기준

챗봇 화면에서 첫 글자가 늦게 뜨는 증상(TTFT)과 글자가 뚝뚝 끊겨서 나오는 증상(ITL)은 사용자에게는 둘 다 "느리다"로 보이지만, vLLM 안에서는 전혀 다른 병목에서 나옵니다. `max_num_batched_tokens`를 올리면 TTFT는 좋아질 수 있지만 같은 배치에 섞인 디코드 요청의 ITL p99가 나빠지고, `max_num_seqs`를 올리면 대기 중인 요청은 빨리 들어오지만 KV 캐시 선점(preemption)으로 지연이 오히려 튀기도 합니다. GPU 메모리도 남아 있고 큐도 비어 보이는데 "어떤 값을 올려야 하느냐"로 헤매기 쉬운 이유는, 지표마다 재는 구간이 서로 다르기 때문입니다.

본 아티클에서는 vLLM V1을 기준으로 TTFT와 ITL이 서버 안에서 어느 구간에서 만들어지는지 먼저 분해하고, Prometheus 지표와 `vllm bench serve`로 원인을 가르는 절차, Prefix Caching, Chunked Prefill과 `max_num_batched_tokens`, `max_num_seqs`를 각각 어떤 기준으로 조정하는지 분석합니다.

이 글의 근거는 2027-01-02에 확인한 vLLM 최신 공식 문서(Optimization and Tuning, Automatic Prefix Caching과 설계 문서, Production Metrics, Benchmark CLI, Engine Arguments)와 최신 공개 릴리스 v0.36.0(2026-12-25) 태그 소스(`SchedulerConfig`, `CacheConfig`, `arg_utils.py`, `v1/core/sched/scheduler.py`, `kv_cache_manager.py`, `kv_cache_utils.py`, `v1/metrics/stats.py`·`loggers.py`·`buckets.py`, `benchmarks/serve.py`, `entrypoints/common/cli_args.py`)입니다. 필자가 모델을 띄워 부하 시험이나 벤치마크를 돌린 실측값은 없으며, 본문의 숫자는 공식 문서에 적힌 기본값·공식·예시이고 계산 예시는 그 사실을 밝혔습니다.

---

## 1. TTFT와 ITL은 어디에서 결정되는가

### 1.1 지연 시간 지표의 정의와 계산식

가장 먼저 용어를 맞춰야 합니다. vLLM 공식 Benchmark CLI 문서도 "지표 이름은 도구마다 표준화되어 있지 않으므로 이름이 아니라 측정 지점과 공식을 비교하라"고 적어 둡니다. vLLM이 쓰는 네 가지 지표는 측정 시작점과 집계 방식이 서로 다릅니다.

| 지표 | 측정 구간과 계산 | 집계 방식 | 주로 보는 화면 |
|---|---|---|---|
| TTFT (Time to First Token) | 요청을 보낸 순간부터 첫 스트리밍 출력을 받은 순간까지 | 요청별 1개 값 | 스트리밍 체감, 챗봇 첫 글자 |
| ITL (Inter-Token Latency) | 연속된 스트리밍 출력 사이의 간격 | 각 간격 표본을 모든 요청에서 모아 집계 | 글자가 뚝뚝 끊기는 체감 |
| TPOT (Time Per Output Token) | `(E2E - TTFT) / (출력 토큰 수 - 1)` | 요청별 1개 값 | 요청당 디코드 평균 속도 |
| E2EL (End-to-End Latency) | 요청을 보낸 순간부터 마지막 출력까지 | 요청별 1개 값 | 요청 전체 소요 시간, 배치 작업 |

일반적인 디코딩에서는 스트리밍 출력 하나가 토큰 하나이므로 ITL과 TPOT가 비슷합니다. 하지만 Speculative Decoding처럼 한 엔진 스텝에서 여러 토큰을 한꺼번에 내보내면 둘이 달라집니다. vLLM 문서에 든 예시를 보면 이 차이가 분명합니다.

```text
공식 문서 예시: TTFT 100ms, 스트리밍 출력 2회, 총 5토큰, E2E 180ms
- ITL 표본: 두 스트리밍 출력 사이의 40ms, 40ms (두 번째 출력에 3토큰이 묶여 있어도 간격은 하나)
- TPOT: (180 - 100) / (5 - 1) = 20ms/token
```

이렇게 ITL은 "출력 이벤트 사이의 벽시계 간격"이고, TPOT는 "요청 하나의 디코드 시간을 전체 출력 토큰 수로 나눈 값"입니다. Speculative Decoding을 켠 뒤 ITL은 그대로인데 TPOT만 좋아졌다면 정상 동작일 수 있으므로, 두 지표를 섞어서 비교하지 않는 것이 좋습니다.

### 1.2 서버 내부에서 TTFT를 세 구간으로 쪼개기

vLLM의 Prometheus 메트릭은 클라이언트가 보는 TTFT를 서버 안에서 다시 세 구간으로 나눠 줍니다. v0.36.0 소스 `vllm/v1/metrics/stats.py`의 이벤트 타임스탬프를 기준으로 정리하면 다음과 같습니다.

| 메트릭 | 측정 구간 | 의미 |
|---|---|---|
| `vllm:time_to_first_token_seconds` | 요청 도착 시각(arrival_time)부터 첫 토큰 출력 시각까지 | 서버가 보는 TTFT. 대기와 프리필을 모두 포함 |
| `vllm:request_queue_time_seconds` | 첫 QUEUED 이벤트부터 첫 SCHEDULED 이벤트까지 | 스케줄러가 실행 자리를 줄 때까지 기다린 시간 |
| `vllm:request_prefill_time_seconds` | 첫 SCHEDULED 시각부터 첫 NEW_TOKEN 시각까지 | 프롬프트를 계산해 첫 토큰을 만든 시간. 프리필 중 선점이 있으면 그 시간도 포함 |
| `vllm:request_decode_time_seconds` | 첫 NEW_TOKEN 시각부터 마지막 NEW_TOKEN 시각까지 | 디코드 구간. 디코드 중 선점이 있으면 그 시간도 포함 |
| `vllm:request_inference_time_seconds` | 첫 SCHEDULED 시각부터 마지막 NEW_TOKEN 시각까지 | 대기를 제외한 실행 구간 전체 |
| `vllm:e2e_request_latency_seconds` | 요청 도착 시각부터 마지막 토큰 시각까지 | 서버가 보는 요청 전체 시간 |
| `vllm:request_time_per_output_token_seconds` | `decode_time / (생성 토큰 수 - 1)` | 요청별 TPOT. 토큰이 1개 이하면 0으로 기록 |
| `vllm:inter_token_latency_seconds` | EngineCore가 기록한 직전 토큰 시각과 현재 토큰 시각의 차이 | 연속된 스트리밍 출력 사이 간격 |
| `vllm:request_prefill_kv_computed_tokens` | 프리필에서 실제로 새로 계산한 KV 토큰 수(캐시 적중 토큰 제외) | 프리필 연산량. `request_prompt_tokens`와 비교 |

클라이언트가 측정한 TTFT는 대략 다음처럼 분해됩니다. vLLM Benchmark CLI 문서도 같은 식을 안내합니다.

```text
클라이언트 TTFT ≈ 서버 대기 시간(server_queue_time) + 서버 프리필 시간(server_ttft) + 프런트엔드/네트워크 오버헤드
프런트엔드/네트워크 오버헤드: 토큰화, 채팅 템플릿 적용, 멀티모달 전처리, 디토큰화, 전송 지연
```

즉 "TTFT가 2초"라는 말 하나만으로는 `max_num_seqs`를 올려야 하는지, Prefix Caching을 손봐야 하는지, 토크나이저나 프록시를 봐야 하는지 알 수 없습니다. 서버 지표에서 `request_queue_time_seconds`가 크면 대기 구간 문제이고, `request_prefill_time_seconds`가 크면 프리필 구간 문제이며, 둘 다 작은데 클라이언트 TTFT만 크면 프런트엔드나 네트워크를 봐야 합니다.

서버가 보는 대기 시간과 프리필 시간을 요청 단위로 보고 싶다면 서버를 `--enable-per-request-metrics`로 시작하고 `vllm bench serve`를 `--save-detailed`로 실행하면 됩니다. 상세 결과의 `server_queue_times`와 `server_ttfts`가 각각 스케줄러 대기 시간과 스케줄링 이후 첫 토큰까지의 시간을 담습니다. 다만 이 옵션은 엔진 통계 로깅이 켜져 있어야 하므로 `--disable-log-stats`와 함께 쓸 수 없고, 동시성이 높을 때 서버 CPU 오버헤드를 더하므로 진단용 실행에만 쓰는 것이 좋습니다.

### 1.3 한 스텝의 규칙: 디코드를 먼저 넣고 남는 예산으로 프리필을 넣는다

vLLM V1 스케줄러의 `schedule()`은 이름은 프리필 단계와 디코드 단계로 나누지 않고, 요청마다 `num_computed_tokens`를 `num_tokens_with_spec`까지 따라잡게 하는 방식으로 동작합니다. 이 구조를 이해하면 TTFT와 ITL이 왜 서로 줄다리기를 하는지 보입니다.

- 매 스텝의 토큰 예산은 `max_num_scheduled_tokens`(지정하지 않으면 `max_num_batched_tokens`)로 시작합니다.
- 실행 중인 RUNNING 요청들을 먼저 돌며 필요한 토큰(보통 디코드 1토큰, Speculative Decoding이면 드래프트 토큰 포함)을 배정하고 예산을 깎습니다.
- 그다음 WAITING 요청을 꺼내 남은 예산 안에서 프리필 토큰을 배정합니다. 프롬프트가 남은 예산보다 길면 Chunked Prefill이 프롬프트를 여러 스텝의 청크로 쪼갭니다.
- KV 블록 할당에 실패하면 FCFS에서는 가장 뒤에 있는 실행 요청을, priority 정책에서는 우선순위가 가장 낮은 요청을 선점(preempt)하고 나중에 다시 계산합니다. V1의 기본 선점 모드는 SWAP이 아니라 RECOMPUTE입니다.

| 구간 | 주된 작업 성격 | 지연을 키우는 요인 | 대표 지표 |
|---|---|---|---|
| 대기 (queue) | 실행 슬롯과 KV 공간을 기다림 | `max_num_seqs` 상한, KV 캐시 부족, 토큰 예산 부족, 앞선 긴 프롬프트 | `request_queue_time_seconds`, `num_requests_waiting` |
| 프리필 (prefill) | 프롬프트 attention 계산, 연산 집약적 | 긴 프롬프트, 낮은 Prefix Cache 적중, 작은 `max_num_batched_tokens`로 인한 다수 청크, 프리필 중 선점 | `request_prefill_time_seconds`, `request_prefill_kv_computed_tokens` |
| 디코드 (decode) | 토큰을 하나씩 생성, 메모리 대역폭 집약적 | 큰 디코드 배치(`max_num_seqs`), 같은 스텝에 섞이는 긴 프리필 청크, KV 선점, Speculative Decoding 설정 | `inter_token_latency_seconds`, `num_requests_running` |

디코드 요청은 연산량 대비 KV 캐시 읽기 비중이 커서 메모리 대역폭에 민감하고, 프리필은 행렬 연산 비중이 커서 GPU 연산에 민감합니다. Chunked Prefill은 이 두 성격이 다른 작업을 한 배치에 섞어 GPU를 더 바쁘게 만들지만, 그 대가로 디코드 요청 한 스텝의 시간이 길어질 수 있습니다. 공식 Optimization 문서가 "작은 `max_num_batched_tokens`(예: 2048)는 ITL에 유리하고, 큰 값은 TTFT에 유리하다"고 설명하는 이유가 바로 이 구조입니다.

---

## 2. 지연 시간 진단: 어느 구간이 느린지 먼저 구분한다

### 2.1 증상별 원인 분류 표

지연 시간이 나빠졌을 때 설정을 하나씩 바꿔 보는 대신, 다음 표로 어느 구간이 원인인지 먼저 좁힙니다. 모든 판단은 같은 시간 창의 p95나 p99를 기준으로 합니다.

| 관찰 | 의심 구간 | 대시보드에서 확인할 것 | 우선 조치 |
|---|---|---|---|
| TTFT p95 상승, ITL 정상, `request_queue_time_seconds` 상승 | 대기 | `num_requests_waiting`, `num_requests_running`이 `max_num_seqs` 근처, `kv_cache_usage_perc` 여유 | `max_num_seqs` 상향, KV 공간 확보, 대기열 상한(`max_num_queued_reqs`)과 스케일아웃 검토 |
| TTFT p95 상승, 대기 시간은 작고 `request_prefill_time_seconds` 상승 | 프리필 | 프롬프트 길이 분포, `prefix_cache_hits`/`queries`, `request_prefill_kv_computed_tokens`, `max_num_batched_tokens` | Prefix Caching 적중률 개선, 토큰 예산 조정, 긴 프롬프트 분할 기준 조정 |
| ITL p95 상승, TTFT와 대기는 정상 | 디코드 | `num_requests_running` 상승, `iteration_tokens_total` 증가, 같은 스텝의 프리필 혼입 | `max_num_batched_tokens` 또는 유입 동시성 완화, `max_num_active_seqs`로 RUNNING 축소 |
| TTFT와 ITL 모두 상승, `kv_cache_usage_perc` 90% 이상, `num_preemptions` 증가 | KV 압박과 선점 | `request_num_preemptions`, `kv_cache_usage_perc`, 선점 로그 | `max_num_seqs` 또는 `max_model_len` 현실화, KV 캐시 확대(TP, 양자화, KV dtype), 레플리카 증설 |
| 서버 TTFT는 정상인데 클라이언트 TTFT만 상승 | 프런트엔드, 네트워크 | `--enable-per-request-metrics`의 `server_queue_times`와 `server_ttfts` 대 클라이언트 TTFT | 토크나이저, 채팅 템플릿, 멀티모달 전처리, 프록시 버퍼링, 연결 재사용 점검 |
| 요청 실패 503가 늘고 대기 시간이 급감 | 입장 제한 | `max_num_queued_reqs` 또는 `max_num_queued_tokens` 도달 여부 | 상한 상향 또는 스케일아웃. 503은 과부하 신호이므로 조용히 넘기지 않음 |

여기서 `num_preemptions`와 `kv_cache_usage_perc`를 반드시 함께 보는 이유는, 선점이 ITL과 TTFT 둘 다에 영향을 주기 때문입니다. 선점된 요청은 V1 기본 모드인 RECOMPUTE로 프롬프트와 지금까지 생성한 토큰을 다시 계산해야 하고, 그동안 다른 요청의 배치에도 부하가 더해집니다. 공식 문서에 나오는 선점 경고 문장은 다음과 같은 형식입니다.

```text
WARNING ... scheduler.py: Sequence group 0 is preempted by PreemptionMode.RECOMPUTE mode
because there is not enough KV cache space. This can affect the end-to-end performance.
Increase gpu_memory_utilization or tensor_parallel_size to provide more KV cache memory.
total_cumulative_preemption_cnt=1
```

### 2.2 대시보드 지표와 PromQL 예시

vLLM은 OpenAI 호환 API 서버의 `/metrics` 엔드포인트로 Prometheus 메트릭을 노출합니다. TTFT와 ITL을 진단할 때 최소한 다음 지표는 함께 봐야 합니다.

- `vllm:time_to_first_token_seconds`, `vllm:inter_token_latency_seconds`, `vllm:request_time_per_output_token_seconds`: 지연 시간 히스토그램
- `vllm:request_queue_time_seconds`, `vllm:request_prefill_time_seconds`, `vllm:request_decode_time_seconds`: 구간별 시간 히스토그램
- `vllm:num_requests_running`, `vllm:num_requests_waiting`, `vllm:num_requests_waiting_by_reason`: 실행 수와 대기 수, 대기 사유(`capacity`, `deferred`)
- `vllm:kv_cache_usage_perc`, `vllm:num_preemptions`, `vllm:request_num_preemptions`: KV 압박과 선점
- `vllm:prefix_cache_queries`, `vllm:prefix_cache_hits`, `vllm:prompt_tokens_cached`, `vllm:prompt_tokens_cached_by_source`: Prefix Cache 적중량
- `vllm:iteration_tokens_total`, `vllm:cudagraph_step_tokens`: 스텝당 처리 토큰 수. 배치가 시퀀스 상한에 막히는지 토큰 예산에 막히는지 읽는 단서

```promql
# 최근 5분 Prefix Cache 히트율 (토큰 기준)
sum(rate(vllm:prefix_cache_hits[5m])) / sum(rate(vllm:prefix_cache_queries[5m]))

# 최근 5분 TTFT p95
histogram_quantile(0.95, sum(rate(vllm:time_to_first_token_seconds_bucket[5m])) by (le))

# 대기 구간과 프리필 구간의 p95를 따로 본다
histogram_quantile(0.95, sum(rate(vllm:request_queue_time_seconds_bucket[5m])) by (le))
histogram_quantile(0.95, sum(rate(vllm:request_prefill_time_seconds_bucket[5m])) by (le))

# 스트리밍 체감에 직결되는 ITL p95
histogram_quantile(0.95, sum(rate(vllm:inter_token_latency_seconds_bucket[5m])) by (le))
```

여러 모델이나 여러 엔진 인스턴스를 한 Prometheus에 모으고 있다면 `by (le)`만으로 합치지 말고 `model_name` 같은 라벨로 나눠야 합니다. 서로 다른 워크로드의 히스토그램 버킷을 합치면 p95가 왜곡됩니다. 대기 사유는 `vllm:num_requests_waiting_by_reason{reason="capacity"}`와 `{reason="deferred"}`로 나뉘는데, `capacity`는 스케줄링 자리나 토큰 예산이 없어서 기다리는 경우이고 `deferred`는 LoRA 예산, KV 전송, 차단 상태 같은 일시적 제약으로 미뤄진 경우입니다.

히스토그램 버킷 기본값도 확인해야 합니다. v0.36.0 `vllm/v1/metrics/buckets.py` 기준으로 TTFT 버킷은 1ms부터 2560초까지 촘촘하지만, 요청 단계 히스토그램(`request_latency` 계열: e2e, queue, prefill, decode)의 가장 작은 기본 경계는 0.3초입니다. "대기 시간 300ms 이하" 같은 SLO를 대시보드에서 정확히 보려면 버킷을 직접 지정해야 합니다. 공식 문서 예시처럼 서버를 시작할 때 `--custom-histogram-buckets`로 바꿀 수 있습니다.

```bash
vllm serve Qwen/Qwen2.5-7B-Instruct \
  --custom-histogram-buckets '{"request_latency": [0.01, 0.05, 0.1, 0.25, 0.5, 1.0, 5.0, 30.0]}'
```

`request_latency` 계열 하나를 바꾸면 e2e, queue, inference, prefill, decode 히스토그램이 함께 바뀝니다. TTFT나 ITL만 따로 바꾸려면 각각 `time_to_first_token`, `inter_token_latency` 키를 쓰면 됩니다. 버킷 경계마다 시계열이 하나씩 늘어나므로 운영에 필요한 계열만 짧게 지정하는 편이 좋습니다.

### 2.3 벤치마크로 같은 조건에서 재현하기

대시보드는 운영 트래픽을 보여 주지만, 설정을 바꿔 가며 비교하려면 통제된 벤치마크가 필요합니다. vLLM의 `vllm bench serve`는 클라이언트 측 TTFT, TPOT, ITL, E2EL을 계산하고, `--goodput`으로 SLO를 만족한 요청의 처리량까지 보여 줍니다.

```bash
vllm bench serve \
  --backend openai-chat \
  --endpoint /v1/chat/completions \
  --model Qwen/Qwen2.5-7B-Instruct \
  --dataset-name sharegpt \
  --dataset-path /data/ShareGPT_V3_unfiltered_cleaned_split.json \
  --num-prompts 500 \
  --request-rate 8 \
  --burstiness 1.0 \
  --max-concurrency 64 \
  --percentile-metrics ttft,tpot,itl,e2el,client_queue_time \
  --metric-percentiles 50,90,95,99 \
  --goodput ttft:800 tpot:40 \
  --save-result --save-detailed
```

위 명령은 초당 8건의 요청을 푸아송 분포(`--burstiness 1.0`)로 보내면서 클라이언트 동시성을 64로 제한하는 SLA 검증 패턴입니다. `--goodput ttft:800 tpot:40`은 TTFT 800ms, TPOT 40ms라는 SLO 안에 들어온 요청만 세어 처리량을 따로 계산합니다. `--goodput`이 받는 이름은 `ttft`, `tpot`, `e2el`뿐이고 값의 단위는 밀리초이므로 ITL은 goodput 조건에 넣을 수 없습니다. 최대 처리량을 볼 때는 `--request-rate inf --max-concurrency 64`처럼 보내고, 대신 `--max-concurrency`가 만든 클라이언트 대기 시간(`client_queue_time`)을 TTFT와 분리해서 해석합니다.

공식 Benchmark CLI 문서에 실린 출력 예시에서 관련 항목만 옮기면 다음과 같습니다. 아래 숫자는 문서 예시이며 필자의 측정값이 아닙니다.

```text
============ Serving Benchmark Result ============
Successful requests:                     10
Benchmark duration (s):                  5.78
Request throughput (req/s):              1.73
---------------Time to First Token----------------
Mean TTFT (ms):                          71.54
Median TTFT (ms):                        73.88
P99 TTFT (ms):                           79.49
-----Time per Output Token (excl. 1st token)------
Mean TPOT (ms):                          7.91
Median TPOT (ms):                        7.96
P99 TPOT (ms):                           8.03
---------------Inter-token Latency----------------
Mean ITL (ms):                           7.74
Median ITL (ms):                         7.70
P99 ITL (ms):                            8.39
==================================================
```

벤치마크에서 가장 흔히 놓치는 함정은 Prefix Cache 오염입니다. 공식 문서도 같은 서버를 상대로 `vllm bench serve`를 반복하면 앞선 실행이 남긴 Prefix Cache를 재사용해 처리량이 부풀려질 수 있다고 경고합니다. 합성 random 데이터셋도 `--seed` 기본값이 0이라 반복 실행 시 같은 프롬프트가 나오고, 같은 실행 안에서도 공유 접두사가 있으면 캐시 적중이 생깁니다. 설정 A와 B를 비교할 때는 서버를 재시작하거나 `vllm bench sweep serve`로 실행 사이 캐시를 초기화하고, 같은 데이터셋·같은 `--seed`·같은 부하 패턴을 쓰며, 평균보다 p50, p95, p99와 goodput을 함께 비교해야 합니다.

또 하나의 기준점은 서버 시작 로그의 KV 캐시 용량입니다. vLLM은 시작할 때 `GPU KV cache size`와 `Maximum concurrency for N tokens per request`를 로그로 남깁니다. 공식 문서에 나온 계산은 `최대 동시성 = KV 캐시 토큰 수 / max_model_len`입니다. 이 숫자가 실제 `max_num_seqs` 후보를 정하는 출발점이고, 용량 계획이면 이 값의 80~90% 부근에서 부하 시험을 시작하는 것이 현실적입니다. 반대로 이 값보다 훨씬 큰 `max_num_seqs`를 잡으면 대기 요청이 아니라 KV 선점이 먼저 터집니다.

---

## 3. Prefix Caching: 프리필 시간을 줄이는 첫 번째 레버

### 3.1 블록 해시 기반 캐시 재사용 메커니즘

Automatic Prefix Caching(APC)은 새 요청의 프롬프트가 기존 요청과 같은 접두사를 가지면 그 접두사에 해당하는 KV 캐시 블록을 재사용해 프리필 계산을 건너뜁니다. vLLM은 해시 기반으로 이를 구현합니다. 각 KV 캐시 블록을 `(부모 블록 해시, 이 블록의 토큰 ID 튜플, 추가 해시)`의 해시로 식별하는데, 부모 해시가 체인처럼 이어지므로 "이 블록 앞의 모든 토큰"이 해시에 반영됩니다. 공식 설계 문서의 예시처럼 블록 3의 해시는 블록 3의 토큰뿐 아니라 앞선 블록 1, 2의 토큰까지 포함합니다. 그래서 앞부분의 토큰이 하나라도 달라지면 그 블록과 그 뒤의 모든 블록이 캐시 미스가 됩니다.

추가 해시에는 LoRA ID, 멀티모달 입력 해시, 멀티테넌트 격리를 위한 캐시 솔트(`cache_salt`) 따위가 들어갑니다. 같은 텍스트라도 LoRA 어댑터나 이미지가 다르면 KV 값이 달라지므로 해시에 함께 묶는 것입니다. v0.36.0 `CacheConfig` 기준으로 기본 블록 크기는 64토큰(`DEFAULT_BLOCK_SIZE = 64`)이고 `enable_prefix_caching` 기본값은 `True`이며, `EngineArgs`는 모델이 Prefix Caching을 지원하면 기본으로 켜고 지원하지 않으면 끕니다. 공식 문서는 V1에서 Chunked Prefill과 Prefix Caching이 가능한 모델에서 기본 활성화된다고 설명합니다. Encoder-Decoder 모델처럼 지원하지 않는 구조에서는 둘 다 꺼집니다.

| 동작 | v0.36.0 소스와 문서에서 확인한 내용 |
|---|---|
| 해시 단위 | 가득 찬 블록(full block)만 캐시. 기본 블록 크기는 64토큰이고 `--block-size`로 바꿀 수 있음 |
| 조회 범위 | 프롬프트의 시작부터 이어지는 가장 긴 캐시 적중 블록 열. 부분 블록은 적중하지 않음 |
| 마지막 토큰 | 로짓을 구해야 하므로 `num_tokens - 1`까지만 캐시 적중으로 인정하고 마지막 토큰은 다시 계산 |
| 블록 정렬 | 할당이 블록 경계에 맞춰지므로 프롬프트 전체가 적중해도 마지막 블록을 다시 계산할 수 있음 |
| 해시 기본값 | v0.11부터 SHA-256이 기본. `--prefix-caching-hash-algo`로 `sha256`, `sha256_cbor`, `xxhash`, `xxhash_cbor` 선택 |
| 사용 중 보호 | 적중 블록은 참조 카운트(`ref_cnt`)를 올리고 빈 큐에서 제거해 실행 중인 요청의 블록이 함부로 쫓겨나지 않게 함 |
| 제거 정책 | 빈 블록 큐를 이용한 LRU. KV 캐시가 부족해 새 블록이 필요할 때 오래된 빈 블록부터 회수 |
| 프리필 선점 | 블록 할당 실패로 요청이 선점되면 V1 기본 RECOMPUTE 모드에서 나중에 다시 계산 |

해시 알고리즘은 보안과 재현성 사이에서 고릅니다. 공식 설계 문서와 v0.36.0 Engine Arguments 설명을 정리하면 다음과 같습니다.

| `--prefix-caching-hash-algo` | 직렬화와 해시 | 특징 |
|---|---|---|
| `sha256` (기본) | Python Pickle + SHA-256 | 충돌 위험이 낮은 안전한 기본값. Python이나 vLLM 버전이 다르면 해시가 재현되지 않을 수 있음 |
| `sha256_cbor` | canonical CBOR + SHA-256 | 언어와 환경을 넘어 재현 가능한 결정적 해시. 여러 인스턴스나 환경에서 같은 캐시 키를 맞출 때 권장 |
| `xxhash` | Pickle + xxHash 128비트 | 빠른 비암호화 해시. 선택 패키지 `xxhash` 필요. 이론적 충돌 위험이 있어 멀티테넌트에서는 주의 |
| `xxhash_cbor` | canonical CBOR + xxHash | 재현 가능한 직렬화에 빠른 해시를 조합. 역시 비암호화 해시의 충돌 위험을 감수 |

보안 관점에서 멀티테넌트 서비스는 `cache_salt`를 눈여겨봐야 합니다. 요청 본문에 `"cache_salt": "tenant-a"` 같은 값을 넣으면 첫 블록 해시에 이 값이 섞여, 같은 솔트를 쓴 요청끼리만 캐시를 공유합니다. 공식 설계 문서는 이를 다른 사용자의 캐시 내용을 응답 시간 차이로 추측하는 타이밍 공격을 막는 장치로 설명합니다. 반대로 테넌트마다 다른 솔트를 쓰면 테넌트 간 캐시 재사용은 포기하는 대신 격리를 얻습니다. 요청마다 무작위 솔트를 넣으면 재사용이 거의 사라지므로, 신뢰 그룹 단위로 고정된 솔트를 쓰는 것이 맞습니다.

### 3.2 히트율과 캐시 절감량 측정

Prefix Cache가 실제로 얼마나 일했는지는 두 가지 층위로 봅니다. 첫째는 토큰 기준 히트율이고, 둘째는 요청별 캐시 적중 토큰 수입니다.

```promql
# 공식 문서가 정의한 Prefix Cache 히트율: 두 카운터의 증가량 비율
sum(rate(vllm:prefix_cache_hits[5m])) / sum(rate(vllm:prefix_cache_queries[5m]))

# 프리필에서 캐시 없이 새로 계산한 KV 토큰 수의 중앙값 (request_prompt_tokens와 함께 비교)
histogram_quantile(0.5, sum(rate(vllm:request_prefill_kv_computed_tokens_bucket[5m])) by (le))
```

`vllm:prefix_cache_queries`와 `vllm:prefix_cache_hits`는 모두 토큰 수 기준 카운터입니다. `vllm:prompt_tokens_cached`는 로컬과 외부 KV 커넥터를 합친 캐시 적중 토큰 수이고, `vllm:prompt_tokens_cached_by_source`는 적중을 공급한 계층을 `device`, `host`, `disk`, `p2p`, `external_unspecified`로 나눠 보여 줍니다. 여러 vLLM 인스턴스나 KV 오프로드 커넥터를 쓰는 구성에서는 `external_prefix_cache_hits`와 `external_prefix_cache_queries`도 함께 봐야 전체 그림이 나옵니다.

요청 하나하나의 적중량을 보고 싶다면 서버를 `--enable-prompt-tokens-details`로 시작하면 됩니다. `/v1/chat/completions`와 `/v1/completions` 응답의 `usage.prompt_tokens_details.cached_tokens`에 적중 토큰 수가 찍히고, 스트리밍에서는 `stream_options: {"include_usage": true}`를 보내야 마지막 청크에 사용량이 실립니다. `/v1/responses`는 이 옵션과 무관하게 `usage.input_tokens_details.cached_tokens`를 항상 보고합니다.

```bash
# 같은 시스템 프롬프트를 앞에 고정한 멀티턴 요청 예시
curl http://localhost:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "Qwen/Qwen2.5-7B-Instruct",
    "messages": [
      {"role": "system", "content": "당신은 ACME 문서를 안내하는 도우미입니다. 아래 규칙을 항상 따릅니다. ..."},
      {"role": "user", "content": "지난 분기 배포 일정을 요약해 줘."}
    ],
    "stream": true,
    "stream_options": {"include_usage": true},
    "cache_salt": "tenant-a"
  }'
```

이 요청을 같은 시스템 프롬프트로 반복하면 첫 요청이 블록을 채운 뒤 다음 요청부터 앞쪽 고정 블록이 적중합니다. 반대로 사용자마다 다른 이름이나 시각이 시스템 프롬프트 맨 앞에 들어가면 첫 블록부터 해시가 달라져 뒤의 긴 지침도 전부 다시 계산됩니다.

### 3.3 프리픽스 캐싱을 망치는 패턴과 튜닝 기준

Prefix Caching은 켜는 것만으로 끝나지 않습니다. 프롬프트 구조와 라우팅이 캐시 친화적이지 않으면 히트율은 0에 가깝습니다. 실무에서 자주 보는 실패 패턴은 다음과 같습니다.

- **맨 앞의 가변 값**: "현재 시각 2027-01-02 16:05:12", 요청 ID, 사용자 이름, 무작위 지문을 시스템 프롬프트 첫머리에 넣으면 매 요청이 첫 블록부터 달라집니다. 고정 지침을 맨 앞에 두고 가변 값은 사용자 메시지 쪽으로 옮깁니다.
- **가변 순서의 컨텍스트**: few-shot 예시, 검색 문서, 도구 정의 목록의 순서가 요청마다 바뀌면 접두사가 어긋납니다. 정렬 순서와 직렬화 형식을 고정합니다.
- **멀티턴 기록 편집**: 이전 대화를 토큰 단위로 그대로 유지하고 새 내용을 끝에 덧붙여야 재사용됩니다. 앞선 턴을 요약하거나 잘라 내면 그 지점 이후가 전부 미스입니다.
- **블록 경계보다 짧은 공유 접두사**: 64토큰 블록 하나를 채우지 못하는 짧은 공유 문장은 캐시되지 않습니다. 공유 프롬프트가 블록 경계에 맞게 길면 더 안정적으로 적중합니다.
- **라우터의 무작위 분산**: KV 캐시는 기본적으로 인스턴스 로컬입니다. 같은 시스템 프롬프트를 쓰는 요청이 여러 레플리카에 라운드로빈으로 흩어지면 각 레플리카가 따로 예열됩니다. 세션 선호도나 캐시 인식 라우팅으로 같은 접두사 요청을 같은 인스턴스에 보내거나, 공유 외부 KV 캐시 계층을 검토합니다.
- **캐시 압박과 제거**: KV 캐시 사용률이 높고 요청 간격이 길면 LRU 빈 큐에서 블록이 회수됩니다. `kv_cache_usage_perc`와 필요하면 `--kv-cache-metrics`로 켜는 `kv_block_reuse_gap_seconds` 같은 샘플링 메트릭을 함께 봅니다.
- **해시 재현성 불일치**: 여러 인스턴스가 같은 접두사를 공유해야 하는데 기본 `sha256`이 Pickle 직렬화를 쓴다면 Python이나 vLLM 버전이 다른 노드끼리 해시가 맞지 않을 수 있습니다. 문서가 권장하는 `sha256_cbor`처럼 환경을 넘어 재현되는 직렬화를 씁니다.
- **캐시가 줄여 주지 않는 구간**: APC는 프리필 시간만 줄입니다. 디코드 생성 시간은 줄이지 않으므로, 출력이 길고 프롬프트가 짧은 워크로드에서는 E2E 개선이 작습니다. ITL이 문제라면 4장과 5장을 봐야 합니다.
- **벤치마크 오염**: 같은 서버를 반복 벤치마크하면 이전 실행이 남긴 Prefix Cache가 적중해 처리량과 TTFT가 실제보다 좋게 나옵니다. 캐시를 비우거나 서버를 재시작하고, `--seed`를 바꾸거나 `vllm bench sweep serve`를 씁니다.

운영 설정은 다음처럼 정리할 수 있습니다. 아래 명령에서 `--enable-prefix-caching`은 지원 모델에서 이미 기본값이지만 의도를 명시하는 용도이고, 핵심은 해시 알고리즘과 프롬프트·라우팅 설계입니다.

```bash
vllm serve Qwen/Qwen2.5-7B-Instruct \
  --enable-prefix-caching \
  --prefix-caching-hash-algo sha256_cbor \
  --enable-prompt-tokens-details
```

> Prefix Caching은 "프롬프트를 어떻게 배열하느냐"의 문제입니다. 고정된 지침과 문서를 항상 맨 앞에 두고, 가변 값은 뒤로 보내고, 가능하면 같은 접두사 요청을 같은 인스턴스로 보내는 것만으로 프리필 시간을 크게 줄일 수 있습니다. 반대로 맨 앞의 시각이나 요청 ID 하나가 모든 블록을 무효화합니다.

---

## 4. Chunked Prefill과 max_num_batched_tokens: TTFT와 ITL의 교환비

### 4.1 스케줄링 규칙과 토큰 예산

vLLM V1에서 Chunked Prefill은 가능한 모델이면 기본으로 켜집니다. `SchedulerConfig.enable_chunked_prefill`의 필드 기본값은 `True`이고, `EngineArgs`는 모델이 Chunked Prefill을 지원하면 기본으로 켭니다. 공식 Optimization 문서는 V1의 기본 동작을 이렇게 설명합니다.

- 디코드 요청을 먼저 배치한다.
- `max_num_batched_tokens` 예산 안에 남는 토큰이 있으면 대기 중인 프리필 요청을 이어서 배치한다.
- 프리필 요청이 남은 예산에 들어가지 않으면 자동으로 여러 청크로 나눈다.

소스 `scheduler.py`에서 이 규칙은 두 예산으로 구현됩니다. 매 스텝 `token_budget = max_num_scheduled_tokens`(지정하지 않으면 `max_num_batched_tokens`)로 시작하고, `input_budget = max_num_batched_tokens`도 따로 둡니다. RUNNING 요청에 토큰을 배정할 때마다 두 예산을 깎고, Speculative Decoding이 있으면 `input_budget`에서 드래프트 슬롯을 먼저 예약합니다. 그래서 Speculative Decoding을 켠 경우 `max_num_scheduled_tokens`가 `max_num_batched_tokens`보다 작을 수 있습니다.

| 설정 상태 | 동작 | 주의점 |
|---|---|---|
| Chunked Prefill 켜짐 (V1 기본) | 긴 프리필을 예산 크기만큼 잘라 여러 스텝에 나눠 처리. 디코드 요청은 먼저 배치 | 작은 예산은 ITL에 유리하고 TTFT에 불리. 큰 예산은 반대 |
| Chunked Prefill 꺼짐 | 프롬프트 하나가 한 스텝에 통째로 들어가야 함 | `max_num_batched_tokens`가 `max_model_len`보다 작으면 시작 시 `ValueError`. 긴 프롬프트 하나가 배치를 독점할 수 있음 |
| 지원하지 않는 모델에서 강제로 끔 | 엔진이 경고를 내고, 모델에 따라 충돌하거나 잘못된 출력 가능 | 공식 문서는 공식 지원 여부를 확인하고 강제로 끄지 말라고 경고 |

Chunked Prefill을 끄면 `SchedulerConfig.verify_max_model_len()`이 `max_num_batched_tokens < max_model_len`일 때 다음 오류를 냅니다. 공식 문서도 Chunked Prefill을 끌 때는 `max_num_batched_tokens`를 최소 `max_model_len` 이상으로 잡으라고 안내합니다.

```text
ValueError: max_num_batched_tokens (2048) is smaller than max_model_len (32768).
This effectively limits the maximum sequence length to max_num_batched_tokens and makes vLLM reject longer sequences.
Please increase max_num_batched_tokens or decrease max_model_len.
```

Chunked Prefill을 끈 상태에서는 `max_num_scheduled_tokens`와 Speculative Decoding 예약분까지 고려했을 때 가장 긴 허용 프롬프트가 한 스텝에 들어가야 합니다. 모델이 KV 캐시가 없는 구조라 엔진이 이를 감지하면 Chunked Prefill과 Prefix Caching을 끄고 필요하면 유효 컨텍스트 길이를 낮춘다고 문서는 설명합니다. 운영 서버에서는 특별한 이유가 없다면 V1 기본값인 Chunked Prefill을 유지하는 편이 안전합니다.

### 4.2 max_num_batched_tokens 튜닝 기준

`max_num_batched_tokens`는 한 iteration에서 처리할 수 있는 최대 토큰 수입니다. Chunked Prefill이 켜져 있으면 이 값이 "한 스텝에 프리필을 얼마나 많이 섞을지"를 정하는 손잡이가 됩니다. 공식 Optimization 문서의 지침은 다음과 같습니다.

- 작은 값(예: 2048)은 한 스텝에 섞이는 프리필 토큰이 적어 ITL이 좋아집니다.
- 큰 값은 한 스텝에 더 많은 프리필 토큰을 처리하므로 TTFT가 좋아집니다.
- 처리량을 최대화하려면 특히 작은 모델과 큰 GPU에서 `max_num_batched_tokens > 8192`를 권장합니다.
- `max_num_batched_tokens`를 `max_model_len`과 같게 두면 디코드 우선은 유지하면서 거의 V0 기본 스케줄링과 같아집니다.

| 우선 목표 | 출발점 | 함께 볼 지표 | 감수해야 할 반대급부 |
|---|---|---|---|
| 스트리밍 끊김 최소화 (ITL p95) | 문서 예시의 2048 부근에서 시작해 상향 조정 | `inter_token_latency_seconds` p95, `num_requests_running`, `iteration_tokens_total` | 긴 프롬프트가 여러 스텝으로 나뉘어 TTFT가 길어지고 처리량이 낮아질 수 있음 |
| 처리량 최대화 | 8192 초과, 큰 모델·GPU에서는 더 크게 | 출력 토큰 처리량, `kv_cache_usage_perc`, ITL p99 | ITL과 TTFT의 꼬리 지연이 나빠질 수 있음 |
| 긴 프롬프트 TTFT 우선 | 프롬프트 길이와 KV 용량을 보고 키움 | `request_prefill_time_seconds` p95, `request_prefill_kv_computed_tokens` | 같은 스텝에 섞이는 디코드 요청의 ITL이 흔들림 |
| 균형형 범용 | 하드웨어별 기본값에서 부하 시험으로 조정 | TTFT와 ITL p95, goodput | 한쪽만 최적화하지는 못함 |

여기서 "하드웨어별 기본값"은 버전마다 다릅니다. `SchedulerConfig`의 필드 기본값 2048과 128은 테스트용 편의값이고, 실제 `vllm serve`는 `EngineArgs.create_engine_config()`에서 사용 맥락(오프라인 `LLM` 클래스인지 OpenAI API 서버인지)과 GPU 종류에 따라 기본값을 정합니다. v0.36.0 `arg_utils.py`의 `get_batch_defaults()` 기준 GPU 기본값은 다음과 같습니다.

| GPU 등급 | `vllm serve` 기본 (`max_num_batched_tokens` / `max_num_seqs`) | 오프라인 `LLM` 기본 (`max_num_batched_tokens` / `max_num_seqs`) |
|---|---|---|
| 160 GiB 이상 (B200, B300 등) | 16384 / 1024 | 16384 / 1024 |
| 70 GiB 이상 160 GiB 미만, A100 아님, GB10 아님 (H100, H200 등) | 8192 / 1024 | 16384 / 1024 |
| 그 외 (A100, 70 GiB 미만, GB10 등) | 2048 / 256 | 8192 / 256 |

TPU와 CPU는 별도 기본값을 쓰고, `--performance-mode throughput`을 쓰면 사용자가 직접 지정하지 않은 `max_num_batched_tokens`와 `max_num_seqs` 기본값이 두 배가 됩니다. `max_num_seqs`를 지정하지 않았을 때는 `min(기본 max_num_seqs, max_num_batched_tokens)`으로 결정되므로, 사용자가 `max_num_batched_tokens`만 작게 잡으면 시퀀스 상한도 함께 낮아질 수 있습니다. 서버를 띄울 때 로그의 `Chunked prefill is enabled with max_num_batched_tokens=...` 문장과 엔진 설정을 확인해 실제 적용값을 아는 것이 출발점입니다.

설정 검증 규칙도 알아 둡니다. `SchedulerConfig.verify_max_model_len()`은 다음을 강제합니다.

- `max_num_batched_tokens`는 `max_num_seqs`보다 크거나 같아야 합니다. 어기면 시작 시 `ValueError`가 납니다.
- `max_num_batched_tokens > max_num_seqs * max_model_len`이면 경고가 나옵니다. 동시성 대비 예산이 비현실적으로 크다는 뜻입니다.
- `long_prefill_token_threshold`는 `max_model_len`보다 클 수 없습니다.
- Chunked Prefill을 끄면 `max_num_batched_tokens >= max_model_len`이어야 합니다.

긴 프롬프트 하나가 예산을 어떻게 소비하는지 구조만 산수로 보면 이렇습니다. 실측값이 아니라 구조 설명용 계산입니다.

```text
프롬프트 8,000토큰, Prefix Cache 적중 0, 다른 요청 없음, 스텝 오버헤드는 논외
- max_num_batched_tokens = 2048: 2048 + 2048 + 2048 + 1856, 총 4스텝 뒤 프롬프트 계산 완료
- max_num_batched_tokens = 16384: 8,000토큰을 한 스텝에 계산

같은 8,000토큰 프롬프트를 처리하는 동안, 다른 디코드 요청이 배치에 함께 있다면
- 2048 예산: 매 스텝 최대 2048토큰의 프리필이 디코드와 섞임
- 16384 예산: 첫 스텝에 8,000토큰의 프리필이 디코드와 섞이며, 그 스텝의 디코드 지연이 크게 늘 수 있음
```

첫 토큰은 프롬프트가 모두 계산된 뒤에 나오므로, 청크 수가 많아질수록 TTFT가 길어집니다. 반대로 한 스텝에 큰 프리필 청크가 들어가면 같은 스텝의 디코드 요청들이 그 연산을 기다려 ITL이 튑니다. 이 교환비가 4장과 5장을 함께 봐야 하는 이유입니다.

### 4.3 긴 프롬프트가 다른 요청을 굶지 않게: long_prefill_token_threshold

Chunked Prefill을 켜 두면 한 스텝의 토큰 예산을 긴 프롬프트 하나가 거의 다 가져갈 수 있습니다. 디코드 요청은 우선 처리되지만, 뒤에 대기 중인 다른 프리필 요청은 그 긴 프롬프트가 끝날 때까지 토큰 예산을 조금씩만 받습니다. v0.36.0에는 이를 제어하는 `--long-prefill-token-threshold`와 `--long-prefill-token-threshold-adaptive`가 있습니다.

- `--long-prefill-token-threshold`: 기본값 0은 비활성화. 값을 주면 프롬프트가 이 토큰 수보다 긴 요청을 "긴 요청"으로 보고, 한 스텝에 배정하는 새 토큰 수를 이 값으로 제한합니다. Chunked Prefill이 꺼져 있으면 무시됩니다.
- 이 상한은 배치에 요청이 하나뿐이면 적용되지 않습니다. 다른 요청을 굶길 상대가 없기 때문입니다.
- `--long-prefill-token-threshold-adaptive`: 켜면 실효 상한을 `max(threshold, max_num_batched_tokens / 대기 및 실행 요청 수)`로 올립니다. 동시 요청이 적을 때는 예산을 더 쓰고, 요청이 많을 때는 공정 분배 이하로 내려가지 않게 합니다.

```bash
# 스텝 예산은 8192로 두되, 긴 프롬프트 하나가 한 스텝에 가져가는 몫은 2048로 제한
vllm serve Qwen/Qwen2.5-7B-Instruct \
  --max-num-batched-tokens 8192 \
  --long-prefill-token-threshold 2048 \
  --long-prefill-token-threshold-adaptive
```

이 설정이 켜져 있으면 긴 프롬프트 하나가 8192 예산을 전부 먹고 뒤의 짧은 프롬프트들이 여러 스텝을 기다리는 일을 막을 수 있습니다. 대신 긴 프롬프트 자체의 TTFT는 길어집니다. 긴 문서 요약처럼 프롬프트가 긴 요청이 주류라면 threshold를 끄거나 크게 잡고, 짧은 대화 요청과 긴 문서 요청이 섞이는 서비스에서 p95 TTFT가 긴 요청 하나에 끌려 올라간다면 이 값을 조정하는 것이 맞습니다.

파이프라인 병렬(Pipeline Parallelism)을 쓰는 구성에는 또 다른 제약이 있습니다. 공식 문서에 따르면 PP에서는 남은 미캐시 프리필 토큰을 스테이지 수로 나눠 올림한 값을 스텝당 프리필 한도로 쓰는데, `--pp-microbatch-min-tokens`(기본 4096)가 하한 역할을 합니다. 예를 들어 18,000토큰 프롬프트, 4스테이지, `max_num_batched_tokens 16384`이면 첫 청크는 4500토큰이고 이후 4096 하한 때문에 청크가 4500, 4096, 4096, 4096, 1212로 나뉩니다. 하한을 0으로 두면 16384, 1616으로 나뉩니다. PP를 쓰는데 청크가 생각보다 잘게 쪼개진다면 이 값을 함께 확인해야 합니다.

### 4.4 Chunked Prefill 운영 함정

- **Chunked Prefill을 끄고 long budget을 강제로 맞추기**: `max_num_batched_tokens`를 `max_model_len` 이상으로 크게 잡으면 시작은 되지만, 한 스텝의 토큰 수가 커져 ITL과 KV 압박이 나빠지고 모델에 따라 비지원 조합일 수 있습니다. V1에서는 기본 활성 상태를 유지하는 편이 좋습니다.
- **토큰 예산만 키우고 ITL 꼬리 지연을 안 보기**: 평균 TTFT와 처리량은 좋아지는데 p99 ITL만 튀는 경우가 흔합니다. 스트리밍 UX는 평균보다 p95, p99 ITL에 민감합니다.
- **토큰 예산만 줄이고 긴 프롬프트 TTFT를 안 보기**: 2048 예산은 ITL에 좋지만 8K, 32K 프롬프트는 여러 스텝을 거쳐야 첫 토큰이 나옵니다. Prefix Caching 적중률이 낮은 긴 문서 워크로드에서는 체감 TTFT가 크게 나빠집니다.
- **긴 프롬프트 하나가 p95 TTFT를 지배**: `long_prefill_token_threshold`와 adaptive 옵션으로 한 요청의 스텝당 몫을 제한하거나, 짧은 요청과 긴 요청의 큐를 분리하는 라우팅을 검토합니다.
- **과부하에서 TTFT SLO 지키기**: `--max-num-queued-tokens`는 프리필 단계에 있는 요청들의 총 프롬프트 토큰 수가 상한을 넘으면 새 요청을 HTTP 503으로 거절합니다. 문서는 이 상한을 `목표 TTFT × 프리필 처리량`으로 잡으라고 안내합니다. 다만 부분적으로 프리필된 요청도 프롬프트 전체 길이로 계산되고 Prefix Cache 적중분은 프리필이 끝나야 알 수 있어서 실제 예상보다 일찍 거절하는 보수적 계산입니다. 이 503은 버그가 아니라 admission 제어이므로 클라이언트의 재시도나 다른 인스턴스 라우팅과 함께 설계해야 합니다.
- **멀티모달 입력의 청크 경계**: `--disable-chunked-mm-input`을 켜면 멀티모달 항목 하나를 부분적으로 스케줄하지 않아 청크 경계가 달라집니다. 이미지가 섞인 프롬프트에서 TTFT가 예상과 다르면 이 옵션과 `encoder_cache_size`를 함께 봅니다.
- **Mamba 계열 하이브리드 모델의 정렬**: 일부 하이브리드 모델은 프리필 청크가 블록 경계나 프리필 체크포인트 정렬을 맞춰야 해서 실제 청크 크기가 설정보다 작아질 수 있습니다. 시작 시 정렬 검증 경고나 오류가 없는지 확인합니다.

---

## 5. max_num_seqs와 동시성 제어: ITL과 대기의 상한

### 5.1 max_num_seqs가 정하는 세 가지

`--max-num-seqs`는 한 iteration에서 처리할 최대 시퀀스 수입니다. 그런데 vLLM 소스와 문서를 보면 이 값은 단순히 "동시 요청 수" 하나만 정하지 않습니다.

- **스케줄러의 RUNNING 상한**: `scheduler.py`는 `max_num_running_reqs = scheduler_config.max_num_seqs`로 두고, 실행 중인 요청 수가 이 값에 닿으면 새 WAITING 요청을 RUNNING으로 들이지 않습니다.
- **모델 러너 자원 크기**: 공식 Engine Arguments 문서는 `max_num_seqs`가 모델 러너의 요청별 버퍼와 CUDA 그래프 캡처 크기를 정한다고 설명합니다. 값을 낮추면 동시 요청 수뿐 아니라 시작 시점의 활성화 메모리와 CUDA 그래프 메모리도 함께 줄어듭니다.
- **기본 입장 상한**: `max_num_active_seqs`를 따로 지정하지 않으면 `max_num_seqs`가 곧 admission 상한입니다. v0.36.0에는 입장 상한만 낮추는 `--max-num-active-seqs`가 있어, 모델 러너와 CUDA 그래프 용량은 그대로 두고 RUNNING에 머무는 요청 수만 줄일 수 있습니다. 이 값은 `max_num_seqs` 이하여야 합니다.

동시 요청 수가 늘어나면 디코드 배치가 커집니다. 모델 가중치를 한 번 읽어 여러 시퀀스에 적용하므로 GPU 처리량과 배치 효율은 올라가지만, 한 스텝에서 처리해야 하는 시퀀스 수와 KV 캐시 읽기량이 늘어나 스텝 시간이 길어집니다. 사용자 체감으로는 ITL이 올라가는 것입니다. 동시에 각 실행 요청이 자기 프롬프트와 생성 토큰의 KV 블록을 붙잡고 있으므로, KV 캐시 용량이 받쳐 주지 못하면 블록 할당이 실패하고 선점이 시작됩니다.

선점이 일어나면 스케줄러는 FCFS 정책에서 실행 큐의 가장 뒤 요청을, priority 정책에서 우선순위가 가장 낮은 요청을 내보냅니다. V1 기본 RECOMPUTE 모드에서는 그 요청이 나중에 프롬프트와 생성분을 다시 계산해야 하므로, 전체적으로 TTFT와 ITL 꼬리 지연이 함께 나빠집니다. 그래서 "대기가 많으니 `max_num_seqs`를 올린다"는 처방은 KV 캐시 사용률과 선점 수를 확인한 뒤에만 적용해야 합니다.

운영 모드도 함께 볼 만합니다. `--performance-mode`는 `balanced`(기본), `interactivity`, `throughput` 중에서 고를 수 있습니다. 공식 문서에 따르면 `interactivity`는 작은 배치에서 요청별 지연을 낮추는 쪽으로, `throughput`은 큰 CUDA 그래프와 공격적인 배칭으로 초당 토큰 처리량을 높이는 쪽으로 동작합니다. 소스에서는 `throughput` 모드일 때 사용자가 지정하지 않은 `max_num_batched_tokens`와 `max_num_seqs` 기본값을 두 배로 올립니다. 챗봇처럼 ITL이 중요한 서비스라면 이 모드 차이도 지연 시간에 영향을 줍니다.

### 5.2 동시성과 대기를 제한하는 설정 비교

vLLM에는 `max_num_seqs` 외에도 대기와 입장을 제어하는 설정이 여러 개 있습니다. 어느 계층에서 무엇을 막는지 구분해야 지연 시간 문제와 503 문제를 섞지 않게 됩니다.

| 설정 | 적용 위치 | 제한 대상 | 한도에 닿으면 | 주로 영향을 주는 지표 |
|---|---|---|---|---|
| `max_num_seqs` | 엔진 스케줄러, 모델 러너 | 한 iteration 시퀀스 수, RUNNING 기본 상한, 러너 버퍼와 CUDA 그래프 크기 | 새 요청이 WAITING에 머묾 | ITL, TTFT(대기), KV 선점 |
| `max_num_active_seqs` | 엔진 스케줄러 | RUNNING에 머무는 요청 수. 러너와 그래프 크기는 유지 | 새 요청이 WAITING에 머묾 | ITL, TTFT(대기) |
| `max_num_batched_tokens` | 엔진 스케줄러 | 한 iteration의 토큰 예산 | 프리필이 청크로 나뉘거나, Chunked Prefill이 꺼져 있으면 더 이상 입장하지 못함 | TTFT(프리필), ITL |
| `max_num_queued_reqs` | API 서버 프로세스 | 대기와 실행을 합친 in-flight 요청 수. DP 랭크 전체 합산 | 새 요청을 HTTP 503으로 거절 | 과부하 보호, 503 비율 |
| `max_num_queued_tokens` | API 서버 프로세스 | 프리필 단계에 있는 요청들의 총 프롬프트 토큰 수 | 새 요청을 HTTP 503으로 거절 | TTFT SLO 보호, 503 비율 |

`max_num_queued_reqs`는 vLLM의 사실상 무제한에 가까운 요청 큐에 상한을 두는 거친 용량 밸브입니다. 문서는 `data_parallel_size * max_num_seqs + 원하는 대기 깊이` 정도로 잡으라고 안내합니다. `max_num_seqs`가 DP 랭크별 엔진 입장 상한인 것과 달리, 이 값은 API 서버 프로세스에서 여러 DP 랭크로 라우팅되는 요청 전체를 셉니다. 한도에 닿으면 클라이언트가 다른 인스턴스로 재시도할 수 있도록 503을 돌려줍니다.

`max_num_queued_tokens`는 TTFT 서비스 수준을 지키기 위한 입장 제어입니다. 문서는 상한을 `목표 TTFT × 프리필 처리량`으로 잡으라고 설명합니다. 여기서 프리필 처리량은 배포 전체의 집계 처리량입니다. 다만 이 값은 보수적으로 셉니다. 부분적으로 프리필된 요청도 프롬프트 전체 길이만큼 차지한 것으로 세고, Prefix Cache 적중분은 프리필이 끝나야 알 수 있기 때문입니다. 그래서 실제 백로그보다 이른 시점에 거절할 수 있는데, 문서는 이를 안전한 방향의 오차로 설명합니다. 짧은 프롬프트가 한 스텝에 끝나는 경우에는 이 영향이 거의 없고, Chunked Prefill로 여러 스텝을 도는 긴 프롬프트에서 영향이 큽니다.

또 하나 구분할 점은 `vllm:num_requests_waiting`과 HTTP 503입니다. Waiting은 엔진이 요청을 받아들였지만 아직 실행하지 못한 상태이고, 503은 API 서버가 아예 받지 않은 상태입니다. 대시보드에서 503이 늘고 Waiting이 줄었다면 스케일아웃이나 상한 조정이 필요한 과부하 신호입니다. 503을 없애려고 `max_num_queued_*`만 무작정 올리면 요청은 받아지지만 TTFT가 SLO 밖으로 밀려나므로, 두 지표를 함께 봅니다.

### 5.3 max_num_seqs 조정 기준과 흔한 실수

`max_num_seqs`를 조정할 때는 다음 순서로 판단합니다.

| 관찰 상태 | 해석 | 조치 | 피해야 할 것 |
|---|---|---|---|
| `num_requests_running`이 `max_num_seqs` 근처, `num_requests_waiting` 상승, `kv_cache_usage_perc` 여유, `num_preemptions` 0 | 동시성 상한이 병목 | `max_num_seqs`를 올려 대기 흡수. 올린 뒤 ITL p95 재측정 | KV 여유 없이 올리기 |
| 위와 같지만 `kv_cache_usage_perc` 90% 이상, `num_preemptions` 증가 | KV 캐시가 병목 | `max_num_seqs`를 올리지 말고 KV 확보(TP, 양자화, KV dtype, `max_model_len` 현실화), 필요하면 `max_num_active_seqs` 축소와 레플리카 증설 | "대기가 많으니 시퀀스 상한부터 올리기" |
| ITL p95 상승, TTFT 정상, `num_requests_running` 높음, `iteration_tokens_total` 큼 | 디코드 배치가 너무 큼 | `max_num_active_seqs`를 먼저 낮춰 RUNNING만 줄이고, 그래도 부족하면 `max_num_seqs` 하향 | 러너와 그래프 크기를 모르고 무작정 고정 |
| ITL이 특정 시간대에만 튀고 그때 긴 프롬프트가 들어옴 | 같은 스텝에 섞이는 프리필 청크 | `max_num_batched_tokens` 하향, `long_prefill_token_threshold` 적용, 긴 요청 풀 분리 | ITL만 보고 `max_num_seqs`만 낮추기 |
| 503 증가, Waiting은 오히려 감소 | API 서버 입장 상한 도달 | 스케일아웃, 상한 상향은 용량 확인 후에, 클라이언트 백오프와 다른 인스턴스 재시도 | 503을 지연 문제로 오인해 엔진 값만 만지기 |

실무에서 유용한 순서는 `max_num_active_seqs`를 먼저 시험하는 것입니다. `max_num_seqs`를 낮추면 러너 버퍼와 CUDA 그래프 캡처 크기가 다시 계산되어 시작 메모리와 시작 시간에 영향을 주지만, `max_num_active_seqs`는 이미 잡아 둔 러너 용량을 유지한 채 RUNNING에 들어가는 요청 수만 줄입니다. "평소에는 작은 디코드 배치로 ITL을 지키고 싶지만 순간적으로는 더 많은 요청을 받고 싶다"거나 "`max_num_seqs` 변경이 시작 메모리와 CUDA 그래프 캡처에 미치는 영향을 줄이고 싶다"는 경우에 이 분리가 잘 맞습니다.

단, 두 설정 모두 제약을 기억해야 합니다. `max_num_batched_tokens`는 `max_num_seqs` 이상이어야 하므로 시퀀스 상한을 올릴 때 토큰 예산이 더 작으면 시작이 실패합니다. 반대로 토큰 예산을 낮출 때는 `max_num_seqs`도 함께 낮춰야 할 수 있습니다. `max_num_active_seqs`는 `max_num_seqs`보다 클 수 없습니다. `max_num_seqs`를 낮춰 시작 메모리와 CUDA 그래프를 줄이는 방법은 [AI 서빙 7편 vLLM CUDA out of memory 해결](https://find-marshmello.tistory.com/314)에서 vLLM의 메모리 구성과 함께 다뤘습니다.

---

## 6. 실전 튜닝 플레이북과 체크리스트

### 6.1 순서대로 적용하는 8단계

1. **SLO와 워크로드를 먼저 정합니다**: TTFT p95 목표, ITL p95 목표, goodput 기준, 동시 요청 수, 프롬프트 길이 분포, 출력 길이 분포, 공유 접두사 비율을 적습니다. 챗봇과 문서 요약은 같은 설정으로 최적화할 수 없습니다.
2. **계측을 갖춥니다**: `/metrics`를 수집하고, 요청 단계 지연이 300ms 이하인 SLO라면 `--custom-histogram-buckets`로 버킷을 맞춥니다. 요청별 Prefix Cache 적중은 `--enable-prompt-tokens-details`로, 서버 대기와 프리필 시간 분리는 `--enable-per-request-metrics`로 진단 실행에서만 확인합니다.
3. **시작 로그를 읽습니다**: `GPU KV cache size`, `Maximum concurrency for N tokens per request`, `Chunked prefill is enabled with max_num_batched_tokens=...`, 적용된 `max_num_seqs`를 확인합니다. 이 숫자가 벤치마크와 튜닝의 출발점입니다.
4. **격리된 벤치마크로 기준선을 만듭니다**: 같은 데이터셋, 같은 `--seed`, 같은 부하 패턴으로 `vllm bench serve`를 돌리고 서버는 재시작하거나 `vllm bench sweep serve`를 씁니다. TTFT, ITL, TPOT, E2EL의 p50, p95, p99와 goodput, `failed_by_status`를 기록합니다.
5. **구간을 구분합니다**: `request_queue_time_seconds`가 큰지 `request_prefill_time_seconds`가 큰지, ITL이 큰지, `kv_cache_usage_perc`와 `num_preemptions`가 어떤지 확인합니다. 이 단계 없이 설정을 바꾸면 대개 잘못된 손잡이를 잡습니다.
6. **Prefix 먼저 고칩니다**: 고정 지침을 맨 앞으로, 가변 값을 뒤로, 순서와 템플릿을 고정하고, 라우팅 선호도와 `cache_salt` 정책, 필요하면 `sha256_cbor`를 정합니다. 변경 전후의 Prefix Cache 히트율과 `request_prefill_time_seconds`를 비교합니다.
7. **토큰 예산과 동시성을 조정합니다**: TTFT가 문제면 `max_num_batched_tokens`와 긴 프롬프트 상한을, ITL이 문제면 `max_num_active_seqs`와 `max_num_batched_tokens`를 봅니다. 과부하는 `max_num_queued_reqs`, `max_num_queued_tokens`로 보호하고, KV가 부족하면 `max_num_seqs`를 올리지 말고 KV 용량이나 레플리카를 늘립니다.
8. **같은 조건으로 다시 측정하고 기록합니다**: p50, p95, p99, goodput, 선점 0, 503 비율을 이전 기준선과 비교합니다. vLLM 버전과 하드웨어가 바뀌면 기본값과 동작이 달라지므로 적용 설정과 버전을 함께 남깁니다.

### 6.2 안티패턴 체크리스트

| 안티패턴 | 왜 문제인가 | 대신 |
|---|---|---|
| `max_num_batched_tokens`를 무조건 크게 | 한 스텝에 섞이는 프리필 청크가 커져 ITL p99가 튐 | ITL SLO와 TTFT SLO를 정하고, 긴 프롬프트에는 `long_prefill_token_threshold` 적용 |
| `max_num_seqs`를 무조건 크게 | KV 선점과 RECOMPUTE로 TTFT, ITL 둘 다 악화 | `kv_cache_usage_perc`와 `num_preemptions` 확인 후 KV 용량 또는 `max_num_active_seqs` 조정 |
| Chunked Prefill 끄기 | `max_num_batched_tokens >= max_model_len` 강제, 긴 프롬프트 독점, 일부 모델 비지원 | V1 기본인 켜짐 상태를 유지하고 토큰 예산으로 조절 |
| Prefix Caching을 켜는 것만으로 끝 | V1은 지원 모델에서 이미 기본 활성. 프롬프트 구조와 라우팅이 나쁘면 히트율 0 | 히트율, `cached_tokens`, `request_prefill_kv_computed_tokens`로 효과 확인 |
| 클라이언트 TTFT만 보기 | 대기, 프리필, 프런트엔드 중 어디가 원인인지 모름 | 서버 히스토그램으로 queue와 prefill을 분리, 진단 시 per-request metrics 활용 |
| ITL과 TPOT를 섞어 보기 | Speculative Decoding처럼 한 출력에 여러 토큰이 오면 값이 달라짐 | 정의와 공식을 구분하고 두 지표를 함께 표기 |
| 평균만 보기 | 스트리밍 체감은 꼬리 지연에 민감 | p95, p99와 goodput 기준으로 비교 |
| 같은 서버를 반복 벤치마크 | 이전 실행의 Prefix Cache로 수치가 부풀려짐 | 서버 재시작, `--seed` 변경, `vllm bench sweep serve` |
| 기본값을 모든 버전에 같다고 가정 | 기본값은 GPU 등급, 사용 맥락, 버전, `performance_mode`에 따라 달라짐 | 시작 로그와 해당 버전 문서, 소스로 확인 |
| 히스토그램 기본 버킷을 그대로 쓰기 | 요청 단계 기본 최소 경계가 0.3초라 그 이하 SLO를 볼 수 없음 | `--custom-histogram-buckets`로 필요한 계열만 짧게 조정 |
| 멀티테넌트에서 캐시 격리 없이 공유 | 캐시 적중 시간 차이로 다른 테넌트 내용을 추측할 여지 | 신뢰 그룹 단위 `cache_salt`, 해시 알고리즘과 충돌 위험 검토 |

### 6.3 가상 시나리오로 정리하는 진단 흐름

아래 세 시나리오는 설명을 위한 가상 사례이며 실측값이 아닙니다. 실제 장애에서는 2장의 지표를 같은 시간 창에서 비교해 판단합니다.

- **가상 시나리오 1: 공통 시스템 프롬프트가 긴 챗봇인데 TTFT p95만 높습니다.** ITL은 정상이고 `request_queue_time_seconds`도 낮은데 `request_prefill_time_seconds`가 높고 Prefix Cache 히트율이 낮습니다. 시스템 프롬프트 맨 앞에 현재 시각과 요청 ID가 붙어 있고, 라운드로빈 라우터가 같은 접두사를 여러 레플리카에 흩뿌리는 상황입니다. 고정 지침을 맨 앞에 두고 가변 값을 사용자 메시지로 옮기며, 테넌트별 `cache_salt`, 세션 선호도 라우팅, 필요하면 `sha256_cbor`를 적용한 뒤 히트율과 프리필 p95를 다시 봅니다.
- **가상 시나리오 2: 긴 RAG 프롬프트와 짧은 대화가 섞여 있는데 ITL p99만 튑니다.** 평소에는 문제없다가 긴 프롬프트 요청이 들어올 때마다 ITL이 튀고, `iteration_tokens_total`과 `num_requests_running`이 함께 올라갑니다. `max_num_batched_tokens`가 커서 긴 프리필 청크가 디코드 배치와 같은 스텝에 섞이는 경우입니다. `max_num_batched_tokens`를 낮추거나 `long_prefill_token_threshold`와 adaptive 옵션으로 한 요청의 스텝당 몫을 제한하고, TTFT가 얼마나 나빠지는지 같은 벤치마크로 확인합니다. 긴 요청 비중이 크면 긴 요청 전용 풀 분리도 검토합니다.
- **가상 시나리오 3: 동시 사용자가 늘자 TTFT와 ITL이 모두 나빠집니다.** `num_requests_waiting`이 쌓이고 `kv_cache_usage_perc`가 90% 이상이며 `num_preemptions`가 증가합니다. 이 상태에서 `max_num_seqs`를 올리면 선점과 재계산이 더 늘어납니다. 대신 KV 용량을 늘리거나(텐서 병렬, 양자화, KV dtype, `max_model_len` 조정), `max_num_active_seqs`로 RUNNING을 줄이고 레플리카를 증설합니다. `max_num_queued_reqs`와 `max_num_queued_tokens`로 입장을 제한해 503과 재시도를 설계하고, 선점 0과 Waiting 상한이 유지되는지 확인합니다.

### 6.4 정리

- **TTFT는 대기와 프리필의 합**입니다. `request_queue_time_seconds`와 `request_prefill_time_seconds`를 분리해 보고, 서버 TTFT와 클라이언트 TTFT의 차이로 프런트엔드 오버헤드를 판단합니다.
- **ITL은 디코드 스텝 시간의 함수**입니다. ITL이 나쁘면 `max_num_seqs`로 만든 큰 디코드 배치, 같은 스텝에 섞이는 프리필 청크, KV 선점을 의심하고 `max_num_active_seqs`와 `max_num_batched_tokens`를 조정합니다.
- **Prefix Caching은 프리필을 줄이는 가장 값싼 레버**입니다. V1에서 대부분 기본 활성이므로 켜는 것보다 프롬프트 앞부분을 고정하고, 히트율과 `cached_tokens`를 측정하고, 라우팅과 해시 재현성을 맞추는 일이 중요합니다.
- **Chunked Prefill은 기본으로 두고 토큰 예산을 조절**합니다. 작은 예산은 ITL에, 큰 예산은 TTFT와 처리량에 유리하며, 긴 프롬프트가 다른 요청을 굶으면 `long_prefill_token_threshold`를 씁니다.
- **`max_num_seqs`는 동시성 상한이자 러너 자원 크기**입니다. 대기가 많아도 KV 캐시가 차 있으면 올리지 말고, ITL을 낮추고 싶으면 `max_num_active_seqs`부터 시험하며, 과부하는 `max_num_queued_reqs`와 `max_num_queued_tokens`로 보호합니다.

> 지연 시간 문제를 만나면 설정부터 바꾸지 말고, TTFT를 대기와 프리필로, ITL을 디코드로 나눈 뒤 그 구간을 직접 키우는 값 하나만 움직입니다. 그리고 같은 조건에서 다시 측정합니다.

---

## 7. 참고 문서

- vLLM, Optimization and Tuning (Optimization Levels, Preemption, Chunked Prefill, Performance Tuning with Chunked Prefill): `https://docs.vllm.ai/en/latest/configuration/optimization/`
- vLLM, Automatic Prefix Caching (기능 문서, 히트율 측정, `cache_salt`, 제약): `https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/`
- vLLM, Automatic Prefix Caching 설계 문서 (블록 해시, 해시 알고리즘, LRU와 블록 수명주기): `https://docs.vllm.ai/en/latest/design/prefix_caching/`
- vLLM, Production Metrics (메트릭 목록, Custom Histogram Buckets, Bucket Cardinality): `https://docs.vllm.ai/en/latest/usage/metrics/`
- vLLM, Benchmark CLI (vllm bench serve, TTFT·ITL·TPOT 정의, Goodput, Timeline, Per-Request Metrics): `https://docs.vllm.ai/en/latest/benchmarking/cli/`
- vLLM, Engine Arguments (`--max-num-seqs`, `--max-num-active-seqs`, `--max-num-batched-tokens`, `--max-num-scheduled-tokens`, `--max-num-queued-reqs`, `--max-num-queued-tokens`, `--long-prefill-token-threshold`, `--prefix-caching-hash-algo`, `--performance-mode`): `https://docs.vllm.ai/en/latest/configuration/engine_args/`
- vLLM v0.36.0 릴리스(2026-12-25): `https://github.com/vllm-project/vllm/releases/tag/v0.36.0`
- vLLM 소스 v0.36.0, `vllm/config/scheduler.py` (SchedulerConfig 기본값, 예산 검증, long prefill threshold): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/config/scheduler.py`
- vLLM 소스 v0.36.0, `vllm/config/cache.py` (`enable_prefix_caching`, `DEFAULT_BLOCK_SIZE`, `prefix_caching_hash_algo`): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/config/cache.py`
- vLLM 소스 v0.36.0, `vllm/engine/arg_utils.py` (`get_batch_defaults`, `_set_default_max_num_seqs_and_batched_tokens_args`, `_set_default_chunked_prefill_and_prefix_caching_args`): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/engine/arg_utils.py`
- vLLM 소스 v0.36.0, `vllm/v1/core/sched/scheduler.py` (schedule, token_budget, input_budget, 선점, long prefill threshold): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/v1/core/sched/scheduler.py`
- vLLM 소스 v0.36.0, `vllm/v1/core/kv_cache_manager.py` (get_computed_blocks, allocate_slots, record_prefix_cache_stats): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/v1/core/kv_cache_manager.py`
- vLLM 소스 v0.36.0, `vllm/v1/core/kv_cache_utils.py` (hash_block_tokens, block hash 구성): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/v1/core/kv_cache_utils.py`
- vLLM 소스 v0.36.0, `vllm/v1/metrics/stats.py` (RequestStateStats, FinishedRequestStats, IterationStats, TTFT와 ITL 계산): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/v1/metrics/stats.py`
- vLLM 소스 v0.36.0, `vllm/v1/metrics/loggers.py` (Prometheus 메트릭 정의, waiting_by_reason): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/v1/metrics/loggers.py`
- vLLM 소스 v0.36.0, `vllm/v1/metrics/buckets.py` (기본 히스토그램 버킷 경계): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/v1/metrics/buckets.py`
- vLLM 소스 v0.36.0, `vllm/benchmarks/serve.py` (goodput, percentile, TTFT·ITL·TPOT 계산): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/benchmarks/serve.py`
- vLLM 소스 v0.36.0, `vllm/entrypoints/common/cli_args.py` (`enable_prompt_tokens_details`, `enable_per_request_metrics`): `https://github.com/vllm-project/vllm/blob/v0.36.0/vllm/entrypoints/common/cli_args.py`
- SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills (arXiv 2308.16369): `https://arxiv.org/abs/2308.16369`
- DeepSpeed-FastGen: High-throughput Text Generation for LLMs via MII and DeepSpeed-Inference (arXiv 2401.08671): `https://arxiv.org/abs/2401.08671`
- DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving (arXiv 2401.09670): `https://arxiv.org/abs/2401.09670`
- 관련 글: AI 서빙 1편 vLLM과 PagedAttention: `https://find-marshmello.tistory.com/286`
- 관련 글: AI 서빙 3편 KV Cache의 비밀: `https://find-marshmello.tistory.com/288`
- 관련 글: AI 서빙 6편 Speculative Decoding: `https://find-marshmello.tistory.com/302`
- 관련 글: AI 서빙 7편 vLLM CUDA out of memory 해결: `https://find-marshmello.tistory.com/314`
- 관련 글: LLM 서버에 사람이 몰리면(대기열, 스케일 아웃): `https://find-marshmello.tistory.com/239`
