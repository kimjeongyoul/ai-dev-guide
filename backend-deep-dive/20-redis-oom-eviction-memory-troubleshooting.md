# [백엔드 심화] Redis OOM command not allowed 해결: maxmemory-policy, bigkeys, TTL 설계와 메모리 단편화 점검

트래픽이 늘어난 어느 날부터 Redis에 쓰기 명령이 `OOM command not allowed when used memory > 'maxmemory'` 오류로 거부되기 시작합니다. `maxmemory`를 넉넉하게 잡았다고 생각했는데도, 어떤 날은 eviction이 전혀 일어나지 않고, 어떤 날은 `used_memory`가 한도보다 낮아 보이는데 같은 오류가 납니다. 이 오류는 Redis를 쓰는 거의 모든 서비스가 한 번은 만나는 장애이고, 원인은 정책 설정 하나, TTL 하나, 지표 하나로 좁혀집니다.

본 아티클에서는 Redis가 `maxmemory`를 언제 어떻게 판정하는지부터 시작해, `maxmemory-policy` 10종의 동작과 근사 eviction 알고리즘, `bigkeys`·`MEMORY USAGE`·`MEMORY STATS`로 큰 키와 새는 메모리를 찾는 법, TTL이 실제로 메모리를 회수하는 시점과 지터 설계, `mem_fragmentation_ratio`와 `activedefrag`로 대표되는 메모리 단편화 점검, 그리고 장애 상황에서 그대로 따라 할 수 있는 진단 런북까지 분석합니다. 이 글의 기본값과 동작은 2027-01-02 기준 공식 문서와 Redis 8.12.2(2026-12-08 공개) 소스 코드에서 확인했으며, 직접 부하 실험이나 벤치마크를 돌린 결과는 없습니다. 표에 있는 산수는 소스에 적힌 공식을 그대로 계산한 값이고, 예시 출력은 설명용으로 형식을 맞춘 것입니다.

> 이 글은 기존 글 [캐시 한 줄이 DB 부하를 90% 줄인다: Redis 실전 적용](https://find-marshmello.tistory.com/255)과 백엔드 심화 글 [멱등성 키(Idempotency-Key) API](https://find-marshmello.tistory.com/300), 백엔드 2편 [분산 락(Distributed Lock)과 Redis Redlock](https://find-marshmello.tistory.com/292) 이후 단계입니다. 그 글들이 Redis를 어떻게 쓰는지 다뤘다면, 이 글은 Redis가 메모리 한도에 부딪혔을 때 안에서 무슨 일이 벌어지는지와 그때 어떤 지표를 봐야 하는지를 다룹니다. 컨테이너가 메모리 한도 때문에 죽는 `OOMKilled`(exit code 137)와는 다른 문제이므로, 그쪽은 K8s 심화 글 [파드 OOMKilled와 CrashLoopBackOff](https://find-marshmello.tistory.com/313)를 참고하시면 좋습니다.

---

## 1. OOM command not allowed는 정확히 언제 발생하는가

### 1.1 오류 문자열이 말하는 것

Redis 소스에서 이 오류는 공유 오류 객체 하나로 정의됩니다.

```text
-OOM command not allowed when used memory > 'maxmemory'.
```

문장을 그대로 읽으면 "사용 메모리가 `maxmemory`보다 크면 명령이 허용되지 않는다"입니다. 하지만 정확히는 세 가지 조건이 모두 맞아야 이 오류가 클라이언트에 돌아갑니다.

| 조건 | 내용 |
|---|---|
| 한도 설정 | `maxmemory`가 0보다 커야 합니다. 64비트 빌드의 기본값은 0(무제한)이고, 32비트 빌드는 시작 시 3GB와 `noeviction`을 자동으로 설정하고 경고 로그를 남깁니다 |
| 메모리 초과 | `used_memory`에서 eviction 계산에서 제외되는 버퍼(`mem_not_counted_for_evict`)를 뺀 값이 `maxmemory`를 넘어야 합니다 |
| eviction 실패 | 정책에 따라 키를 지워 한도 아래로 내려가지 못했거나, 정책이 `noeviction`이어야 합니다 |

세 번째 조건이 핵심입니다. `allkeys-lru`처럼 지울 키가 있는 정책이라면 메모리가 넘쳐도 키를 지워서 자리를 만들기 때문에 오류가 나지 않습니다. **오류가 난다는 것은 "Redis가 메모리를 비우려고 했는데 비울 수 있는 키가 없었다"는 뜻이거나 "정책이 지우지 말라고 되어 있다"는 뜻입니다.**

그리고 이 오류는 모든 명령에 나지 않습니다. 명령마다 붙어 있는 `DENYOOM` 플래그가 있는 명령, 즉 데이터를 새로 쓰거나 늘릴 수 있는 명령에만 거부가 걸립니다.

| 구분 | 대표 명령 | OOM 상태에서 동작 |
|---|---|---|
| 쓰기 (거부됨) | `SET`, `SETEX`, `INCR`, `HSET`, `LPUSH`, `SADD`, `ZADD`, `XADD`, `RESTORE`, `BLESS SET` | `-OOM command not allowed ...` 오류 |
| 읽기 (허용) | `GET`, `MGET`, `HGETALL`, `LRANGE`, `TTL`, `INFO`, `SCAN` | 정상 응답 |
| 삭제·만료·설정 (허용) | `DEL`, `UNLINK`, `EXPIRE`, `PEXPIRE`, `CONFIG SET`, `BLESS CLEAR` | 정상 실행 |

이 표는 8.12.2 소스의 명령 정의 파일(`src/commands/*.json`)에서 `command_flags`를 확인한 결과입니다. 운영에서 자주 쓰는 사실이 하나 나옵니다. OOM이 나도 `GET`은 계속 되고, `DEL`·`UNLINK`·`EXPIRE`도 계속 됩니다. 그래서 장애 대응으로 "일단 급한 대로 큰 키를 `UNLINK`하거나 TTL을 걸어라"가 가능한 것입니다. 반대로 `BLESS SET`은 `DENYOOM`이라서 OOM 상태에서는 실행되지 않고, 보호를 푸는 `BLESS CLEAR`는 실행됩니다.

> OOM 오류는 "메모리가 부족하다"가 아니라 "지울 수 있는 키가 없다"는 신호입니다. 무엇을 지울 수 있는지 정하는 정책과, 지울 자격을 주는 TTL을 먼저 봅니다.

### 1.2 검사 시점과 eviction 예산

Redis는 명령을 실행하기 직전에 `performEvictions()`를 호출합니다. 즉 메모리 한도 검사는 명령 단위로 일어나고, 명령이 메모리를 얼마나 더 쓰려는지 미리 계산해서 막는 방식이 아닙니다. 그 결과로 생기는 동작이 두 가지 있습니다.

첫째, 큰 명령 하나는 한도를 크게 넘길 수 있습니다. 공식 문서("Key eviction")도 "큰 집합 교집합을 새 키에 저장하는 것처럼 많은 데이터를 한 번에 추가하는 명령은 한도를 일시적으로 크게 초과할 수 있다"고 설명합니다.

둘째, eviction은 한 번 호출에 무한히 오래 걸리지 않습니다. `performEvictions()`는 `maxmemory-eviction-tenacity` 설정으로 계산한 시간 예산 안에서만 키를 지우고, 예산을 넘기면 작업을 시간 이벤트(`evictionTimeProc`)로 넘겨서 이벤트 루프에서 이어서 지웁니다.

```text
tenacity <= 10    : 50마이크로초 * tenacity
10 < tenacity < 100 : 500마이크로초 * 1.15^(tenacity - 10)
tenacity == 100   : 제한 없음
```

기본값 `maxmemory-eviction-tenacity 10`은 한 번의 검사에서 500마이크로초(0.5ms)를 eviction에 쓰겠다는 뜻입니다. 소스의 반환값은 세 가지입니다.

| 반환값 | 의미 | 명령 처리 |
|---|---|---|
| `EVICT_OK` | 한도 이하이거나 eviction이 필요 없음 | 정상 실행 |
| `EVICT_RUNNING` | 한도 초과이지만 시간 예산을 넘겨 백그라운드 이벤트로 계속 지우는 중 | `DENYOOM` 명령도 실행 허용 |
| `EVICT_FAIL` | 한도 초과이고 지울 수 있는 키가 없음 | `DENYOOM` 명령 거부 (`OOM`) |

중요한 점은 **`EVICT_RUNNING`에서도 쓰기가 허용된다**는 것입니다. "한도를 넘었는데 왜 안 막지?"가 아니라, Redis는 "지우는 중이니 이번 명령은 보내 준다"를 택합니다. 그래서 eviction이 느리게 따라가는 상황에서는 메모리가 한도를 넘은 상태로 명령이 계속 처리되다가, 지울 키가 바닥나면 그때부터 `OOM`이 터집니다.

| tenacity | 한 번의 eviction 시간 한도 | 계산식 |
|---|---|---|
| 0 | 0마이크로초 | 50 * 0 |
| 1 | 50마이크로초 | 50 * 1 |
| 5 | 250마이크로초 | 50 * 5 |
| 10 (기본값) | 500마이크로초 | 50 * 10 |
| 20 | 약 2.02ms | 500 * 1.15^10 |
| 30 | 약 8.18ms | 500 * 1.15^20 |
| 40 | 약 33.1ms | 500 * 1.15^30 |
| 50 | 약 133.9ms | 500 * 1.15^40 |
| 99 | 약 126초 | 500 * 1.15^89 |

tenacity를 올리면 한 번에 더 오래 지우기 때문에 명령 응답이 느려집니다. redis.conf 주석도 "쓰기 트래픽이 유난히 많은 경우에만 올리고, 낮추면 eviction 효과가 떨어지는 대신 지연이 줄어든다"고 안내합니다. 기본값 10은 "지연을 거의 늘리지 않으면서 eviction은 다음 틱에 이어서 한다"는 균형점입니다.

eviction 검사 자체가 건너뛰어지는 경우도 있습니다. 소스의 `isSafeToPerformEvictions()` 기준으로는 다음 상황입니다.

- 긴 명령(스크립트 시간 초과 등)을 처리 중일 때
- 데이터셋을 로딩 중일 때
- 복제본이고 `replica-ignore-maxmemory yes`(기본값)일 때
- 클러스터 슬롯 마이그레이션으로 데이터를 가져오는 클라이언트일 때
- `CLIENT PAUSE`로 eviction 액션이 일시 정지된 동안

### 1.3 maxmemory가 남아 보이는데 OOM이 나는 이유

Redis가 비교하는 값은 `maxmemory`와 `used_memory` 그대로가 아닙니다. **`used_memory`에서 `mem_not_counted_for_evict`를 뺀 값**입니다. 그 항목은 복제 버퍼(백로그 크기를 넘는 부분), 슬롯 마이그레이션 출력 버퍼, AOF 버퍼입니다. 이유는 소스 주석에 명확합니다. 키를 지우면 그 DEL이 복제 버퍼와 AOF 버퍼에 쌓이는데, 이 버퍼까지 한도 계산에 넣으면 "지우면 버퍼가 차서 더 지우고, 또 버퍼가 차서 더 지우는" 되먹임 루프가 생기기 때문입니다.

반대로 `used_memory`에는 데이터 말고도 많은 것이 들어 있습니다.

| 구성 요소 | 관련 INFO 필드 | 설명 |
|---|---|---|
| 데이터셋 | `used_memory_dataset` | 실제 키와 값이 차지하는 메모리 |
| 키스페이스 오버헤드 | `used_memory_overhead` | 해시 테이블, expires 딕셔너리, 클라이언트, 복제 백로그, AOF 버퍼, 스크립트 캐시 등 |
| 시작 메모리 | `used_memory_startup` | Redis 자체가 뜨면서 쓰는 기본 메모리 |
| 클라이언트 버퍼 | `mem_clients_normal`, `mem_clients_slaves` | 응답 대기 버퍼, pub/sub 버퍼 |
| 복제 | `mem_replication_backlog`, `mem_total_replication_buffers` | 백로그와 전체 복제 버퍼 |
| 스크립트·함수 캐시 | `used_memory_scripts`, `used_memory_functions` | EVAL 스크립트 캐시 등 |
| 해시 테이블 리해싱 | `mem_overhead_db_hashtable_rehashing` | 리해싱 중 임시 오버헤드 |

여기서 실무에서 자주 놀라는 지점이 있습니다. 데이터가 적은데 `used_memory`가 높다면, **범인은 데이터가 아니라 클라이언트 버퍼나 복제 백로그, 혹은 지워지지 않고 남은 큰 키**일 수 있습니다. `used_memory_dataset`과 `used_memory_overhead`를 나눠 보면 어느 쪽인지 바로 갈립니다.

또 하나의 함정은 복제본입니다. `replica-ignore-maxmemory yes`가 기본값이라 복제본은 자기 `maxmemory` 설정을 무시합니다. eviction은 마스터가 하고, 마스터가 지운 키의 DEL이 복제본으로 전파됩니다. 복제본은 마스터보다 메모리를 더 쓸 수 있으므로(출력 버퍼, 자료구조 차이), 복제본 호스트는 `maxmemory`보다 여유 있게 잡아야 합니다. 반대로 말하면 "복제본에서만 OOM이 난다"는 상황은 보통 쓰기 가능한 복제본이거나, 마스터의 eviction 전파를 기다리는 동안의 일시적인 것입니다.

`maxmemory`가 호스트 메모리 전체를 가리키는 것은 아니라는 점도 기억해야 합니다. `maxmemory`는 Redis가 자기 할당자로 잡은 메모리에 대한 한도이고, OS 페이지 단위의 RSS나 컨테이너 cgroup 한도와는 다릅니다. 이 차이는 5장의 단편화 얘기와 이어집니다.

### 1.4 최소 재현과 첫 확인 명령

OOM 알림을 받으면 가장 먼저 이 명령들로 현재 상태를 찍습니다.

```text
127.0.0.1:6379> CONFIG GET maxmemory maxmemory-policy maxmemory-samples maxmemory-eviction-tenacity
127.0.0.1:6379> INFO memory
127.0.0.1:6379> INFO stats
127.0.0.1:6379> INFO keyspace
```

`INFO memory`에서 먼저 볼 줄은 다섯 개입니다.

```text
used_memory: 2147483648
used_memory_human: 2.00G
used_memory_rss: 2468134912
maxmemory: 2147483648
maxmemory_policy: noeviction
used_memory_dataset: 1584320132
used_memory_overhead: 562871040
mem_not_counted_for_evict: 401408
allocator_frag_ratio: 1.06
mem_fragmentation_ratio: 1.15
```

- `used_memory`와 `maxmemory`가 같거나 `maxmemory`가 더 큰데 오류가 나면, `mem_not_counted_for_evict`를 뺀 값을 보거나 실제로는 `used_memory`가 `maxmemory`를 살짝 넘은 상태인지 확인합니다.
- `used_memory_dataset`이 `used_memory`의 대부분을 차지하면 데이터가 많은 것이고, `used_memory_overhead`가 크면 클라이언트·복제·해시 테이블을 봐야 합니다.
- `maxmemory_policy`가 `noeviction`이면 정책 때문일 가능성이 가장 큽니다.
- `mem_fragmentation_ratio`는 RSS/used_memory 비율이고, `allocator_frag_ratio`는 할당자 기준의 진짜 외부 단편화입니다. 둘은 의미가 다르고 5장에서 따로 설명합니다.

`INFO stats`에서는 `evicted_keys`, `rejected_calls`가 있는 `commandstats`, `expired_keys`, `expired_stale_perc`, `current_eviction_exceeded_time`을 봅니다.

```text
evicted_keys: 0
expired_keys: 1284311
expired_stale_perc: 0.00
current_eviction_exceeded_time: 8472000
```

`evicted_keys`가 0인데 OOM이 난다면 정책이 `noeviction`이거나 `volatile-*`인데 지울 수 있는(만료가 설정된) 키가 없다는 뜻입니다. 반대로 `evicted_keys`가 계속 늘고 있는데 OOM이 간헐적으로 난다면, eviction이 따라가지 못하는 순간이 있다는 뜻이고 `current_eviction_exceeded_time`과 `evicted_keys` 증가 속도를 함께 보면 됩니다.

---

## 2. maxmemory-policy 10종과 eviction 동작

### 2.1 정책 목록과 선택 기준

`maxmemory-policy`는 Redis 8.12에서 10종입니다. 앞의 다섯은 모든 키를 대상으로 하고, 뒤의 다섯은 만료(TTL)가 설정된 키만 대상으로 합니다.

| 정책 | 지울 대상 | 선택 기준 | 주 용도 |
|---|---|---|---|
| `noeviction` | 없음 | 없음 | 지우면 안 되는 저장소, 캐시가 아닌 데이터 |
| `allkeys-lru` | 모든 키 | 최근에 가장 오래 안 쓴 키 | 일반적인 캐시의 기본값 |
| `allkeys-lfu` | 모든 키 | 사용 빈도가 가장 낮은 키 | 접근 빈도 차이가 큰 캐시 |
| `allkeys-lrm` | 모든 키 | 가장 오래 수정되지 않은 키 (Redis 8.6+) | 읽기는 많지만 갱신은 드문 데이터 |
| `allkeys-random` | 모든 키 | 무작위 | 모든 키를 비슷한 빈도로 접근 |
| `volatile-lru` | TTL 있는 키 | 최근에 가장 오래 안 쓴 키 | 캐시와 영구 키를 한 인스턴스에 섞을 때 |
| `volatile-lfu` | TTL 있는 키 | 사용 빈도가 가장 낮은 키 | 위와 같으나 빈도 기준 |
| `volatile-lrm` | TTL 있는 키 | 가장 오래 수정되지 않은 키 | 위와 같으나 수정 시각 기준 |
| `volatile-random` | TTL 있는 키 | 무작위 | 위와 같으나 단순 무작위 |
| `volatile-ttl` | TTL 있는 키 | 남은 TTL이 가장 짧은 키 | 짧은 TTL을 우선순위로 쓸 때 |

**기본값은 `noeviction`입니다.** 캐시로 Redis를 쓰면서 `maxmemory`를 설정했다면 정책을 명시적으로 바꾸지 않은 한 이 기본값이 남아 있고, 그 상태에서 한도에 닿는 순간부터 쓰기가 거부됩니다. 실제 장애의 상당수가 "maxmemory는 걸었는데 정책을 안 바꿨다"에서 시작합니다.

공식 문서가 제시하는 선택 기준은 이렇습니다. 접근이 파레토 분포(소수 키가 대부분 접근)를 따르는 일반적인 캐시라면 `allkeys-lru`가 무난한 기본값입니다. 읽기는 많지만 최근에 수정되지 않은 데이터를 밀어내고 싶다면 `allkeys-lrm`이 맞습니다. 모든 키를 비슷하게 접근한다면 `allkeys-random`입니다. `volatile-ttl`은 애플리케이션이 "이 키가 먼저 지워져도 좋다"를 TTL로 표현할 수 있을 때만 의미가 있습니다. `volatile-*` 정책은 하나의 인스턴스에 캐시 키와 영구 키를 같이 둘 때 쓰지만, 가능하면 인스턴스를 나누라고 문서는 권합니다. 만료를 설정하는 것 자체가 키당 메모리를 더 쓰기 때문에, 모든 키가 캐시라면 `allkeys-*` 쪽이 메모리 효율도 좋습니다.

### 2.2 LRU, LFU, LRM은 정확한 알고리즘이 아니다

Redis의 LRU, LFU, LRM, `volatile-ttl`은 모두 근사 알고리즘입니다. 정확한 우선순위 큐를 유지하면 키당 메모리와 갱신 비용이 너무 커지기 때문입니다.

**LRU와 LRM**: Redis는 키마다 객체 안의 24비트 공간(`lru` 필드)에 마지막 접근 시각을 줄여서 저장합니다. 기존 LRU는 읽기(`GET`)와 쓰기 모두에서 이 시각을 갱신합니다. LRM(Least Recently Modified, Redis 8.6에 추가)은 쓰기 명령에서만 이 시각을 갱신합니다. 소스의 `lookupKey()`는 정책에 LRM 플래그가 있으면 읽기에서 시각을 갱신하지 않고, 키를 수정하는 경로(`keyModified()`, `updateLRM()`)에서만 시각을 갱신합니다. 그래서 "자주 읽히지만 갱신은 드문" 데이터는 LRM에서 오래된 수정 시각을 유지한 채 eviction 후보가 됩니다.

**LFU**: 같은 24비트를 16비트 마지막 접근 시각(분 단위)과 8비트 로그 카운터로 쪼개 씁니다. 카운터는 0에서 시작하지 않고 5(`LFU_INIT_VAL`)에서 시작해서, 새 키가 몇 번은 접근될 기회를 얻습니다. 접근할 때마다 카운터는 다음 확률로만 1 증가합니다.

```text
P = 1 / (baseval * lfu-log-factor + 1)
baseval = max(counter - 5, 0)
```

`lfu-log-factor` 기본값 10에서 접근 횟수와 카운터의 관계는 redis.conf에 있는 표 그대로입니다.

| lfu-log-factor | 100회 | 1,000회 | 100K회 | 1M회 | 10M회 |
|---|---|---|---|---|---|
| 0 | 104 | 255 | 255 | 255 | 255 |
| 1 | 18 | 49 | 255 | 255 | 255 |
| 10 (기본값) | 10 | 18 | 142 | 255 | 255 |
| 100 | 8 | 11 | 49 | 143 | 255 |

카운터는 영원히 남지 않고, `lfu-decay-time`(기본 1분)마다 1씩 줄어듭니다. 그래서 "예전에 인기 있었지만 지금은 안 쓰는 키"가 다시 후보가 됩니다. `lfu-decay-time 0`은 감소를 끄는 설정입니다. 이 값이 잘못되면(예를 들어 0이나 아주 큰 값) 빈도 기준이 왜곡되므로, LFU를 쓴다면 이 두 값을 먼저 확인합니다.

**샘플링**: LRU, LFU, LRM, `volatile-ttl`은 후보를 고를 때 키를 무작위로 `maxmemory-samples`개(기본 5, 최대 64) 뽑아 그중에서 고르고, 지난번에 고른 후보 풀(16칸)을 이어서 씁니다. 샘플 수가 클수록 정확한 LRU에 가깝지만 CPU를 더 씁니다. 공식 문서는 10이면 실제 LRU에 매우 가깝고 5도 충분히 쓸 만하다고 설명합니다.

| 설정 | 기본값 | 범위 | 영향 |
|---|---|---|---|
| `maxmemory-samples` | 5 | 1~64 | 클수록 정확, CPU 증가 |
| `lfu-log-factor` | 10 | 0~ | 클수록 카운터가 천천히 증가 |
| `lfu-decay-time` | 1 | 분 | 카운터 감소 주기, 0은 감소 안 함 |
| `maxmemory-eviction-tenacity` | 10 | 0~100 | 한 번의 eviction 시간 예산 |

정책에 따른 부가 명령 하나를 기억해 두면 좋습니다. LFU 정책일 때만 `OBJECT FREQ`가 동작하고(아니면 "An LFU maxmemory policy is not selected" 오류), 반대로 LFU 정책에서는 `OBJECT IDLETIME`이 오류를 냅니다("An LFU maxmemory policy is selected, idle time not tracked"). 정책을 런타임에 바꾸면 LRU와 LFU가 쓰는 24비트의 해석이 달라지므로, 소스 오류 메시지도 "LRU와 LFU 데이터가 적응하는 데 시간이 걸린다"고 안내합니다.
### 2.3 volatile 정책의 함정: 지울 키가 없으면 noeviction과 같다

`volatile-*` 정책은 만료가 설정된 키만 지웁니다. 그런데 만료가 설정된 키가 하나도 없으면 어떻게 될까요. 공식 문서가 한 줄로 답합니다. "volatile 계열 정책은 만료가 설정된 키가 없으면 noeviction처럼 동작합니다."

현실에서 더 흔한 모양은 "만료 키가 하나도 없음"이 아니라 "만료 키는 있는데 전체의 극히 일부"인 경우입니다. 예를 들어 세션 키에는 TTL이 있는데, 다른 곳에서 넣은 캐시 키에는 TTL을 안 걸었다고 해 봅시다. `volatile-lru`는 TTL 있는 세션 키만 지우고, 정작 메모리를 차지하는 TTL 없는 캐시 키는 건드리지 않습니다. 그 결과 세션은 다 날아갔는데 메모리는 여전히 한도 위이고, 얼마 지나지 않아 OOM이 납니다. TTL 있는 키가 바닥나면 그다음부터는 noeviction과 똑같이 동작합니다.

> `volatile-*` 정책을 쓰기 전에 `INFO keyspace`의 `expires/keys` 비율부터 확인합니다. 이 비율이 낮으면 volatile 정책은 사실상 `noeviction`과 같습니다.

그래서 `volatile-*`를 쓰는 시스템에서는 다음 두 값을 반드시 함께 봅니다.

```text
127.0.0.1:6379> INFO keyspace
db0:keys=1842104,expires=23088,avg_ttl=1840000,subexpiry=0
```

이 예에서 전체 키 1,842,104개 중 만료가 있는 키는 23,088개(약 1.25%)뿐입니다. 이 상태에서 `volatile-lru`는 1.25%의 키만으로 메모리를 맞춰야 하니, 사실상 정책이 없는 것이나 마찬가지입니다. `expires/keys` 비율이 낮다면 정책을 `allkeys-*`로 바꾸거나, TTL 없는 키들에 TTL을 걸어서 비율을 올려야 합니다. `avg_ttl`이 지나치게 길면(위 예처럼 수십 분) 만료가 거의 안 일어나고 있다는 신호이고, 짧으면 만료 폭주 쪽을 의심합니다.

### 2.4 eviction이 지운 키는 어떻게 복제본에 전파되는가

마스터가 eviction으로 지운 키는 복제본과 AOF에 `DEL`로 전파됩니다. 공식 복제 문서는 "마스터가 키를 만료시키거나 LRU 때문에 evict하면 합성된 DEL 명령을 만들어 모든 복제본에 보낸다"고 설명합니다. 이때 eviction이 한 번에 많은 키를 지우면 그만큼 DEL이 복제 버퍼에 쌓입니다. 앞서 1.3에서 본 대로 복제 버퍼는 `mem_not_counted_for_evict`로 한도 계산에서 빠지지만, 복제본 입장에서는 받아서 처리해야 하는 양입니다. eviction 폭주와 복제 지연이 같이 오는 이유입니다.

지워지는 방식도 설정에 따라 갈립니다.

| 설정 | 기본값 | 설명 |
|---|---|---|
| `lazyfree-lazy-eviction` | no | yes면 eviction도 백그라운드 스레드(`UNLINK`처럼)로 해제 |
| `lazyfree-lazy-expire` | no | yes면 만료 삭제도 백그라운드로 해제 |
| `lazyfree-lazy-server-del` | no | `RENAME`처럼 기존 값을 덮어써 지우는 내부 삭제도 백그라운드로 |
| `lazyfree-lazy-user-del` | no | yes면 `DEL`이 `UNLINK`처럼 동작 |
| `lazyfree-lazy-user-flush` | no | `FLUSHDB`·`FLUSHALL` 기본 동작을 비동기로 |

**기본값은 모두 no, 즉 eviction과 만료 삭제가 기본적으로 동기(blocking)입니다.** 작은 값이면 문제가 없지만, 원소 수백만 개짜리 해시나 리스트가 eviction 혹은 만료로 지워지는 순간 Redis는 그 크기를 해제하는 동안 메인 스레드를 잡고 멈춥니다. 이것이 "메모리 한도에 닿는 순간 응답이 튄다"는 전형적인 패턴입니다. 큰 값을 가진 키가 있다면 `lazyfree-lazy-eviction yes`와 `lazyfree-lazy-expire yes`를 검토할 가치가 있습니다. 단, 비동기 해제 중에는 해제된 메모리가 바로 `used_memory`에서 빠지지 않을 수 있고, `lazyfree_pending_objects`에 대기 수가 잡힙니다.

### 2.5 키 보호와 클라이언트 eviction: BLESS와 maxmemory-clients

Redis 8.12에는 "이 키는 evict하지 마라"를 키 단위로 표시하는 `BLESS` 명령이 추가됐습니다.

```text
127.0.0.1:6379> SET session:42 "some value"
OK
127.0.0.1:6379> BLESS SET session:42 NO-EVICT
(integer) 1
127.0.0.1:6379> BLESS GET session:42
1) "NO-EVICT"
127.0.0.1:6379> BLESS SCAN 0 NO-EVICT COUNT 100
1) "0"
2) 1) "session:42"
```

`NO-EVICT`가 현재 유일한 보호 플래그이고, **보호된 키는 어떤 `maxmemory-policy`에서도 eviction 후보로 선택되지 않습니다.** 문서에 따르면 보호 키가 너무 많아 eviction만으로 `maxmemory`를 맞출 수 없게 되면, Redis는 일정 부분 초과를 허용합니다. 쓰기는 `used_memory`가 `maxmemory`의 1.25배를 넘기 전까지 계속 성공하고, 그 선을 넘으면 그때부터 보통의 OOM 오류를 냅니다. 이 허용치는 모든 정책에 똑같이 적용됩니다.

BLESS에는 알아 둘 제약이 있습니다.

- 키가 이미 존재해야 합니다. 없으면 "ERR no such key"입니다.
- 같은 키에 다시 `BLESS SET`을 하면 1이 아니라 0을 반환합니다(멱등).
- `DUMP` 결과에 플래그가 들어가지 않고 `RESTORE`도 플래그를 복원하지 않습니다. 다만 `RESTORE ... REPLACE`의 대상 키가 이미 보호 상태라면 기존 보호는 유지됩니다.
- 플래그는 재시작을 넘어 유지되고 일반 쓰기처럼 복제됩니다.
- `BLESS SET` 자체가 OOM 상태에서는 거부될 수 있습니다(`DENYOOM`). 보호를 푸는 `BLESS CLEAR`는 OOM이어도 실행됩니다.
- `INFO stats`의 `blessed_keys`와 `MEMORY STATS`의 `db0.overhead.hashtable.blessed`로 보호 키 수와 추적 오버헤드를 확인할 수 있습니다.

다른 축의 보호도 있습니다. `maxmemory-clients`(기본 0, 비활성)는 모든 클라이언트 연결이 쓰는 메모리에 별도 상한을 두고, 넘으면 메모리를 많이 쓰는 연결부터 끊어서 메모리를 회수합니다. pub/sub으로 쏟아지는 메시지나 느린 소비자가 만드는 출력 버퍼가 Redis 전체 메모리를 먹는 것을 막는 장치입니다. 이와 별개로 `CLIENT NO-EVICT on`을 실행한 연결은 클라이언트 eviction 대상에서 제외됩니다(Redis 7.0+). `maxmemory-clients`는 퍼센트(`5%` 등)나 절대값(`1g`)으로 설정하며, `INFO stats`의 `evicted_clients`로 끊긴 연결 수를 확인합니다.

### 2.6 정책을 바꿀 때의 확인 순서

정책과 한도는 `CONFIG SET`으로 런타임에 바꿀 수 있습니다.

```text
127.0.0.1:6379> CONFIG SET maxmemory-policy allkeys-lru
OK
127.0.0.1:6379> CONFIG SET maxmemory 6gb
OK
```

`maxmemory`를 현재 사용량보다 작게 낮추면 Redis는 경고 로그를 남깁니다("WARNING: the new maxmemory value set via CONFIG SET ... is smaller than the current memory usage ... This will result in key eviction and/or the inability to accept new write commands depending on the maxmemory-policy"). 그 순간부터 eviction이 몰아서 일어나고, 시간 예산(기본 0.5ms)을 넘긴 부분은 이벤트 루프에서 이어집니다.

**정책을 바꿨다면 최소한 아래 세 가지를 확인해야 "바꿨다"가 끝납니다.**

- `INFO stats`의 `evicted_keys`가 실제로 증가하는가. 늘지 않는다면 지울 대상이 없다는 뜻입니다(volatile 정책과 TTL 없는 키 조합).
- `INFO stats`의 `keyspace_hits`/`keyspace_misses` 비율이 급격히 무너지지 않는가. eviction이 의도한 키를 지우는지 확인하는 지표입니다.
- `INFO commandstats`에서 `SET`·`HSET` 등 쓰기 명령의 `rejected_calls`가 0으로 돌아왔는가. OOM으로 거부된 횟수가 이 카운터에 쌓입니다.

정책 선택의 정답은 하나가 아니므로, 정책을 바꿔 가며 `evicted_keys`와 히트율을 보면서 맞추는 것이 정석입니다.

---

## 3. 어디에 메모리가 들어 있는가: bigkeys와 MEMORY 명령

### 3.1 INFO memory에서 먼저 읽는 필드

`INFO memory`에는 60개 가까운 필드가 있습니다. 전부 외울 필요는 없고, 판단에 쓰는 필드만 구분해서 봅니다.

| 필드 | 의미 | 읽는 법 |
|---|---|---|
| `used_memory` | 할당자가 Redis를 위해 잡은 총 바이트. `maxmemory`와 비교되는 값 | 한도 대비 위치 |
| `used_memory_human` | 위 값의 사람이 읽는 표기 | 대시보드 표시용 |
| `used_memory_rss` | OS가 본 프로세스의 상주 메모리(RSS) | 컨테이너 한도와 비교 |
| `used_memory_peak` | 최고 사용 메모리 | 피크가 현재보다 훨씬 크면 RSS가 안 내려가는 이유 |
| `used_memory_peak_perc` | 사용 메모리가 피크 대비 몇 퍼센트인지 | 낮으면 "피크 후 빈 껍데기" 가능성 |
| `used_memory_overhead` | 데이터가 아닌 모든 오버헤드 합계 | 크면 클라이언트·복제·해시 테이블 의심 |
| `used_memory_dataset` | `used_memory`에서 오버헤드를 뺀 데이터 크기 | 실제 데이터 크기 |
| `used_memory_dataset_perc` | 시작 메모리를 뺀 순증가분 대비 데이터 비율 | 데이터가 새는지 |
| `maxmemory` | 설정된 한도 | 0이면 무제한 |
| `maxmemory_policy` | 적용 중인 정책 문자열 | noeviction 여부 |
| `mem_not_counted_for_evict` | AOF·복제 버퍼 등 한도 계산에서 빠지는 메모리 | 한도와 used가 엇갈릴 때 |
| `mem_clients_normal` | 일반 클라이언트 버퍼 | 느린 소비자, 큰 파이프라인 |
| `mem_replication_backlog` | 복제 백로그 | 복제본 연결 여부와 `repl-backlog-size` |
| `mem_aof_buffer` | AOF 버퍼 | AOF fsync 지연 |
| `allocator_allocated` | 할당자가 잡은 바이트(내부 단편화 포함) | 보통 `used_memory`와 비슷 |
| `allocator_active` | 할당자 활성 페이지(외부 단편화 포함) | 단편화 판정의 분자 |
| `allocator_resident` | 할당자가 상주 중인 바이트 | OS에 돌려줄 수 있는 페이지 포함 |
| `allocator_muzzy` | 해제됐지만 OS에 완전히 반납되지 않은 페이지 | 7.x부터 보이는 지표 |
| `allocator_frag_ratio` | `allocator_active / allocator_allocated` | 진짜 외부 단편화 |
| `allocator_rss_ratio` | `allocator_resident / allocator_active` | 곧 OS에 반납될 수 있는 페이지 비율 |
| `rss_overhead_ratio` | `used_memory_rss / allocator_resident` | 할당자 밖 오버헤드(코드, 스택 등) |
| `mem_fragmentation_ratio` | `used_memory_rss / used_memory` | 단편화만의 비율이 아님(5장 참고) |
| `mem_fragmentation_bytes` | RSS와 used_memory의 차이(바이트) | 10MB 미만이면 비율이 커도 무시 |
| `active_defrag_running` | activedefrag가 돌고 있으면 목표 CPU 퍼센트 | 0이면 안 도는 중 |
| `lazyfree_pending_objects` | 비동기 해제 대기 중인 객체 수 | 0이 아니면 해제 지연 중 |
| `lazyfreed_objects` | 지금까지 비동기로 해제한 객체 수 | 누적 지표 |

표의 두 줄만 기억해도 절반은 해결됩니다. `used_memory_dataset`이 작은데 `used_memory`가 크면 데이터가 아니라 오버헤드(클라이언트, 복제, 해시 테이블)이고, `allocator_frag_ratio`가 아니라 `mem_fragmentation_ratio`만 보고 "단편화가 심하다"고 판단하면 오진입니다.

### 3.2 redis-cli --bigkeys, --memkeys, --keystats, --hotkeys

큰 키를 찾는 가장 흔한 도구는 `redis-cli`의 내장 모드입니다.

```bash
redis-cli -h 10.0.1.20 -p 6379 --bigkeys
redis-cli -h 10.0.1.20 -p 6379 --memkeys --memkeys-samples 5
redis-cli -h 10.0.1.20 -p 6379 --keystats
redis-cli -h 10.0.1.20 -p 6379 --hotkeys
```

| 옵션 | 무엇을 재는가 | 대상 정책 | 비고 |
|---|---|---|---|
| `--bigkeys` | 타입별 원소 수 또는 문자열 길이(`STRLEN`, `HLEN`, `LLEN`, `SCARD`, `ZCARD`, `XLEN`) | 아무거나 | 가장 큰 키와 타입별 요약 출력 |
| `--memkeys` | 키마다 `MEMORY USAGE` 바이트 | 아무거나 | `--memkeys-samples n`으로 중첩 샘플 수 지정 |
| `--keystats` | 원소 수와 메모리 크기를 함께 | 아무거나 | Redis 8.12에서 추가된 옵션. `--keystats-samples n` |
| `--hotkeys` | `OBJECT FREQ` 빈도 | LFU 정책일 때만 | LFU가 아니면 오류 안내 |

`--bigkeys`의 출력은 이런 모양입니다.

```text
-------- summary -------

Sampled 1842104 keys in the keyspace!
Total key length in bytes is 48211934 (avg len 26.17)

Biggest string found "cache:product:detail:8831204" has 184320 bytes
Biggest   list found "queue:orders:pending" has 42118 items
Biggest    set found "sess:active:users" has 210553 members
Biggest   hash found "cart:user:index" has 880311 fields
Biggest   zset found "rank:daily:2027-01-01" has 125000 members

4821100 strings with 392114880 bytes (26.17% of keys, avg size 81.33)
...
```

이 도구들의 공통점은 `SCAN`으로 전체 키를 훑으면서 타입별 명령이나 `MEMORY USAGE`를 파이프라인으로 보낸다는 것입니다. `KEYS *`처럼 한 번에 멈추지는 않지만 공짜가 아닙니다. 운영 중 대형 인스턴스에서 돌리면 초당 상당한 명령을 보내고, 타입별 크기 명령은 `O(N)`인 것도 있어서(리스트 `LLEN`은 O(1)이지만 해시 필드 전체를 세는 명령은 아님) 부하를 만듭니다. 피크 시간대는 피하고, 가능하면 복제본에서 돌립니다. `--count`(기본 10)로 한 번에 읽어 오는 키 수를 조절하고, `--pattern`으로 대상 키를 좁힐 수 있습니다.

주의할 점이 하나 있습니다. **`--bigkeys`의 "원소 수"와 `--memkeys`의 "바이트"는 다를 수 있습니다.** 원소가 100만 개인 해시라도 값이 전부 짧으면 원소 수 기준으로는 거대하지만 바이트는 상대적으로 작을 수 있고, 반대로 원소 100개짜리 해시에 긴 문자열이 들어 있으면 바이트 기준으로는 큰 키입니다. 둘 다 보고 타입에 따라 판단합니다. 8.12의 `--keystats`는 이 두 축을 한 번에 보여 주려고 추가됐습니다.

### 3.3 MEMORY USAGE: 키 하나의 실제 메모리

`MEMORY USAGE key`는 키와 값이 차지하는 바이트를 돌려줍니다. 키가 없으면 nil입니다.

```text
127.0.0.1:6379> MEMORY USAGE cart:user:index
(integer) 109881344
127.0.0.1:6379> MEMORY USAGE cart:user:index SAMPLES 0
(integer) 112003912
127.0.0.1:6379> MEMORY USAGE cart:user:index SAMPLES 20
(integer) 110114720
```

- `SAMPLES`의 기본값은 5입니다. 중첩된 값(해시의 필드, 리스트의 원소 등)을 몇 개 표본으로 추정할지 정합니다.
- `SAMPLES 0`은 표본이 아니라 전부를 세라는 뜻입니다. 가장 정확하지만 그만큼 오래 걸립니다.
- 표본 수가 작으면 오차가 생깁니다. 위 예처럼 같은 키가 109.9MB와 112.0MB로 조금 다르게 나올 수 있습니다.

`MEMORY USAGE`는 키 하나하나에 대해서만 정확합니다. 전체 키를 이 명령으로 다 훑으면 비용이 크므로, 실제로는 `--memkeys`(내부적으로 같은 명령을 파이프라인으로)나 아래의 스캔 조합을 씁니다.

### 3.4 MEMORY STATS: 전체 지형 보기

`MEMORY STATS`는 `INFO memory`보다 세분화된 맵을 돌려줍니다. 8.12에서는 `36 + db 개수`개의 항목을 반환합니다. 주요 항목만 뽑으면 이렇습니다.

```text
127.0.0.1:6379> MEMORY STATS
 1) "peak.allocated"
 2) (integer) 2677385216
 3) "total.allocated"
 4) (integer) 2147483648
 5) "startup.allocated"
 6) (integer) 879392
...
   "db.0"
     "overhead.hashtable.main"  (integer) 102760448
     "overhead.hashtable.expires" (integer) 1310720
     "overhead.hashtable.blessed" (integer) 0
   "overhead.total" (integer) 562871040
   "keys.count" (integer) 1842104
   "keys.bytes-per-key" (integer) 860
   "dataset.bytes" (integer) 1584320132
   "dataset.percentage" (float) 73.65
   "peak.percentage" (float) 80.21
   "allocator.allocated" (integer) 2147483648
   "allocator.active" (integer) 2276335616
   "allocator.resident" (integer) 2468134912
   "allocator-fragmentation.ratio" (float) 1.06
   "allocator-fragmentation.bytes" (integer) 128851968
   "allocator-rss.ratio" (float) 1.08
   "rss-overhead.ratio" (float) 1.02
   "fragmentation" (float) 1.15
   "fragmentation.bytes" (integer) 320651264
```

읽는 순서를 정리하면 이렇습니다.

- `keys.count`와 `keys.bytes-per-key`: 키 하나가 평균 몇 바이트인지. 860바이트면 작은 편이고, 수 KB 이상이면 값이 큰 키가 많다는 뜻입니다.
- `dataset.bytes`와 `dataset.percentage`: 전체 중 데이터 비율. 이 값이 낮고 `overhead.total`이 크면 오버헤드를 쫓아야 합니다.
- `peak.percentage`: 현재가 피크의 몇 퍼센트인지. 50% 아래라면 "한때 많이 썼다가 지금은 비었는데 RSS는 남은" 상태일 수 있습니다.
- `allocator-fragmentation.ratio`와 `fragmentation`: 5장에서 다룹니다.
- `db.0.overhead.hashtable.main`과 `expires`: 키스페이스 해시 테이블과 만료 딕셔너리의 오버헤드. 만료 키가 전체 키에 비해 적은데 `expires` 오버헤드가 크면 TTL이 넓게 퍼져 있다는 뜻입니다.
- `db.0.overhead.hashtable.blessed`: 8.12에서 추가된 보호 키 딕셔너리 오버헤드입니다.

### 3.5 Redis 8.6 이후의 서버 쪽 도구

최근 버전에는 클라이언트 도구 없이 서버에서 직접 분포를 보는 기능이 생겼습니다.

**`key-memory-histograms`(8.6)**: 시작 시 `yes`로 켜면 `INFO keysizes`에 타입별 메모리 히스토그램(`db0_distrib_strings_sizes`, `db0_distrib_hashes_sizes` 등)이 추가됩니다. 기존의 원소 수 히스토그램(`distrib_*_items`)에 실제 메모리 크기 히스토그램을 더하는 것이고, 시작 시점에만 켜는 설정입니다(런타임 변경 무효). "큰 키가 몇 개쯤 있고 어느 구간에 몰려 있는가"를 스캔 없이 보는 용도입니다.

**`HOTKEYS`(8.6)**: 일정 시간 동안 CPU 시간 점유율과 네트워크 바이트 점유율 기준으로 뜨거운 키를 추적합니다.

```text
127.0.0.1:6379> HOTKEYS START METRICS 2 CPU NET COUNT 10
OK
... (트래픽이 흐른 뒤) ...
127.0.0.1:6379> HOTKEYS GET
127.0.0.1:6379> HOTKEYS STOP
127.0.0.1:6379> HOTKEYS RESET
```

한 번에 하나의 추적 세션만 돌릴 수 있고, `HOTKEYS STOP`은 데이터를 남긴 채 멈추고 `HOTKEYS RESET`이 자원을 해제합니다. 클러스터에서는 노드마다 따로 봐야 합니다. `--hotkeys`가 LFU 정책을 전제로 하는 것과 달리 `HOTKEYS`는 정책과 무관하게 동작합니다.

### 3.6 큰 키가 장애를 만드는 경로

큰 키(big key)는 메모리 자체보다 "지우거나 만료시킬 때 생기는 멈춤"이 문제입니다. Redis는 명령을 단일 스레드에서 처리하므로, 원소 수백만 개짜리 객체를 해제하는 동안 다른 모든 요청이 기다립니다.

- 동기 삭제: `DEL`, 만료 삭제(`lazyfree-lazy-expire no`일 때), eviction 삭제(`lazyfree-lazy-eviction no`일 때)는 메인 스레드에서 해제합니다.
- 비동기 삭제: `UNLINK`는 해제를 백그라운드 스레드로 넘깁니다. `FLUSHDB ASYNC`, `FLUSHALL ASYNC`도 같은 방식입니다.
- 큰 키를 읽는 명령 자체(`HGETALL`, `SMEMBERS`, `LRANGE 0 -1`)도 그만큼의 응답 생성과 네트워크 전송을 유발하고, 클라이언트 출력 버퍼를 키웁니다.

그래서 **큰 키를 발견했을 때의 처방은 "`DEL`"이 아니라 "`UNLINK`"**입니다. 그리고 가능하면 애플리케이션에서 큰 컬렉션을 잘게 쪼개는 것(해시를 샤딩하거나, 필드를 나누거나, 키 이름에 파티션을 두는 방식)이 근본 대책입니다.

### 3.7 자료구조 인코딩 임계값

작은 컬렉션은 listpack, 정수 집합은 intset 같은 압축 인코딩으로 저장되어 메모리를 크게 아낍니다. 임계값을 넘는 순간 일반 해시 테이블이나 다른 인코딩으로 바꿔서 메모리 사용량이 갑자기 뛸 수 있습니다. 큰 키를 찾을 때 "왜 이 작은 해시가 이렇게 커졌지"의 답이 여기 있는 경우가 많습니다.

| 설정 | 기본값 | 적용 |
|---|---|---|
| `hash-max-listpack-entries` | 512 | 해시 필드 수 상한 |
| `hash-max-listpack-value` | 64 | 해시 값 길이 상한(바이트) |
| `set-max-intset-entries` | 512 | 정수만 있는 집합의 원소 수 상한 |
| `set-max-listpack-entries` | 128 | 집합 원소 수 상한(7.2+) |
| `set-max-listpack-value` | 64 | 집합 원소 길이 상한(7.2+) |
| `zset-max-listpack-entries` | 128 | 정렬 집합 원소 수 상한 |
| `zset-max-listpack-value` | 64 | 정렬 집합 원소 길이 상한 |
| `list-max-listpack-size` | -2 | 리스트 노드 크기 규칙(음수는 크기 기반) |
| `stream-node-max-bytes` | 4096 | 스트림 노드당 바이트 상한 |
| `stream-node-max-entries` | 100 | 스트림 노드당 엔트리 수 상한 |

**`hash-max-listpack-value`를 넘는 필드 하나가 들어오는 순간 해시 전체가 hashtable 인코딩으로 바뀌고, 이 변환은 되돌아가지 않습니다**(필드를 다시 지워도 유지). `OBJECT ENCODING key`로 현재 인코딩을 확인할 수 있습니다.

```text
127.0.0.1:6379> OBJECT ENCODING cart:user:index
"hashtable"
127.0.0.1:6379> OBJECT ENCODING session:42
"listpack"
```

Redis 8.10에는 필드 구성이 비슷한 해시끼리 템플릿을 공유하는 해시 템플릿 인코딩이 추가됐습니다. `hash-min-template-entries`(기본 0, 비활성)와 `hash-max-template-entries`(기본 0, 상한 없음)로 켜고, `INFO memory`의 `used_memory_hash_templates`로 템플릿이 쓰는 메모리를 봅니다. 기본값이 0이라 명시적으로 켜지 않으면 동작하지 않습니다.

### 3.8 TTL 없는 키와 만료 안 된 키 색출

메모리가 새는 것처럼 보일 때 실제로는 "TTL을 안 건 키"이거나 "만료됐는데 아직 안 지워진 키"인 경우가 많습니다. 다음 두 조각으로 확인합니다.

```bash
# 1) TTL이 없는 키의 비율 (샘플)
redis-cli --scan --count 1000 | head -n 100000 | while read -r k; do
  ttl=$(redis-cli --no-raw TTL "$k")
  [ "$ttl" = "-1" ] && echo "$k"
done | wc -l
```

```bash
# 2) 만료 시각이 이미 지난 키가 남아 있는지 (논리적으로 만료된 키)
redis-cli INFO stats | grep -E "expired_keys|expired_stale_perc|expired_time_cap"
redis-cli INFO keyspace
```

> TTL이 없는 키는 `SET`으로 값을 덮어쓸 때 TTL이 지워진 결과인 경우가 가장 흔합니다. 코드에서 `SET` 호출에 `EX`·`PX`·`KEEPTTL`이 붙었는지부터 확인합니다.

`TTL`은 키가 없으면 -2, 만료가 없으면 -1을 돌려줍니다. 1번 스크립트는 키마다 `redis-cli`를 새로 띄우므로 아주 느립니다. 운영에서는 `redis-cli --scan`을 파이프로 넘겨 `xargs -n 100`으로 묶거나, 애플리케이션 코드에서 `SCAN` + `TTL`을 파이프라인으로 처리하는 편이 낫습니다. `KEYS *`는 절대 쓰지 않습니다. 단일 스레드를 전체 스캔으로 붙잡아 두기 때문입니다.

2번의 `expired_stale_perc`는 "논리적으로는 만료됐는데 아직 메모리에 남아 있는 키의 추정 비율"입니다. 이 값이 0이 아니면 active expire가 밀리고 있다는 뜻이고, 4장에서 자세히 다룹니다.
---

## 4. TTL 설계: 만료가 메모리를 회수하는 시점

### 4.1 만료되는 두 경로: lazy와 active

**TTL이 지났다고 해서 Redis가 즉시 그 키를 메모리에서 지우지는 않습니다.** 만료는 두 경로로 처리됩니다.

**lazy 만료(접근 시)**: 클라이언트가 키를 읽으려 할 때(`lookupKey()`), Redis는 그 키의 만료 시각을 확인하고 이미 지났으면 키를 지우고 없는 것으로 응답합니다. 자주 접근되는 키는 이 경로로 빠르게 정리됩니다. 문제는 아무도 접근하지 않는 키입니다. 이 경로만 있으면 만료된 키가 메모리에 영원히 남습니다.

**active 만료(주기 스캔)**: 그래서 Redis는 별도로 `activeExpireCycle()`을 돌려 만료 시각이 지난 키를 찾아 지웁니다. 이 주기가 4장의 핵심입니다.

| 상수 | 값 | 의미 |
|---|---|---|
| `ACTIVE_EXPIRE_CYCLE_KEYS_PER_LOOP` | 20 | DB마다 한 루프에서 보는 키 수 |
| `ACTIVE_EXPIRE_CYCLE_FAST_DURATION` | 1,000마이크로초 | 빠른 사이클의 1회 시간 한도 |
| `ACTIVE_EXPIRE_CYCLE_SLOW_TIME_PERC` | 25 | 느린 사이클이 쓸 수 있는 CPU 시간 상한(%) |
| `ACTIVE_EXPIRE_CYCLE_ACCEPTABLE_STALE` | 10 | 남은 만료 키 비율이 이 값(%)을 넘으면 추가 작업 |

느린 사이클은 `hz`(기본 10)번 매초 호출되고, 한 번에 `config_cycle_slow_time_perc * 1,000,000 / hz / 100`마이크로초까지 씁니다. 기본값이면 초당 10회, 매번 25,000마이크로초, 즉 CPU 시간의 25%까지 쓸 수 있습니다. 빠른 사이클은 이벤트 루프의 `beforeSleep()`에서 돌며 1ms 한도로 짧게 돕니다. 빠른 사이클은 직전 느린 사이클이 시간 한도에 걸려 끝났거나, 추정 만료 잔존 비율이 기준을 넘을 때만 돕니다.

`active-expire-effort`(기본 1, 범위 1~10)를 올리면 이 값들이 어떻게 바뀌는지 소스 공식으로 계산하면 이렇습니다(`effort = 설정값 - 1`).

| effort | 루프당 키 수 | 빠른 사이클 한도 | 느린 사이클 CPU 상한 | 허용 만료 잔존 |
|---|---|---|---|---|
| 1 (기본값) | 20 | 1,000마이크로초 | 25% | 10% |
| 2 | 25 | 1,250마이크로초 | 27% | 9% |
| 5 | 40 | 2,000마이크로초 | 33% | 6% |
| 10 | 65 | 3,250마이크로초 | 43% | 1% |

effort를 올리면 만료된 키가 메모리에 남는 시간은 줄지만, 그만큼 CPU를 더 쓰고 명령 지연이 늘 수 있습니다. redis.conf 주석도 "메모리, CPU, 지연 사이의 트레이드오프"라고 적고 있습니다.

### 4.2 TTL 명령의 실제 의미

TTL을 설계할 때 자주 틀리는 지점이 "어떤 명령이 TTL을 지우고 어떤 명령이 유지하는가"입니다.

| 명령 | TTL에 미치는 영향 |
|---|---|
| `EXPIRE`, `PEXPIRE`, `EXPIREAT`, `PEXPIREAT` | TTL 설정 |
| `EXPIRE ... NX` | 만료가 없을 때만 설정 |
| `EXPIRE ... XX` | 만료가 이미 있을 때만 설정 |
| `EXPIRE ... GT` / `LT` | 새 만료가 현재보다 크면/작으면 설정. 만료 없는 키는 무한 TTL로 간주 |
| `TTL`, `PTTL` | 남은 시간. 키가 없으면 -2, 만료가 없으면 -1 |
| `PERSIST` | TTL을 지워 영구 키로 |
| `DEL`, `SET`, `GETSET`, 모든 `*STORE` | 키를 지우거나 내용을 덮어쓰므로 TTL도 사라짐 |
| `SET ... KEEPTTL` | 덮어쓰면서 기존 TTL 유지 |
| `INCR`, `LPUSH`, `HSET`, `SADD` 등 | 값을 바꾸지만 키를 대체하지 않으므로 TTL 유지 |
| `RENAME` | TTL이 새 키 이름으로 따라감 |
| `EXPIRE`에 0 이하, `EXPIREAT`에 과거 시각 | 만료가 아니라 즉시 삭제. 키 이벤트도 `expired`가 아니라 `del` |

여기서 **`SET`이 TTL을 지운다는 점**이 실무 사고를 자주 만듭니다. 캐시 키를 갱신하면서 `SET key value`만 쓰면 TTL이 사라지고, 그 키는 영원히 남아 메모리를 차지합니다. 갱신 코드에서 `SET key value EX 3600`이나 `SET key value KEEPTTL`을 쓰지 않고 평범한 `SET`을 쓰고 있다면, 바로 그곳이 TTL 없는 키의 온상입니다.

TTL을 설정할 때는 `EXPIRE`의 조건 옵션(`NX`, `XX`, `GT`, `LT`)도 유용합니다. 예를 들어 "이미 더 긴 TTL이 걸린 키는 줄이지 마라"는 `GT`, "TTL이 없는 키에만 새로 걸어라"는 `NX`입니다.

### 4.3 복제본과 만료

복제본은 스스로 키를 만료시키지 않습니다. 복제 문서의 표현을 그대로 옮기면 이렇습니다.

- 복제본은 키를 만료시키지 않고, 마스터가 만료시키기를 기다립니다. 마스터가 키를 만료시키거나 LRU 때문에 evict하면 합성된 `DEL`을 만들어 모든 복제본에 전파합니다.
- 마스터가 `DEL`을 보내지 못한 사이에 복제본에는 이미 논리적으로 만료된 키가 남아 있을 수 있습니다. 이때 복제본은 자기 논리 시계로 "이 키는 없는 것"으로 읽기 응답을 하되, 일관성을 해치지 않는 범위에서만 그렇게 합니다.
- Lua 스크립트 실행 중에는 키 만료가 일어나지 않습니다. 스크립트가 도는 동안 시간이 멈춘 것처럼 동작합니다.
- 복제본이 마스터로 승격되면 그때부터 스스로 만료를 처리합니다.

이 구조 때문에 "복제본의 `INFO keyspace` 키 수가 마스터보다 많다"는 관찰은 정상일 수 있습니다. 마스터의 DEL이 아직 도착하지 않은 만료 키가 남아 있기 때문입니다. `expired_stale_perc`는 이런 잔존 키의 추정치를 보여 줍니다.

### 4.4 TTL 지터 설계: 같은 초에 만료되지 않게

TTL을 똑같이 주면 만료가 같은 시각에 몰립니다. 캐시를 한꺼번에 채운 뒤 1시간 TTL을 일괄로 걸었다면, 1시간 뒤 같은 초에 수만 키가 만료되고 그 순간 요청이 DB로 몰립니다. 이 현상은 [Cache Stampede 방어 전략](https://find-marshmello.blogspot.com/2026/12/cache-stampede-db.html)에서 다룬 문제와 뿌리가 같습니다. 만료 폭주는 active expire의 CPU 사용과 지연 스파이크로도 이어집니다.

해법은 TTL에 지터를 더하는 것입니다. 기준 TTL의 일정 비율(예: ±10%)만큼 무작위로 흔들어 만료 시각을 흩습니다.

```java
// Spring Boot + StringRedisTemplate 예시
private static final Duration BASE_TTL = Duration.ofHours(1);
private static final double JITTER_RATIO = 0.10;

public void putWithJitter(String key, String value) {
    long baseSeconds = BASE_TTL.toSeconds();
    long jitter = (long) (baseSeconds * JITTER_RATIO *
            (ThreadLocalRandom.current().nextDouble() * 2 - 1));
    Duration ttl = Duration.ofSeconds(baseSeconds + jitter); // 54분 ~ 66분
    redisTemplate.opsForValue().set(key, value, ttl);
}
```

지터를 넣을 때는 두 가지를 같이 정합니다.

- 최소 TTL을 너무 짧게 만들지 않습니다. ±10%면 1시간 기준 54분이 하한입니다. 음수나 0이 될 수 있는 공식이면 지터를 넓히다가 일부 키가 즉시 만료되는 사고가 납니다.
- 만료가 몰리는 대상을 분산합니다. 같은 데이터를 여러 키에 캐시하거나(예: 목록 페이지), 재시작 직후 대량 워밍업을 할 때는 키별로 지터를 따로 뽑아야 효과가 있습니다. 코드에서 TTL을 한 번 계산해 모든 키에 같은 값을 넘기면 지터는 의미가 없습니다.

**지터는 Redis의 기능이 아니라 애플리케이션의 설계입니다.** Redis는 `EXPIRE`에 지터 옵션을 따로 제공하지 않습니다.

### 4.5 만료가 밀리고 있다는 신호

만료가 밀리는 상황은 `INFO stats`에서 잡힙니다.

| 필드 | 의미 | 해석 |
|---|---|---|
| `expired_keys` | 만료로 삭제된 누적 키 수 | 증가하는지만 본다 |
| `expired_keys_active` | 그중 active 사이클이 지운 수 | lazy로 지워진 수와 비교 |
| `expired_stale_perc` | 논리적으로 만료됐는데 남아 있을 추정 비율(%) | 0이 아니면 밀리는 중 |
| `expired_time_cap_reached_count` | active 사이클이 시간 한도에 걸린 횟수 | 0보다 크면 CPU가 부족 |
| `expire_cycle_cpu_milliseconds` | 만료 처리에 쓴 CPU 누적(ms) | 추세를 본다 |
| `expired_subkeys` | 만료된 서브키(해시 필드 만료 등) 수 | 7.4+ 해시 필드 TTL을 쓰면 함께 본다 |

만료가 밀린다는 판단이 서면 순서대로 이렇게 봅니다.

1. TTL이 과도하게 짧은 키가 대량으로 있는지 확인합니다. 1분 TTL로 수십만 키를 만들면 만료가 초당 수천 개씩 발생하는데, active expire와 CPU가 감당하기 어렵습니다.
2. `active-expire-effort`를 1에서 올려 봅니다. 다만 만료 처리가 늘어난 만큼 명령 지연이 커질 수 있어, 지연 지표를 보면서 올립니다.
3. 만료 삭제가 큰 키를 동기로 해제하는 것이 아닌지 봅니다. 큰 키가 만료되어 해제되는 순간 지연이 튄다면 `lazyfree-lazy-expire yes`와 `UNLINK`를 검토합니다.
4. 근본적으로는 만료 폭주가 일어나는 TTL 정책(같은 시각에 몰리는 만료, 극단적으로 짧은 TTL)을 고칩니다.

### 4.6 TTL 없는 키 색출과 일괄 적용

3.8에서 본 대로 TTL이 없는 키를 찾는 데는 `SCAN`을 씁니다. 찾은 키에 TTL을 일괄로 걸 때는 서버를 멈추지 않도록 나눠서 처리합니다. 아래는 대상 패턴을 좁혀 `SCAN`으로 읽고 `TTL`이 -1인 키에만 `EXPIRE`를 거는 예시입니다(운영에서는 먼저 소량으로 시험합니다).

```bash
redis-cli --scan --pattern 'cache:*' --count 500 \
  | while read -r k; do
      ttl=$(redis-cli TTL "$k")
      if [ "$ttl" = "-1" ]; then
        redis-cli EXPIRE "$k" $((3600 + RANDOM % 600)) > /dev/null
      fi
    done
```

키마다 `redis-cli`를 새로 띄우므로 이 방식은 처리량이 낮습니다. 키가 수십만 개라면 `redis-cli --pipe`나 애플리케이션의 파이프라인을 쓰고, 메모리 한도에 닿아 OOM이 나 있는 상태라면 TTL 일괄 적용만으로는 부족합니다. `EXPIRE`는 TTL만 표시할 뿐 메모리를 즉시 회수하지 않기 때문입니다. 급할 때는 큰 키부터 `UNLINK`로 지워서 한도를 확보하고, 그다음에 TTL을 거는 순서가 맞습니다.

또 하나, `SET`으로 이미 TTL이 지워진 키가 있는지 찾는 가장 빠른 방법은 코드 검토입니다. `SET` 호출 중 `EX`/`PX`/`KEEPTTL`이 붙지 않은 것을 grep 해 보면, TTL이 새는 지점이 몇 군데로 줄어듭니다.

---

## 5. 메모리 단편화: fragmentation_ratio를 오해하지 않기

### 5.1 네 가지 비율의 차이

`INFO memory`에는 "단편화를 보여 주는" 비율이 네 개 있습니다. 이름이 비슷하지만 분자와 분모가 다르고, 보는 목적도 다릅니다.

| 지표 | 계산 | 무엇을 보여 주는가 |
|---|---|---|
| `allocator_frag_ratio` | `allocator_active / allocator_allocated` | 할당자 기준의 진짜 외부 단편화. "할당된 메모리 대비 활성 페이지가 얼마나 더 큰가" |
| `allocator_rss_ratio` | `allocator_resident / allocator_active` | 곧 OS에 반납될 수 있는 비활성 페이지 비율 |
| `rss_overhead_ratio` | `used_memory_rss / allocator_resident` | 할당자 밖 오버헤드(코드, 스택, 공유 라이브러리) |
| `mem_fragmentation_ratio` | `used_memory_rss / used_memory` | 전체 RSS 오버헤드. 단편화만이 아님 |

공식 문서가 특히 강조하는 부분이 마지막 줄입니다. `mem_fragmentation_ratio`는 이름 때문에 단편화 비율처럼 보이지만, 실제로는 RSS 전체를 `used_memory`로 나눈 값이라 코드·스택·공유 라이브러리 같은 것까지 포함합니다. 진짜 외부 단편화는 `allocator_frag_ratio`이고, 그 차이인 `allocator_frag_bytes`와 함께 봅니다. `mem_fragmentation_bytes`(RSS와 used의 차이)가 몇 MB 수준으로 작다면 비율이 1.5를 넘어도 문제가 아닙니다.

예를 하나 들어 계산해 봅시다.

```text
used_memory                   = 2,147,483,648
used_memory_rss               = 2,468,134,912
allocator_allocated           = 2,147,483,648
allocator_active              = 2,276,335,616
allocator_resident            = 2,468,134,912

mem_fragmentation_ratio = 2,468,134,912 / 2,147,483,648 = 1.15
allocator_frag_ratio    = 2,276,335,616 / 2,147,483,648 = 1.06
allocator_rss_ratio     = 2,468,134,912 / 2,276,335,616 = 1.08
mem_fragmentation_bytes = 320,651,264 (약 306MB)
```

RSS가 used보다 15% 크지만, 할당자 기준 단편화는 6%이고, 나머지는 아직 OS에 반납되지 않은 페이지(allocator_rss 8%)와 할당자 밖 오버헤드입니다. 이런 상태라면 "단편화가 심각하다"보다는 "여유 페이지가 아직 반납되지 않았다"로 읽는 것이 맞습니다.

> `mem_fragmentation_ratio`는 단편화 비율이 아닙니다. 진짜 외부 단편화는 `allocator_frag_ratio`이고, 두 지표 모두 바이트 차이가 10MB를 넘지 않으면 문제로 보지 않습니다.

### 5.2 왜 RSS는 내려가지 않는가

메모리 최적화 문서의 설명은 단순합니다. Redis는 키를 지울 때 할당자에게 메모리를 돌려주지만, 할당자가 그 메모리를 항상 OS에 돌려주지는 않습니다. 예를 들어 5GB를 채웠다가 2GB를 지우면, 키들이 같은 페이지에 섞여 있었기 때문에 RSS는 여전히 5GB 근처이고 `used_memory`만 3GB로 줄어듭니다. 그 상태에서 다시 2GB를 채우면 RSS는 그대로 유지되고 늘지 않습니다. 할당자가 비워 둔 2GB를 재사용하기 때문입니다.

그래서 "피크가 현재보다 훨씬 큰" 인스턴스는 단편화 비율이 높게 나오는데, 이는 누수가 아니라 정상적인 할당자 동작입니다. `MEMORY DOCTOR`도 "과거에 현재 사용량의 150%를 넘게 썼다면 할당자가 피크 이후 메모리를 반납하지 못해 단편화 비율이 크게 보이지만, 이는 대개 해롭지 않다"고 안내합니다. 이런 경우 `MEMORY PURGE`를 시도해 보거나, 정말 필요하면 재시작이 답입니다.

또 하나, 컨테이너 환경에서는 이 차이가 치명적일 수 있습니다. `maxmemory`는 `used_memory` 기준이지만, **컨테이너 런타임이 보는 것은 프로세스의 RSS(그리고 cgroup 메모리)**입니다. `used_memory`가 한도 아래여도 RSS가 컨테이너 메모리 리밋을 넘으면 컨테이너가 OOM으로 죽습니다(`OOMKilled`, exit code 137). Redis 컨테이너를 운영한다면 `maxmemory`와 함께 컨테이너 리밋을 RSS 기준으로 여유 있게 잡아야 합니다. 이 주제는 K8s 심화 글 [파드 OOMKilled와 CrashLoopBackOff](https://find-marshmello.tistory.com/313)에서 더 다룹니다.

### 5.3 MEMORY DOCTOR: 진단 요약 읽기

`MEMORY DOCTOR`는 소스에서 정해 둔 임계값으로 문제를 요약합니다.

```text
127.0.0.1:6379> MEMORY DOCTOR
Sam, I detected a few issues in this Redis instance memory implants:

 * High total RSS: This instance has a memory fragmentation and RSS overhead greater than 1.4 ...
 * High allocator fragmentation: This instance has an allocator external fragmentation greater than 1.1 ...
```

어떤 기준으로 이 문장들이 나오는지 소스에서 확인하면 이렇습니다.

| 항목 | 발동 조건 |
|---|---|
| 빈 인스턴스 | `total_allocated`가 5MB 미만 |
| 피크가 큰 경우 | `used_memory_peak / used_memory > 1.5` |
| 전체 RSS 오버헤드 높음 | `mem_fragmentation_ratio > 1.4` 그리고 `mem_fragmentation_bytes > 10MB` |
| 할당자 외부 단편화 높음 | `allocator_frag_ratio > 1.1` 그리고 `allocator_frag_bytes > 10MB` |
| 할당자 RSS 높음 | `allocator_rss_ratio > 1.1` 그리고 `allocator_rss_bytes > 10MB` |
| 할당자 밖 RSS 높음 | `rss_overhead_ratio > 1.1` 그리고 `rss_overhead_bytes > 10MB` |
| 클라이언트 버퍼 큼 | 일반 클라이언트 평균이 200KB 초과 |
| 복제 버퍼 큼 | 복제본 수가 있고 복제 버퍼가 10MB 초과 |
| 스크립트 캐시 많음 | 캐시된 EVAL 스크립트가 1,000개 초과 |

여기서 두 가지를 읽을 수 있습니다. **비율이 기준을 넘어도 바이트가 10MB를 넘지 않으면 문제로 보지 않는다**는 것, 그리고 문제가 없으면 "Hi Sam, I can't find any memory issue in your instance"라는 문장을 돌려준다는 것입니다.

### 5.4 MEMORY PURGE, jemalloc-bg-thread, MEMORY MALLOC-STATS

할당자가 쥐고 있는 빈 페이지를 OS에 돌려주게 하는 명령이 `MEMORY PURGE`입니다. 문서에 따르면 이 명령은 jemalloc 할당자를 쓸 때만 동작하고, 다른 할당자에서는 아무 일도 하지 않는 무해한 noop입니다. 메모리 양에 따라 느릴 수 있으므로(`O(할당량)`) 피크 시간대에는 피합니다.

`jemalloc-bg-thread`는 기본값 `yes`입니다. jemalloc이 백그라운드 스레드에서 페이지를 비동기로 반납하게 해서, "트래픽이 없는 동안에도 해제된 페이지가 돌아오게" 합니다. 기본값을 유지하는 것이 좋습니다.

`MEMORY MALLOC-STATS`는 할당자(jemalloc)의 내부 통계 문자열을 통째로 돌려줍니다. jemalloc이 아니면 통계 대신 "Stats not supported for the current allocator" 응답이 옵니다(소스 기준). `mem_allocator` 필드로 현재 할당자를 먼저 확인하고, jemalloc일 때만 이 출력을 분석합니다. `jemalloc-bg-thread`, `activedefrag` 같은 기능은 모두 "Redis가 포함한 jemalloc으로 빌드됐을 때"를 전제로 합니다(Linux 기본 빌드).

### 5.5 activedefrag: 단편화를 실제로 줄이는 기능

`activedefrag`는 할당자 수준의 단편화를 실제로 줄이는 기능입니다. 기본값은 `no`(꺼짐)이고, redis.conf는 "단편화 문제가 없다면 켤 필요가 없다"고 못 박습니다. jemalloc의 할당 위치를 바꾸면서 값을 새 연속 영역으로 복사하고 옛 영역을 해제하는 방식이라, CPU와 메모리 대역폭을 씁니다.

```text
127.0.0.1:6379> CONFIG SET activedefrag yes
OK
127.0.0.1:6379> INFO memory | grep -E "active_defrag_running|allocator_frag_ratio|mem_fragmentation_ratio"
```

동작 기준은 소스에서 이렇게 정의됩니다.

- 판정에 쓰는 단편화 비율은 `allocator_frag_ratio`가 아니라 "작은 bin에서 낭비되는 바이트 / 전체 할당 바이트 * 100"입니다(소스의 `getAllocatorFragmentation()`). 할당이 큰 bin에 몰려 있으면 비율이 낮게 나오도록 설계돼 있습니다.
- 이 비율이 `active-defrag-threshold-lower`(기본 10%) 이상이고, 낭비 바이트가 `active-defrag-ignore-bytes`(기본 100MB) 이상일 때 시작합니다.
- 비율이 `active-defrag-threshold-upper`(기본 100%)에 가까워질수록 CPU 목표를 `active-defrag-cycle-min`(1%)에서 `active-defrag-cycle-max`(25%) 사이에서 보간해 올립니다.

| 설정 | 기본값 | 의미 |
|---|---|---|
| `activedefrag` | no | 기능 켜기 |
| `active-defrag-ignore-bytes` | 100mb | 이보다 낭비가 작으면 시작 안 함 |
| `active-defrag-threshold-lower` | 10 | 시작 단편화 비율(%) |
| `active-defrag-threshold-upper` | 100 | 최대 노력에 도달하는 비율(%) |
| `active-defrag-cycle-min` | 1 | 최소 CPU 목표(%) |
| `active-defrag-cycle-max` | 25 | 최대 CPU 목표(%) |
| `active-defrag-max-scan-fields` | 1000 | 메인 딕셔너리 스캔에서 처리할 필드 상한 |
| `jemalloc-bg-thread` | yes | jemalloc 백그라운드 비우기 스레드 |

진행 상황은 `INFO memory`의 `active_defrag_running`(돌고 있으면 목표 CPU 퍼센트, 아니면 0)과 `INFO stats`의 `active_defrag_hits`, `active_defrag_misses`, `active_defrag_key_hits`, `active_defrag_key_misses`로 봅니다. `hits`가 거의 늘지 않으면 defrag가 CPU만 쓰고 효과가 없다는 뜻이므로 끄는 것이 낫습니다.

### 5.6 재시작이 답인 경우

단편화가 실제로 문제이고(allocator_frag_ratio가 높고 바이트도 큼) activedefrag도 효과가 없다면 남는 선택은 재시작입니다. 재시작은 깨끗한 할당자로 다시 시작하므로 RSS가 used_memory에 가깝게 내려옵니다. 복제본이 있으면 한 대씩 재시작하거나, 마스터를 내리고 복제본을 승격하는 방식으로 무중단에 가깝게 처리할 수 있습니다. 다만 재시작은 메모리 문제를 초기화할 뿐 원인(피크를 만드는 워크로드, 지워지지 않는 큰 키, TTL 없는 키)을 고치지 않으면 며칠 안에 같은 상태로 돌아옵니다.

---

## 6. 진단 런북과 예방

### 6.1 5분 진단 순서

OOM 알림이나 "Redis 느려짐" 알림을 받았을 때, 아래 순서대로 명령을 실행하면 원인을 좁힐 수 있습니다.

```text
# 1단계: 한도와 정책, 현재 사용량
CONFIG GET maxmemory maxmemory-policy maxmemory-samples maxmemory-eviction-tenacity
INFO memory

# 2단계: eviction이 일어났는지, 거부된 명령이 있는지
INFO stats
INFO commandstats

# 3단계: 만료가 밀리고 있는지
INFO keyspace
INFO stats (expired_keys, expired_stale_perc, expired_time_cap_reached_count)

# 4단계: 큰 키 찾기 (피크 시간 피해서, 가능하면 복제본에서)
redis-cli --bigkeys
redis-cli --memkeys

# 5단계: 단편화와 할당자 상태
MEMORY DOCTOR
MEMORY STATS
```

명령 결과를 증상별로 정리하면 이렇습니다.

| 증상 | 먼저 볼 값 | 흔한 원인 | 조치 |
|---|---|---|---|
| `OOM` 오류, `evicted_keys` 0 | `maxmemory_policy`가 `noeviction` | 정책 미설정 | `allkeys-lru` 등으로 변경, 또는 한도 증설 |
| `OOM` 오류, `evicted_keys` 0, 정책은 volatile | `INFO keyspace`의 `expires/keys` | TTL 없는 키가 대부분 | TTL 일괄 적용, 또는 `allkeys-*`로 변경 |
| `OOM`, `evicted_keys`는 증가 | `current_eviction_exceeded_time`, `mem_clients_normal`, `mem_replication_backlog` | eviction이 따라가지 못함, 버퍼가 큼 | tenacity 조정, 버퍼 원인 제거, 큰 키 정리 |
| 쓰기는 되는데 메모리만 계속 증가 | `used_memory_dataset`, `used_memory_overhead` | TTL이 `SET`으로 지워짐, 큰 키 누적 | TTL 누락 코드 수정, `--memkeys`로 큰 키 색출 |
| RSS만 높고 used는 낮음 | `allocator_frag_ratio`, `mem_fragmentation_bytes` | 단편화, 피크 후 미반납 | `MEMORY PURGE`, `activedefrag`, 필요 시 재시작 |
| 응답이 주기적으로 튐 | `lazyfree_pending_objects`, `expired_time_cap_reached_count`, `eviction-cycle` 지연 | 큰 키 동기 삭제·만료 | `UNLINK`, `lazyfree-lazy-expire yes`, 큰 키 분할 |
| 만료가 안 됨 | `expired_stale_perc`, `expire_cycle_cpu_milliseconds` | active expire 밀림, TTL 폭주 | `active-expire-effort` 상향, TTL 지터 |

### 6.2 사례 1: noeviction 캐시가 한도에 닿았다

가장 흔한 모양입니다. `maxmemory`만 걸고 정책을 기본값으로 두었거나, 정책을 모르는 채로 캐시로 쓰고 있었습니다. `INFO memory`에서 `maxmemory_policy: noeviction`이 보이면 즉시 정책을 정해야 합니다. 캐시라면 `allkeys-lru`부터 시작하고, `evicted_keys`와 `keyspace_hits`/`keyspace_misses`를 보며 조정합니다. 정책을 바꿀 수 없는(지우면 안 되는) 데이터라면 `maxmemory`를 늘리고 세대를 정리해야 합니다.

### 6.3 사례 2: volatile-lru인데 TTL 없는 키가 대부분이다

`evicted_keys`가 0에 가깝고, `INFO keyspace`에서 `expires`가 `keys`에 비해 작습니다. 이 상태에서 `volatile-lru`는 사실상 `noeviction`입니다. 두 가지 길이 있습니다. 정책을 `allkeys-lru`로 바꾸고 모든 키를 evict 가능하게 하거나, TTL 없는 키에 TTL을 걸어 volatile 비율을 올리거나. 두 번째 길은 키가 재생성 가능한 캐시일 때만 의미가 있습니다. 영구 키를 캐시 인스턴스에 두고 있다면 인스턴스를 분리하는 것이 정석입니다.

### 6.4 사례 3: 큰 키 하나가 응답을 멈춘다

`--bigkeys`에서 원소 수가 큰 컬렉션이 잡히고, `SLOWLOG`나 지연 로그에 그 키를 지우거나 만료시키는 시각에 스파이크가 찍힙니다. 이때는 `DEL` 대신 `UNLINK`를 쓰고, `lazyfree-lazy-expire`와 `lazyfree-lazy-eviction`을 켭니다. 큰 컬렉션은 해시 필드나 키 파티션으로 잘게 쪼개는 것이 근본 대책입니다.

### 6.5 사례 4: maxmemory는 여유가 있는데 파드가 OOMKilled

`used_memory`가 `maxmemory` 아래인데 컨테이너가 죽으면 RSS를 봅니다. `used_memory_rss`와 컨테이너 메모리 리밋을 비교하고, `allocator_frag_ratio`가 높으면 `activedefrag`나 `MEMORY PURGE`를 검토합니다. 또한 `maxmemory`를 컨테이너 리밋과 같게 잡으면 `used_memory` 외의 RSS 오버헤드(코드, 스택, 단편화)를 담을 공간이 없어 먼저 죽습니다. 컨테이너 리밋보다 낮게 `maxmemory`를 잡는 것이 기본입니다.

### 6.6 모니터링 지표와 알림

OOM을 사전에 잡으려면 아래 지표에 알림을 겁니다. `INFO`를 주기적으로 수집해 대시보드를 만든다면 이 목록이 최소 세트입니다.

| 지표 | 알림 조건 예시 | 의미 |
|---|---|---|
| `used_memory / maxmemory` | 0.9 이상 | 한도 접근 |
| `evicted_keys` 증가율 | 갑자기 급증 | eviction 폭주 |
| `commandstats`의 `rejected_calls` | 0보다 큼 | OOM 거부 발생 |
| `current_eviction_exceeded_time` | 계속 증가 | 한도 초과 상태 지속 |
| `expired_stale_perc` | 1% 이상 | 만료 밀림 |
| `allocator_frag_ratio` | 1.1 이상 + `allocator_frag_bytes` 10MB 이상 | 외부 단편화 |
| `mem_fragmentation_ratio` | 1.4 이상 + `mem_fragmentation_bytes` 10MB 이상 | RSS 오버헤드 |
| `active_defrag_running` | 0이 아닌 상태가 오래 지속 | defrag가 끝나지 않음 |
| `lazyfree_pending_objects` | 계속 증가 | 비동기 해제가 밀림 |

### 6.7 애플리케이션 쪽 예방 체크리스트

- 모든 캐시 쓰기 경로에 TTL을 붙였는가. `SET`만 쓰는 곳이 없는가.
- TTL에 지터를 넣어 만료가 한 시각에 몰리지 않게 했는가.
- 한 키에 들어가는 값을 크기로 제한했는가(예: 값 길이 상한, 컬렉션 원소 수 상한).
- `KEYS *`나 큰 컬렉션에 대한 전체 조회(`HGETALL`, `SMEMBERS`, `LRANGE 0 -1`)를 운영 경로에서 쓰지 않는가.
- 캐시 인스턴스에 영구 키를 섞지 않았는가. 섞었다면 `volatile-*`가 맞는지 확인했는가.
- OOM 오류를 만났을 때의 처리(재시도, 폴백, 알림)가 있는가. [재시도 폭주(Retry Storm)와 서킷 브레이커](https://find-marshmello.tistory.com/321)에서 다룬 대로, OOM 같은 거부 오류를 즉시 재시도하면 부하만 커집니다.
- `maxmemory` 설정과 함께 `maxmemory-policy`, `maxmemory-samples`, `lazyfree-lazy-*` 값을 문서화했는가.

> 정리하면, Redis OOM 대응의 순서는 **정책 확인, 지울 대상 확인, 큰 키 색출, TTL 점검, 단편화 점검**입니다. 오류 메시지가 가리키는 것은 "메모리가 부족하다"가 아니라 "지울 수 있는 키가 없다"이므로, 무엇을 지울 수 있게 만들지부터 정하는 것이 출발점입니다.

---

## 참고 문서

- [Redis Docs, Key eviction](https://redis.io/docs/latest/develop/reference/eviction/)
- [Redis Docs, Memory optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)
- [Redis Docs, INFO](https://redis.io/docs/latest/commands/info/)
- [Redis Docs, MEMORY STATS](https://redis.io/docs/latest/commands/memory-stats/)
- [Redis Docs, MEMORY USAGE](https://redis.io/docs/latest/commands/memory-usage/)
- [Redis Docs, MEMORY DOCTOR](https://redis.io/docs/latest/commands/memory-doctor/)
- [Redis Docs, MEMORY PURGE](https://redis.io/docs/latest/commands/memory-purge/)
- [Redis Docs, MEMORY MALLOC-STATS](https://redis.io/docs/latest/commands/memory-malloc-stats/)
- [Redis Docs, BLESS SET](https://redis.io/docs/latest/commands/bless-set/)
- [Redis Docs, BLESS GET](https://redis.io/docs/latest/commands/bless-get/)
- [Redis Docs, BLESS SCAN](https://redis.io/docs/latest/commands/bless-scan/)
- [Redis Docs, BLESS CLEAR](https://redis.io/docs/latest/commands/bless-clear/)
- [Redis Docs, HOTKEYS](https://redis.io/docs/latest/commands/hotkeys/)
- [Redis Docs, EXPIRE](https://redis.io/docs/latest/commands/expire/)
- [Redis Docs, CLIENT NO-EVICT](https://redis.io/docs/latest/commands/client-no-evict/)
- [Redis Docs, Replication (How Redis replication deals with expires on keys)](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
- [Redis 8.12.2 redis.conf](https://github.com/redis/redis/blob/8.12.2/redis.conf)
- [Redis 8.12.2 소스, src/evict.c](https://github.com/redis/redis/blob/8.12.2/src/evict.c)
- [Redis 8.12.2 소스, src/object.c](https://github.com/redis/redis/blob/8.12.2/src/object.c)
- [Redis 8.12.2 소스, src/expire.c](https://github.com/redis/redis/blob/8.12.2/src/expire.c)
- [Redis 8.12.2 소스, src/defrag.c](https://github.com/redis/redis/blob/8.12.2/src/defrag.c)
- [Redis 8.12.2 소스, src/server.c](https://github.com/redis/redis/blob/8.12.2/src/server.c)
- [Redis 8.12.2 소스, src/config.c](https://github.com/redis/redis/blob/8.12.2/src/config.c)
- [Redis 8.12.2 소스, src/redis-cli.c](https://github.com/redis/redis/blob/8.12.2/src/redis-cli.c)
- [Redis 8.12.2 소스, src/zmalloc.c](https://github.com/redis/redis/blob/8.12.2/src/zmalloc.c)
- [Redis 8.12.2 소스, src/db.c](https://github.com/redis/redis/blob/8.12.2/src/db.c)
- [Redis Releases, 8.6.0 (LRM, HOTKEYS)](https://github.com/redis/redis/releases/tag/8.6.0)
- [Redis Releases, 8.12.0 (BLESS, set member expiration)](https://github.com/redis/redis/releases/tag/8.12.0)
- [Redis Releases, 8.12.2 (2026-12-08)](https://github.com/redis/redis/releases/tag/8.12.2)
- [티스토리, 캐시 한 줄이 DB 부하를 90% 줄인다: Redis 실전 적용](https://find-marshmello.tistory.com/255)
- [티스토리, 백엔드 심화: 멱등성 키(Idempotency-Key) API](https://find-marshmello.tistory.com/300)
- [티스토리, 백엔드 2편: 분산 락(Distributed Lock)과 Redis Redlock](https://find-marshmello.tistory.com/292)
- [티스토리, 백엔드 심화: 재시도 폭주(Retry Storm)와 서킷 브레이커](https://find-marshmello.tistory.com/321)
- [티스토리, K8s 심화: 파드 OOMKilled와 CrashLoopBackOff](https://find-marshmello.tistory.com/313)
- [개발 블로그, Cache Stampede 방어 전략](https://find-marshmello.blogspot.com/2026/12/cache-stampede-db.html)
