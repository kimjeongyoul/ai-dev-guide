# [AI 서빙 7편] vLLM CUDA out of memory 해결: gpu_memory_utilization·max_model_len·KV 캐시 점검

`vllm serve`로 모델을 올리려는데 `torch.OutOfMemoryError: CUDA out of memory`가 뜨거나, `No available memory for the cache blocks`, `the model's max seq len ... is larger than the available KV cache memory` 같은 `ValueError`로 시작이 멈춥니다. 반대로 서버는 떠 있는데 요청이 갈수록 느려지고, 5초마다 찍히는 로그에 `GPU KV cache usage: 100.0%`와 `Preemptions: 3`이 보이는 경우도 있습니다. 겉으로는 모두 "메모리 부족"처럼 보이지만 원인과 손대야 할 설정은 서로 다릅니다.

특히 인터넷에 흔한 "gpu_memory_utilization을 0.95로 올려라" 처방은 vLLM 버전과 KV 캐시 사이징 방식에 따라 정반대로 작동할 수 있습니다. 2027-01-01 기준 최신 vLLM 문서에서는 CUDA/ROCm에서 extensible KV 캐시가 기본이고 `gpu_memory_utilization` 기본값이 1.0인데, 이 모드에서 값을 1.0 아래로 내리면 그만큼 KV 캐시에서 메모리가 빠집니다. 반면 v0.11.0처럼 값이 0.9였던 구버전에서는 이 값을 올려야 KV 캐시가 커졌습니다.

본 아티클에서는 vLLM에서 GPU 메모리가 가중치, 활성화, CUDA 그래프, KV 캐시로 어떻게 나뉘는지 정리한 뒤, 오류 문구별로 무엇을 확인해야 하는지, `gpu_memory_utilization`과 `max_model_len`, `max_num_seqs`, KV 캐시 dtype을 어떤 순서로 조정하는지, 그리고 실행 로그와 Prometheus 메트릭으로 KV 캐시 고갈(preemption)을 어떻게 판별하는지를 분석합니다.

이 글의 근거는 2027-01-01에 확인한 vLLM 공식 문서(Engine Arguments, Optimization and Tuning, Conserving Memory, PagedAttention, Metrics)와 v0.11.0 문서(버전 차이 비교), vLLM GitHub `main` 소스(`kv_cache_planning.py`, `gpu_worker.py`, `cache_config.py`, `loggers.py`), PyTorch 2.16 CUDA 메모리 관리 문서와 `CUDACachingAllocator.cpp`, Qwen2.5-7B-Instruct 공개 `config.json`입니다. 필자가 모델을 띄워 부하 시험이나 벤치마크를 돌려 측정한 값은 없으며, 본문의 숫자와 로그 예시는 공식 문서, 소스, 공개 모델 설정에서 계산한 예시입니다.

---

## 1. CUDA out of memory는 한 가지 오류가 아니다

### 1.1 같은 말처럼 보여도 발생 지점이 세 갈래다

vLLM을 쓰다 만나는 "메모리 부족" 증상은 크게 세 가지입니다. 첫째는 PyTorch CUDA 캐시 할당자가 던지는 `torch.OutOfMemoryError`로, 모델 가중치를 올리거나 프로파일링, CUDA 그래프 캡처, 또는 실행 중 활성화 텐서를 할당하다가 납니다. 둘째는 vLLM이 KV 캐시 크기를 계산하는 단계에서 던지는 `ValueError`로, KV 캐시에 쓸 메모리가 0 이하가 되었거나 요청의 최대 길이(`max_model_len`)를 담을 만큼 KV 캐시가 안 나올 때 납니다. 셋째는 CUDA OOM 예외가 아니라, KV 캐시가 모자라 vLLM이 실행 중인 요청을 선점(preempt)하고 다시 계산하는 상태입니다. 서버는 살아 있지만 지연이 치솟습니다.

```text
1) 시작 또는 실행 중, PyTorch 할당자
   torch.OutOfMemoryError: CUDA out of memory. Tried to allocate 20.00 MiB.
   GPU 0 has a total capacity of 23.65 GiB of which 13.81 MiB is free. ...
   Of the allocated memory ... is allocated by PyTorch, and ... is reserved by PyTorch but unallocated.

2) 시작 중, vLLM KV 캐시 계획
   ValueError: No available memory for the cache blocks. ... See https://docs.vllm.ai/en/latest/configuration/conserving_memory/ for more details.

3) 시작 중, vLLM KV 캐시 계획
   ValueError: To serve at least one request with the model's max seq len (32768), (1.75 GiB KV cache is needed,
   which is larger than the available KV cache memory (1.20 GiB). Based on the available memory, the estimated
   maximum model length is 22184. ... Decreasing `max_model_len` also reduces what is needed. ...

4) 실행 중, 예외 없이 느려짐
   INFO ... Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 412.3 tokens/s,
   Running: 24 reqs, Waiting: 5 reqs, Finished: 120 reqs, Preemptions: 3, GPU KV cache usage: 99.8%, Prefix cache hit rate: 12.4%
```

위 문장들은 vLLM 소스의 메시지 형식과 PyTorch 할당자 메시지 형식을 옮긴 예시입니다. 숫자는 상황에 따라 달라지지만 문장 구조는 같습니다. **첫 단계는 이 문장이 어느 갈래인지 가르는 일**이고, 갈래마다 봐야 할 설정이 다릅니다.

### 1.2 시작 시점의 torch.OutOfMemoryError: 가중치, 프로파일링, CUDA 그래프

vLLM은 모델을 올린 뒤 본격적으로 서빙하기 전에 다음 순서로 GPU 메모리를 씁니다. 먼저 가중치를 디바이스에 올리고, 최대 배치(`max_num_seqs`, `max_num_batched_tokens`)를 가정한 더미 입력으로 프로파일링 실행을 하며, 기본 설정에서는 CUDA 그래프를 캡처합니다. 이 세 단계 중 어디에서나 `torch.OutOfMemoryError`가 날 수 있습니다.

시작 로그에는 어디에 얼마를 썼는지가 그대로 찍힙니다. 예를 들어 estimate 기반 사이징에서 utilization을 0.92로 잡은 경우, 소스 `gpu_worker.py`는 다음과 같은 형식으로 남깁니다.

```text
INFO ... Free memory on device (21.98/23.65 GiB) on startup. Desired GPU memory utilization is (0.92, 21.76 GiB).
Actual usage is 14.41 GiB for consumed memory (weights + non-torch), 0.86 GiB for peak activation,
and 1.10 GiB for CUDAGraph memory. ...
INFO ... Available KV cache memory: 5.39 GiB
```

여기서 `weights + non-torch`는 모델 가중치와 NCCL 버퍼처럼 PyTorch 밖에서 잡히는 몫, `peak activation`은 프로파일링 때 측정한 활성화 텐서 피크, `CUDAGraph memory`는 CUDA 그래프 캡처가 잡아 두는 몫입니다. 이 합이 확보한 메모리(utilization으로 잡은 상한)를 넘으면 시작 시점 OOM이 납니다. 다른 프로세스가 같은 GPU에 이미 올라와 있거나, 모델이 그 GPU에 그냥 안 들어가거나, `max_model_len`과 `max_num_seqs`가 커서 프로파일링 피크가 커졌거나, `compilation_config`의 CUDA 그래프 캡처 크기가 큰 경우가 여기에 해당합니다.

공식 Conserving Memory 문서는 이 상황의 선택지를 텐서 병렬(`tensor_parallel_size`), 양자화(`quantization`), 컨텍스트와 배치 제한(`max_model_len`, `max_num_seqs`), CUDA 그래프 축소(`compilation_config`의 `cudagraph_capture_sizes`, 또는 `enforce_eager`), 멀티모달 입력 제한(`limit_mm_per_prompt`) 순으로 안내합니다.

### 1.3 KV 캐시 계획 단계의 ValueError 두 문장을 구분한다

vLLM은 가중치와 활성화 피크를 측정한 뒤 남은 메모리로 KV 캐시를 잡습니다. 이 계획을 세우는 `kv_cache_planning.py`에는 대표적인 오류 문장이 두 개 있습니다.

첫째, KV 캐시에 쓸 메모리가 아예 없거나 0 이하일 때입니다.

```text
ValueError: No available memory for the cache blocks. <안내 문장> See https://docs.vllm.ai/en/latest/configuration/conserving_memory/ for more details.
```

둘째, KV 캐시 메모리는 조금 있지만 `max_model_len` 길이의 요청 하나를 담기에 모자랄 때입니다.

```text
ValueError: To serve at least one request with the model's max seq len (32768), (1.75 GiB KV cache is needed, which is larger than the available KV cache memory (1.20 GiB). Based on the available memory, the estimated maximum model length is 22184. <안내 문장> Decreasing `max_model_len` also reduces what is needed. ...
```

두 번째 문장은 특히 유용합니다. **요청 하나를 최대 길이까지 감당하기 위해 KV 캐시가 몇 GiB 필요한지, 현재 확보된 KV 캐시가 몇 GiB인지, 그 메모리로 최대 몇 토큰까지 가능한지(estimated maximum model length)** 를 함께 알려 줍니다. 여기서 추정 최대 길이가 실제 서비스 요청 길이보다 크면 `max_model_len`을 그 값 이하로 명시하면 됩니다. 반대로 확보된 KV 캐시 자체가 너무 작으면 `max_model_len`을 줄이거나 다른 조치로 KV 캐시를 늘려야 합니다.

`max_model_len`을 `-1` 또는 `auto`로 두었을 때 담을 수 있는 길이가 0 이하가 되면 세 번째 문장이 나옵니다.

```text
ValueError: Cannot auto-fit max_model_len: not enough GPU memory available to serve even a single token. <안내 문장>
```

여기서 안내 문장은 사이징 모드에 따라 달라집니다. 소스의 `_more_kv_cache_memory_hint()`는 extensible KV 캐시 모드면 `max_model_len` 또는 `max_num_seqs`를 줄이거나 더 큰 메모리의 디바이스를 쓰라고 하고, estimate 기반 모드면 "Try increasing `gpu_memory_utilization` when initializing the engine"이라고 안내합니다.

이보다 앞단에서, 시작 시점의 여유 메모리가 utilization으로 잡은 예산보다 적으면 프로파일링도 하기 전에 `ValueError: Free memory on device ... on startup is less than desired GPU memory utilization (0.92, ... GiB). Decrease GPU memory utilization or reduce GPU memory used by other processes.`가 납니다. 이 오류는 extensible KV 캐시가 꺼진 estimate 기반 경로에서만 나며, 같은 GPU에 다른 프로세스가 이미 메모리를 쓰고 있다는 신호입니다. extensible 모드에서는 예산이 상한 역할만 하므로 주소 공간을 예약하고, 실제 페이지는 워밍업 뒤에 커밋합니다.

> 위 `ValueError`들은 "모델이 GPU에 안 들어간다"가 아니라 "모델을 올린 뒤 남은 메모리로 KV 캐시를 잡았더니 요청의 최대 길이를 담지 못한다"는 뜻입니다. 먼저 `max_model_len`이 실제 워크로드에 비해 과하게 큰지 확인하고, 그다음에 KV 캐시 자체를 늘릴 방법을 봅니다.

### 1.4 실행 중 OOM과 preemption은 다른 현상이다

vLLM은 시작할 때 KV 캐시를 미리 잡아 두고, 실행 중에는 그 안에서 블록을 나눠 씁니다. 그래서 KV 캐시가 부족해질 때 보통은 CUDA OOM 예외가 아니라 **preemption**이 일어납니다. 공식 Optimization and Tuning 문서는 이 현상을 이렇게 설명합니다. 자기회귀 생성 특성상 배치된 모든 요청을 감당할 KV 캐시가 부족해지는 순간이 있고, 이때 vLLM은 다른 요청을 위해 일부 요청을 선점해 KV 공간을 비우며, 선점된 요청은 공간이 생기면 처음부터 다시 계산(recompute)됩니다. 엔드투엔드 지연에 나쁜 영향을 줍니다.

문서에는 구버전(V0) 형식의 경고 예시가 실려 있습니다.

```text
WARNING ... Sequence group 0 is preempted by PreemptionMode.RECOMPUTE mode because there is not enough KV cache space.
This can affect the end-to-end performance. Increase gpu_memory_utilization or tensor_parallel_size to provide more KV cache memory.
total_cumulative_preemption_cnt=1
```

V1 엔진에서는 5초 주기 통계 로그에 `Preemptions: N`과 `GPU KV cache usage: XX.X%`가 함께 찍히고, Prometheus에는 `vllm:num_preemptions`와 `vllm:request_num_preemptions`가 노출됩니다. V1의 기본 선점 모드는 SWAP이 아니라 RECOMPUTE입니다. 문서는 "SWAP 선점 모드에 쓰던 `--swap-space` 플래그는 V1에서 제거되었다"고 적고 있습니다.

다만 실행 중에도 `torch.OutOfMemoryError`가 날 수 있습니다. vLLM이 시작할 때 측정한 피크보다 큰 활성화 메모리가 필요한 요청이 들어오거나(대표적으로 멀티모달 인코더 캐시는 프로파일링 힌트의 영향을 받지만 런타임 입력 크기에 따라 달라진다고 문서가 명시합니다), `logprobs`를 아주 크게 요청하거나(`--max-logprobs` 문서는 -1이면 `output_length × vocab_size`만큼의 logprob이 허용되어 OOM을 유발할 수 있다고 경고합니다), vLLM이 워밍업 후 한 번 측정한 뒤 다른 프로세스가 같은 GPU에 메모리를 추가로 잡는 경우입니다. 문서는 "vLLM은 워밍업 후 한 번만 여유 메모리를 측정하므로 나중에 일어나는 할당은 보지 못한다"고 적습니다.

**표 1.1 증상별로 먼저 볼 것**

| 증상 | 발생 시점 | 의미 | 첫 확인 | 대응 방향 |
|---|---|---|---|---|
| `torch.OutOfMemoryError: CUDA out of memory` | 시작 중 | 가중치, 활성화 피크, CUDA 그래프, 또는 같은 GPU의 다른 프로세스 때문에 할당 실패 | 시작 로그의 `Free memory on device`, `nvidia-smi` 점유 프로세스 | co-tenant 정리, `max_model_len`/`max_num_seqs` 축소, CUDA 그래프 축소, 양자화, TP |
| `ValueError: No available memory for the cache blocks` | 시작 중, KV 캐시 계획 | KV 캐시에 쓸 메모리가 0 이하 | `Available KV cache memory` 로그, utilization | 사이징 모드 확인, `max_model_len`/`max_num_seqs` 축소, TP, 양자화 |
| `ValueError: ... max seq len ... larger than the available KV cache memory` | 시작 중, KV 캐시 계획 | 요청 하나의 최대 길이를 담을 KV 캐시가 없음 | 메시지의 필요 GiB 대비 확보 GiB, 추정 최대 길이 | `max_model_len`을 추정 길이 이하로 명시 |
| `Preemptions: N`, `GPU KV cache usage` 100% | 실행 중 | KV 캐시 고갈로 선점과 재계산 반복 | `vllm:kv_cache_usage_perc`, `vllm:num_preemptions`, Waiting 수 | KV 캐시 늘리기, `max_num_seqs`/`max_model_len` 축소, KV dtype fp8 |
| `torch.OutOfMemoryError` | 실행 중 | 프로파일링 피크를 넘는 활성화, 멀티모달, 큰 logprobs, 단편화, co-tenant | 오류 직전 요청 유형, allocator 문장의 reserved/unallocated | 요청 제한, `max_num_batched_tokens` 축소, allocator 설정, headroom 확보 |

---

## 2. vLLM은 GPU 메모리를 어떻게 나누는가

### 2.1 시작 로그에서 읽어야 할 네 숫자

OOM을 해결하려면 먼저 "이 엔진에 KV 캐시가 몇 GiB, 몇 토큰 잡혔는지"를 알아야 합니다. 시작 로그와 5초 통계 로그에서 다음 네 숫자를 찾습니다.

- `Available KV cache memory: X GiB`: 프로파일링과 CUDA 그래프를 뺀 뒤 KV 캐시에 배정된 메모리
- `GPU KV cache size: N tokens`: 그 메모리를 블록 단위로 나눴을 때 저장 가능한 총 토큰 수
- `Maximum concurrency for M tokens per request: K.KKx`: 요청이 모두 M토큰(`max_model_len`)일 때 이론적으로 동시에 처리 가능한 요청 수
- `Free memory on device (A/B GiB) on startup`, `Actual usage is ...`: 시작 시점의 GPU 여유와 구성별 사용량

`GPU KV cache size`와 `Maximum concurrency`는 `kv_cache_utils.py`의 `update_kv_cache_capacity()`가 `GPU KV cache size: %s tokens, Maximum concurrency for %s tokens per request: %.2fx` 형식으로 남깁니다. `Maximum concurrency`는 KV 캐시 토큰 용량을 `max_model_len`으로 나눈 값이므로, `max_model_len`을 바꾸면 이 숫자가 반비례로 움직입니다.

### 2.2 토큰당 KV 캐시 바이트는 공식으로 계산한다

KV 캐시 크기는 "토큰 하나를 저장하는 데 몇 바이트가 드는가"를 알면 산수로 확인할 수 있습니다. 일반적인 어텐션 레이어(멀티헤드 어텐션, GQA 포함)에서 토큰 하나당 KV 캐시 바이트는 다음과 같습니다.

```text
토큰당 KV 바이트 = 2 (Key와 Value) × 레이어 수 × KV 헤드 수 × head_dim × KV dtype 바이트 수
```

GQA(Grouped Query Attention) 모델은 쿼리 헤드 수보다 KV 헤드 수가 적어서 이 값이 크게 줄어듭니다. Qwen2.5-7B-Instruct의 공개 `config.json`(hidden_size 3584, num_hidden_layers 28, num_attention_heads 28, num_key_value_heads 4, torch_dtype bfloat16, max_position_embeddings 32768)으로 계산하면 다음과 같습니다. head_dim은 hidden_size를 어텐션 헤드 수로 나눈 128입니다.

**표 2.1 Qwen2.5-7B-Instruct의 KV 캐시 산수 (BF16 기준)**

| 항목 | 값 | 계산 |
|---|---|---|
| 레이어 수 | 28 | `num_hidden_layers` |
| KV 헤드 수 | 4 | `num_key_value_heads` (쿼리 헤드는 28) |
| head_dim | 128 | 3584 ÷ 28 |
| KV dtype | BF16, 2바이트 | `torch_dtype` |
| 토큰당 KV 바이트 | 57,344 B (56 KiB) | 2 × 28 × 4 × 128 × 2 |
| 1 GiB에 저장되는 토큰 | 약 18,725 토큰 | 1,073,741,824 ÷ 57,344 |
| 8,192 토큰 한 요청 | 448 MiB | 8,192 × 56 KiB |
| 32,768 토큰 한 요청 | 1.75 GiB | 32,768 × 56 KiB |
| 131,072 토큰 한 요청 | 7.0 GiB | 131,072 × 56 KiB |
| `--kv-cache-dtype fp8`로 바꾼 32,768 토큰 | 896 MiB (토큰당 28 KiB) | 바이트 절반 |

참고로 이 모델의 가중치는 7,615,616,512개 파라미터에 BF16이므로 단순 곱으로 15,231,233,024바이트, 약 14.2 GiB입니다. 24 GiB GPU에서 가중치만 14.2 GiB를 쓰고 나면 활성화와 CUDA 그래프까지 빼고 KV 캐시에 6 GiB 남짓이 남는 식입니다. 이 숫자들은 공개 설정에서 계산한 이론값이며, 실제로는 블록 경계 정렬, prefix caching 공유, 모델 구조(MLA, 슬라이딩 윈도 등)에 따라 달라집니다.

`--kv-cache-dtype fp8`은 KV 캐시를 1바이트로 저장해 용량을 대략 절반으로 줄입니다. 지원 범위는 문서 기준 CUDA 11.8+에서 `fp8`(`fp8_e4m3`)과 `fp8_e5m2`이고, ROCm에서는 `fp8`(`fp8_e4m3`)입니다. vLLM은 이 옵션을 켤 때 "KV 캐시 저장 데이터 타입을 낮춰 GPU 메모리 사용과 성능을 개선하지만, 적절한 스케일링 팩터가 없으면 정확도가 떨어질 수 있다"는 로그를 남깁니다. **메모리가 급하면 fp8을 먼저 검토하되, 품질 회귀를 평가한 뒤 적용해야 합니다.**

### 2.3 Maximum concurrency 숫자를 동시성 예산으로 읽는다

예를 들어 KV 캐시가 6 GiB 잡혔고 Qwen2.5-7B-Instruct처럼 토큰당 57,344바이트라면 저장 가능한 토큰은 약 112,347토큰입니다.

- `max_model_len`이 32,768이면 `Maximum concurrency`는 약 3.43x입니다. 최대 길이 요청 3개와 조금밖에 동시에 못 돌립니다.
- `max_model_len`이 8,192이면 약 13.71x로 늘어납니다.
- 실제 평균 요청이 프롬프트 2,000토큰, 출력 2,000토큰이라면 약 28개 요청(112,347 ÷ 4,000)이 이론상 동시에 들어갑니다.

이 산수는 "동시 요청 수 × 평균 컨텍스트 길이 × 토큰당 KV 바이트"가 KV 캐시 토큰 용량을 넘는지 보는 데 씁니다. 다만 KV cache usage가 100%에 가까워지면 새 토큰을 넣을 여유 블록이 없어 선점이 나기 쉬우므로, 가용 용량의 전부를 동시성 예산으로 잡지 말고 어느 정도 여유를 남기는 편이 안전합니다.

### 2.4 블록, prefix caching, 그리고 단편화

vLLM은 KV 캐시를 고정 크기 블록으로 나눠 요청마다 필요한 만큼 할당하는 PagedAttention을 씁니다. PagedAttention 논문 초록은 이 설계로 KV 캐시 메모리 낭비를 거의 0에 가깝게 만들고 요청 안과 요청 사이에서 KV 캐시를 유연하게 공유한다고 요약합니다. 요청 하나가 블록을 꽉 채우지 못하면 마지막 블록의 남는 칸은 다른 요청이 쓸 수 없어 낭비되므로, 실제 저장 가능 토큰 수는 계산값보다 블록 크기만큼 조금 줄어듭니다. 블록 크기의 기본값은 플랫폼과 백엔드가 정하며, 2027-01-01 기준 `main` 소스의 `CacheConfig.DEFAULT_BLOCK_SIZE`는 64입니다.

프리픽스 캐싱(prefix caching)은 같은 접두사를 가진 요청끼리 이미 계산한 KV 블록을 공유합니다. 시스템 프롬프트나 긴 공통 문서가 붙는 서비스에서는 실제 KV 캐시 요구량이 계산보다 크게 줄어듭니다. 최신 소스 `CacheConfig.enable_prefix_caching`의 기본값은 `True`이고, 공식 Metrics 문서도 V1에서 prefix caching이 기본으로 켜져 있다고 설명합니다. 반대로 말하면, 프리픽스가 매번 달라지는 워크로드에서는 이 절약이 거의 없다는 뜻이므로 `Prefix cache hit rate`를 함께 봐야 합니다.

`--num-gpu-blocks-override`는 프로파일링된 블록 수를 강제로 지정하는 옵션인데, 문서는 "선점(preemption)을 테스트하는 용도"라고 설명합니다. 운영에서 메모리를 아끼려고 쓰는 옵션이 아닙니다.

---

## 3. gpu_memory_utilization: 기본값부터 버전을 확인한다

### 3.1 이 플래그의 정의

Engine Arguments 문서는 `--gpu-memory-utilization`(별칭 `--device-memory-utilization`)을 이렇게 정의합니다. 모델 실행기가 쓸 GPU 메모리의 비율이며 0에서 1 사이입니다. 예를 들어 0.5면 GPU 메모리의 50%를 쓴다는 뜻입니다. 이 값은 인스턴스별 상한이고 현재 vLLM 인스턴스에만 적용됩니다. 같은 GPU에 vLLM 인스턴스 두 개를 띄운다면 각각 0.5로 설정할 수 있다고 문서는 적습니다.

### 3.2 최신 문서와 v0.11.0 문서에서 기본값이 다르다

같은 플래그라도 버전에 따라 기본값과 의미가 달라졌습니다. 2027-01-01에 확인한 최신/stable 문서와 v0.11.0 문서를 비교하면 다음과 같습니다.

**표 3.1 gpu_memory_utilization 관련 동작의 버전 차이**

| 항목 | v0.11.0 문서 기준 | 2027-01-01 최신/stable 문서 기준 |
|---|---|---|
| `gpu_memory_utilization` 기본값 | 0.9 | extensible KV 캐시면 1.0(CUDA/ROCm), 아니면 0.92 |
| KV 캐시 사이징 | utilization과 메모리 프로파일링 추정으로 계산 | CUDA/ROCm은 CUDA 그래프 캡처와 워밍업 후 실제로 남은 메모리로 계산(extensible KV 캐시) |
| 값의 의미 | 디바이스 메모리에서 vLLM이 쓸 비율. 올리면 KV 캐시가 커짐 | extensible 모드에서는 인스턴스 전체의 하드 상한. 1.0 아래로 내리면 KV 캐시가 줄어듦 |
| `--swap-space` | 있음(기본 4 GiB) | V1에서 제거됨 |
| `--max-model-len` | 정수 또는 생략 | `-1` 또는 `auto` 자동 맞춤 지원 |
| `enable_prefix_caching` 기본값 | None(엔진에서 해석) | `CacheConfig` 기본값 `True` |
| `--kv-cache-memory-bytes` | 있음 | 있음(설정 시 `gpu_memory_utilization`을 무시) |

이 차이가 실무에서 중요한 이유는 간단합니다. 구버전 문서를 보고 "utilization을 0.9에서 0.95로 올려 KV 캐시를 늘리라"는 처방을 최신 버전 CUDA 설치에 그대로 적용하면, extensible KV 캐시 모드에서는 하드 상한을 0.95로 낮춰 KV 캐시를 오히려 줄이는 결과가 됩니다. 반대로 v0.11.0 같은 estimate 기반 환경에서 utilization을 그대로 두고 `max_model_len`만 건드리면 KV 캐시가 늘지 않습니다.

### 3.3 extensible KV 캐시 모드: 기본값이면 이 값을 만지지 않는다

최신 Engine Arguments 문서의 `--enable-extensible-kv-cache` 설명은 이 모드가 어떻게 동작하는지 잘 보여 줍니다. 디바이스 가상 메모리로 KV 캐시 주소 범위를 예약해 두고, 워밍업 뒤에 실제 물리 페이지를 커밋합니다. 그래서 프로파일링 추정치가 아니라 **CUDA 그래프 캡처 이후 실제로 남은 메모리**로 캐시 크기를 정합니다. 드라이버가 VMM(Virtual Memory Management)을 지원하지 않으면 추정 기반 사이징으로 폴백합니다. CUDA와 ROCm에서는 `--kv-cache-memory-bytes`를 지정하지 않은 경우 기본으로 켜집니다.

이 모드에서 `gpu_memory_utilization`은 "이 인스턴스가 쓸 수 있는 전체 상한"입니다. 문서는 이렇게 안내합니다. extensible KV 캐시가 기본인 CUDA/ROCm에서는 vLLM이 측정하지 못하는 메모리가 필요할 때가 아니면 **이 값을 비워 두라**고 합니다. vLLM이 측정하지 못하는 메모리의 예로는 같은 GPU를 공유하는 다른 프로세스(특히 vLLM이 시작된 뒤에 할당하는 프로세스), CPU와 메모리를 공유하는 통합 메모리 디바이스(GB10, Jetson 등), 가중치 업데이트의 전송 버퍼, 자체 디바이스 버퍼를 할당하는 KV 커넥터를 들고 있습니다. 그리고 "1.0보다 낮은 값은 KV 캐시에서 메모리를 빼앗는다"고 명시합니다.

정리하면 최신 CUDA/ROCm 환경에서 시작 OOM이 나는 경우의 처방은 "utilization을 0.95로 올려라"가 아니라 다음 순서입니다. 먼저 같은 GPU에 다른 프로세스가 있는지 보고, 있다면 그 프로세스와 나눠 쓸 상한(예: 두 인스턴스가 각각 0.5)을 정합니다. co-tenant가 없고 extensible 모드이며 값을 낮게 잡아 두었다면, 값을 지우거나 올려서 KV 캐시가 전체 여유를 쓰게 합니다. 그래도 부족하면 `max_model_len`과 `max_num_seqs`를 줄이거나 더 큰 GPU, 텐서 병렬을 검토합니다.

### 3.4 estimate 기반(폴백) 모드에서는 올려야 KV 캐시가 커진다

문서는 extensible KV 캐시가 꺼지거나 폴백되는 조건을 적어 두었습니다. `--no-enable-extensible-kv-cache`, `--kv-cache-memory-bytes`, `--num-gpu-blocks-override`를 쓰거나, KV 커넥터가 KV 캐시를 공유/등록하는 방식이 지원 범위 밖일 때입니다(예: LMCache의 멀티프로세스 커넥터, ROCm의 NIXL·Mooncake·MoRIIO, IMEX 채널이 없는 호스트의 NIXL). TPU, XPU, CPU 같은 다른 플랫폼도 같은 경로를 씁니다.

이 경로에서 `gpu_memory_utilization`은 디바이스 메모리 중 vLLM이 가중치, 활성화, KV 캐시에 쓸 비율입니다. 기본값은 0.92이고 **값이 높을수록 KV 캐시가 커집니다.** 소스 `_more_kv_cache_memory_hint()`도 이 모드에서 KV 캐시 부족 오류가 나면 "Try increasing `gpu_memory_utilization` when initializing the engine"이라고 안내합니다. 다만 너무 높이면 프로파일링 추정이 워밍업 뒤 실제 사용량을 조금 과소평가할 때 시작 OOM이 날 수 있으므로, 다른 프로세스와 드라이버 몫을 남겨 두는 선에서 조정합니다.

### 3.5 실무 함정 세 가지

**첫째, 같은 GPU를 공유하는 프로세스는 vLLM이 시작된 뒤에 할당해도 문제가 됩니다.** 문서가 강조하듯 vLLM은 워밍업 뒤 여유 메모리를 한 번만 측정합니다. 그 뒤에 같은 GPU에서 학습 프로세스나 다른 인코더 인스턴스가 메모리를 잡으면 vLLM은 그것을 보지 못하고, KV 캐시가 잡아 둔 주소 공간과 충돌하거나 새 할당이 실패할 수 있습니다. 공유한다면 시작 전에 합의한 상한으로 utilization을 나눠 잡는 편이 안전합니다.

**둘째, `--kv-cache-memory-bytes`는 `gpu_memory_utilization`을 무시합니다.** 문서는 이 옵션이 "얼마나 많은 메모리를 쓸지에 대해 `gpu_memory_utilization`보다 세밀한 제어를 제공한다"고 설명하며, 설정 시에는 utilization이 무시된다고 못 박습니다. 또 Optimization 문서는 `--kv-cache-memory`(로그에 찍히는 이름)로 메모리 프로파일링을 건너뛸 수 있지만, 보수적으로 잡으면 동시성이 떨어지고 낙관적으로 잡으면 할당 시점에 실패하며, 같은 GPU와 같은 초기 여유 메모리에서만 유효하다고 경고합니다. 부팅이 OOM으로 실패하면 이 플래그를 빼고 다시 프로파일링하라고 안내합니다.

**셋째, 통합 메모리 디바이스와 CPU RAM도 구분해야 합니다.** GB10, Jetson처럼 CPU와 GPU가 메모리를 공유하는 디바이스는 이 값이 특히 의미 있게 작동합니다. 그리고 CUDA OOM이 아니라 호스트 메모리 부족으로 죽는 경우도 있으니, 멀티모달 모델이면 `mm_processor_cache_gb`(기본 4 GiB), CPU 백엔드면 `VLLM_CPU_KVCACHE_SPACE` 같은 옵션도 함께 봅니다.

---

## 4. max_model_len: KV 캐시 요구량을 정하는 상한

### 4.1 max_model_len이 정하는 것

`--max-model-len`은 프롬프트와 출력을 합친 모델 컨텍스트 길이입니다. 지정하지 않으면 모델 `config.json`에서 자동으로 유도됩니다(예: Qwen2.5-7B-Instruct는 `max_position_embeddings` 32768). vLLM은 시작할 때 "이 길이의 요청 하나를 받아 주려면 KV 캐시가 몇 바이트 필요한지"를 계산해 확보된 KV 캐시와 비교합니다. 그래서 `max_model_len`이 너무 크면 1.3절의 두 번째 `ValueError`가 납니다. 반대로 이 값을 줄이면 요청당 최대 KV 캐시 요구량이 줄어들어, 같은 GPU에서 `Maximum concurrency`가 그만큼 올라갑니다.

### 4.2 `-1`/`auto` 자동 맞춤과 경고 메시지

최신 문서는 `--max-model-len`에 `-1` 또는 `auto`를 넣으면 GPU 메모리에 들어가는 최대 길이를 자동으로 고른다고 설명합니다. 모델의 최대 컨텍스트가 들어가면 그 값을 쓰고, 안 들어가면 들어가는 가장 큰 길이를 찾습니다. 소스 `kv_cache_planning.py`의 `_auto_fit_max_model_len()`은 이 과정을 로그로 남깁니다.

```text
INFO ... Auto-fit max_model_len: full model context length 32768 fits in available KV cache memory (18.60 GiB)
INFO ... Auto-fit max_model_len: reduced from 131072 to 32768 to fit in available KV cache memory (18.60 GiB)
WARNING ... --max-model-len auto reduced max_model_len from 32768 to 6144 (0.33 GiB available for the KV cache).
Requests longer than 6144 tokens will be rejected. Increase `gpu_memory_utilization` or set --max-model-len explicitly.
```

소스는 자동 맞춤 결과가 8,192토큰 미만이면(`AUTO_FIT_SHORT_MAX_MODEL_LEN = 8192`) 경고 레벨로 "이 길이보다 긴 요청은 거부된다"고 알립니다. 확보한 KV 캐시가 너무 작아 `max_model_len`이 6,144처럼 작아졌다면, 서비스가 정상이 아닙니다. 그 값을 그대로 받아들이기 전에 KV 캐시를 늘리거나 `max_model_len`을 명시하고, 워크로드의 요청 길이에 맞춰 설계를 다시 봐야 합니다.

`--allow-long-max-model-len`은 모델 `config.json`에서 유도한 최대 길이보다 큰 `max_model_len`을 허용하는 옵션입니다. 기본값은 `False`이고, 문서는 "매우 조심해서 써야 한다"고 경고합니다. 유도 최대치를 넘는 위치는 상대 위치 인코딩(RoPE)에서 NaN을 만들거나 절대 위치 인코딩에서 범위를 넘는 오류를 낼 수 있습니다. **OOM을 해결하려고 이 옵션을 켜는 것은 방향이 반대입니다.**

### 4.3 max_model_len을 줄일 때의 득과 실

`max_model_len`을 줄이면 얻는 것은 두 가지입니다. 요청 하나가 최대 길이까지 자랄 때 필요한 KV 캐시 최소량이 줄어들고, 같은 KV 캐시에서 이론 동시성이 늘어납니다. 잃는 것은 그 길이를 넘는 요청을 처리하지 못한다는 점입니다. 프롬프트가 `max_model_len`을 넘으면 요청이 거부되고, 출력이 길이 한도에 닿으면 `finish_reason`이 `length`로 끝납니다.

실무에서는 모델의 최대 길이를 그대로 쓰기보다 실제 워크로드의 요청 길이 분포(p99의 프롬프트 길이 + 최대 출력 토큰 수)와 시스템 프롬프트 길이를 더해 정합니다. 예를 들어 시스템 프롬프트 1,500토큰, 사용자 입력 p99 2,000토큰, 최대 출력 1,000토큰이라면 4,500토큰 내외로 잡고, 클라이언트의 `max_tokens`도 그 안에서 제한합니다.

### 4.4 max_num_seqs와 max_num_batched_tokens도 함께 본다

`--max-num-seqs`는 한 iteration에서 처리할 최대 시퀀스 수이고, `--max-num-batched-tokens`는 한 iteration에서 처리할 최대 토큰 수입니다. 최신 문서는 둘 다 "고정 기본값이 없고 실행 문맥에서 엔진 구성 시 정해진다"고 적습니다. 소스의 `max_num_active_seqs` 설명에 따르면 `max_num_seqs`는 모델 러너의 요청별 버퍼와 CUDA 그래프 캡처 크기를 정하는 값이기도 합니다. 그래서 이 값을 낮추면 활성화 피크와 CUDA 그래프 메모리, 동시 실행 요청 수가 함께 줄어듭니다.

공식 Optimization 문서는 preemption이 잦을 때의 조치로 ① `gpu_memory_utilization`을 비워 두거나 올리기, ② `max_num_seqs` 또는 `max_num_batched_tokens` 줄이기, ③ `tensor_parallel_size` 올리기, ④ `pipeline_parallel_size` 올리기를 제시합니다. 또 V1에서는 chunked prefill이 가능한 경우 기본으로 켜져 있어, 긴 프리필을 작은 청크로 나눠 디코드 요청과 같은 배치에 섞는다고 설명합니다.

---

## 5. KV 캐시 점검: 로그, 메트릭, 산수

### 5.1 5초 통계 로그 한 줄 읽기

vLLM은 `LoggingStatLogger`로 5초마다 INFO 로그 한 줄을 남깁니다(유휴 상태면 debug). 소스 `loggers.py` 기준 형식은 다음과 같습니다.

```text
INFO ... Avg prompt throughput: 120.4 tokens/s, Avg generation throughput: 412.3 tokens/s, Running: 24 reqs,
Waiting: 5 reqs, Finished: 120 reqs, Preemptions: 3, GPU KV cache usage: 99.8%, Prefix cache hit rate: 12.4%
```

각 필드의 의미는 이렇습니다. `Running`은 지금 배치에서 실행 중인 요청, `Waiting`은 대기 중인 요청입니다. `Preemptions`는 그때까지 누적된 선점 수이고 0보다 클 때만 출력됩니다. `GPU KV cache usage`는 사용 중인 KV 캐시 블록 비율입니다. `Prefix cache hit rate`는 프리픽스 캐시 적중률입니다. **`GPU KV cache usage`가 100%에 붙어 있고 `Preemptions`가 늘고 `Waiting`이 쌓이면 KV 캐시가 모자란 상태**입니다.

### 5.2 Prometheus 메트릭과 PromQL

vLLM 서버는 `/metrics` 엔드포인트로 `vllm:` 접두사 메트릭을 노출합니다. 공식 Metrics 문서와 소스 `loggers.py`에서 확인한 주요 항목은 다음과 같습니다.

**표 5.1 KV 캐시 점검에 쓰는 메트릭**

| 메트릭 | 종류 | 의미 |
|---|---|---|
| `vllm:kv_cache_usage_perc` | Gauge | 사용 중인 KV 캐시 블록 비율, 1이면 100% |
| `vllm:num_requests_running` | Gauge | 모델 실행 배치에 있는 요청 수 |
| `vllm:num_requests_waiting` | Gauge | 처리 대기 중인 요청 수 |
| `vllm:num_requests_waiting_by_reason` | Gauge | 대기 이유별(`capacity`, `deferred`) 요청 수 |
| `vllm:num_preemptions` | Counter | 엔진의 누적 선점 횟수 |
| `vllm:request_num_preemptions` | Histogram | 요청 하나가 선점된 횟수 분포 |
| `vllm:prefix_cache_queries` / `vllm:prefix_cache_hits` | Counter | 프리픽스 캐시 조회/적중 토큰 수 |
| `vllm:request_success` | Counter | 종료된 요청 수(종료 이유별) |
| `vllm:time_to_first_token_seconds` | Histogram | 첫 토큰까지 걸린 시간(TTFT) |
| `vllm:inter_token_latency_seconds` | Histogram | 연속 스트림 출력 사이의 간격(ITL) |

확인은 간단한 명령으로 합니다.

```bash
curl -s http://localhost:8000/metrics | grep -E "vllm:(kv_cache_usage_perc|num_requests_(running|waiting)|num_preemptions|prefix_cache_(queries|hits))"
```

PromQL로는 예를 들어 KV 캐시 사용률, 대기 요청, 선점 증가, 프리픽스 적중률을 따로 봅니다.

```promql
vllm:kv_cache_usage_perc

vllm:num_requests_waiting

increase(vllm:num_preemptions[10m])

rate(vllm:prefix_cache_hits[5m]) / rate(vllm:prefix_cache_queries[5m])
```

KV 캐시 사용률이 일정 시간 0.9 이상이면서 `num_preemptions` 증가가 겹치면 알림을 걸어 두는 편이 좋습니다. 다만 대시보드마다 몇 초 주기로 긁는지에 따라 순간값이 흔들리므로, `max_over_time(vllm:kv_cache_usage_perc[5m])` 같은 집계로 보는 편이 안정적입니다.

### 5.3 산수로 동시성을 확인한다

메트릭이 없다면 시작 로그와 산수만으로도 답을 낼 수 있습니다. 1장에서 본 `GPU KV cache size: N tokens`에 목표 사용률(예: 여유를 남겨 0.85)을 곱한 뒤, 요청당 예상 토큰 수로 나누면 대략적인 동시 처리 가능 요청 수가 나옵니다.

```text
동시 요청 수 ≈ (GPU KV cache 저장 토큰 × 목표 사용률) ÷ (평균 프롬프트 토큰 + 평균 출력 토큰)

예: 112,347 토큰 × 0.85 = 95,495 토큰
    요청당 4,000 토큰이면 95,495 ÷ 4,000 ≈ 23.9 요청
```

이 값이 실제 트래픽의 동시 요청 수보다 작으면 KV 캐시가 부족해집니다. 반대로 충분한데도 Waiting이 쌓인다면 KV 캐시가 아니라 `max_num_seqs` 상한, 스케줄러, 프리필 길이 같은 다른 원인을 봐야 합니다.

### 5.4 관찰 결과로 원인 가르기

**표 5.2 지표 조합별 해석과 조치**

| 관찰 조합 | 해석 | 우선 조치 |
|---|---|---|
| `kv_cache_usage_perc` 90~100%, `Preemptions` 증가, `Waiting` 증가 | KV 캐시 고갈로 선점과 재계산 발생 | KV 캐시 늘리기(더 큰 GPU, TP/PP, `--kv-cache-dtype fp8`), `max_num_seqs`/`max_num_batched_tokens` 축소, `max_model_len` 현실화 |
| `kv_cache_usage_perc` 낮은데 `Waiting` 많음 | KV 캐시는 남았지만 동시 실행이나 토큰 예산이 병목 | `max_num_seqs`, `max_num_batched_tokens` 상향 검토, 긴 프리필 분할 확인 |
| `kv_cache_usage_perc` 낮고 `Preemptions` 0, TTFT/ITL만 높음 | KV 용량 문제가 아님 | 요청 길이 분포, 큐 대기, 엔진 로그, GPU 연산 포화 확인 |
| 시작 시 `No available memory for the cache blocks` | 가중치, 활성화, CUDA 그래프가 메모리를 다 먹음 | 시작 로그의 `Actual usage` 구성 확인, `max_model_len`/`max_num_seqs` 축소, CUDA 그래프 축소, 양자화, TP |
| 시작 시 `... larger than the available KV cache memory` | KV 캐시는 있으나 `max_model_len` 한 요청을 못 담음 | `max_model_len`을 메시지의 추정 최대 길이 이하로 명시 |

### 5.5 `--kv-cache-memory-bytes`로 KV 캐시 크기를 직접 고정하기

자동 계산 대신 KV 캐시 크기를 바이트로 직접 지정할 수도 있습니다. 문서에 따르면 `--kv-cache-memory-bytes`는 GPU당 KV 캐시 크기를 바이트로 정하고, 설정하면 `gpu_memory_utilization`을 무시합니다. `1k`, `2M`, `1G` 같은 사람이 읽기 쉬운 단위도 받습니다. 이 옵션은 extensible KV 캐시도 끄기 때문에 사이징 방식이 estimate 기반으로 바뀝니다.

```bash
vllm serve Qwen/Qwen2.5-7B-Instruct \
  --max-model-len 16384 \
  --kv-cache-memory-bytes 6G
```

주의할 점은 문서가 명시하듯 "보수적으로 잡으면 동시성이 떨어지고, 낙관적으로 잡으면 할당 시점에 실패한다"는 것입니다. 컨테이너 이미지처럼 매번 같은 GPU와 같은 초기 여유 메모리로 부팅하는 환경에서, 시작 로그가 알려 준 값을 재현용으로 고정할 때 쓰는 편이 안전합니다. 하드웨어나 co-tenant가 바뀌어 부팅이 OOM으로 실패하면 이 옵션을 빼고 다시 프로파일링합니다.

---

## 6. 실전 절차와 설정 예시

### 6.1 1단계: 오류 문구로 분기한다

```text
[시작 중 torch.OutOfMemoryError]
  -> 시작 로그의 Free memory on device / Actual usage 확인
  -> nvidia-smi로 같은 GPU 점유 프로세스 확인
  -> max_model_len / max_num_seqs / CUDA 그래프 / 양자화 / TP 검토

[시작 중 ValueError: No available memory for the cache blocks]
  -> 사이징 모드 확인(extensible이면 utilization을 비우거나 co-tenant 몫만 남김)
  -> max_model_len, max_num_seqs 축소
  -> TP, PP, 양자화, 더 큰 GPU

[시작 중 ValueError: ... max seq len ... larger than ... KV cache memory]
  -> 메시지의 estimated maximum model length 확인
  -> max_model_len을 그 값 이하로 명시하거나 KV 캐시 늘리기

[시작 중 ValueError: Cannot auto-fit max_model_len ...]
  -> max_model_len=-1/auto를 쓰지 말고 명시값으로 바꾸고 KV 캐시 확보

[실행 중 느려짐, Preemptions > 0, GPU KV cache usage 100%]
  -> KV 캐시 늘리기 / max_num_seqs, max_model_len 축소 / KV dtype fp8
  -> 프리픽스 캐시 적중률 확인

[실행 중 torch.OutOfMemoryError]
  -> 오류 직전 요청 유형(멀티모달, 큰 logprobs, 긴 입력) 확인
  -> 할당자 문장의 reserved but unallocated 확인, co-tenant 확인, headroom 확보
```

### 6.2 2단계: 실측 확인 명령

먼저 GPU에서 누가 얼마를 쓰는지 봅니다. vLLM이 워밍업 뒤 여유 메모리를 한 번만 본다는 점을 기억하면, 나중에 올라온 프로세스가 있는지가 중요합니다.

```bash
nvidia-smi

nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv
```

다음은 vLLM 시작 로그에서 KV 캐시 관련 줄만 추립니다.

```bash
vllm serve Qwen/Qwen2.5-7B-Instruct --max-model-len 8192 2>&1 \
  | grep -E "Free memory on device|Available KV cache memory|KV cache size|Maximum concurrency|Preemptions|KV cache usage"
```

실행 중 지표는 `/metrics`에서 확인합니다.

```bash
curl -s http://localhost:8000/metrics \
  | grep -E "vllm:(kv_cache_usage_perc|num_requests_(running|waiting)|num_preemptions|request_num_preemptions_count)"
```

파이썬에서 직접 남은 GPU 메모리를 보려면 `torch.cuda.mem_get_info()`가 `(free, total)` 바이트를 돌려줍니다. PyTorch 문서는 `memory_allocated()`/`max_memory_allocated()`로 텐서가 차지한 메모리를, `memory_reserved()`/`max_memory_reserved()`로 캐시 할당자가 관리하는 메모리를 보라고 안내합니다. `nvidia-smi`의 사용량은 캐시 할당자가 잡아 두었지만 비어 있는 메모리까지 포함해 보이므로, "nvidia-smi는 여유가 있는데 OOM이 난다"면 이 차이를 먼저 의심합니다.

### 6.3 3단계: 조치 우선순위

**표 6.1 KV 캐시 부족과 시작 OOM의 조치 비교**

| 순서 | 조치 | 효과 | 주의 |
|---|---|---|---|
| 1 | 사이징 모드와 co-tenant 확인 | extensible 모드에서 utilization을 잘못 낮추는 실수 방지 | CUDA/ROCm extensible 기본값은 1.0, 폴백은 0.92 |
| 2 | `max_model_len`을 워크로드에 맞게 명시 | 요청당 KV 요구량과 프로파일링 피크 감소, 동시성 증가 | 그보다 긴 요청 거부/`length` 종료 |
| 3 | `max_num_seqs`, `max_num_batched_tokens` 축소 | 활성화 피크, CUDA 그래프, 동시성 감소 | 처리량 손실 |
| 4 | `--kv-cache-dtype fp8` | KV 캐시 용량 약 2배 | 정확도 회귀 가능, 스케일링 필요 |
| 5 | `--tensor-parallel-size`, `--pipeline-parallel-size` 증가 | 가중치와 KV 캐시를 GPU 여러 개로 분산 | 통신 오버헤드, 지연 증가 가능 |
| 6 | CUDA 그래프 축소(`compilation_config.cudagraph_capture_sizes`, `--enforce-eager`) | 그래프 캡처 메모리 감소 | 디코드 성능 저하, `enforce_eager`는 `torch.compile`과 CUDA 그래프를 모두 끔 |
| 7 | 양자화(`--quantization`), `--cpu-offload-gb` | 가중치 메모리 감소 | 정확도, CPU-GPU 왕복으로 크게 느려질 수 있음 |

### 6.4 설정 예시

24 GiB GPU에서 Qwen2.5-7B-Instruct를 8K 컨텍스트로 서빙한다고 가정한 예다. KV 캐시는 약 6 GiB, `max_num_seqs`는 16 정도로 잡아 동시 요청과 CUDA 그래프 메모리를 함께 제한합니다.

```bash
vllm serve Qwen/Qwen2.5-7B-Instruct \
  --max-model-len 8192 \
  --max-num-seqs 16 \
  --kv-cache-dtype fp8
```

같은 설정을 파이썬 API로 쓸 때는 이렇게 됩니다.

```python
from vllm import LLM

llm = LLM(
    model="Qwen/Qwen2.5-7B-Instruct",
    max_model_len=8192,
    max_num_seqs=16,
    kv_cache_dtype="fp8",
    # 같은 GPU를 다른 프로세스와 나눠 쓸 때만 명시한다.
    # extensible KV 캐시 기본 환경에서는 비워 두는 편이 KV 캐시에 유리하다.
    gpu_memory_utilization=0.85,
)
```

설정을 바꾼 뒤에는 시작 로그에서 `Available KV cache memory`, `GPU KV cache size`, `Maximum concurrency`가 어떻게 변했는지 비교합니다. 예를 들어 `max_model_len`을 32,768에서 8,192로 낮추면 같은 KV 캐시에서 `Maximum concurrency`가 약 4배로 커집니다. 이때 `max_model_len` 이하로 요청을 제한하지 않으면, 길이 초과 요청이 거부되거나 출력이 잘립니다.

### 6.5 PyTorch 캐시 할당자와 PYTORCH_ALLOC_CONF

`torch.OutOfMemoryError` 문장은 원인을 꽤 자세히 알려 줍니다. PyTorch 2.16 문서와 `CUDACachingAllocator.cpp` 기준으로 문장은 "무엇을 얼마나 할당하려 했는지(`Tried to allocate`)", "GPU 총 용량과 그중 여유(`total capacity`, `is free`)", "PyTorch가 할당한 메모리와 예약했지만 아직 할당하지 않은 메모리(`allocated by PyTorch`, `reserved by PyTorch but unallocated`)"를 순서대로 보여 줍니다.

```text
torch.OutOfMemoryError: CUDA out of memory. Tried to allocate 512.00 MiB.
GPU 0 has a total capacity of 23.65 GiB of which 180.00 MiB is free. ...
Of the allocated memory 14.80 GiB is allocated by PyTorch, and 8.10 GiB is reserved by PyTorch but unallocated.
If reserved but unallocated memory is large try setting PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True to avoid fragmentation.
```

여기서 **reserved but unallocated가 크다면** 텐서가 실제로 쓰는 양보다 캐시 할당자가 잡아 둔 빈 조각이 많다는 뜻이고, 단편화가 의심됩니다. 문서는 PyTorch가 캐싱 할당자를 쓰기 때문에 다 쓴 메모리도 `nvidia-smi`에는 사용 중처럼 보이며, `empty_cache()`는 캐시된 빈 메모리를 풀지만 텐서가 점유한 메모리는 풀지 못한다고 설명합니다.

PyTorch 문서는 캐시 할당자 동작을 환경 변수로 제어한다고 적습니다. **정식 이름은 `PYTORCH_ALLOC_CONF`이고 `PYTORCH_CUDA_ALLOC_CONF`는 하위 호환을 위한 별칭**입니다. 형식은 `옵션:값,옵션2:값2`입니다. KV 캐시 OOM 점검에 자주 쓰는 옵션은 다음과 같습니다.

**표 6.2 PyTorch 캐시 할당자 옵션**

| 옵션 | 의미 | 주의 |
|---|---|---|
| `expandable_segments:True` | 할당 세그먼트를 필요할 때 늘려, 배치 크기가 바뀌며 생기는 조각을 줄임. 문서 기준 실험적 기능이고 기본은 False | 가상 주소 공간을 더 예약(세그먼트당 디바이스 메모리의 약 9/8)할 수 있음 |
| `max_split_size_mb:<값>` | 이 크기보다 큰 블록을 쪼개지 않아 단편화 완화 | 문서가 "최후의 수단"으로 권고. 성능 비용이 클 수 있음 |
| `garbage_collection_threshold:<0~1>` | 애플리케이션 사용량이 임계치를 넘으면 오래된 빈 블록부터 적극 회수. 기본 1.0 | 동기화 비용을 줄이려는 서버에 유용 |
| `per_process_memory_fraction:<0~1>` | 모든 CUDA 디바이스에서 프로세스가 할당할 수 있는 비율 상한. 초과하면 OOM 예외 | `throw_on_cudamalloc_oom:True`와 함께 쓰면 한도를 넘는 할당을 드라이버 호출 전에 예외로 거부해 서버 프로세스가 죽는 것을 막을 수 있음 |

사용 예는 다음과 같습니다.

```bash
PYTORCH_ALLOC_CONF=expandable_segments:True vllm serve Qwen/Qwen2.5-7B-Instruct --max-model-len 8192
```

vLLM Optimization 문서는 한 가지 차이를 언급합니다. KV 캐시 크기를 정한 뒤에는 vLLM이 PyTorch 캐시 할당자가 예약할 수 있는 메모리 상한을 정해, 빈 블록을 풀어 다른 할당에 쓰게 합니다. ROCm에서는 그 시점부터 PyTorch가 expandable segments로 할당하며, 기본 세그먼트를 유지하려면 `PYTORCH_ALLOC_CONF=expandable_segments:False`를 설정한다고 적혀 있습니다. 운영 중인 환경에서 이 값을 바꿀 때는 버전과 플랫폼별 기본값이 다르다는 점을 먼저 확인해야 합니다.

### 6.6 자주 겪는 함정

- **"gpu_memory_utilization을 0.95로 올려라"를 버전 확인 없이 적용하기**: 최신 CUDA/ROCm extensible KV 캐시 기본 환경에서는 1.0 아래 값이 KV 캐시를 줄입니다. 사이징 모드부터 확인합니다.
- **max_model_len을 무작정 줄이기**: 동시성은 좋아지지만 그보다 긴 요청이 거부되거나 `finish_reason=length`로 잘립니다. 워크로드의 p99와 시스템 프롬프트 길이를 더해 정합니다.
- **`--allow-long-max-model-len`으로 길이 오류 넘기기**: RoPE NaN 등 정밀도와 범위 오류를 부를 수 있습니다. OOM 해결책이 아닙니다.
- **nvidia-smi만 보고 판단하기**: PyTorch가 예약했지만 비어 있는 메모리까지 사용 중으로 보입니다. `kv_cache_usage_perc`와 allocator 문장의 reserved/unallocated를 함께 봅니다.
- **같은 GPU의 다른 프로세스 무시하기**: vLLM은 워밍업 후 한 번만 여유 메모리를 봅니다. 나중에 올라온 프로세스는 인식하지 못합니다.
- **컨테이너 메모리 OOM과 혼동하기**: 파드가 `OOMKilled`(exit code 137)로 죽는 것은 컨테이너 cgroup의 호스트 메모리 한도 문제이고, CUDA out of memory는 GPU 디바이스 메모리 문제입니다. 두 문제는 원인과 확인 지점이 다릅니다.

> KV 캐시 관련 오류를 만나면 이 순서로만 움직입니다. 오류 문장이 PyTorch OOM인지 vLLM `ValueError`인지 가르고, 시작 로그의 `Available KV cache memory`와 `GPU KV cache size`를 읽고, 필요하면 `max_model_len`을 먼저 현실화한 뒤, 마지막으로 KV 캐시를 늘리거나 줄일 방법을 정합니다.

### 6.7 정리

- 시작 시 `torch.OutOfMemoryError`는 가중치, 활성화 피크, CUDA 그래프, co-tenant 문제입니다. 시작 로그의 `Actual usage` 구성과 `nvidia-smi` 점유 프로세스부터 봅니다.
- `No available memory for the cache blocks`와 `... larger than the available KV cache memory`는 vLLM이 KV 캐시를 계획하다 내는 오류입니다. 후자는 메시지에 필요 GiB, 확보 GiB, 추정 최대 길이가 들어 있습니다.
- `gpu_memory_utilization`은 최신 CUDA/ROCm extensible KV 캐시 모드에서 1.0이 기본이고 1.0 아래 값은 KV 캐시를 줄입니다. estimate 기반 폴백에서만 0.92가 기본이자 "올리면 KV 캐시가 커지는" 값입니다.
- 토큰당 KV 바이트는 `2 × 레이어 수 × KV 헤드 수 × head_dim × dtype 바이트 수`로 계산하고, 이를 시작 로그의 `GPU KV cache size`와 비교해 동시성 예산을 잡습니다.
- 실행 중에는 CUDA OOM보다 `Preemptions: N`과 `GPU KV cache usage` 100%가 먼저 나타납니다. `vllm:kv_cache_usage_perc`, `vllm:num_preemptions`, `vllm:num_requests_waiting`을 함께 보고 `max_model_len`, `max_num_seqs`, KV dtype fp8, 텐서 병렬을 우선순위대로 적용합니다.
- `torch.OutOfMemoryError` 문장의 reserved/unallocated가 크면 단편화를 의심하고 `PYTORCH_ALLOC_CONF=expandable_segments:True`를 포함한 할당자 옵션을 검토합니다.

### 참고 문서

- vLLM, Engine Arguments (`--gpu-memory-utilization`, `--max-model-len`, `--kv-cache-dtype`, `--enable-extensible-kv-cache`, `--kv-cache-memory-bytes`, `--max-num-seqs`, `--max-num-batched-tokens`, `--enforce-eager`, `--cpu-offload-gb`): `https://docs.vllm.ai/en/latest/configuration/engine_args/`
- vLLM, Optimization and Tuning (GPU Memory Utilization, Preemption, Chunked Prefill): `https://docs.vllm.ai/en/latest/configuration/optimization/`
- vLLM, Conserving Memory (Tensor Parallelism, Quantization, Context length and batch size, Reduce CUDA Graphs, Multi-modal input limits): `https://docs.vllm.ai/en/latest/configuration/conserving_memory/`
- vLLM, PagedAttention: `https://docs.vllm.ai/en/latest/design/paged_attention/`
- vLLM, Metrics (v1 metrics 목록, 로깅 주기, KV 캐시 메트릭, swap-space 제거): `https://docs.vllm.ai/en/latest/design/metrics/`
- vLLM v0.11.0, Engine Arguments (기본값 0.9, `--swap-space` 비교용): `https://docs.vllm.ai/en/v0.11.0/configuration/engine_args/`
- vLLM 소스, `vllm/v1/core/kv_cache_planning.py` (KV 캐시 오류 문장, auto-fit max_model_len): `https://github.com/vllm-project/vllm/blob/main/vllm/v1/core/kv_cache_planning.py`
- vLLM 소스, `vllm/v1/worker/gpu_worker.py` (Free memory on device, Available KV cache memory 로그): `https://github.com/vllm-project/vllm/blob/main/vllm/v1/worker/gpu_worker.py`
- vLLM 소스, `vllm/v1/core/kv_cache_utils.py` (GPU KV cache size, Maximum concurrency 로그): `https://github.com/vllm-project/vllm/blob/main/vllm/v1/core/kv_cache_utils.py`
- vLLM 소스, `vllm/v1/metrics/loggers.py` (5초 통계 로그 형식, vllm: 메트릭 정의): `https://github.com/vllm-project/vllm/blob/main/vllm/v1/metrics/loggers.py`
- vLLM 소스, `vllm/config/cache.py` (`enable_prefix_caching`, `DEFAULT_BLOCK_SIZE`, `DEFAULT_GPU_MEMORY_UTILIZATION`): `https://github.com/vllm-project/vllm/blob/main/vllm/config/cache.py`
- PyTorch, CUDA semantics (`PYTORCH_ALLOC_CONF` 옵션, 캐싱 할당자, expandable_segments): `https://docs.pytorch.org/docs/2.16/notes/cuda.html`
- PyTorch 소스, `c10/cuda/CUDACachingAllocator.cpp` (CUDA out of memory 메시지 형식): `https://github.com/pytorch/pytorch/blob/main/c10/cuda/CUDACachingAllocator.cpp`
- PagedAttention 논문(arXiv 2309.06180): `https://arxiv.org/abs/2309.06180`
- Qwen2.5-7B-Instruct `config.json` (KV 캐시 산수 예시): `https://huggingface.co/Qwen/Qwen2.5-7B-Instruct/blob/main/config.json`
- 관련 글: AI 서빙 1편 vLLM과 PagedAttention: `https://find-marshmello.tistory.com/286`
- 관련 글: AI 서빙 3편 KV Cache의 비밀: `https://find-marshmello.tistory.com/288`
- 관련 글: AI 서빙 6편 Speculative Decoding: `https://find-marshmello.tistory.com/302`
- 관련 글: 온프레미스 LLM 서빙 Ollama vs vLLM: `https://find-marshmello.tistory.com/238`
- 관련 글: LLM 서버에 사람이 몰리면(대기열, 스케일 아웃): `https://find-marshmello.tistory.com/239`
- 관련 글: K8s 심화 파드 OOMKilled와 CrashLoopBackOff: `https://find-marshmello.tistory.com/313`
