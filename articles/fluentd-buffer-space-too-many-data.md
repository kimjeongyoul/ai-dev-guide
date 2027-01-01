# [로그 심화] Fluentd buffer space has too many data 해결: 버퍼 한도, overflow_action, 재시도 점검

Fluentd 로그에 `failed to write data into buffer by buffer overflow`와 `BufferOverflowError: buffer space has too many data`가 찍히기 시작하면, 그 시점에는 이미 출력 대상의 지연이나 장애가 버퍼 한도까지 번진 상태인 경우가 많습니다. 메시지만 보고 `total_limit_size`를 무작정 키우면 디스크나 메모리만 더 쓰면서 원인은 그대로 남고, 반대로 재시도가 끝날 때까지 기다리면 큐에 있던 데이터가 한꺼번에 정리될 수도 있습니다.

`buffer space has too many data`는 원인을 알려 주는 문구라기보다 "버퍼에 더 넣을 자리가 없다"는 결과 문구에 가깝습니다. 그래서 이 오류를 다루는 순서는 (1) 어느 코드가 어떤 조건에서 이 예외를 던지는지 확인하고, (2) 어떤 경로로 버퍼가 차는지 계산한 뒤, (3) 재시도와 `overflow_action`이 그 상황에서 실제로 무엇을 하는지 확인하는 순서가 되어야 합니다.

본 아티클에서는 Fluentd v1.20.1 문서와 소스 기준으로 `BufferOverflowError`가 발생하는 정확한 지점, `stage`·`queue`·flush 중인 청크가 용량에 잡히는 방식, `overflow_action` 세 가지(`throw_exception`, `block`, `drop_oldest_chunk`)의 실제 동작과 입력 플러그인에 미치는 영향, `retry_*` 파라미터의 계산과 재시도 한도 도달 시 데이터가 어디로 가는지, 마지막으로 로그와 모니터링 지표로 원인을 좁히는 절차와 설정 예시를 분석합니다.

이 글의 근거는 2027-01-01에 확인한 Fluentd 최신 릴리스 v1.20.1(2026-10-26 공개) 소스와 공식 문서(docs.fluentd.org의 Buffer Plugins, Config: Buffer Section, Output Plugins, Troubleshooting Guide)입니다. 오래된 버전과의 비교는 v1.0.0과 v0.12.43 소스로 확인했습니다. 필자가 별도의 부하 테스트나 장애 재현 실험을 수행한 결과는 없으며, 본문의 수치는 모두 문서와 소스에 정의된 기본값입니다. 설정 예시는 문서에 정의된 파라미터를 바탕으로 한 설명용 예시이므로 운영에 적용하기 전에 대상 버전에서 동작을 확인해야 합니다. 소스 인용은 설명에 필요한 부분만 줄여 옮긴 발췌입니다.

이 블로그에는 Fluentd 입문·설치 글([Fluentd 시작하기](https://find-marshmello.tistory.com/14), [Windows 설치 가이드](https://find-marshmello.tistory.com/15), [Linux 설치 가이드](https://find-marshmello.tistory.com/16), [Fluentd 예제](https://find-marshmello.tistory.com/18))과 [로그 심화] Fluentd 구조화 로그 파이프라인 글([Fluentd와 구조화 로그(JSON) 파이프라인](https://find-marshmello.tistory.com/308))이 이미 있습니다. 308번 글의 5장에서 버퍼·재시도 파라미터 표를 한 번 다뤘으므로, 이 글은 그중 `buffer space has too many data` 오류의 발생 지점과 진단, 대응에 초점을 맞춥니다. 기존 글은 수정하지 않았습니다.

---

## 1. `buffer space has too many data`는 어디서 나오는가

### 1.1 로그에 찍히는 모습

이 예외는 출력 플러그인이 이벤트를 버퍼에 쓰려는 순간, 버퍼 인스턴스의 총 사용량이 `total_limit_size` 이상이면 발생합니다. 사용자가 검색하는 문구는 예외 메시지이고, 실제 진단에는 그 위에 찍히는 경고 줄의 `action` 값과 뒤따르는 재시도·큐 정리 로그가 더 중요합니다.

```text
2027-01-01 09:10:12 +0900 [warn]: #0 failed to write data into buffer by buffer overflow action=:throw_exception
2027-01-01 09:10:12 +0900 [warn]: #0 emit transaction failed: error=#<Fluent::Plugin::Buffer::BufferOverflowError: buffer space has too many data> location="/opt/fluentd/lib/fluent/plugin/buffer.rb:352:in `write'" tag="app.access"
```

위 두 줄은 소스에 정의된 메시지 문자열을 바탕으로 재구성한 예시이며, 실행 환경의 로그 포매터에 따라 필드 순서와 따옴표 표기는 달라질 수 있습니다. 각 줄의 출처와 의미는 다음과 같습니다.

| 로그 줄에 나타나는 문자열 | 소스 위치 (v1.20.1) | 의미 |
|---|---|---|
| `failed to write data into buffer by buffer overflow` | `output.rb`의 `write_guard` | 버퍼 쓰기가 `BufferOverflowError`로 거부되었다. `action` 필드에 설정된 `overflow_action` 값이 찍힌다 |
| `BufferOverflowError: buffer space has too many data` | `buffer.rb`의 `Buffer#write` | `storable?`가 false였다. 즉 `stage`와 `queue` 사용량 합계가 `total_limit_size` 이상이다 |
| `emit transaction failed:` | `root_agent.rb`의 `handle_emits_error` | `<label @ERROR>`가 없어서 이벤트 라우터가 예외를 입력 플러그인 쪽으로 다시 던지며 남기는 경고 |
| `send an error event stream to @ERROR:` | `root_agent.rb`의 `handle_emits_error` | `<label @ERROR>`가 있어 이벤트가 그 레이블로 우회된 경우 |
| `dropping oldest chunk to make space after buffer overflow` | `output.rb`의 `write_guard` | `drop_oldest_chunk`가 큐의 가장 오래된 청크를 하나 버린 경우 |
| `no queued chunks to be dropped for drop_oldest_chunk` | `output.rb`의 `write_guard` | 버릴 큐 청크가 없어서 예외를 그대로 다시 던지는 경우 |

`action` 값이 `:throw_exception`이든 `:block`이든 `:drop_oldest_chunk`든 출발점은 같습니다. 쓰기 시점에 버퍼 사용량이 한도에 닿아 있었다는 사실입니다.

### 1.2 예외가 던져지는 정확한 지점

`buffer space has too many data` 문자열은 v1.20.1 소스의 `lib/fluent/plugin/buffer.rb`에서 한 곳에만 등장합니다. 예외 클래스는 `Fluent::Plugin::Buffer::BufferOverflowError`이고, `Buffer#write`가 쓰기 작업을 시작하기 전에 `storable?`를 검사합니다.

```ruby
# lib/fluent/plugin/buffer.rb (v1.20.1 발췌)
def storable?
  @total_limit_size > @stage_size_metrics.get + @queue_size_metrics.get
end

def write(metadata_and_data, format: nil, size: nil, enqueue: false)
  return if metadata_and_data.size < 1
  raise BufferOverflowError, "buffer space has too many data" unless storable?
  # ...
end
```

이 짧은 코드에서 실무에 중요한 사실이 네 가지 나옵니다.

- 비교 대상은 설정값 `total_limit_size`와 **바이트 단위 사용량 합계**(`stage_size + queue_size`)입니다. 청크 개수가 아니라 바이트로 판정합니다.
- 비교가 `>`이므로 사용량이 한도와 **같아도** `storable?`는 false입니다. "한도 미만일 때만 저장 가능"이라고 읽어야 합니다.
- 검사는 `write`에 들어올 때 한 번만 수행되고, 이어지는 청크 분할·추가 루프에서는 다시 판정하지 않습니다. 공식 문서도 "한 번의 쓰기가 이 한도를 넘길 수 있다"고 명시합니다. 그래서 경고의 `buffer_total_queued_size`가 `total_limit_size`를 살짝 넘은 값으로 보일 수 있습니다.
- `queue_size`는 이름과 달리 큐에만 있는 청크의 크기가 아닙니다. flush 스레드가 큐에서 꺼낸 뒤 아직 commit/purge되지 않은 청크(`@dequeued`)도 `purge_chunk`에서 빠질 때까지 이 값에 남아 있습니다. 실제로 `dequeue_chunk`는 `queue_size`를 줄이지 않고 `purge_chunk`가 차감합니다.

예외를 잡아서 `action`별로 처리하는 곳은 출력 플러그인 공통 코드인 `output.rb`의 `write_guard`입니다.

```ruby
# lib/fluent/plugin/output.rb (v1.20.1 발췌)
def write_guard(&block)
  begin
    block.call
  rescue Fluent::Plugin::Buffer::BufferOverflowError
    log.warn "failed to write data into buffer by buffer overflow", action: @buffer_config.overflow_action
    case @buffer_config.overflow_action
    when :throw_exception
      raise
    when :block
      log.debug "buffer.write is now blocking"
      until @buffer.storable?
        # 1초 간격으로 다시 확인하고, 종료 중이면 루프를 깨고 예외를 던진다
        sleep 1
      end
      retry
    when :drop_oldest_chunk
      # 큐에서 가장 오래된 청크를 꺼내 purge한 뒤 다시 시도한다
    end
  end
end
```

즉 `buffer space has too many data`는 항상 "버퍼가 꽉 찼다"는 뜻으로 먼저 읽고, 그다음에 `action` 값으로 이 버퍼가 그 상황에서 무엇을 하도록 설정됐는지 봐야 합니다.

> 정리: `buffer space has too many data`는 `total_limit_size`와 `stage + queue` 사용량을 비교하는 `Buffer#write`의 입구 검사에서만 나온다. 이 문구를 보면 용량을 키우기 전에 그 직전에 출력이 실패하고 있었는지부터 확인한다.

### 1.3 같은 경고지만 다른 메시지: 원인을 구분하는 법

같은 `BufferOverflowError` 클래스라도 메시지가 다르면 원인이 완전히 다릅니다. `failed to write data into buffer by buffer overflow` 경고는 `BufferOverflowError`를 잡을 때마다 찍히므로, 예외 메시지까지 읽지 않고 `total_limit_size`부터 키우면 엉뚱한 처방이 됩니다.

| 클래스 | 대표 메시지 | 발생 조건 | 먼저 확인할 것 |
|---|---|---|---|
| `BufferOverflowError` | `buffer space has too many data` | `stage + queue` 사용량이 `total_limit_size` 이상 | 버퍼 사용량, 재시도 상태, 유입량 |
| `BufferOverflowError` | `can't create buffer file for ... Stop creating buffer files: error = ...` | file 버퍼의 청크 파일·메타데이터 파일 생성 실패 (`file_chunk.rb`, `file_single_chunk.rb`) | 디스크 여유, 파일 디스크립터 한도, 디렉터리 권한 |
| `BufferChunkOverflowError` | `a N bytes record ... is larger than buffer chunk limit size (N)` | 레코드 하나(또는 직렬화 결과 하나)가 `chunk_limit_size`보다 큼 | `chunk_limit_size` 상향 또는 큰 레코드 분리 |

첫 번째 경우만이 이 글의 주제인 "공간 부족"입니다. 두 번째는 소스 주석에 "Too many open files 같은 회복 가능한 오류를 가정한다"고 적혀 있듯 파일 생성 실패를 `BufferOverflowError`로 감싸서 던지는 경우이고, 세 번째는 `BufferError`를 상속한 별도 클래스로 `write_guard`의 `rescue` 대상이 아닙니다. 세 경우 모두 로그에는 비슷하게 `emit transaction failed: error=#<...>` 형태로 보일 수 있으므로, `error=` 뒤의 클래스명과 메시지를 먼저 확인해야 합니다.

### 1.4 오래된 버전과의 차이 (td-agent v3 독자용)

이 블로그의 설치 글은 Windows 가이드가 td-agent 3.8.1(MSI) 기준이고 Linux 가이드가 td-agent 4 기준입니다. td-agent v3는 Fluentd v0.12 계열, td-agent v4와 fluent-package는 Fluentd v1 계열입니다. v0.12.43 소스의 버퍼는 파라미터 이름과 예외 메시지가 모두 다릅니다.

| 세대 | 대표 버전 | 한도 관련 파라미터 | 버퍼 한도 예외 |
|---|---|---|---|
| v0.12 계열 | td-agent v3 | `buffer_chunk_limit`(기본 8MB), `buffer_queue_limit`(기본 256), `buffer_queue_full_action`(`exception`/`block`/`drop_oldest_chunk`) | `BufferQueueLimitError`, 메시지 `queue size exceeds limit` |
| v1 계열 | td-agent v4, fluent-package, v1.20.1 | `chunk_limit_size`, `total_limit_size`, `overflow_action`, `retry_*` | `BufferOverflowError`, 메시지 `buffer space has too many data` (v1.0.0 소스에서도 동일) |

서버가 아직 td-agent v3라면 이 글의 파라미터 이름을 그대로 쓸 수 없습니다. 반대로 v1 계열에서 예전 설정의 `buffer_queue_limit` 같은 이름을 쓰면 `outdated configuration parameters` 경고와 함께 호환 계층이 동작하므로, 이 글에서는 v1 계열 파라미터만 기준으로 설명합니다.

---

## 2. 버퍼가 차는 구조: stage, queue, flush 중인 청크

### 2.1 청크가 머무는 세 자리

Fluentd의 버퍼는 이벤트를 청크(chunk) 단위로 묶어 관리하고, 청크는 크게 세 자리를 거칩니다. 공식 문서의 표현을 빌리면 `stage`는 이벤트를 채우는 곳, `queue`는 전송을 기다리는 곳입니다. 여기에 flush 스레드가 꺼내 간 상태(dequeued)가 더해집니다.

| 상태 | 내부 구조 (buffer.rb) | 용량 집계 | flush 스레드가 꺼내는가 | 다음 전환 |
|---|---|---|---|---|
| stage | `@stage` (메타데이터별 현재 청크) | `stage_size`에 포함 | 아니오 | 청크가 `chunk_limit_size`의 95%(`chunk_full_threshold`) 이상이 되거나 flush 조건을 만족하면 queue로 |
| queue | `@queue` (전송 대기·재시도 대기 청크) | `queue_size`에 포함 | 예 (`dequeue_chunk`) | flush 성공 시 purge, 실패 시 다시 queue 머리로 |
| flush 중 | `@dequeued` (꺼내서 쓰는 중) | `queue_size`에 그대로 포함 | 이미 꺼냄 | `commit_write` → `purge_chunk`에서 바이트 차감, 실패 시 `takeback_chunk`로 queue 복귀 |

중요한 점은 flush 중인 청크도 `total_limit_size` 계산에 들어간다는 것입니다. 출력 대상이 응답하지 않아 청크 하나가 붙잡혀 있어도 그 청크의 바이트는 계속 한도를 차지합니다. 또 재시도 실패로 청크가 queue로 돌아가면(`takeback_chunk`) 순서상 맨 앞에 다시 들어가므로, 뒤에 쌓인 청크들은 그 청크가 성공할 때까지 나가지 못합니다.

### 2.2 한도와 flush 관련 기본값

버퍼 종류에 따라 기본값이 다릅니다. 공식 문서의 표와 v1.20.1 소스(`buffer.rb`, `buf_file.rb`, `buf_file_single.rb`)를 합치면 다음과 같습니다.

| 파라미터 | `buf_memory` | `buf_file` / `buf_file_single` | 의미 |
|---|---|---|---|
| `chunk_limit_size` | 8MB | 256MB | 청크 하나의 최대 크기 |
| `total_limit_size` | 512MB | 64GB | 버퍼 인스턴스 전체 한도 (stage + queue + flush 중) |
| `chunk_full_threshold` | 0.95 | 0.95 | 청크 크기가 이 비율 이상이면 "가득 참"으로 보고 enqueue |
| `chunk_limit_records` | 없음 | 없음 | 레코드 수 기준 청크 한도 (선택) |
| `queued_chunks_limit_size` | `flush_thread_count`와 같은 값 (기본 1) | 같음 | 큐에 둘 수 있는 청크 수 상한 |
| `persistent?` (재시작 후 유지) | 아니오 | 예 | 프로세스가 내려가면 메모리 버퍼는 사라진다 |
| `flush_at_shutdown` 기본값 | true | false | 종료 시 강제 flush 여부 |
| 재시도 한도 도달 시 파일 피난(v1.19.0 이상) | 미지원 | 지원 | 자세한 내용은 4.3절 |

`<buffer>`의 `@type`을 생략하면 출력 플러그인이 정한 기본 버퍼 타입을 쓰고, 그런 기본값이 없는 플러그인은 `memory`를 씁니다. 예를 들어 `out_forward`는 `<buffer>`에서 청크 키 기본값만 정하므로 `@type file`을 적지 않으면 512MB 메모리 버퍼로 동작합니다. 반면 `out_file`은 플러그인 쪽에서 기본 버퍼 타입을 `file`로 정해 둡니다.

flush 동작을 정하는 공통 기본값은 다음과 같습니다.

| 파라미터 | 기본값 | 동작 |
|---|---|---|
| `flush_mode` | `default` | `time` 청크 키가 있으면 `lazy`, 없으면 `interval`로 해석된다 |
| `flush_interval` | 60s | `flush_mode interval`일 때 enqueue 주기 |
| `flush_thread_count` | 1 | 청크를 flush하는 스레드 수 |
| `flush_thread_interval` | 1.0s | flush할 청크가 없을 때 쉬는 간격 |
| `flush_thread_burst_interval` | 1.0s | 큐에 청크가 남아 있을 때 다음 청크까지 쉬는 간격 |
| `delayed_commit_timeout` | 60s | 비동기 write(try_write)의 commit 대기 시간 |
| `compress` | `text` | `gzip`/`zstd`로 버퍼 청크를 압축 저장 (zstd는 v1.19.0 이상) |
| `slow_flush_log_threshold` | 20.0초 | 청크 하나 flush가 이보다 오래 걸리면 경고 로그 |

설정에서 자주 걸리는 함정이 하나 있습니다. `time` 청크 키를 쓰면서 `flush_mode`를 적지 않고 `<buffer>` 안에 `flush_interval`만 적으면, 해석된 모드가 `lazy`라서 소스가 "`flush_interval` is ignored because default `flush_mode` is not `interval`" 경고를 남기고 그 값을 무시합니다. `timekey` 기준 대기가 아니라 간격 기준으로 flush하고 싶다면 `flush_mode interval`을 명시해야 합니다.

### 2.3 청크가 queue로 넘어가는 시점

청크가 stage에서 queue로 넘어가는 경로는 네 가지입니다.

- 쓰기 도중 청크 크기가 `chunk_limit_size × chunk_full_threshold`(기본 0.95) 이상이 되면 그 청크를 바로 enqueue합니다. 이 경로는 `write` 안에서 실행되며 큐 길이 제한(`queued_chunks_limit_size`)을 확인하지 않습니다.
- `flush_mode immediate`이면 매 쓰기 직후 enqueue합니다.
- `flush_mode interval`이면 enqueue 스레드가 생성 시각으로부터 `flush_interval`이 지난 청크를 enqueue합니다.
- `time` 청크 키가 있으면 해당 timekey 구간이 끝나고 `timekey_wait`(기본 600초)가 지난 청크를 enqueue합니다.

여기서 `flush_mode interval`과 `time` 청크 키에 의한 enqueue는 둘 다 `enqueue_all`을 쓰는데, 이 경로는 큐 길이가 `queued_chunks_limit_size` 이상이면 그 자리에서 멈춥니다. 큐가 막히면 스테이지에 남은 청크들이 flush 후보가 되지 못한 채 용량만 차지합니다. 반대로 쓰기 시점에 95%를 넘겨 바로 enqueue되는 청크는 이 제한을 받지 않습니다.

### 2.4 잘게 쪼개진 청크가 한도를 먼저 채우는 이유

`total_limit_size`가 8MB 청크 64개(512MB) 또는 256MB 청크 256개(64GB)라는 숫자만 보면 넘칠 일이 없어 보입니다. 하지만 한도는 **바이트 합계**이고 stage도 포함하므로, 청크가 가득 차기 전에 잘게 흩어져 있기만 해도 한도에 도달합니다.

- 청크 키(`<buffer tag,host,...>`)의 값이 다양할수록 값마다 stage 청크가 하나씩 생깁니다. 예를 들어 요청 ID나 사용자 ID처럼 카디널리티가 높은 필드를 청크 키로 넣으면 청크가 수만 개로 흩어지고, 각 청크는 95% 임계치에 도달하지 못한 채 stage에 남습니다. 소스는 청크 키가 많으면 `many chunk keys specified, and it may cause too many chunks on your system.` 경고를 남깁니다.
- `time` 청크 키와 기본 `lazy` 모드 조합에서는 청크가 95%에 도달하지 않는 한 `timekey` 구간 종료 + `timekey_wait`(기본 10분)까지 flush 후보가 되지 않습니다. 청크 키를 함께 써서 청크가 작아졌다면 이 대기가 그대로 누적됩니다.
- 큐가 `queued_chunks_limit_size`에 막히면 2.3절에서 본 대로 stage 청크가 flush 후보가 되지 못합니다.
- flush 스레드가 큐에 남은 청크를 처리하는 간격은 `flush_thread_burst_interval`(기본 1초)이고 스레드 기본 수는 1개입니다. 새 이벤트가 유입될 때마다 스레드를 깨우는 경로는 있지만, 유입이 멈춘 뒤 쌓인 큐를 비우는 속도는 이 간격과 스레드 수의 영향을 받습니다.

정리하면, "청크 하나가 크다"보다 "청크가 몇 개 있고 각각이 어느 상태에 있는가"가 한도 도달 시점을 결정합니다.

### 2.5 용량 산정 예시

아래 표는 실제 측정값이 아니라 기본값을 이용한 계산 예시입니다. 초당 3MB의 이벤트가 유입되고 출력 대상이 응답하지 않아 신규 이벤트가 버퍼에만 쌓이는 상황을 가정했습니다.

| 버퍼 종류 | 기본 `total_limit_size` | 기본 `chunk_limit_size` | 한도까지 차는 시간 (3MB/s 가정) | 청크 수 |
|---|---|---|---|---|
| `memory` | 512MB | 8MB | 약 171초 (2분 51초) | 64개 |
| `file` | 64GB | 256MB | 약 21,845초 (약 6시간 4분) | 256개 |

같은 장애라도 기본 메모리 버퍼에서는 3분이면, 기본 파일 버퍼에서는 6시간이면 한도에 닿습니다. 파일 버퍼는 오래 버티는 대신 그만큼 디스크를 쓰고, 메모리 버퍼는 512MB가 프로세스 메모리에 그대로 더해집니다. 이 숫자는 `total_limit_size`를 조정할 때 "얼마나 시간을 벌려는가"의 기준으로 쓰면 됩니다.

---

## 3. 흔한 원인 다섯 가지

### 3.1 출력 대상의 지연·장애로 재시도가 쌓일 때 (가장 흔함)

`buffer space has too many data`의 가장 흔한 뿌리는 버퍼 설정이 아니라 출력 대상입니다. 출력 플러그인의 `write` 또는 `try_write`가 회복 가능한 예외를 던지면 청크는 queue 머리로 돌아가고 재시도 상태가 시작됩니다. 재시도가 진행되는 동안 새 이벤트는 계속 들어와 stage와 queue를 채웁니다.

소스의 `UNRECOVERABLE_ERRORS` 목록(`Fluent::UnrecoverableError`, `TypeError`, `ArgumentError`, `NoMethodError`, `MessagePack::UnpackError`, `EncodingError`, `JSON::GeneratorError`)에 해당하지 않는 오류는 재시도 대상으로 취급됩니다. 네트워크 타임아웃, 연결 거부, 원격 서버의 일시적 오류 등이 여기에 해당합니다.

따라서 `buffer overflow` 경고를 찾기 전에 로그에서 그보다 먼저 등장하는 `failed to flush the buffer. retry_times=... next_retry_time=...` 줄을 먼저 찾아야 합니다. 4장에서 이 로그를 읽는 법을 다룹니다.

### 3.2 flush 설정이 유입 속도를 따라가지 못할 때

- `flush_mode`를 기본값(`time` 키가 있으면 `lazy`)으로 둔 채 `timekey`를 길게 잡으면, 청크가 95%에 차지 않는 한 구간 종료 + `timekey_wait`까지 stage에 머뭅니다. 2.4절의 조건과 겹치면 한도에 먼저 닿습니다.
- `flush_thread_count`가 기본 1이면 flush 스레드 하나가 순차 처리합니다. 청크 하나 flush가 오래 걸리는 대상(예: 원격 API 호출)에서는 큐 소진 속도가 그만큼 느려집니다.
- `slow_flush_log_threshold`(기본 20초)를 넘긴 flush는 `buffer flush took longer time than slow_flush_log_threshold` 경고를 남깁니다. 이 경고가 함께 보이면 출력 대상 응답 시간 자체가 병목입니다.

### 3.3 chunk key 카디널리티가 높을 때

2.4절에서 설명한 대로, 카디널리티가 높은 필드를 청크 키로 쓰면 수많은 작은 stage 청크가 생겨 `total_limit_size`를 일찍 소진합니다. 파일 버퍼에서는 청크마다 파일과 파일 디스크립터를 쓰므로 3.5절의 파일 생성 실패(`can't create buffer file`)로 이어질 수도 있습니다. 공식 문서가 `queued_chunks_limit_size`를 소개하며 "`flush_interval`을 1초처럼 작게 두면 작은 큐 청크가 많이 생겨 파일 버퍼에서 fd를 많이 소모할 수 있다"고 설명하는 상황과 같은 결입니다.

### 3.4 기본 메모리 버퍼의 512MB 한도

`@type file`을 적지 않은 출력은 메모리 버퍼를 쓰고, 2.5절의 예시처럼 유입 3MB/s에서 약 3분이면 512MB가 찹니다. 게다가 `memory` 버퍼는 프로세스가 내려가면 내용이 사라지므로, 재시작이 겹치면 "재시도가 끝나기 전에 버퍼가 비워지는" 데이터 손실도 생깁니다. 공식 Troubleshooting Guide도 BufferOverflowError 대응으로 memory에서 file로 바꾸는 것을 먼저 제안합니다(기본 한도가 64GB로 훨씬 큼).

### 3.5 파일 디스크립터·디스크·권한 문제

`BufferOverflowError`의 다른 메시지인 `can't create buffer file for ... Stop creating buffer files: error = ...`는 버퍼에 공간이 남아 있어도 발생합니다. 파일 버퍼의 청크 파일이나 메타데이터 파일을 만들지 못했기 때문이며, 원인은 디스크 가득 참, inode 고갈, 파일 디스크립터 한도(`ulimit -n`), 디렉터리 권한, path 오타 등입니다. 이 경우 `total_limit_size`를 조정해도 해결되지 않으므로 6.3절의 OS 자원 점검을 먼저 해야 합니다.

---

## 4. 재시도 동작 점검: retry_* 파라미터와 로그

### 4.1 재시도가 시작되고 끝나는 흐름

출력 플러그인의 flush가 실패하면 `try_flush`가 청크를 queue로 되돌리고(`takeback_chunk`) `update_retry_state`를 호출합니다. 이때 처음 실패라면 출력 플러그인 인스턴스에 재시도 상태(`@retry`)가 만들어지고, 이후 flush 스레드들은 `@retry.next_time`까지 기다립니다. 재시도 상태가 살아 있는 동안에는 새 이벤트가 들어와도 즉시 flush를 깨우는 경로(`!@retry && queued?`)가 동작하지 않습니다.

재시도가 성공하면 `commit_write`가 `retry succeeded.` 경고를 남기고 재시도 상태를 지웁니다. 중간에 일부만 성공하는 구조가 아니라, "재시도 중인 머리 청크가 성공"해야 전체 재시도 상태가 풀립니다. 그래서 재시도 로그의 `retry_times`는 출력 플러그인 단위로 누적되는 값입니다.

### 4.2 지수 백오프 계산

기본 `retry_type`은 `exponential_backoff`입니다. 공식 문서의 식은 `c + c×b^1 + ... + c×b^(k-1) = c×(b^k - 1)/(b - 1)`이고, 기본값 `retry_wait` 1초, `retry_exponential_backoff_base` 2를 넣으면 대기 간격이 1초, 2초, 4초, 8초로 늘어납니다. 누적 시각 기준으로는 1초, 3초, 7초, 15초, 31초, 63초에 재시도를 시도하게 됩니다.

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `retry_type` | `exponential_backoff` | `periodic`으로 바꾸면 `retry_wait` 고정 간격으로 재시도 |
| `retry_wait` | 1s | 첫 재시도 대기, 지수 백오프의 상수 c |
| `retry_exponential_backoff_base` | 2 | 지수 백오프의 밑 b |
| `retry_max_interval` | 없음 | 간격 상한. 예를 들어 5m로 두면 커지는 간격이 5분에서 멈춘다 |
| `retry_randomize` | true | 대기 간격을 무작위로 흔든다. 소스의 `randomize_width` 0.125로 0.875배에서 1.125배 사이로 조정 |
| `retry_timeout` | 72h | 재시도를 이어 온 시점부터 이 시간이 지나면 한도 도달로 본다 |
| `retry_max_times` | 없음 | 최대 재시도 횟수 (선택) |
| `retry_forever` | false | true면 `retry_timeout`과 `retry_max_times`를 무시하고 계속 재시도 |
| `retry_secondary_threshold` | 0.8 | `retry_timeout` 구간 중 이 비율에 도달하면 `<secondary>`로 전환 |

공식 문서의 `retry_timeout 100s` 예시 표는 1초, 3초, 7초, 15초, 31초, 63초, 100초에 재시도하는 모습을 보여 줍니다. 마지막 줄은 "다음 간격이 127초가 될 차례인데 한도 100초에 맞춰 그 시각에 재시도한다"는 뜻입니다.

### 4.3 재시도 한도에 도달하면 무엇이 사라지는가

`retry_forever`가 false이고 `retry_timeout`(기본 72시간)이나 `retry_max_times`에 도달하면 출력 플러그인은 `Hit limit for retries. dropping all chunks in the buffer queue.` 오류 로그를 남기고 `clear_queue!`로 큐를 정리합니다. 이때 정리 대상은 **queue에 있는 청크**이며, stage에 남아 있던 청크는 별도로 정리되지 않습니다. 큐에 들어 있던 실패 청크는 실패 직전 `takeback_chunk`로 queue에 돌아가 있으므로 이 정리에 포함됩니다.

| 구분 | v1.18 이하 (및 모든 `buf_memory`) | v1.19.0 이상의 `buf_file` / `buf_file_single` |
|---|---|---|
| 한도 도달 시 큐 청크 | 파일·메모리 모두 purge되어 사라짐 | purge 전에 청크 파일을 피난 디렉터리로 복사 |
| 피난 디렉터리 | 없음 | `${root_dir}/buffer/${plugin_id}/` |
| 복구 방법 | 없음 | 원인 조치 후 피난한 청크 파일을 버퍼 디렉터리로 옮기고 Fluentd 재시작 |
| 피난 크기 상한 | 없음 | `evacuate_limit_size` (v1.20.0 이상, 기본 `nil`은 무제한, `0`은 비활성화) |

공식 문서에 따르면 파일 버퍼의 피난 기능은 v1.19.0(fluent-package v6)부터 제공되고, `evacuate_limit_size`는 v1.20.0부터 제공됩니다. `root_dir`을 `<system>`에 지정하지 않으면 피난 디렉터리의 기준 경로는 `/tmp/fluent`(소스의 `FLUENT_BACKUP_DIR` 미설정 시 기본값)입니다. 재부팅이나 `/tmp` 정리로 사라질 수 있으니 운영에서는 `root_dir`을 영속 경로로 지정하는 편이 안전합니다. 피난 디렉터리에 이미 쌓인 파일 크기도 한도 계산에 포함되므로, 한 번 피난이 일어난 디렉터리는 파일을 옮기거나 지우기 전까지 새 청크가 피난되지 않습니다.

> 주의: 재시도 한도 도달로 정리되는 것은 queue의 청크다. v1.18 이하나 `buf_memory`에서는 그대로 사라지고, v1.19.0 이상의 파일 버퍼는 `${root_dir}/buffer/${plugin_id}/`로 피난한 뒤 정리한다. `root_dir`을 지정하지 않으면 기준 경로가 `/tmp/fluent`가 된다.

참고로 회복 불가능한 오류(`UNRECOVERABLE_ERRORS`)는 재시도 대상이 아닙니다. `<secondary>`가 없으면 `${root_dir}/backup/worker<id>/<plugin_id>/<chunk_id>.log`로 백업하고, `<secondary>`가 있으면 그쪽으로 넘깁니다. 이 경로는 재시도 한도로 인한 피난과 다른 기능입니다.

### 4.4 secondary로 넘어가는 시점

`<secondary>`를 설정하면 재시도 상태가 `retry_secondary_threshold`(기본 0.8) 비율에 도달하는 시점부터 flush 대상을 secondary로 바꿉니다. 공식 문서의 `retry_timeout 100s` 예시에서는 7번째 재시도(누적 80초)부터 secondary가 쓰입니다. `retry_max_times`를 함께 지정하면 소스는 `retry_timeout`과 `retry_max_times`로 계산한 총 재시도 시간 중 작은 값을 기준으로 전환 시점을 잡습니다.

secondary는 문서가 권하는 `secondary_file`(`@type secondary_file`, `directory`, `basename`)을 쓰면 청크를 그대로 파일로 덤프합니다. 다만 몇 가지 주의점이 있습니다.

- 기본 `retry_secondary_threshold 0.8`과 기본 `retry_timeout 72h` 조합이면 secondary로 넘어가기까지 약 57.6시간이 걸립니다. 버퍼 넘침을 막으려고 secondary를 두는 것이라면 그 전에 버퍼가 먼저 차므로, `retry_timeout`을 줄이거나 `retry_secondary_threshold`를 낮춰야 의미가 있습니다.
- `retry_forever true`와 `<secondary>`를 함께 쓰면 소스가 설정 시점에 `<secondary> with 'retry_forever', only unrecoverable errors are moved to secondary` 경고를 남기고, 회복 가능한 오류는 secondary로 넘어가지 않습니다.
- `<secondary>`는 primary의 버퍼 청크를 그대로 받으므로 primary와 형식이 맞는 플러그인이어야 합니다. 회복 불가능한 오류가 secondary로 넘어가려면 primary와 다른 타입이어야 한다는 것도 문서에 적혀 있습니다.

### 4.5 재시도 관련 로그 읽기

| 로그 문자열 | 의미 | 확인할 것 |
|---|---|---|
| `failed to flush the buffer. retry_times=... next_retry_time=... chunk=... error=...` | 회복 가능한 오류로 flush 실패, 다음 재시도 예약 | `error` 필드의 실제 원인, `next_retry_time`이 미래이면 정상 대기 상태 |
| `retry succeeded.` | 재시도가 성공해 재시도 상태 해제 | 원인이 실제로 해소됐는지 |
| `failed to flush the buffer with secondary output.` | secondary로 전환된 뒤에도 실패 | secondary 경로와 저장소 상태 |
| `retry succeeded by secondary.` | secondary로 flush 성공 | primary 복구 여부 |
| `Hit limit for retries. dropping all chunks in the buffer queue.` | 재시도 한도 도달, 큐 정리 | `records` 필드의 레코드 수, 피난 파일 존재 여부 |
| `failed to flush the buffer chunk, timeout to commit.` | 비동기 write가 `delayed_commit_timeout` 안에 commit되지 않음 | 대상 응답 시간과 `delayed_commit_timeout` |
| `got unrecoverable error in primary and no secondary` | 회복 불가능한 오류, 백업으로 이동 | 백업 파일과 레코드 형식, 플러그인 설정 |

`failed to flush the buffer.` 줄의 `retry_times`가 계속 커지고 `next_retry_time` 간격이 벌어지고 있다면, 그 시점부터 버퍼는 유입만 받고 비우지 못하는 상태입니다. 이 줄이 먼저 쌓인 뒤에 `buffer overflow`가 나오는 것이 전형적인 순서입니다.

---

## 5. overflow_action 세 가지: 무엇을 버리고 무엇을 멈추는가

### 5.1 세 가지 동작 비교

| `overflow_action` | 버퍼가 가득 찼을 때 | 이벤트 | 입력 플러그인 영향 | 데이터 손실 위험 | 문서가 권하는 상황 |
|---|---|---|---|---|---|
| `throw_exception` (기본) | `BufferOverflowError`를 던진다 | 버퍼에 쓰지 않는다 | `@ERROR`가 있으면 그쪽으로 우회, 없으면 입력 플러그인으로 예외 전파 | 입력 플러그인에 따라 다름 (`in_tail`은 위치를 유지, 소켓 입력은 연결 종료) | 스트리밍 입력 일반 |
| `block` | `storable?`가 될 때까지 1초 간격으로 기다렸다가 다시 쓴다 | 기다리는 동안 보류 | 입력 스레드가 멈춘다 | 종료 중에 걸리면 예외로 바뀜 | 배치성 작업, 주로 `in_tail` |
| `drop_oldest_chunk` | 큐에서 가장 오래된 청크 하나를 purge한 뒤 다시 쓴다 | 새 이벤트를 받기 위해 오래된 청크를 버린다 | 영향 없음(버퍼가 비워지면 정상 진행) | 버린 청크의 데이터는 사라짐 | 최신 이벤트가 더 중요한 모니터링·메트릭 |

문서는 `block`을 BufferOverflowError를 피하려는 용도로 쓰지 말라고 명시합니다. "BufferOverflowError가 자주 난다면 목적지 용량이 트래픽을 감당하지 못한다는 뜻"이므로 목적지나 파이프라인을 먼저 고치고, 임시 대응으로는 `@ERROR` 레이블이나 secondary를 권합니다. 또 `block`은 `in_tail`에는 맞지만 소켓 기반 입력 플러그인은 이 동작을 가정하지 않습니다.

### 5.2 `throw_exception`에서 실제로 일어나는 일

기본값 `throw_exception`의 경로는 소스상 다음 순서입니다.

1. `write_guard`가 `failed to write data into buffer by buffer overflow action=:throw_exception` 경고를 남기고 예외를 다시 던집니다.
2. 이벤트 라우터(`event_router.rb`의 `emit_stream`)가 출력 플러그인의 예외를 잡아 `handle_emits_error`로 넘깁니다.
3. `<label @ERROR>`가 설정되어 있으면 `send an error event stream to @ERROR:` 경고를 남기고 해당 이벤트 스트림을 `@ERROR` 레이블로 보냅니다. 이 경우 입력 플러그인 입장에서는 출력이 성공한 것으로 보입니다.
4. `<label @ERROR>`가 없으면 `emit transaction failed:` 경고와 백트레이스를 남기고 예외를 입력 플러그인으로 다시 던집니다.

입력 플러그인별 결과는 다릅니다.

- **`in_tail`**: `in_tail/line_feeder.rb`의 `emit`이 `BufferOverflowError`를 잡아 false를 돌려줍니다. 그러면 `in_tail/io_handler.rb`는 읽은 줄을 버리지 않고 파일 위치(`pos_file`에 기록되는 오프셋)도 전진시키지 않습니다. 다음 알림에서 같은 줄을 다시 내보내려고 시도합니다. 공식 문서는 이를 "tail input stops reading new lines"로 설명합니다. 로그 파일 자체가 커지면서 쌓이고, 버퍼에 자리가 생기면 그때부터 다시 읽습니다.
- **`in_forward` 같은 소켓 입력**: 이벤트 라우터가 던진 예외가 연결 처리 코드까지 올라가 `unexpected error on reading data` 오류 로그를 남기고 연결을 닫습니다(`plugin_helper/server.rb`). `in_forward`는 이벤트를 버퍼에 넣은 뒤에 응답을 보내므로, 이 경우 보내는 쪽은 ack를 받지 못합니다. 재전송 여부는 보내는 클라이언트 설정에 맡겨집니다.

`<label @ERROR>`를 두면 입력 플러그인이 멈추지 않고 이벤트가 다른 목적지로 흘러가므로, "유실 없이 우회"에 가깝습니다. 다만 `@ERROR` 레이블의 출력도 자체 버퍼를 가지므로 그쪽 버퍼가 넘치지 않도록 별도 한도와 `overflow_action`을 정해 두어야 합니다.

### 5.3 `block`을 운영에서 쓸 때의 주의점

소스의 `block` 구현은 `@buffer.storable?`가 될 때까지 1초 간격으로 잠들었다가 다시 쓰기를 시도합니다. 이 동안 입력 플러그인의 스레드가 붙잡힙니다. Fluentd가 종료 중이면 `breaking block behavior to shutdown Fluentd` 오류 로그를 남기고 예외를 던지며 루프를 빠져나옵니다.

> 주의: 문서는 `block`을 BufferOverflowError를 피하려는 용도로 쓰지 말라고 명시한다. Buffer overflow가 반복된다면 목적지 용량이 트래픽을 감당하지 못한다는 신호이며, `block`은 그동안 입력 스레드를 붙잡고 있을 뿐이다.

기억할 점은 `block`이 오류를 없애는 게 아니라는 사실입니다. 버퍼가 비워지지 않으면 입력이 무한정 멈추고, `in_tail`이라면 읽지 못한 로그가 원본 파일에 계속 쌓입니다. 배치성 작업에서 처리량을 조절하는 용도로만 쓰고, 상시 고유입 파이프라인에서는 목적지 처리량이나 `total_limit_size`, 우회 경로를 먼저 손보는 편이 낫습니다.

### 5.4 `drop_oldest_chunk`의 함정

`drop_oldest_chunk`는 `@buffer.dequeue_chunk`로 큐의 가장 오래된 청크를 꺼내 purge하고, 자리가 생기면 다시 쓰기를 시도합니다. 이 동작에는 알아 둘 함정이 있습니다.

- **stage 청크와 flush 중인 청크는 버리지 않습니다.** 버릴 수 있는 것은 queue에 있는 청크뿐입니다. 예를 들어 `flush_mode lazy`와 `time` 청크 키 조합으로 모든 청크가 stage에 머물러 있고 queue가 비어 있다면, 버릴 청크가 없어 `no queued chunks to be dropped for drop_oldest_chunk` 오류 로그를 남기고 예외를 그대로 던집니다.
- **하나를 버리고도 자리가 부족하면 예외를 던지고, 버린 청크는 되돌리지 않습니다.** 공식 문서도 이 점을 명시합니다. 즉 한 번의 이벤트 쓰기에서 청크 하나가 버려진 뒤에도 쓰기가 거부될 수 있습니다.
- **버린 양은 지표로 남습니다.** `drop_oldest_chunk_count`가 증가하므로, 모니터링에서 이 값이 0이 아니면 데이터가 일부 버려지고 있다는 뜻으로 읽을 수 있습니다.

### 5.5 어떤 값을 골라야 하는가

| 상황 | 권장 | 이유 |
|---|---|---|
| 로그 유실을 최소화해야 하는 `in_tail` 수집 | `throw_exception` + `@ERROR` 레이블 (또는 `block` + 여유 있는 한도) | `in_tail`은 위치를 유지하므로 버퍼가 비면 이어 읽는다. `@ERROR`는 우회 목적지를 제공한다 |
| 소켓 입력(`in_forward` 등)을 받는 수집기 | `throw_exception` + `@ERROR` | `block`은 소켓 입력을 염두에 두지 않는다. `@ERROR`가 없으면 연결이 끊긴다 |
| 메트릭·모니터링처럼 최신 이벤트가 중요한 파이프라인 | `drop_oldest_chunk` | 오래된 이벤트를 버리고 새 이벤트를 유지하는 문서의 권장 용도 |
| 배치성 작업, 처리량을 조절하고 싶을 때 | `block` (한도와 함께) | 입력을 잠시 멈춰 처리 속도를 맞춘다 |
| 그냥 오류를 없애고 싶을 때 | 어느 것도 단독 해법이 아님 | 공식 문서는 목적지 용량·성능 개선을 먼저 권한다 |

---

## 6. 진단 절차: 로그와 지표로 원인 좁히기

### 6.1 1단계: 로그에서 순서 읽기

먼저 로그에서 버퍼 관련 줄만 시간 순서대로 뽑습니다. 설치 형태에 따라 로그 경로가 다르므로 환경에 맞게 바꿉니다(예: `/var/log/td-agent/td-agent.log`, `/var/log/fluent/fluentd.log`).

```bash
grep -E "buffer overflow|buffer space has too many data|failed to flush the buffer|Hit limit for retries|dropping all chunks|evacuated to|unexpected error on reading data" /var/log/fluent/fluentd.log | tail -n 100
```

읽는 순서는 다음과 같습니다.

1. `failed to flush the buffer.`가 먼저 반복되고 뒤에 `buffer overflow`가 나오면, 원인은 출력 대상이나 재시도 설정입니다.
2. `buffer overflow`만 있고 그 앞에 flush 실패가 없다면, 유입 대비 flush 설정(2.3절, 3.2절)이나 카디널리티(3.3절)를 봅니다.
3. 같은 시각에 `can't create buffer file`이 보이면 3.5절의 파일 생성 실패입니다.
4. `Hit limit for retries.`가 보이면 이미 큐 정리가 일어난 뒤이므로, 4.3절의 피난 파일 여부를 확인합니다.

### 6.2 2단계: monitor_agent 지표로 버퍼 상태 보기

`in_monitor_agent`를 켜면 각 출력 플러그인의 버퍼 수치를 JSON으로 읽을 수 있습니다. `include_retry true`를 주면 재시도 상태(`steps`, `next_time`)도 함께 나옵니다.

```xml
<source>
  @type monitor_agent
  bind 127.0.0.1
  port 24220
  include_retry true
</source>
```

```bash
curl -s http://127.0.0.1:24220/api/plugins.json | jq '.plugins[] | select(.plugin_category == "output") | {
  plugin_id, type,
  buffer_stage_length, buffer_queue_length,
  buffer_total_queued_size, buffer_available_buffer_space_ratios,
  retry_count, retry, drop_oldest_chunk_count
}'
```

값의 형태는 다음과 같습니다(아래 값은 형식을 보여 주기 위한 예시입니다).

```json
{
  "plugin_id": "out_forward_app",
  "type": "forward",
  "buffer_stage_length": 12,
  "buffer_queue_length": 3,
  "buffer_total_queued_size": 418381824,
  "buffer_available_buffer_space_ratios": 61.1,
  "retry_count": 4,
  "retry": { "steps": 4, "next_time": "2027-01-01T09:18:07+09:00" },
  "drop_oldest_chunk_count": 0
}
```

주요 필드의 의미는 다음과 같습니다.

| 필드 | 의미 | 해석 |
|---|---|---|
| `buffer_stage_length` | stage에 있는 청크 수 | 이 값이 크고 queue는 작으면 flush 조건에 걸리지 못한 청크가 많다는 뜻 |
| `buffer_queue_length` | queue에 있는 청크 수 | 이 값이 줄지 않으면 출력 대상이 느리거나 실패 중 |
| `buffer_total_queued_size` | `stage_size + queue_size` (바이트) | `total_limit_size`와 비교한다 |
| `buffer_available_buffer_space_ratios` | 남은 공간 비율(%, 소수 첫째 자리) | 0에 가까워지면 overflow 직전 |
| `buffer_queue_byte_size` / `buffer_stage_byte_size` | queue와 stage 각각의 바이트 | 어느 쪽이 한도를 채우는지 구분할 때 쓴다 |
| `retry_count` | 지금까지 누적된 flush 오류 횟수 | 계속 증가하면 재시도 중 |
| `retry.steps` / `retry.next_time` | 현재 재시도 횟수와 다음 재시도 시각 | `next_time`이 미래면 대기 상태 |
| `drop_oldest_chunk_count` | `drop_oldest_chunk`로 버린 청크 수 | 0이 아니면 데이터가 버려진 뒤 |
| `rollback_count` | 청크가 queue로 되돌아간 횟수 | 재시도·delayed commit 타임아웃과 함께 늘어난다 |

`buffer_available_buffer_space_ratios`가 낮은데 `buffer_queue_length`는 0이나 1이라면, 큐에 청크가 안 쌓여 있다는 이유로 "문제없다"고 판단하면 안 됩니다. 2.4절처럼 stage에 잘게 흩어진 청크가 한도를 채우는 경우가 있습니다.

### 6.3 3단계: 파일 버퍼 디렉터리와 OS 자원 확인

파일 버퍼를 쓴다면 버퍼 경로의 크기와 파일 수, 디스크, 파일 디스크립터를 함께 봅니다.

```bash
du -sh /var/log/fluent/buffer/* 2>/dev/null
ls -1 /var/log/fluent/buffer/out_forward_app | wc -l
df -h /var/log/fluent/buffer
ulimit -n
ls /proc/<fluentd_pid>/fd | wc -l
```

- 버퍼 디렉터리가 `total_limit_size` 수준이고 파일 수가 많으면, 2.5절의 용량 산정과 3.3절의 카디널리티를 다시 계산합니다.
- `df`에 여유가 없거나 `ls /proc/<pid>/fd | wc -l`이 `ulimit -n`에 근접하면 3.5절의 파일 생성 실패를 먼저 해결합니다.
- 피난 파일이 `${root_dir}/buffer/${plugin_id}/`에 있는지 확인합니다. 있으면 재시도 한도 도달로 큐가 정리된 뒤이며, 4.3절의 절차로 복구 여부를 판단합니다.

### 6.4 증상별 판단 표

| 로그·지표 증상 | 의심 원인 | 다음 조치 |
|---|---|---|
| `failed to flush the buffer.` 반복 뒤 `buffer overflow` | 출력 대상 지연·장애 | 대상 복구, `error` 필드 확인, `retry_max_interval`로 재시도 간격 상한 설정, secondary 또는 `@ERROR` 검토 |
| `Hit limit for retries. dropping all chunks` | 재시도 한도 도달 | 피난 파일 확인(v1.19 이상), `retry_timeout`·`retry_forever`·secondary 정책 재검토 |
| `buffer_stage_length`가 크고 `buffer_queue_length`는 작음 | `time` 키의 `lazy` flush, `timekey_wait`, 청크 키 카디널리티, 큐 길이 제한 | `flush_mode interval` + `flush_interval` 명시, 청크 키 축소, `timekey_wait` 조정 |
| `buffer_queue_length`가 줄지 않고 `retry.steps`가 증가 | 출력 대상이 느리거나 실패 중 | 대상 응답 시간과 오류 확인, `flush_thread_count`·`workers` 조정 |
| `buffer flush took longer time than slow_flush_log_threshold` 동반 | 청크 하나 flush가 20초 초과 | 대상 응답 시간·타임아웃·배치 크기(`chunk_limit_size`) 점검 |
| `can't create buffer file` 메시지 | fd·디스크·권한 | 6.3절 자원 점검, `queued_chunks_limit_size`로 큐 청크 수 제한 |
| `BufferChunkOverflowError: a N bytes record ...` | 레코드 하나가 `chunk_limit_size` 초과 | `chunk_limit_size` 상향 또는 큰 레코드 분리 |
| `drop_oldest_chunk_count` 증가 | `drop_oldest_chunk`가 동작 | 유실 허용 여부 확인, 목적지 처리량 개선 |

---

## 7. 해결 설정과 적용 순서

### 7.1 순서: 원인, 우회, 용량

공식 문서의 우선순위는 "목적지 문제를 해결하는 것이 먼저, 용량 증설은 시간을 버는 대응"입니다. 실무에서도 다음 순서가 안전합니다.

1. **원인 확인**: 로그에서 `failed to flush the buffer.`와 `error=` 필드를 확인해 출력 대상 장애인지, flush 설정인지, 자원 문제인지 가립니다.
2. **유실 방지 장치**: `@ERROR` 레이블이나 `<secondary>`를 두어 넘친 이벤트가 사라지는 대신 우회하게 합니다.
3. **처리량 조정**: `flush_mode`, `flush_interval`, `flush_thread_count`, `workers`, `chunk_limit_size`를 점검합니다.
4. **용량 조정**: 위 조치로도 부족할 때 `total_limit_size`를 늘리고, 디스크·메모리 한도와 `evacuate_limit_size`를 함께 정합니다.

### 7.2 파라미터별 영향 정리

| 파라미터 | 바꾸면 달라지는 것 | 주의점 |
|---|---|---|
| `flush_mode interval` + `flush_interval` | `time` 청크 키에서도 시간 기준으로 flush | 둘을 함께 명시해야 한다. `flush_mode` 없이 `flush_interval`만 쓰면 무시된다 |
| `flush_thread_count` | 병렬 flush 수 | 늘리면 `queued_chunks_limit_size` 기본값도 같이 늘어난다(명시하지 않은 경우) |
| `workers` (`<system>`) | 워커 프로세스 수 | 워커마다 버퍼 인스턴스가 따로 생겨 한도·사용량이 워커 수만큼 커질 수 있다. 파일 버퍼는 멀티 워커에서 디렉터리 경로 설정이 필요하다 |
| `chunk_limit_size` | 청크 하나의 크기 | 작게 하면 flush 빈도와 파일 수가 늘고, 크게 하면 `BufferChunkOverflowError` 위험은 줄지만 늦게 flush된다 |
| `total_limit_size` | 버퍼 전체 한도 | 메모리 버퍼는 프로세스 메모리, 파일 버퍼는 디스크 용량 안에서 정한다 |
| `queued_chunks_limit_size` | 큐에 둘 청크 수 상한 | 작게 하면 큐 대신 stage에 남아 flush 기회를 기다린다 |
| `compress gzip` / `zstd` | 버퍼 청크를 압축 저장 | 같은 한도에 더 많은 이벤트를 담지만 압축 CPU가 든다. 압축률은 로그 내용에 따라 다르다 |
| `timekey` / `timekey_wait` | `time` 키 청크가 flush 후보가 되는 시점 | 크면 그만큼 오래 stage에 머문다 |
| `retry_max_interval` | 지수 백오프 간격 상한 | 장애가 길어질 때 재시도 간격이 몇 시간으로 벌어지는 것을 막는다 |
| `retry_timeout` | 재시도 총 기간 | 너무 짧으면 일시 장애에도 큐가 정리된다. 피난 기능이 있어도 복구 부담이 늘어난다 |
| `retry_secondary_threshold` | secondary 전환 시점 | 기본 0.8은 기본 `retry_timeout 72h`와 함께면 너무 늦다 |
| `evacuate_limit_size` | 한도 도달 시 피난할 파일 총량 | `nil`은 무제한, `0`은 피난 비활성화. `@id`를 지정해야 디렉터리가 안정적이다 |

### 7.3 설정 예시

아래는 `in_tail`로 JSON 로그를 읽어 `out_forward`로 보내는 파이프라인에 파일 버퍼, 재시도 상한, secondary, `@ERROR` 레이블을 함께 둔 예시입니다. 값은 설명용이며 운영 트래픽과 디스크 크기에 맞춰 조정해야 합니다.

```xml
<system>
  root_dir /var/lib/fluent
  emit_error_log_interval 30s
</system>

<source>
  @type monitor_agent
  bind 127.0.0.1
  port 24220
  include_retry true
</source>

<source>
  @type tail
  path /var/log/app/*.log
  pos_file /var/log/fluent/pos/app.pos
  tag app.log
  <parse>
    @type json
  </parse>
</source>

<match app.log>
  @type forward
  @id out_forward_app
  <server>
    host log-collector.internal
    port 24224
  </server>
  <buffer time>
    @type file
    path /var/log/fluent/buffer/out_forward_app
    timekey 1m
    timekey_wait 1m
    flush_mode interval
    flush_interval 5s
    flush_thread_count 4
    chunk_limit_size 16m
    total_limit_size 8g
    queued_chunks_limit_size 8
    compress gzip
    overflow_action throw_exception
    retry_wait 1s
    retry_max_interval 1m
    retry_timeout 24h
    retry_secondary_threshold 0.5
    evacuate_limit_size 2g
  </buffer>
  <secondary>
    @type secondary_file
    directory /var/log/fluent/error
    basename forward_app
  </secondary>
</match>

<label @ERROR>
  <match **>
    @type file
    path /var/log/fluent/overflow/app_overflow
    append true
    <buffer time>
      @type file
      path /var/log/fluent/buffer/error_overflow
      timekey 1h
      timekey_wait 5m
      flush_mode interval
      flush_interval 30s
      total_limit_size 4g
      overflow_action drop_oldest_chunk
    </buffer>
    <format>
      @type json
    </format>
  </match>
</label>
```

이 예시에서 각 부분의 역할은 다음과 같습니다.

- `flush_mode interval`과 `flush_interval 5s`를 함께 명시해 `timekey 1m`을 쓰면서도 5초 간격으로 flush합니다. `timekey_wait 1m`이므로 구간 종료 후 최대 1분까지 기다립니다.
- `flush_thread_count 4`, `queued_chunks_limit_size 8`로 큐에 청크를 어느 정도 쌓아 두고 병렬로 비웁니다.
- `retry_max_interval 1m`으로 재시도 간격이 무한정 벌어지지 않게 하고, `retry_timeout 24h`와 `retry_secondary_threshold 0.5`로 12시간 시점부터 secondary 파일로 넘깁니다.
- `root_dir`을 `/var/lib/fluent`로 지정해 피난 디렉터리(`${root_dir}/buffer/out_forward_app/`)와 백업 디렉터리가 `/tmp`에 있지 않게 했습니다. 버퍼 경로(`/var/log/fluent/buffer/out_forward_app`)와 겹치지 않게 잡은 것입니다.
- `overflow_action throw_exception`과 `@ERROR` 레이블 조합으로, 넘친 이벤트는 유실 대신 `@ERROR`의 파일로 흘려보냅니다. `@ERROR` 쪽 버퍼는 자체 한도(`4g`)와 `drop_oldest_chunk`를 두어, 우회 경로가 다시 넘쳐 원래 파이프라인을 막지 않게 했습니다.
- `emit_error_log_interval 30s`는 `emit transaction failed:` 같은 반복 경고를 30초 간격으로 제한합니다.

### 7.4 적용 후 확인

설정을 바꾼 뒤에는 다음을 확인합니다.

- 새 `buffer overflow` 경고가 멈추고 `buffer_available_buffer_space_ratios`가 안정적으로 회복되는지
- `retry_count`와 `retry.steps`가 더 이상 증가하지 않고 `retry succeeded.`가 찍히는지
- `drop_oldest_chunk_count`가 0으로 유지되는지
- `Hit limit for retries.` 후 피난 파일이 생겼다면 원인 조치 뒤 4.3절 절차로 복구했는지

---

## 8. 재발 방지 체크리스트와 정리

| 확인 항목 | 기준 | 확인 방법 |
|---|---|---|
| 출력 대상 상태 | 재시도 중이 아닌가 | `failed to flush the buffer.` 로그, `retry.steps` |
| 버퍼 종류 | 영속성이 필요한 출력은 file인가 | `<buffer>`의 `@type`, `buf_memory` 기본 512MB |
| `total_limit_size` | 유입 속도 × 허용 장애 시간보다 큰가 | 2.5절 계산 예시와 실제 유입량 |
| `flush_mode`와 `flush_interval` | `time` 키에서 `lazy`가 의도인가 | 설정과 시작 로그의 무시 경고 |
| 청크 키 | 카디널리티가 높은 필드를 키로 쓰지 않았는가 | `many chunk keys` 경고, `buffer_stage_length` |
| `queued_chunks_limit_size` | 큐 청크 수가 상한에 막혀 있지 않은가 | `buffer_queue_length`와 설정값 비교 |
| 재시도 간격 | `retry_max_interval`이 있는가 | `next_retry_time` 간격 |
| 재시도 한도 | `retry_timeout`·`evacuate_limit_size`·`root_dir`를 정했는가 | 설정과 피난 디렉터리 |
| 우회 경로 | `@ERROR` 또는 secondary가 있는가 | `send an error event stream to @ERROR:` 로그 |
| `overflow_action` | 입력 플러그인과 상황에 맞는가 | `action=` 필드와 5.5절 표 |
| OS 자원 | fd·디스크·권한에 여유가 있는가 | 6.3절 명령 |

> 요약: 이 오류는 결과 문구다. 로그에서 `failed to flush the buffer.`가 먼저 있었는지, `buffer_stage_length`와 `buffer_queue_length` 중 어디가 차 있는지, 예외 메시지가 정말 공간 부족인지를 순서대로 확인한 뒤 `overflow_action`, `retry_*`, `@ERROR`·secondary, 용량 순으로 조정한다.

정리하면, `buffer space has too many data`는 `Buffer#write` 입구에서 `stage + queue` 사용량이 `total_limit_size` 이상일 때만 나오는 예외 메시지입니다. 이 문구를 보면 (1) 직전에 출력 대상이 실패해 재시도 상태였는지, (2) flush 설정과 청크 키 때문에 stage가 차고 있지는 않은지, (3) 예외 메시지가 정말 공간 부족인지(파일 생성 실패나 `BufferChunkOverflowError`가 아닌지)를 순서대로 확인하고, 그다음에 `overflow_action`, `retry_*`, `@ERROR`·secondary, 용량 순으로 손보는 것이 안전합니다. `total_limit_size`는 마지막 카드로 두는 편이 좋습니다.

---

### 참고 문서

- Fluentd Buffer Plugins 개요: https://docs.fluentd.org/buffer
- Fluentd Config: Buffer Section: https://docs.fluentd.org/configuration/buffer-section
- Fluentd Output Plugins (overflow_action, retry, secondary): https://docs.fluentd.org/output
- Fluentd Troubleshooting Guide: https://docs.fluentd.org/troubleshooting-guide
- Fluentd v1.20.1 릴리스: https://github.com/fluent/fluentd/releases/tag/v1.20.1
- Fluentd v1.20.1 `lib/fluent/plugin/buffer.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/buffer.rb
- Fluentd v1.20.1 `lib/fluent/plugin/output.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/output.rb
- Fluentd v1.20.1 `lib/fluent/plugin_helper/retry_state.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin_helper/retry_state.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_tail/line_feeder.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_tail/line_feeder.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_tail/io_handler.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_tail/io_handler.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_forward.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_forward.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_monitor_agent.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_monitor_agent.rb
- Fluentd v1.20.1 `lib/fluent/plugin/buf_file.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/buf_file.rb
- Fluentd v1.20.1 `lib/fluent/plugin/buffer/file_chunk.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/buffer/file_chunk.rb
- Fluentd v1.20.1 `lib/fluent/root_agent.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/root_agent.rb
- Fluentd v1.20.1 `lib/fluent/event_router.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/event_router.rb
- Fluentd v1.0.0 `lib/fluent/plugin/buffer.rb` (메시지 문자열 비교): https://github.com/fluent/fluentd/blob/v1.0.0/lib/fluent/plugin/buffer.rb
- Fluentd v0.12.43 `lib/fluent/buffer.rb` (구버전 파라미터 비교): https://github.com/fluent/fluentd/blob/v0.12.43/lib/fluent/buffer.rb
