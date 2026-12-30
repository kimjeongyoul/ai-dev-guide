# [AI 서빙 6편] Speculative Decoding — LLM 추론 품질은 유지하면서 생성 속도를 높이는 원리

LLM이 토큰을 하나 생성할 때마다 모델의 모든 가중치는 HBM(고대역폭 메모리)에서 가속기로 한 번씩 읽힙니다. 70B 파라미터를 FP16(2바이트)으로 올린 모델이라면 스텝마다 약 140GB를 읽어야 하고, 토큰 하나를 만들 때마다 이 일을 처음부터 다시 합니다. 연산 장치가 아무리 빠르더라도 메모리 대역폭이 그 속도를 받쳐 주지 못하면, 디코딩은 "GPU가 노는 시간"이 대부분인 메모리 대역폭 병목 상태에 머무릅니다.

Speculative Decoding(추측 디코딩)은 이 남는 연산과 대역폭을 미래 토큰을 미리 검증하는 데 씁니다. 작고 빠른 장치가 초안(draft) 토큰 여러 개를 먼저 찍어 두면, 큰 모델(target)은 그 초안들을 한 번의 forward로 나란히 검증하고 수락된 만큼 한 번에 내보냅니다. 핵심은 속도만 올리는 근사 기법이 아니라, 수락·거절 규칙을 통해 **최종 출력 분포를 원래 모델과 똑같이 유지**한다는 점입니다.

본 아티클에서는 자기회귀 디코딩의 메모리 대역폭 병목을 산술 강도로 정리한 뒤, Speculative Decoding의 수락/거절 확률과 잔차 분포 재샘플링이 왜 분포를 보존하는지 증명 개요를 따라가고, Draft Model·Medusa·EAGLE·Lookahead·Prompt Lookup 같은 실무 기법을 비교하고, vLLM·TensorRT-LLM·SGLang에서의 설정 예제와 함정(배치 크기 증가 시 손익분기점, Acceptance Rate와 Draft 모델 선택, KV Cache 메모리 오버헤드)을 분석합니다.

이 글의 수치는 각 논문 저자가 보고한 값과 엔진 공식 문서에 적힌 내용입니다. 필자가 모델을 띄워 직접 벤치마크를 재현한 값은 아니며, 논문별 수치는 하드웨어·모델·태스크가 서로 달라 서로 직접 비교할 수 없습니다. 엔진 옵션 이름과 기본값은 2026-12-31 기준 공개 문서를 확인한 것이며, vLLM·TensorRT-LLM·SGLang의 Speculative Decoding 문서는 최근 버전에서 크게 바뀌었으므로 사용 중인 버전의 문서를 다시 확인해야 합니다.

---

## 1. 자기회귀 디코딩은 왜 메모리 대역폭에 묶이는가

### 1.1 디코드 한 스텝은 가중치를 전부 읽는다

트랜스포머 디코더는 토큰을 하나 만들 때마다 이전 토큰 전체를 입력으로 한 번의 forward를 수행합니다. Prefill 단계와 달리 Decode 단계에서는 시퀀스 하나가 한 스텝에 토큰 1개를 만들기 때문에, 행렬곱의 모양이 `배치 × 활성 차원` 대 `활성 차원 × 가중치`가 됩니다. 연산량에 비해 읽어야 하는 데이터(가중치 전체 + KV Cache)가 압도적으로 큽니다.

Leviathan 등(2023)은 이점을 "추론은 연산보다 메모리 대역폭과 통신에 병목이 걸리는 경우가 많다"고 요약합니다. Chen 등(2023)은 더 직접적으로, 모델 크기를 총 메모리 대역폭으로 나눈 값이 자기회귀 샘플링 속도의 **하드 상한(hard ceiling)** 이 된다고 씁니다. 파라미터가 한 번이라도 가속기 메모리를 통과해야 하기 때문입니다.

### 1.2 산술 강도로 본 병목: 배치가 작을 때는 메모리, 클 때는 연산

산술 강도(Arithmetic Intensity)는 데이터 1바이트를 옮길 때 수행하는 부동소수점 연산(FLOPs) 수입니다. 가속기의 최대 연산 성능을 최대 메모리 대역폭으로 나눈 값이 **균형점(ridge point)** 이고, 산술 강도가 이보다 낮으면 메모리 대역폭 병목, 높으면 연산 병목이 됩니다.

디코딩에서 배치 크기가 B이고 가중치 정밀도가 FP16(2바이트)이라고 단순화하면, 가중치 1개당 연산은 약 2 FLOPs, 읽는 데이터는 2바이트이므로 가중치만 볼 때의 산술 강도는 대략 `B FLOPs/byte`가 됩니다. 즉 배치가 커질수록 산술 강도가 선형으로 올라가고, 어느 지점을 넘으면 디코딩이 메모리 병목에서 연산 병목으로 넘어갑니다.

| 항목 | 값 | 비고 |
|---|---|---|
| 70B 모델 가중치 크기 (FP16) | 140 GB | 파라미터 1개당 2바이트 |
| H100 SXM 80GB HBM 대역폭 | 약 3.35 TB/s | 제조사 스펙 |
| 가중치를 한 번 읽는 시간 | 약 41.8 ms | 140 GB ÷ 3.35 TB/s |
| 시퀀스 1개 기준 초당 토큰 상한 | 약 24 tokens/s | 단순 산술, 실제 측정값 아님 |
| H100 SXM BF16 dense 연산 | 약 989 TFLOPS | 제조사 스펙 |
| 연산/대역폭 균형점 | 약 295 FLOPs/byte | 989 TFLOPS ÷ 3.35 TB/s |
| FP16 디코드 산술 강도 (가중치 기준) | 약 B FLOPs/byte | 배치 B일 때, KV Cache 읽기 제외 |

이 표의 마지막 두 줄을 보면, FP16 모델에서 가중치만 고려한 이론적 균형점은 배치 약 300 근처입니다. 실제로는 KV Cache 읽기, 어텐션 연산, 텐서 병렬 통신, 커널 효율 때문에 손익분기점이 더 낮은 배치에서 찾아옵니다. 방향은 분명합니다. **배치가 작을 때는 연산 장치가 남고, 배치가 클 때는 남는 연산이 사라집니다.** Speculative Decoding이 효과를 내는 구간이 전자라는 점이 뒤에 나오는 여러 함정의 근원입니다.

### 1.3 남는 연산을 미래 토큰 검증에 쓴다

디코드 한 스텝에서 "지금 토큰 1개"를 계산할 때 가속기가 쉬고 있다면, 그 남는 시간에 미래 위치 여러 개를 나란히 계산해 두는 것이 Speculative Decoding의 발상입니다. 프로세서의 분기 예측(speculative execution)과 같은 원리입니다. 다만 언어 모델의 다음 토큰은 확률적으로 정해지므로, "추측이 맞았는지"를 확률적으로 판정하고 틀렸을 때 분포를 복원하는 별도의 샘플링 규칙이 필요합니다. 그것이 2장의 speculative sampling입니다.

---

## 2. 기본 알고리즘: Draft로 추측하고 Target으로 검증한다

### 2.1 한 번의 Target 실행으로 γ+1개 위치를 계산한다

두 모델을 둡니다. 목표 모델의 다음 토큰 분포를 `p(x_t | x_<t)`, 더 작고 빠른 근사(초안) 모델의 분포를 `q(x_t | x_<t)`라 하겠습니다.

- Draft 단계: 근사 모델이 현재 접두사(prefix)에서 토큰을 γ개 자기회귀적으로 이어 찍습니다. 후보 `x_1, ..., x_γ`와 각 위치의 분포 `q_1, ..., q_γ`를 얻습니다.
- Verify 단계: 목표 모델을 `prefix`에 이어 `prefix + [x_1, ..., x_γ]`까지 **한 번의 forward**로 실행합니다. 인과적 어텐션(causal attention) 덕분에 위치마다 다음 토큰 분포 `p_1, ..., p_γ, p_{γ+1}`이 한 번에 나옵니다.
- 수락 단계: 앞에서부터 `x_i`를 `min(1, p_i(x_i) / q_i(x_i))` 확률로 수락합니다. 처음 거절된 위치에서는 그 위치의 분포를 아래 잔차 분포로 고쳐 다시 샘플링하고, γ개가 모두 수락되면 `p_{γ+1}`에서 보너스 토큰을 하나 더 뽑습니다.

결과적으로 목표 모델의 forward 한 번으로 최소 1개, 최대 γ+1개의 토큰을 얻습니다. 거절이 나더라도 최소 1개는 항상 나오므로, 표준 자기회귀 디코딩보다 느려지는 경우는 (같은 forward 횟수를 세면) 없습니다. 다만 초안 모델을 실행하는 비용이 따로 듭니다.

### 2.2 수락 확률과 거절 시 잔차 분포 재샘플링

한 위치에서의 규칙은 다음과 같습니다. (Leviathan 등, 2023, 2.3절 / Chen 등, 2023)

- 초안 분포 `q`에서 `x`를 뽑습니다.
- `q(x) <= p(x)`이면 그대로 수락합니다.
- `q(x) > p(x)`이면 확률 `1 - p(x)/q(x)`로 거절하고, 거절된 경우 다음 **잔차 분포(residual distribution)** 에서 다시 뽑습니다.

```text
p'(x) = norm( max(0, p(x) - q(x)) )

수락 확률:  A(x) = min(1, p(x) / q(x))
```

직관적으로, 초안 모델이 목표 모델보다 그 토큰을 과하게(q > p) 믿었다면 그 초과분을 깎아 내고, 목표 모델이 더 믿는(p > q) 토큰 쪽으로 남은 확률 질량을 다시 배분하는 것입니다.

### 2.3 왜 출력 분포가 그대로인가 (무손실 증명 개요)

한 토큰 `x`가 최종 출력될 확률은 "초안에서 뽑혀 수락될 확률"과 "거절된 뒤 잔차 분포에서 다시 뽑힐 확률"의 합입니다. 거절이 일어날 전체 확률은 `1 - Σ_y min(p(y), q(y))`이고, 잔차 분포의 정규화 상수는 `Σ_y max(0, p(y) - q(y)) = 1 - Σ_y min(p(y), q(y))`이므로 두 값이 같습니다. 이를 대입하면 다음과 같습니다.

```text
P(X = x) = q(x) * min(1, p(x)/q(x))
           + (1 - Σ_y min(p(y), q(y))) * max(0, p(x) - q(x)) / (1 - Σ_y min(p(y), q(y)))
         = min(p(x), q(x)) + max(0, p(x) - q(x))
         = p(x)
```

즉 어떤 `p`, `q`에 대해서도 출력 분포는 정확히 `p`가 됩니다. Leviathan 등은 이 결과를 부록 A.1에서 증명하고, 본문에서 초안 토큰 `x ~ q`가 수락될 평균 확률이 `β = Σ_x min(p(x), q(x)) = 1 - TV(p, q)`임을 정리 3.5로 보입니다. 두 분포의 총변이거리(TV distance)가 작을수록 수락률이 높다는 뜻이고, 그래서 "초안 모델이 목표 모델과 비슷할수록" 빠릅니다.

토큰 여러 개로 확장해도 같습니다. `x_1, ..., x_i`가 수락되었다면 수락 여부 판정에 쓴 조건부 분포는 이미 `p_j(· | x_<j)`이므로, 수락된 접두사 열의 결합 확률은 목표 모델의 결합 확률과 같습니다. 처음 거절된 위치 `i+1`에서는 위 잔차 재샘플링이 조건부 분포 `p_{i+1}`을 그대로 복원하고, 그 뒤 토큰은 버려집니다. γ개가 모두 수락되면 `p_{γ+1}`에서 뽑는 보너스 토큰이 목표 분포를 따릅니다. 이것이 "분포 보존(distribution-preserving)" 또는 "무손실(lossless)"이라 부르는 성질입니다.

greedy 디코딩(온도 0)에서는 더 단순해집니다. `p`, `q`가 각각 최빈 토큰에 확률 1을 주는 one-hot 분포이므로, 초안 토큰이 목표 모델의 argmax와 같으면 `min(1, p/q) = 1`로 수락되고, 다르면 확률 1로 거절되어 잔차 분포가 목표 모델의 argmax를 곧바로 뽑습니다. 즉 "초안이 목표 모델의 greedy 선택과 일치하는 토큰까지" 수락하는 규칙과 같습니다.

### 2.4 한 스텝의 의사코드

아래는 Leviathan 등의 Algorithm 1을 그대로 옮긴 것입니다. 실제 엔진은 배치·트리·KV Cache 처리를 덧붙이지만, 한 요청의 핵심 루프는 이 모양입니다.

```python
def speculative_step(target, draft, prefix, gamma, rng):
    # 1) Draft: 작은 모델이 gamma개 토큰을 자기회귀적으로 제안
    drafts, q_probs = [], []
    ctx = prefix
    for _ in range(gamma):
        q = draft.next_distribution(ctx)
        x = sample(q, rng)
        drafts.append(x)
        q_probs.append(q)
        ctx = ctx + [x]

    # 2) Verify: target을 한 번만 실행해 gamma+1개 위치의 분포를 얻는다
    p_probs = target.next_distributions(prefix + drafts)  # p_1 ... p_{gamma+1}

    # 3) 왼쪽부터 수락 판정
    for i in range(gamma):
        x = drafts[i]
        accept_prob = min(1.0, p_probs[i][x] / q_probs[i][x])
        if rng.random() < accept_prob:
            continue
        # 거절: 잔차 분포 norm(max(0, p - q))에서 다시 샘플링하고 뒤는 버린다
        residual = [max(0.0, p - q) for p, q in zip(p_probs[i], q_probs[i])]
        t = sample(normalize(residual), rng)
        return prefix + drafts[:i] + [t]

    # 모두 수락: 보너스 토큰 하나를 더 얹는다
    t = sample(p_probs[gamma], rng)
    return prefix + drafts + [t]
```

---

## 3. 기대 이득: Acceptance Rate와 γ, 그리고 Draft 비용

### 3.1 한 번의 Target 호출로 얻는 토큰 수

Leviathan 등은 각 위치의 수락률이 독립이고 평균이 `α = E[β]`라고 단순화했을 때, 한 스텝에서 얻는 토큰 수의 기대값을 다음 식으로 유도합니다. (논문 식 1)

```text
E[생성 토큰 수] = (1 - α^(γ+1)) / (1 - α)
```

α를 0.5, 0.7, 0.8, 0.9로 두고 γ를 바꿔 가며 계산하면 다음과 같습니다. (아래 값은 위 식으로 직접 계산한 값입니다)

| α (평균 수락률) | γ=1 | γ=3 | γ=5 | γ=7 |
|---|---|---|---|---|
| 0.5 | 1.50 | 1.88 | 1.97 | 1.99 |
| 0.7 | 1.70 | 2.53 | 2.94 | 3.14 |
| 0.8 | 1.80 | 2.95 | 3.69 | 4.16 |
| 0.9 | 1.90 | 3.44 | 4.69 | 5.70 |

표에서 두 가지가 보입니다. 첫째, 수락률 α가 낮으면 γ를 아무리 늘려도 기대 이득이 1/(1-α) 근처에서 막힙니다. α=0.5이면 γ를 7까지 늘려도 1.99 토큰입니다. 둘째, α가 높아도 γ의 한계 효용은 급격히 줄어듭니다. α=0.9에서 γ=3의 3.44에서 γ=7의 5.70으로 늘어나는 사이, 검증해야 하는 위치는 4개에서 8개로 두 배가 됩니다. **γ를 키우는 일은 "더 많은 검증 연산"을 내주고 "조금 더 많은 수락 토큰"을 사는 거래**입니다.

### 3.2 Draft 비용까지 넣은 실제 속도 향상

초안 모델 실행 시간이 목표 모델 한 스텝의 `c`배라고 합시다. 한 스텝의 비용은 초안 γ번 + 목표 1번 = `γc + 1`배가 되고, 얻는 토큰은 `(1-α^(γ+1))/(1-α)`개이므로, 전체 walltime 기대 향상률은 다음이 됩니다. (Leviathan 등 정리 3.8)

```text
Speedup = (1 - α^(γ+1)) / ( (1 - α) * (γc + 1) )
```

이 식에서 바로 나오는 조건이 있습니다. **α > c여야 이득을 볼 수 있는 γ가 존재**하고, 그때 γ=1만 써도 향상률이 최소 `(1 + α) / (1 + c)`입니다. (논문 따름정리 3.9) 초안 모델이 아무리 정확해도(α가 높아도) 그 모델을 γ번 돌리는 비용 c가 수락률을 넘으면 손해라는 뜻입니다.

예를 들어 α=0.8, c=0.05, γ=3이면 Speedup = 2.95 / (1 × 1.15) ≈ 2.57배입니다. 물론 이 값은 α가 위치마다 같고, 검증이 추가 시간 없이 병렬로 된다는 가정에 기반한 계산이며, 실제 측정값이 아닙니다. Leviathan 등은 실험에서 초안 모델이 목표 모델보다 두 자릿수 배 작아 c가 0.05 미만이었다고 보고합니다. T5-XXL(11B)에서 2X~3X 가속을 같은 출력으로 얻었다는 것이 그 논문의 대표 수치이고, Chen 등의 DeepMind 연구는 Chinchilla 70B에서 분산 환경 기준 2~2.5배 디코딩 가속을 보고합니다.

### 3.3 가정의 한계: α는 위치마다 다르고 독립이 아니다

위 식의 α는 편의를 위한 단순화입니다. 실제로는 위치가 뒤로 갈수록 수락률이 떨어지고, 문맥(도메인)에 따라 크게 달라집니다. 코드·요약·문서 인용처럼 복사 비중이 큰 생성은 수락률이 높고, 자유로운 창작·역할극은 낮은 경향이 있습니다. 그래서 실무 엔진은 γ를 고정하지 않고 배치 크기나 최근 수락률에 따라 바꾸거나, 아예 여러 후보를 트리로 펼쳐 검증하는 방식을 씁니다.

---

## 4. 실무 기법 비교: Draft Model, Medusa, EAGLE, Lookahead, Prompt Lookup

### 4.1 Draft Model — 고전적 Speculative Decoding

목표 모델과 같은 토크나이저를 쓰는 더 작은 모델을 초안 모델로 둡니다. 새로 학습할 필요 없이 기성 모델 쌍(예: 같은 계열의 작은 모델)을 그대로 쓸 수 있고, 출력 분포도 정확히 보존됩니다. 대신 적당한 작은 모델이 없는 계열도 있고, 초안 모델과 목표 모델을 함께 서빙해야 해서 메모리·배치 관리가 복잡해집니다. Chen 등은 분산 서빙 환경에서 이 어려움을 다뤘고, EAGLE 저자들은 "13B 모델에 7B 모델을 초안으로 쓰면 초안 오버헤드가 커서 일반 자기회귀 디코딩보다 느려진다"고 지적합니다.

### 4.2 Medusa — 별도 Draft 모델 대신 여러 개의 디코딩 헤드

Medusa(arXiv:2401.10774)는 별도 초안 모델을 없애고, 목표 모델의 마지막 은닉 상태 위에 추가 디코딩 헤드(MLP) 여러 개를 붙여 다음 1, 2, 3...번째 토큰을 동시에 예측합니다. 각 헤드가 낸 후보들을 **트리 어텐션(tree attention)** 으로 묶어 목표 모델 한 번의 forward에서 나란히 검증합니다.

- Medusa-1: 백본을 고정(frozen)한 채 헤드만 학습. 논문은 2.2배 이상 가속을 품질 저하 없이 달성했다고 보고합니다.
- Medusa-2: 헤드와 백본을 함께 미세 조정해 수락률을 높이고, 2.3~2.8배 가속을 보고합니다.
- Medusa는 거절 샘플링 외에 **typical acceptance** 라는 완화된 수락 기준을 제안합니다. 품질을 비슷하게 유지하면서 수락률을 높이는 방식이지만, 잔차 재샘플링처럼 출력 분포를 정확히 보존한다는 보장은 없습니다. EAGLE 논문도 Medusa의 비-greedy 생성이 손실 없는 분포 보존을 보장하지 않는다고 지적합니다.
- 헤드를 학습해야 하고(또는 공개된 Medusa 헤드 가중치를 써야 하고), 백본을 바꾸는 Medusa-2는 재학습 비용이 듭니다. 2026-12-31 기준 vLLM 공식 문서의 추론 기법 목록에는 Medusa가 포함되어 있지 않으므로, 엔진 버전에 따른 지원 여부를 먼저 확인해야 합니다.

### 4.3 EAGLE — 특징(Feature) 수준에서 예측하는 경량 Draft

EAGLE(arXiv:2401.15077)은 초안을 "토큰"이 아니라 목표 모델의 **두 번째 최상위 레이어 특징(second-to-top-layer feature, LM Head 직전의 은닉 상태)** 수준에서 자기회귀적으로 예측합니다. 초안 모델은 목표 모델의 임베딩과 LM Head를 재사용하는 가벼운 구조(단일 트랜스포머 디코더 레이어)이고, 논문은 LLaMA2-Chat 70B 기준 10억 파라미터 미만의 디코더 레이어를 ShareGPT 대화 7만 개 이하로 학습해 4×A100(40G)에서 1~2일이 걸렸다고 밝힙니다.

또 한 가지 핵심 설계는, 특징을 예측할 때 **한 스텝 앞선 토큰 열**을 입력으로 넣어 "다음 토큰이 무엇으로 샘플링됐는지"에 따른 특징의 불확실성을 없앤 것입니다. 논문은 토큰 수준 예측(1.5배)보다 특징 수준(1.9배), 그리고 이 한 스텝 앞선 토큰을 더한 뒤(2.8배) 가속이 커진다고 보고합니다.

주요 수치는 다음과 같습니다.

| 버전 | 핵심 변경 | 논문 보고 수치 |
|---|---|---|
| EAGLE (1) | 특징 수준 자기회귀, 단일 디코더 레이어 초안 | LLaMA2-Chat 70B 지연 시간 2.7배~3.5배, 처리량 2배. 초안 정확도 약 0.8(Medusa 약 0.6, Lookahead는 더 낮음). 분포 보존을 이론적으로 보장 |
| EAGLE-2 | 문맥에 따라 달라지는 **동적 초안 트리**(초안 모델의 신뢰도로 후보 확장) | 가속 3.05배~4.26배, EAGLE-1 대비 20~40% 빠름. 분포 보존 |
| EAGLE-3 | 특징 예측을 버리고 직접 토큰 예측 + **학습 시점 테스트(training-time test)** 로 다중 레이어 특징 융합 | 최대 6.5배, EAGLE-2 대비 약 1.4배. SGLang 배치 64에서 처리량 1.38배 |

EAGLE 계열은 현재 vLLM·TensorRT-LLM·SGLang 세 엔진 모두에서 1순위로 안내되는 방식입니다. 새로 학습할 일이 없다면 공개된 EAGLE/EAGLE-3 초안 가중치를 쓰면 되고, 도메인 특화가 필요하면 작은 데이터셋으로 초안 레이어만 학습하면 됩니다.

### 4.4 Lookahead Decoding — Draft 없이 Jacobi 반복과 n-gram 풀

Lookahead Decoding(arXiv:2402.02057)은 초안 모델도, 외부 데이터 저장소도 쓰지 않습니다. 자기회귀 디코딩을 비선형 방정식의 **고정점 Jacobi 반복**으로 다시 써서, 한 스텝에서 여러 위치의 토큰을 병렬로 생성하고, 그렇게 나온 n-gram 후보들을 n-gram 풀(pool)에 쌓아 두었다가 검증 브랜치에서 확인합니다. "추측"과 "검증"을 같은 forward 안에서 처리한다는 설명입니다.

논문은 MT-Bench에서 최대 1.8배, 코드 완성 태스크에서 8개 GPU의 Lookahead Parallelism으로 최대 4배 가속을 보고합니다. 추가 모델이나 학습이 전혀 필요 없다는 점이 장점이지만, 초안 모델을 쓰는 방식보다 수락률이 낮고(앞서 EAGLE 논문은 Lookahead의 정확도가 Medusa보다도 낮다고 평가합니다) 이득 폭이 제한적입니다. Lookahead 원 논문은 샘플링에서도 분포 보존을 지원한다고 기술하지만, EAGLE 논문은 비교 실험을 greedy 디코딩에 한정했으므로 실제 엔진에서의 샘플링 지원은 해당 문서를 확인해야 합니다. 참고로 2026-12-31 기준 TensorRT-LLM 문서의 주요 Speculative Decoding 방식 목록에는 Lookahead가 이름을 올리고 있지 않고, vLLM 문서의 최신 기법 목록에도 없습니다.

### 4.5 Prompt Lookup / N-gram — 프롬프트에서 n-gram을 찾아 복사한다

Prompt Lookup Decoding(Saxena, 2023)은 초안 모델을 문자열 매칭으로 바꿉니다. 현재 생성 중인 마지막 n-gram을 프롬프트(및 이미 생성한 출력) 안에서 찾아, 그 뒤에 이어졌던 토큰 열을 초안으로 내놓습니다. 요약·문서 QA·멀티턴 대화·코드 편집처럼 **입력 문맥을 그대로 인용·복사하는 비중이 큰(input-grounded)** 태스크에서 잘 동작합니다.

- 참고 구현의 기본값은 최대 n-gram 크기 3, 후보 길이 10이고, 논문 격 실험은 A100 40GB에서 Mistral-7B-Instruct-v0.1의 greedy 디코딩으로 진행됐습니다.
- 저자는 요약과 문맥 QA에서 평균 약 2.4배 속도를 보고하며, 전체적으로 2~4배 가속을 말합니다. 다만 MT-Bench처럼 자유 생성 비중이 큰 태스크에서는 첫 턴 이득이 작고, 역할극(roleplay) 카테고리는 이득이 가장 낮았으며, 코드(coding)는 두 번째 턴에서 이득이 컸다고 밝힙니다.
- 초안 모델·추가 학습·추가 메모리가 필요 없고, 거절 샘플링을 그대로 쓰면 출력 분포도 보존됩니다.
- 이 방식은 엔진에 내장되어 있습니다. vLLM은 `ngram` 방식(예전 문서의 `speculative_model="[ngram]"`), TensorRT-LLM은 `NGram` 방식을 "Prompt Lookup Decoding의 구현"이라고 명시합니다. 다만 TensorRT-LLM 문서는 `NGram`을 deprecated로 표시하고 2027년 1월 제거 예정이라며, 대신 Suffix Automaton(`SA`) 사용을 안내합니다.

### 4.6 MTP(Multi-Token Prediction) — 모델이 이미 다음 토큰 헤드를 가진 경우

DeepSeek 계열처럼 학습 단계에서 멀티 토큰 예측 모듈을 모델에 함께 넣어 둔 경우(DeepSeek-V3의 MTP 등)에는 별도 초안 모델 없이 그 헤드를 초안 생성에 쓸 수 있습니다. vLLM은 `mtp`, TensorRT-LLM은 `MTP`, SGLang은 `NEXTN`이라 부릅니다. 목표 모델 자체가 초안 능력을 갖고 있어 별도 모델을 붙이는 것보다 메모리·배포가 단순합니다. 다만 아키텍처에 MTP 헤드가 있는 모델에만 쓸 수 있습니다.

### 4.7 한눈에 비교

| 기법 | 초안 생성 방식 | 추가 학습/모델 | 출력 분포 보존 | 대표 보고 수치 | 잘 맞는 상황 |
|---|---|---|---|---|---|
| Draft Model | 작은 별도 모델이 자기회귀 생성 | 같은 토크나이저의 작은 모델 | 보장(표준 거절 샘플링) | T5-XXL 2~3배, Chinchilla 70B 2~2.5배 | 같은 계열의 좋은 소형 모델이 있을 때 |
| Medusa | 목표 모델 위 추가 디코딩 헤드 + 트리 검증 | 헤드 학습 필요(Medusa-2는 백본도) | 표준 거절 샘플링은 보장, typical acceptance는 손실 있음 | Medusa-1 2.2배 이상, Medusa-2 2.3~2.8배 | 별도 초안 모델 없이 붙이고 싶을 때 |
| EAGLE / EAGLE-2 / EAGLE-3 | 특징(또는 토큰) 수준 경량 초안 레이어, 트리 검증 | 공개 초안 가중치 또는 소량 학습 | 보장 | 2.7~3.5배, 3.05~4.26배, 최대 6.5배 | 범용. 세 엔진 모두 1순위 권장 |
| Lookahead | Jacobi 반복 병렬 생성 + n-gram 풀 | 없음 | greedy 중심(원 논문은 샘플링도 주장) | MT-Bench 1.8배, 코드 완성 최대 4배(8 GPU) | 모델을 못 붙이거나 학습이 불가할 때 |
| Prompt Lookup / N-gram / SA | 프롬프트·이전 출력 n-gram 매칭 | 없음 | 보장(표준 거절 샘플링) | 요약·문맥 QA 약 2.4배, 2~4배 | 요약·RAG·코드 편집 등 인용 비중이 큰 태스크 |
| MTP | 모델 내장 멀티 토큰 헤드 | 없음(모델이 보유) | 보장 | 모델·구현 의존 | DeepSeek 등 MTP 내장 모델 |

이 표의 수치는 각 논문이 서로 다른 모델·하드웨어·태스크에서 보고한 값입니다. 같은 조건에서의 순위를 뜻하지 않으며, EAGLE-2 논문은 "손실 없는 분포 보존을 보장하는 기법"끼리만 비교했다고 명시합니다.

---

## 5. 엔진 설정 예제

아래 예제는 2026-12-31 기준 각 엔진 공식 문서에 실린 형태를 기준으로 정리했습니다. 버전이 다르면 옵션 이름이 다를 수 있습니다.

### 5.1 vLLM — `--speculative-config`

vLLM은 `--speculative-config`에 JSON 문자열을 넘겨 설정합니다. 문서는 이 기능을 "중간~낮은 QPS의 메모리 병목 워크로드에서 토큰 간 지연(inter-token latency)을 줄이는" 용도로 소개합니다.

```bash
# 1) EAGLE-3 초안 모델
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --speculative-config '{
    "method": "eagle3",
    "model": "yuhuili/EAGLE3-LLaMA3.1-Instruct-8B",
    "num_speculative_tokens": 3,
    "draft_tensor_parallel_size": 1
  }'
```

```bash
# 2) 일반 Draft 모델
vllm serve <target-model> \
  --speculative-config '{
    "method": "draft_model",
    "model": "<draft-model>",
    "num_speculative_tokens": 5
  }'
```

```bash
# 3) N-gram(Prompt Lookup) — 초안 모델 없이
vllm serve Qwen/Qwen3-8B \
  --speculative-config '{
    "method": "ngram",
    "num_speculative_tokens": 4,
    "prompt_lookup_min": 2,
    "prompt_lookup_max": 5
  }'
```

주요 키는 다음과 같습니다. (vLLM 공식 문서의 `--speculative-config` 스키마 표 기준)

| 키 | 의미 | 비고 |
|---|---|---|
| `method` | 추론 방식 | 문서에 안내된 값: `draft_model`, `ngram`, `suffix`, `mtp`, `eagle3`, `dflash` 등(버전에 따라 다름) |
| `model` | 초안 모델·EAGLE 헤드 식별자 | `ngram`, `suffix`, `mtp`는 생략 가능한 경우가 많음 |
| `num_speculative_tokens` | 스텝당 제안할 초안 토큰 수 (γ) | 모델 메타데이터에서 추론되지 않으면 필수 |
| `draft_tensor_parallel_size` | 초안 모델의 텐서 병렬 크기 | vLLM 문서는 EAGLE 계열 초안을 텐서 병렬 없이(1) 실행하도록 안내 |
| `rejection_sample_method` | 검증 방식 | 기본 `standard`(분포 보존). `synthetic`, `block`, 손실 있는 `fly` 등 |
| `draft_sample_method` | 초안 샘플링 방식 | 기본 `greedy`, `probabilistic`은 초안 분포까지 써서 확률비 검증 |

### 5.2 TensorRT-LLM — `speculative_config` YAML과 Python API

TensorRT-LLM은 "낮은 배치 크기에서의 LLM 추론 가속" 기법으로 소개합니다. `trtllm-serve`·`trtllm-bench`에는 `--config` YAML 파일의 `speculative_config`로 넘기고, YAML에는 `decoding_type`으로 방식을 지정합니다.

```yaml
# trtllm-serve --config config.yaml
speculative_config:
  decoding_type: Eagle3
  max_draft_len: 4
  speculative_model: yuhuili/EAGLE3-LLaMA3.1-Instruct-8B
```

```yaml
# 동적 초안 트리(EAGLE 3 / MTP-Eagle) 예시
max_batch_size: 4
speculative_config:
  decoding_type: Eagle3
  max_draft_len: 6
  speculative_model: /path/to/eagle3_model
  use_dynamic_tree: true
  dynamic_tree_max_topK: 10
  max_total_draft_tokens: 60
```

Python API로는 `Eagle3DecodingConfig`, `DraftTargetDecodingConfig`, `NGramDecodingConfig`, `MTPDecodingConfig` 같은 설정 객체를 `LLM(..., speculative_config=...)`에 넘깁니다.

```python
from tensorrt_llm.llmapi import Eagle3DecodingConfig

speculative_config = Eagle3DecodingConfig(
    max_draft_len=3,
    speculative_model="yuhuili/EAGLE3-LLaMA3.1-Instruct-8B",
)
llm = LLM("meta-llama/Llama-3.1-8B-Instruct", speculative_config=speculative_config)
```

문서 기준으로 기억할 점은 다음과 같습니다.

- `decoding_type`으로 쓸 수 있는 값은 `MTP`, `Eagle3`, `NGram`(deprecated, `SA` 사용 권장), `Draft_Target`, `PARD`, `DFlash`, `SA`입니다. PyTorch 백엔드는 `Eagle3`만 지원하며 `Eagle`은 하위 호환 별칭이지만 EAGLE v1/v2 체크포인트와는 호환되지 않습니다.
- Draft/Target 방식은 초안 모델과 목표 모델의 토크나이저가 다르면 수락률이 매우 낮아져 오히려 성능이 나빠진다고 문서가 명시합니다.
- `Eagle3DecodingConfig`의 `draft_len_schedule`은 활성 배치 크기에 따라 초안 길이를 바꾸는 개발자용 인터페이스입니다. 문서 예시는 `{4: 4, 8: 2, 32: 1}`이고, 33 이상 배치는 암묵적으로 `draft_len=0`(추론 끔)으로 처리됩니다.
- `max_total_draft_tokens`는 선형 체인이 아닌 트리 초안에서 검증할 전체 초안 토큰 수입니다.

### 5.3 SGLang — `sglang serve` 플래그

SGLang은 엔진 실행 인자로 직접 받습니다. 문서는 "최고의 속도/품질: EAGLE-3(`--speculative-algorithm EAGLE3`), 호환성이 넓은 기본값: EAGLE-2(`--speculative-algorithm EAGLE`)"라고 안내합니다.

```bash
sglang serve \
  --model meta-llama/Meta-Llama-3.1-8B-Instruct \
  --speculative-algorithm EAGLE3 \
  --speculative-draft-model-path jamesliu1/sglang-EAGLE3-Llama-3.1-Instruct-8B \
  --speculative-num-steps 3 \
  --speculative-eagle-topk 4 \
  --speculative-num-draft-tokens 16 \
  --mem-fraction-static 0.7 \
  --cuda-graph-max-bs-decode 8
```

| 플래그 | 의미 | 비고 |
|---|---|---|
| `--speculative-algorithm` | 방식 | `EAGLE`, `EAGLE3`, `NEXTN`, `STANDALONE`, `NGRAM`, `DFLASH`, `DSPARK`, `UNO`, `CLOVER` 등 |
| `--speculative-draft-model-path` | 초안 모델 경로 | EAGLE/EAGLE3/STANDALONE에서 보통 필요 |
| `--speculative-num-steps` | 초안 자기회귀 깊이 | 늘리면 추측 범위가 늘지만 연쇄 거절 위험도 커짐 |
| `--speculative-eagle-topk` | 스텝당 분기 수 | 키우면 후보 다양성↑, 메모리·연산↑ |
| `--speculative-num-draft-tokens` | 병렬 검증 최대 토큰 수 | 트리 검증 용량. 키우면 GPU 메모리 사용↑ |
| `--speculative-accept-threshold-single` / `-acc` | 누적 수락 임계값 | 기본값 1.0(표준 검증). 낮추면 더 공격적으로 수락 |

SGLang 문서는 위 세 값(`num-steps`, `eagle-topk`, `num-draft-tokens`)을 모두 비워 두면 자동 튜닝을 쓰고, 명시하려면 셋을 함께 정하라고 안내합니다. 또 OOM이 날 때는 예를 들어 `5/8/64`에서 `3/1/4`로 줄이라는 식의 가이드를 제공하며, 이 세 값이 초안 트리가 쓰는 메모리를 직접 좌우한다고 설명합니다. EAGLE/EAGLE3에 `topk=1`을 쓰는 경우에는 수락 길이 변화에 맞춰 `num_steps`를 런타임에 조정하는 Adaptive Speculative Decoding(`--speculative-adaptive`)도 지원합니다.

### 5.4 엔진별 정리

| 엔진 | 설정 진입점 | 주요 방식 이름 | 메모 |
|---|---|---|---|
| vLLM | `--speculative-config '{JSON}'` 또는 Python `speculative_config={...}` | `draft_model`, `ngram`, `suffix`, `eagle3`, `mtp`, `dflash` 등 | 중간~낮은 QPS 메모리 병목 워크로드용으로 문서화 |
| TensorRT-LLM | `--config` YAML의 `speculative_config` 또는 Python 설정 객체 | `Eagle3`, `MTP`, `NGram`(deprecated), `SA`, `Draft_Target`, `PARD`, `DFlash` | 낮은 배치 크기 가속용. PyTorch 백엔드는 `Eagle3`만 |
| SGLang | `sglang serve --speculative-algorithm ...` | `EAGLE`, `EAGLE3`, `NEXTN`, `STANDALONE`, `NGRAM`, `DFLASH` 등 | 트리 검증 파라미터 3종과 적응형 모드 지원 |

---

## 6. 함정: 배치가 커지면 왜 오히려 느려지는가

### 6.1 산술 강도의 변화와 손익분기점

앞의 3.2절 계산식은 "목표 모델의 검증이 초안 γ개를 얹어도 한 스텝과 같은 시간에 끝난다"는 전제를 깔고 있습니다. 이 전제는 **메모리 대역폭 병목 구간에서만** 참에 가깝습니다. 배치가 커져 디코딩이 연산 병목으로 넘어가면, 검증할 위치를 1개에서 γ+1개로 늘리는 일은 곧 연산량을 γ+1배로 늘리는 일이 됩니다. 거절된 초안 위치까지 계산에 포함되므로, 초안 품질이 낮을수록 그 낭비는 더 커집니다.

엔진 문서들이 하나같이 낮은 배치를 강조하는 이유가 여기 있습니다.

- vLLM 문서: "중간~낮은 QPS의 메모리 병목 워크로드에서 토큰 간 지연을 줄인다"
- TensorRT-LLM 문서: "낮은 배치 크기에서의 LLM 추론 가속 기법"
- SGLang Adaptive 문서: "높은 배치에서는 버려진 초안 스텝의 비용이 배치 안 모든 시퀀스에 곱해지므로, 최적 스텝 수가 낮은 배치보다 작은 경우가 많다"
- TensorRT-LLM `draft_len_schedule` 예시: 배치 1~4는 초안 4개, 5~8은 2개, 9~32는 1개, 33 이상은 초안 0개(추론 끔)

실무에서는 배치 크기(또는 초당 요청 수)가 커질수록 γ를 줄이거나 추론을 끄는 정책을 두는 것이 안전합니다. 반대로 말해, 높은 QPS에서 처리량(throughput)이 목표라면 Speculative Decoding은 총연산을 늘리는 거래이므로 신중해야 합니다. 이득은 주로 **지연 시간(latency)** 쪽에서 나옵니다.

### 6.2 Acceptance Rate와 Draft 모델 선택

수락률 α가 초안 비용 c를 넘지 못하면 어떤 γ도 손해라는 조건(α > c)을 다시 봅시다. Draft 모델을 고를 때 흔히 하는 실수가 "정확도를 위해 초안 모델을 너무 크게 잡는 것"과 "너무 작게 잡는 것" 양쪽입니다.

- **너무 크면**: α는 올라가지만 c가 커져 `γc + 1`이 이득을 잡아먹습니다. EAGLE 논문이 든 예가 13B에 7B 초안으로, 오히려 일반 디코딩보다 느려집니다.
- **너무 작으면**: c는 작지만 α가 낮아 기대 토큰 수가 `1/(1-α)`에서 막힙니다.
- **토크나이저 불일치**: TensorRT-LLM 문서가 명시하듯 토크나이저가 다른 초안 모델은 수락률이 극단적으로 낮아져 성능이 역주행합니다.
- **도메인 불일치**: 범용 대화로 학습된 초안 모델은 코드·의료·법률 같은 특화 도메인에서 수락률이 떨어질 수 있습니다. EAGLE 초안은 도메인 데이터로 초안 레이어만 학습해 올릴 수 있다는 점이 장점입니다.
- **EAGLE 계열처럼 목표 모델의 특징을 재사용하는 방식**은 초안 정확도가 높아(논문 기준 EAGLE 약 0.8, Medusa 약 0.6) 같은 비용으로 더 높은 α를 노릴 수 있습니다.

어떤 조합이 좋은지는 도메인·모델·샘플링 설정(온도, top-p)·배치 크기에 따라 달라지므로, 수락 길이(acceptance length, 검증 1회당 평균 수락 토큰 수)와 위치별 수락률을 직접 재고 γ를 정하는 것이 원칙입니다.

### 6.3 KV Cache와 메모리 오버헤드

Speculative Decoding은 "모델 하나"였던 메모리 계산을 바꿉니다.

- **초안 모델의 KV Cache**: 초안 모델도 자기회귀 생성을 하므로 요청별 KV Cache가 필요합니다. EAGLE 계열은 초안이 단일 레이어라 목표 모델(수십 레이어)에 비하면 작지만, Draft Model 방식은 작은 모델 전체의 KV Cache가 추가됩니다. EAGLE 초안의 가중치는 목표 모델의 임베딩·LM Head를 재사용하지만 KV Cache까지 공짜는 아닙니다.
- **검증 토큰만큼 늘어나는 작업 공간**: 한 스텝에서 목표 모델이 검증하는 위치가 1개에서 γ+1개(트리면 `num_draft_tokens`개)로 늘어나므로, 어텐션 마스크·활성화·KV Cache 예약 공간이 그만큼 커집니다. SGLang 문서가 `num_steps`, `eagle_topk`, `num_draft_tokens`가 초안 트리 메모리를 직접 좌우한다고 말하고, OOM 시 이 셋을 줄이라고 안내하는 이유입니다.
- **배치당 토큰 수 증가**: vLLM Ascend 문서는 EAGLE과 `num_speculative_tokens=K`일 때 CUDA 그래프 캡처 크기를 `n * (K + 1)` 형태로 잡아야 한다고 안내합니다. 그래프·버퍼가 배치 크기 × (K+1)만큼 커질 수 있다는 뜻입니다.
- **초안 모델 텐서 병렬**: vLLM 문서는 EAGLE 계열 초안을 텐서 병렬 없이(1) 실행하라고 안내합니다. 목표 모델을 멀티 GPU로 나눠도 초안은 한 GPU에 올라가므로, 그 GPU의 메모리 여유를 따로 계산해야 합니다.

### 6.4 무손실 보장이 깨지는 설정

"Speculative Decoding은 출력이 같다"는 말은 **표준 거절 샘플링 + 잔차 재샘플링**을 쓸 때만 참입니다. 다음 설정은 의도적으로 분포 보존을 포기하거나 완화합니다.

- Medusa의 typical acceptance: 품질을 비슷하게 유지하면서 수락률을 높이는 방식이지만 분포 보존을 보장하지 않습니다.
- SGLang의 `--speculative-accept-threshold-single`, `--speculative-accept-threshold-acc`: 기본값 1.0에서 벗어나 낮추면 더 공격적으로 수락합니다. 기본값 그대로면 표준 검증입니다.
- vLLM의 `rejection_sample_method`: 기본 `standard`가 표준이고, `fly`는 문서에 손실 있는(lossy) 검증으로 명시되어 있습니다.
- 초안을 greedy로 뽑고 확률비가 아닌 "일치 여부"로만 수락하는 설정(`draft_sample_method: greedy`의 동작)은 greedy 요청에는 정확하지만, 무작위 샘플링 요청에서 분포를 엄밀히 보존하는지 문서 기준으로 확인하고 써야 합니다.

품질 보존이 계약 조건에 걸린 서비스라면 이 옵션들을 기본값에서 바꾸지 않는 것이 안전합니다.

### 6.5 무엇을 측정해야 하는가

논문 수치를 그대로 믿고 γ를 정하지 말고, 내 워크로드에서 다음을 측정합니다.

- **수락 길이(acceptance length)**: 검증 1회당 평균 수락 토큰 수. 작으면 γ를 줄이거나 초안 모델을 바꿉니다.
- **위치별 수락률**: 뒤쪽 위치의 수락률이 급락하면 γ가 과합니다.
- **토큰 간 지연 시간(ITL)과 처리량(토큰/초)**: 배치 크기별로 함께 봅니다. 배치가 커질수록 이득이 줄고 역전되는 구간을 찾아 끄는 기준을 정합니다.
- **거절 낭비율**: 검증했지만 버려진 초안 위치의 비율. 연산 병목 구간에서 이 값이 비용으로 직결됩니다.
- vLLM은 요청별 수락 메트릭 문서(`acceptance_metrics`)와 벤치마크 CLI를 제공하므로, 배포 전 같은 하드웨어·같은 프롬프트 세트로 켜고 끈 비교를 하는 것이 가장 확실합니다.

---

## 7. 운영 체크리스트

- **워크로드 확인**: 지연 시간이 중요한 중간~낮은 QPS의 메모리 병목 구간인가. 높은 QPS 처리량이 목표라면 기대 효과가 작거나 역효과일 수 있습니다.
- **초안 모델 선택**: 목표 모델과 토크나이저가 같은가, 도메인이 맞는가, 초안 비용 c가 수락률 α보다 충분히 작은가. EAGLE-3 초안 가중치가 있으면 그것부터 검토합니다.
- **손실 보장 확인**: `standard` 거절 샘플링에서 설정을 바꾸지 않았는가. accept threshold, typical acceptance, lossy 검증 옵션을 실수로 켜지 않았는가.
- **배치와 γ 정책**: 배치가 커지면 γ를 줄이거나 끄는가. TensorRT-LLM의 `draft_len_schedule`이나 SGLang의 adaptive 모드처럼 런타임 자동 조정을 쓰는가.
- **메모리 계산**: 초안 모델 가중치+KV Cache, 검증 토큰만큼 커지는 활성화·KV 예약, CUDA 그래프 크기(배치 × (K+1))를 합산했는가. OOM이 나면 `num_steps`, `topk`, `num_draft_tokens`부터 줄입니다.
- **측정**: 수락 길이, 위치별 수락률, ITL, 처리량을 배치별로 측정하고, 켜기 전후 A/B 비교를 남깁니다. 논문 수치를 설정값으로 곧바로 옮기지 않습니다.
- **버전 문서 재확인**: 엔진별 옵션 이름과 지원 방식이 최근 버전에서 자주 바뀝니다. 예: TensorRT-LLM은 `NGram` deprecated·2027년 1월 제거 예정, PyTorch 백엔드는 `Eagle3`만 지원.

---

## 8. 마무리: 추측은 공짜가 아니라 거래다

Speculative Decoding은 "작은 모델이 여러 토큰을 먼저 찍고, 큰 모델이 한 번에 검증한다"는 단순한 아이디어입니다. 그 아이디어를 정확하게 만드는 것은 수락 확률 `min(1, p/q)`와 거절 시 잔차 분포 `norm(max(0, p - q))` 재샘플링이고, 이 두 줄 덕분에 출력 분포를 바꾸지 않으면서 목표 모델 호출 횟수를 `(1 - α^(γ+1)) / (1 - α)`배 줄일 수 있습니다.

그러나 이득은 저절로 오지 않습니다. 메모리 대역폭 병목 구간에서만, α > c일 때만, 배치가 작을 때만 이득이 납니다. 초안 모델이 너무 크면 비용이 이득을 먹고, 배치가 커지면 검증 연산이 낭비로 돌아오며, KV Cache와 검증 작업 공간은 조용히 메모리를 더 씁니다. 그래서 실무의 승부는 "기법을 아는가"가 아니라 "내 워크로드에서 α와 c를 재고, 배치에 따라 γ를 조절할 수 있는가"에 있습니다. EAGLE-3 초안과 엔진의 자동 조정 옵션을 기본값으로 두고 수락 길이와 지연 시간을 측정하는 것부터 시작하면 됩니다.

### 참고 문서

- Leviathan, Kalman, Matias, Fast Inference from Transformers via Speculative Decoding, ICML 2023: `https://arxiv.org/abs/2211.17192`
- Chen et al., Accelerating Large Language Model Decoding with Speculative Sampling (DeepMind, 2023): `https://arxiv.org/abs/2302.01318`
- Cai et al., Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads (2024): `https://arxiv.org/abs/2401.10774`
- Li et al., EAGLE: Speculative Sampling Requires Rethinking Feature Uncertainty (2024): `https://arxiv.org/abs/2401.15077`
- Li et al., EAGLE-2: Faster Inference of Language Models with Dynamic Draft Trees (2024): `https://arxiv.org/abs/2406.16858`
- Li et al., EAGLE-3: Scaling up Inference Acceleration of Large Language Models via Training-Time Test (2025): `https://arxiv.org/abs/2503.01840`
- Fu et al., Break the Sequential Dependency of LLM Inference Using Lookahead Decoding (2024): `https://arxiv.org/abs/2402.02057`
- Saxena, Prompt Lookup Decoding: `https://github.com/apoorvumang/prompt-lookup-decoding`
- vLLM Speculative Decoding 문서: `https://github.com/vllm-project/vllm/blob/main/docs/features/speculative_decoding/README.md`
- TensorRT-LLM Speculative Decoding 문서: `https://nvidia.github.io/TensorRT-LLM/features/speculative-decoding.html`
- SGLang Speculative Decoding 문서: `https://docs.sglang.io/docs/advanced_features/speculative_decoding`
