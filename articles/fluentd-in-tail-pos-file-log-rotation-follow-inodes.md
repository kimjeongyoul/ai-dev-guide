# [로그 심화] Fluentd in_tail 로그 수집이 멈췄을 때: pos_file, 로그 로테이션, follow_inodes 점검

Fluentd로 애플리케이션 로그를 수집하다 보면 **프로세스는 살아 있고 에러도 없는데 특정 파일의 새 로그만 검색되지 않는 순간**이 옵니다. 파일은 분명히 커지고 있는데 Fluentd에는 아무 일도 일어나지 않고, 재시작하면 그제서야 밀린 로그가 쏟아지기도 합니다. 반대로 재시작한 뒤 같은 로그가 두 번 들어오거나, 로테이션 직후 몇 줄이 사라지기도 합니다.

`in_tail`은 `tail -F`처럼 단순해 보이지만 내부에서는 파일 목록 새로고침, 파일별 inotify 감시자, 바이트 위치 기록, 로테이션 판정, 이전 파일 유지 시간이 각각 다른 주기와 조건으로 맞물려 동작합니다. 그래서 "수집이 멈췄다"는 증상 하나에도 원인은 파일을 더 이상 찾지 못한 것, 찾았지만 위치가 어긋난 것, 읽었지만 파서가 버린 것, 버퍼가 막아 위치 갱신을 멈춘 것 등 여러 갈래가 있습니다.

본 아티클에서는 Fluentd v1.20.1 소스와 공식 문서를 기준으로 `in_tail`이 파일 목록을 다시 만드는 방식(`refresh_interval`, `exclude_path`, `limit_recently_modified`), `pos_file`의 실제 형식과 `follow_inodes`에 따른 키 차이, rename과 copytruncate 로테이션을 판정하는 신호와 `rotate_wait`, `read_from_head`, `emit_unmatched_lines`, 버퍼·권한·파일 디스크립터·inotify에서 수집이 멈추는 경로, 그리고 로그와 `pos_file`로 원인을 좁히는 절차를 분석합니다.

이 글의 근거는 2027-01-02에 확인한 Fluentd 최신 릴리스 v1.20.1(2026-10-26 공개) 소스(`in_tail.rb`와 `in_tail/` 아래 파일들)와 공식 문서(docs.fluentd.org의 tail 입력, Linux Capability, Logging, Monitor Agent, Troubleshooting Guide, Multiline Parser 문서)입니다. 필자가 별도의 장애 재현이나 부하 실험을 수행한 결과는 없으며, 본문의 기본값과 동작 설명은 모두 문서와 소스에 정의된 내용입니다. 설정 예시는 설명용이므로 운영에 적용하기 전에 대상 버전에서 동작을 확인해야 합니다. 소스 인용은 설명에 필요한 부분만 줄여 옮긴 발췌입니다.

이 블로그에는 Fluentd 입문·설치 글([Fluentd 시작하기](https://find-marshmello.tistory.com/14), [Windows 설치 가이드](https://find-marshmello.tistory.com/15), [Linux 설치 가이드](https://find-marshmello.tistory.com/16), [Fluentd 예제](https://find-marshmello.tistory.com/18))과 [로그 심화] Fluentd 구조화 로그 파이프라인 글([Fluentd와 구조화 로그(JSON) 파이프라인](https://find-marshmello.tistory.com/308)), [Fluentd buffer space has too many data 해결](https://find-marshmello.tistory.com/317)이 이미 있습니다. 버퍼 오류 자체의 진단은 317번 글이 자세히 다루므로, 이 글은 `in_tail`이 파일을 놓치거나 위치가 어긋나는 문제와 버퍼가 수집을 멈추게 하는 접점에 초점을 맞춥니다. 기존 글은 수정하지 않았습니다.

---

## 1. 수집이 멈췄을 때 먼저 나누는 네 가지 증상

### 1.1 증상별로 원인이 다르다

"로그가 안 들어온다"는 말은 `in_tail` 관점에서 네 가지로 나뉩니다. 어느 갈래인지에 따라 볼 파일과 명령이 달라집니다.

| 증상 | 확인 지점 | 대표 원인 |
|---|---|---|
| 새 파일이 생겼는데 수집되지 않는다 | `tracked_file_count`, 디버그 로그의 `target` 목록 | `refresh_interval` 대기, glob 패턴 불일치, `exclude_path`, `limit_recently_modified`, 디렉터리 권한 |
| 파일은 있지만 시작 시점 이후 내용이 없다 | `following tail of` 로그, `pos_file` | `read_from_head` 기본값, 시작 시 파일 끝에서 출발, `pos_file`의 어긋난 위치 |
| 로테이션 뒤부터 안 들어온다 | `detected rotation of` 로그, `rotated_file_count` | logrotate `nocreate`, inode 추적과 `follow_inodes` 설정, `rotate_wait` |
| 읽는 것 같은데 이벤트가 이상하거나 멈춘다 | `failed to flush the buffer.`, `pattern not matched`, 파서 경고 | 버퍼 오버플로, `unmatched_lines` 처리, `max_line_size` 초과, 권한 오류, inotify 한계 |

1.1절 표의 지표 이름은 `in_tail`이 `in_monitor_agent`에 노출하는 통계 필드입니다. 이 필드들은 `statistics` 메서드가 `input` 아래에 넣는 값이고, `in_monitor_agent`가 플러그인 정보에 합쳐서 보여 줍니다.

### 1.2 로그에서 먼저 찾을 문구

`in_tail`은 조용히 멈추는 대신 대개 경고를 남깁니다. 다만 한 번 찍힌 뒤 반복되지 않거나, 다른 플러그인 경고에 묻히기 쉬워서 찾을 문자열을 미리 정해 두는 편이 좋습니다.

| 로그 문구 (소스의 메시지) | 소스 위치 (v1.20.1) | 의미와 다음 확인 |
|---|---|---|
| `following tail of <path>` | `in_tail/io_handler.rb` | 실제로 파일 핸들을 열어 따라 읽기 시작했다. 이 줄이 없으면 파일이 감시 목록에 없다 |
| `PATH unreadable. It is excluded and would be examined next time.` | `in_tail/dir_watcher.rb` | 파일 읽기 권한이 없다. 다음 새로고침에서 다시 검사한다 |
| `Skip <path> because '<dir>' lacks execute permission.` | `in_tail.rb` | 상위 디렉터리에 실행 권한이 없다. 설정 검증 시점에 경고한다 |
| `detected rotation of <path>; waiting N seconds` | `in_tail.rb` | 로테이션을 감지하고 `rotate_wait` 동안 이전 파일을 더 읽는다 |
| `Could not follow a file (inode: ...) because an existing watcher for that filepath follows a different inode: ...` | `in_tail/dir_watcher.rb` | 같은 경로에 다른 inode를 보는 감시자가 남아 새 파일을 따라가지 못했다. 재시작이 필요할 수 있다 |
| `Skip update_watcher because watcher has been already updated by other inotify event` | `in_tail.rb` | 같은 로테이션에 대한 inotify 이벤트가 중복 도착해 두 번째 갱신을 건너뛰었다 |
| `pattern not matched: "..."` | `in_tail/line_feeder.rb` | 파서가 줄을 해석하지 못해 기본값으로 버렸다. `emit_unmatched_lines`로 확인할 수 있다 |
| `got incomplete line before first line from <path>` | `in_tail/line_feeder.rb` | 멀티라인 파서의 첫 줄 패턴에 맞지 않는 줄이 먼저 왔다. 기본값으로 버린다 |
| `received line length is longer than N` | `in_tail/io_handler.rb` | `max_line_size`보다 긴 줄을 건너뛰었다 |
| `in_tail worker parsing is unavailable; using synchronous parsing (...)` | `in_tail.rb` | `num_threads`를 2 이상 줬지만 조건이 맞지 않아 이벤트 루프에서 동기 파싱한다 |
| `Too many directories to watch: ...` | `in_tail/dir_watcher.rb` | `enable_dir_watcher`의 감시 디렉터리가 `dir_watcher_limit`을 넘어 일부를 돌아가며 감시한다 |

표의 문구는 소스에 정의된 문자열이고, 실제 로그에서는 타임스탬프와 `#0` 같은 프로세스 번호, 필드 포맷이 앞뒤에 붙습니다. 예를 들어 `Could not follow` 경고는 마지막에 "If you keep getting this message, please restart Fluentd."라는 안내가 이어집니다.

### 1.3 디버그 로그로 감시 대상과 현재 대상을 비교한다

`<source>`에 `@log_level debug`를 주면 60초마다 도는 새로고침 결과가 남습니다. 이때 `tailing paths: target = ... | existing = ...` 줄이 핵심입니다. `target`은 이번 새로고침에서 패턴과 조건에 맞아 찾은 파일 목록이고, `existing`은 지금 감시자가 붙어 있는 파일의 inode와 경로 목록입니다.

```text
<source>
  @type tail
  @label @TAIL
  @log_level debug
  path /var/log/order-api/*.log
  pos_file /var/fluentd/pos/order-api.pos
  tag app.order
  <parse>
    @type json
  </parse>
</source>
```

디버그 로그를 켜면 `in_tail: change of /var/log/order-api requested to refresh watchers` 같은 디렉터리 이벤트와 `tailing paths: target = ... | existing = ...` 줄을 함께 볼 수 있습니다. `target`에 파일이 없으면 패턴이나 필터 문제이고, `target`에는 있는데 `existing`에 없거나 `following tail of`가 그 경로에 대해 한 번도 찍히지 않았다면 시작 단계의 설정 오류나 권한 문제를 봅니다.

---

## 2. in_tail이 파일을 따라가는 구조

### 2.1 파일 목록은 refresh_interval마다 다시 만든다

`in_tail`은 시작할 때와 `refresh_interval`(기본 60초)마다 `refresh_watchers`를 실행합니다. 이때 설정의 `path`를 현재 시각으로 확장하고(strftime), 필요하면 glob으로 펼친 뒤, 필터를 통과한 파일만 감시 대상으로 삼습니다. 경로에 `*`나 strftime이 없어도 파일이 아직 없으면 목록에서 빠졌다가, 다음 새로고침 때 파일이 생겼으면 새로 추가됩니다.

```text
1) path 확장: strftime 치환 후 use_glob?이면 Dir.glob
2) 파일 조건 검사: 디렉터리 제외, 읽기 가능 여부, limit_recently_modified
3) exclude_path 확장 후 제외
4) File.exist? 확인 후 inode를 읽어 target 목록 구성
5) follow_inodes이면 inode, 아니면 경로를 키로 기존 감시자와 비교
6) 빠진 대상은 stop_watchers, 새 대상은 start_watchers
```

이 흐름에서 실무에 자주 걸리는 부분은 다음과 같습니다.

- glob은 기본값 `glob_policy backward_compatible`에서 `*`만 특수문자로 해석합니다. `?`와 `[]`는 `extended`, `{}`는 `always`로 바꿔야 패턴으로 동작합니다.
- `path`는 기본 구분자가 쉼표(`,`)라서 여러 경로를 한 줄에 쓸 수 있지만, `exclude_path`는 문서에 따라 항상 쉼표로 나뉩니다. `path_delimiter`를 바꿔도 `exclude_path`에는 적용되지 않습니다.
- 파일이 있어도 읽기 권한이 없거나(`File.readable?`이 false) 상위 디렉터리에 실행 권한이 없으면 목록에서 빠지거나 경고가 남습니다. `check_dir_permission`은 설정 시점에 상위 디렉터리의 실행 권한을 미리 검사해 경고합니다.
- `limit_recently_modified`를 지정하면 glob으로 찾은 파일 중 수정 시각이 (현재 시각 - 지정 시간)보다 오래된 파일을 대상에서 뺍니다. `File.mtime` 기준이며, 대상에서 빠진 파일은 mtime이 갱신되어 다음 새로고침에서 조건을 통과할 때 다시 잡힙니다.

### 2.2 파일별 감시자와 읽기 핸들

감시 대상 하나마다 `TailWatcher`가 하나 생깁니다. `TailWatcher`에는 파일 상태 변화를 받는 `StatWatcher`(Linux에서는 inotify)와 1초마다 깨우는 `TimerTrigger`가 붙습니다. 두 감시자는 모두 `on_notify`를 부르고, `on_notify`는 경로에 대해 `stat`을 수행해 로테이션 여부를 판정한 뒤 실제 읽기를 수행합니다.

- `enable_stat_watcher`(기본 true)가 파일별 `StatWatcher`를 켭니다.
- `enable_watch_timer`(기본 true)가 파일별 1초 타이머를 켭니다. inotify가 있는 시스템에서 파일이 아주 많으면 이 타이머를 끄는 것이 CPU와 I/O를 줄이는 공식 문서의 안내입니다. 단, 둘 다 false로 두면 설정 오류로 거부됩니다.
- `enable_dir_watcher`(1.20.0, 기본 false)는 개별 파일이 아니라 패턴이 가리키는 디렉터리를 감시해 새 파일을 더 빨리 발견합니다. 디렉터리 이벤트는 1초 동안 모아 한 번만 새로고침을 요청하고, 주기 새로고침은 계속 유지됩니다. 감시 디렉터리가 `dir_watcher_limit`(기본 100)을 넘으면 주기 새로고침마다 감시 구간을 돌립니다.

읽기 자체는 `IOHandler`가 맡습니다. 한 번의 `readpartial`로 최대 64KiB(`BYTES_TO_READ`)를 읽어 줄바꿈 단위로 쪼갠 뒤, `read_lines_limit`(기본 1000줄)에 닿으면 다음 알림에서 이어 읽습니다. **이벤트를 버퍼에 성공적으로 넘겼을 때만 파일 위치(`pe`)를 갱신합니다.** 줄 끝이 아직 오지 않은 부분 줄은 위치에 포함하지 않아 다음 읽기나 재시작 때 다시 읽습니다.

```ruby
# lib/fluent/plugin/in_tail/io_handler.rb (v1.20.1 발췌)
received = @receive_lines.call(@lines, @watcher)
if received
  @watcher.pe.update_pos(io.pos - @fifo.reading_bytesize)
  @lines.clear
else
  # 버퍼가 넘쳐 거부된 경우: 줄을 버리지 않고 위치도 옮기지 않는다
  @pending_read_more ||= read_more
  read_more = false
end
```

이 코드에서 `received`가 false인 경우는 `LineFeeder#emit`이 `BufferOverflowError`를 잡았을 때입니다. 즉 버퍼가 가득 차 있으면 `in_tail`은 줄을 버리지 않고 위치도 전진시키지 않으므로, 파일 크기와 `pos_file`의 위치가 벌어지면서 수집이 멈춘 것처럼 보입니다. 이 동작은 [Fluentd buffer space has too many data 해결](https://find-marshmello.tistory.com/317) 글에서 더 자세히 다뤘습니다.

### 2.3 시작 시 어디부터 읽는지 정하는 세 갈래

`read_from_head`의 기본값은 false입니다. 하지만 시작 시 모든 파일을 무조건 끝에서 읽는 것은 아니고, `pos_file`의 기록과 현재 파일의 inode에 따라 세 갈래로 나뉩니다. 이 분기는 `TailWatcher#on_rotate`의 첫 호출에서 수행됩니다.

| 상황 (시작 시점) | 판정 | 읽기 시작 위치 |
|---|---|---|
| `pos_file`에 이 파일의 기록이 없다 (첫 실행, inode 0) | 새 파일로 간주 | `read_from_head true`면 0, false면 파일 크기(끝) |
| `pos_file`의 inode가 현재 파일과 같다 | 이어 읽기 | 저장된 위치. 단 파일 크기가 저장 위치보다 작으면 잘린 것으로 보고 0부터 |
| `pos_file`의 inode가 현재 파일과 다르다 | 로테이션된 새 파일로 간주 | 0부터 (저장 위치 무시) |

여기서 세 번째 줄은 `follow_inodes false`일 때 경로를 키로 기록을 찾았을 때의 이야기입니다. `follow_inodes true`는 기록을 inode로 찾기 때문에, **Fluentd가 꺼져 있는 동안 로테이션이 일어나 새 inode가 생기면 `pos_file`에 그 inode의 항목이 없습니다.** 그러면 첫 번째 줄의 "새 파일"로 판정되어 `read_from_head false`에서는 파일 끝부터 읽게 됩니다.

```text
# follow_inodes true + read_from_head false에서
# Fluentd가 꺼진 사이 rename 로테이션이 발생한 경우
- pos_file:  /var/log/app/app.log  <pos>  <old-inode>
- 시작 시 expand_paths: app.log의 inode는 new-inode
- PositionFile.load의 compact 단계에서 old-inode 항목이 제거됨
- @pf[new-inode]는 pos 0, inode 0인 새 항목으로 생성됨
- TailWatcher는 "기록 없음"으로 판정해 파일 끝에서 시작
```

이 표와 예시는 소스 흐름을 따라 정리한 것이며 직접 재현한 결과는 아닙니다. Fluentd 중단 중 로테이션이 잦은 환경이라면 `read_from_head true`를 쓸지 검토하거나, 중단 시간을 줄이고 재시작 직후 위치를 확인하는 편이 안전합니다.

또한 문서는 v1.14.3부터 `in_tail`이 시작 뒤에 새로 추가된 파일은 `read_from_head false`여도 자동으로 처음부터 읽는다고 설명합니다. `read_from_head`는 시작 시점에 이미 존재하던 파일에만 영향을 줍니다. 소스에서도 `TailWatcher`에 넘기는 값이 `!@startup || @read_from_head`로 계산됩니다. 반대로 `read_from_head true`는 시작 시 기존 파일을 처음부터 끝까지 읽으므로 파일이 크면 시작이 오래 걸리고, 공식 문서는 이를 피하려고 `skip_refresh_on_startup`을 함께 쓰라고 안내합니다.

---

## 3. pos_file: 형식, 키, 어긋나는 경우

### 3.1 pos_file 한 줄의 실제 형식

`pos_file`은 사람이 읽는 요약 파일이 아니라 고정 폭 위치 기록 파일입니다. `PositionFile`은 각 경로에 대해 한 줄을 만들고, 줄의 위치를 기억해 두었다가 그 자리에 16자리 16진수 두 개를 덮어씁니다.

```text
/var/log/order-api/app.log	000000000000a3f1	0000000000021b4c
/var/log/order-api/app.log.1	0000000000000000	000000000001f0aa
```

| 필드 | 폭 | 의미 |
|---|---|---|
| 경로 | 가변 | 감시 중인 파일 경로. 탭까지가 경로 |
| 위치 | 16자리 16진수 | 마지막으로 처리한 바이트 오프셋 |
| inode | 16자리 16진수 | 당시 파일의 inode 번호 |

항목을 그만 감시하게 되면 위치 자리에 `ffffffffffffffff`(`UNWATCHED_POSITION`)를 적습니다. 이 줄은 `pos_file_compaction_interval`에 의한 정리나 다음 시작 시점의 정리에서 제거됩니다. 해석할 수 없는 줄은 `Unparsable line in pos_file: <line>` 경고를 남기고 건너뜁니다. 같은 키가 두 번 나오면 `... already exists. use latest one: deleted ...` 경고 후 마지막 줄을 씁니다.

```ruby
# lib/fluent/plugin/in_tail/position_file.rb (v1.20.1 발췌)
class FilePositionEntry
  POS_SIZE = 16
  INO_OFFSET = 17
  INO_SIZE = 16
  LN_OFFSET = 33
  SIZE = 34

  def update(ino, pos)
    @file_mutex.synchronize {
      @file.pos = @seek
      @file.write "%016x\t%016x" % [pos, ino]
    }
    @pos = pos
    @inode = ino
  end
end
```

위치와 inode가 16진수인 이유는 이 항목을 자리마다 고정 폭으로 덮어쓰기 위해서입니다. 그래서 **`pos_file`을 실행 중에 텍스트 편집기로 고치면 파일 안의 오프셋(`@seek`)과 내용이 어긋나 다른 줄을 덮어쓸 수 있습니다.** 수정은 반드시 Fluentd를 멈춘 상태에서 해야 합니다.

### 3.2 follow_inodes에 따라 키가 경로에서 inode로 바뀐다

`PositionFile`은 `follow_inodes` 값에 따라 항목을 찾는 키를 바꿉니다.

```ruby
# position_file.rb (v1.20.1 발췌)
def [](target_info)
  if m = @map[@follow_inodes ? target_info.ino : target_info.path]
    return m
  end
  # 항목이 없으면 pos 0, inode 0으로 새 줄을 추가한다
end
```

- `follow_inodes false`(기본): 경로가 키입니다. 파일이 rename되어도 같은 경로 줄에 새 inode와 새 위치를 씁니다.
- `follow_inodes true`: inode가 키입니다. 로테이션으로 이름이 바뀐 파일은 이전 inode의 항목과 함께 계속 추적되고, 새 파일은 새 inode 항목을 받습니다.

이 차이가 2.3절의 시작 분기와 5장의 중복 수집 방지로 이어집니다. `follow_inodes true`는 `pos_file`이 없으면 설정 오류로 거부됩니다(`Can't follow inodes without pos_file configuration parameter`). 위치를 inode별로 저장할 곳이 없으면 동작할 수 없기 때문입니다.

### 3.3 시작 시 compaction과 pos_file_compaction_interval

Fluentd가 시작할 때 `PositionFile.load`는 먼저 `compact(existing_targets)`를 호출합니다. 이때 `existing_targets`는 현재 `path` 패턴으로 찾은 파일들의 키 집합입니다. 따라서 지금 패턴에 맞지 않는 파일의 항목은 시작 시점에 `pos_file`에서 지워집니다.

**이 동작은 "어제는 읽었지만 오늘은 패턴 밖으로 밀려난 파일"의 위치를 잃는다는 뜻이기도 합니다.** 예를 들어 날짜가 들어간 경로(`/var/log/app/%Y%m%d.log`)를 쓰고 자정에 새 파일이 생기면, 이전 날짜 파일 항목은 다음 시작 때 정리됩니다. 또한 `pos_file_compaction_interval`을 지정하면 실행 중에도 같은 정리를 주기적으로 수행해, `*` 패턴으로 많은 파일을 오가며 감시할 때 `pos_file`이 끝없이 커지는 것을 막습니다. 문서는 이 파라미터가 `pos_file`을 설정했을 때만 의미가 있다고 설명합니다.

### 3.4 pos_file이 어긋날 때 생기는 일

| 상황 | 소스상 동작 | 결과와 예방 |
|---|---|---|
| 같은 `pos_file`을 `in_tail` 두 개가 공유 | 같은 프로세스면 설정 시 `Other 'in_tail' plugin already use same pos_file path` 오류로 중단. 프로세스가 다르면 보호 없음 | 서로 위치를 덮어써 파일 손상. 문서도 공유를 금지한다. source마다 별도 `pos_file` |
| 실행 중 `pos_file` 삭제·이동 | 열어 둔 파일 디스크립터에 계속 쓰지만 경로에는 파일이 없음 | 재시작하면 기록이 없어 `read_from_head false`면 파일 끝부터. 삭제 전에 Fluentd를 멈춘다 |
| 실행 중 `pos_file` 직접 편집 | 메모리의 `@seek`와 inode가 그대로라 엉뚱한 자리를 덮어씀 | 파일 손상. 반드시 중지 후 수정 |
| `pos_file` 없이 `in_tail` 사용 | 경고 두 줄만 남기고 메모리 위치만 사용 | 재시작할 때마다 파일 끝에서 시작해 그 사이 로그를 잃는다 |
| `pos_file` 항목의 inode가 현재 파일과 다름 | `follow_inodes false`면 새 파일로 보고 0부터 읽음. `follow_inodes true`면 새 inode 항목이 없어 2.3절처럼 파일 끝에서 시작할 수 있음 | 저장 위치와 `stat`의 inode를 비교해 어느 쪽인지 확인 |
| 같은 inode인데 파일이 잘림 | 시작 시 파일 크기 < 저장 위치면 0부터 읽음. 실행 중이면 `RotateHandler`가 크기 감소로 로테이션 판정 | 시작 시의 잘림은 복구되지만, 실행 중 copytruncate 뒤 급격히 다시 커지면 신호를 놓칠 수 있다 |

### 3.5 pos_file을 16진수에서 읽는 방법

`pos_file`의 위치와 inode는 16진수라서 `stat`의 10진수 inode와 바로 비교되지 않습니다. 다음처럼 16진수를 10진수로 바꿔 현재 파일 크기, inode와 나란히 놓고 봅니다.

```bash
POS=/var/fluentd/pos/order-api.pos
LOG=/var/log/order-api/app.log

# pos_file 내용 (경로, 16진수 위치, 16진수 inode)
cat "$POS"

# 현재 파일의 inode와 크기
stat -c 'inode=%i size=%s' "$LOG"

# pos_file의 두 번째 필드(16진수 위치)를 10진수로 변환
awk -F '\t' '{printf "%s pos_dec=%d inode_dec=%d\n", $1, strtonum("0x"$2), strtonum("0x"$3)}' "$POS"
```

`awk`의 `strtonum`은 gawk 확장이므로 없는 환경에서는 `printf '%d\n' 0x000000000000a3f1`이나 파이썬 한 줄로 바꿔도 됩니다.

```bash
python3 - <<'PY'
line = "/var/log/order-api/app.log\t000000000000a3f1\t0000000000021b4c"
path, pos, ino = line.split("\t")
print(path, int(pos, 16), int(ino, 16))
PY
```

여기서 위치가 파일 크기보다 훨씬 뒤처져 있으면 `in_tail`이 읽지 못하고 있다는 뜻이고, 위치가 파일 크기와 같으면 최신까지 따라잡은 상태입니다. 위치가 파일 크기보다 큰데도 inode가 같다면 잘린 파일을 아직 복구하지 못한 상황일 수 있습니다.
---

## 4. 로그 로테이션: rename과 copytruncate

### 4.1 in_tail이 로테이션으로 보는 두 신호

`in_tail`은 별도의 로테이션 이벤트를 받지 않습니다. 파일 상태를 확인할 때마다 이전에 본 inode와 크기를 기억해 두고, 둘 중 하나라도 달라지면 로테이션으로 판정합니다.

```ruby
# lib/fluent/plugin/in_tail/tail_watcher.rb (v1.20.1 발췌)
def on_notify(stat)
  if stat.nil?
    inode = nil
    fsize = 0
  else
    inode = stat.ino
    fsize = stat.size
  end

  if @inode != inode || fsize < @fsize
    @on_rotate.call(stat)
  end
  @inode = inode
  @fsize = fsize
end
```

여기서 알 수 있는 사실은 다음과 같습니다.

- 판정 신호는 inode 변경, 또는 파일 크기가 이전에 본 크기보다 줄어든 경우입니다. 크기가 그대로이거나 늘어난 것만으로는 로테이션을 알 수 없습니다.
- `stat`이 실패하면(파일이 사라졌거나 권한 오류) inode를 nil로 두고 로테이션을 호출합니다. 새 파일이 곧바로 생기지 않으면 감시자가 경로를 잃거나 갱신 대기 상태가 됩니다.
- 크기 비교는 "마지막으로 알림을 받은 시점의 크기"와 이루어집니다. 그래서 copytruncate처럼 같은 inode에서 내용만 바뀌는 방식은 크기가 줄어든 순간을 잡아야 감지됩니다.

### 4.2 rename 방식: inode가 바뀌는 로테이션

가장 흔한 `logrotate` 기본 방식은 `app.log`를 `app.log.1`로 옮기고 새 `app.log`를 만드는 것입니다. 경로의 inode가 바뀌므로 첫 번째 신호에 걸립니다. 이때 `in_tail`은 이전 파일을 즉시 닫지 않고 `rotate_wait`(기본 5초) 동안 열어 둔 채 이어 읽으면서, 새 파일을 위한 감시자를 따로 만듭니다.

```ruby
# lib/fluent/plugin/in_tail.rb (v1.20.1 발췌, follow_inodes true 구간)
new_target_info = TargetInfo.new(path, new_inode)

if @follow_inodes
  new_position_entry = @pf[new_target_info]
  # refresh_watcher가 먼저 새 파일을 찾아 둔 경우에는 이 값이 0이 아니다
  if new_position_entry.read_inode == 0
    @tails[path] = setup_watcher(new_target_info, new_position_entry)
    @tails[path].on_notify
  end
else
  @tails[path] = setup_watcher(new_target_info, pe)
  @tails[path].on_notify
end

detach_watcher_after_rotate_wait(tail_watcher, pe.read_inode)
```

`@rotate_wait`가 필요한 이유를 공식 문서는 이렇게 설명합니다. 파일을 회전하는 동안 애플리케이션이 이전 파일에 아직 몇 줄을 더 쓸 수 있기 때문입니다. **이전 파일에 대한 참조를 `rotate_wait` 동안 유지해 늦게 도착한 줄을 읽은 뒤 새 파일로 완전히 넘어갑니다.** `detach_watcher_after_rotate_wait`는 일반적으로 `rotate_wait`초 뒤 한 번 실행되는 타이머를 걸고, 스로틀링(`read_bytes_limit_per_second` 또는 `<group>` 제한)이 켜져 있으면 1초마다 깨어나 스로틀 상태에서 이전 파일의 끝(eof)에 도달했고 `rotate_wait`가 지났을 때 닫습니다.

설정값 `rotate_wait`가 너무 짧으면 이전 파일에 늦게 쓰인 줄을 놓칠 수 있고, `open_on_every_update true`는 파일을 매번 열고 닫으므로 이 대기 없이 바로 닫습니다. 반대로 `rotate_wait`가 길어도 새 파일 읽기는 시작되므로 손실은 줄지만, 이전 파일 핸들과 감시자가 그만큼 오래 남습니다.

### 4.3 copytruncate 방식: inode가 그대로인 로테이션

`logrotate`의 `copytruncate`는 파일을 복사해 `.1`을 만든 뒤 원본 파일을 같은 inode 그대로 0바이트로 자릅니다. inode가 바뀌지 않으므로 `in_tail`은 크기가 줄어드는 신호만으로 이를 감지합니다.

```text
# copytruncate 직후 in_tail의 처리 (TailWatcher#on_rotate, 같은 inode 분기)
if inode == @pe.read_inode # truncated
  @pe.update_pos(0)
  @io_handler.close
end
```

이 방식에는 소스 구조상 피할 수 없는 함정이 셋 있습니다.

- **복사와 잘라내기 사이에 애플리케이션이 쓴 줄은 복사본에도 새 파일에도 없을 수 있습니다.** `in_tail`이 아무리 정확해도 그 사이의 줄은 이미 유실된 것입니다. 그래서 문서는 가능하면 rename 방식이나 애플리케이션의 reopen 신호(HUP 등)를 쓰는 편이 낫다고 안내합니다.
- 잘림을 감지하는 조건은 `fsize < @fsize`입니다. 잘라낸 직후 새 로그가 빠르게 쌓여 파일 크기가 알림 사이에 이전 크기 이상으로 다시 커지면, 크기 감소 신호를 놓쳐 로테이션으로 판정하지 않을 수 있습니다. 그러면 이전에 읽던 위치에서 계속 읽어 파일 앞부분의 새 로그를 건너뜁니다. 소스의 비교식에서 바로 따라오는 결론이며, 재현 실험으로 측정한 수치는 아닙니다.
- 복사본(`app.log.1`)은 원본과 inode가 다르므로, `path`가 `*.log*`나 디렉터리 전체(`/var/log/app/*`)처럼 복사본 이름도 포함하면 새 파일로 발견됩니다. 복사본은 처음부터 읽히므로 로그가 중복됩니다. 공식 문서도 디렉터리 감시(`enable_dir_watcher`)를 켜면 로테이션 파일을 더 빨리 발견할 수 있으니 `follow_inodes true`를 쓰라고 안내하면서, copytruncate 복사본은 inode가 달라 막을 수 없으니 `exclude_path`로 빼거나 패턴 밖에 두라고 명시합니다.

### 4.4 logrotate에서 nocreate를 쓰지 않는다

`logrotate`의 `nocreate`는 로테이션 뒤 새 파일을 만들지 않습니다. **공식 `in_tail` 문서는 이 경우 `in_tail`이 따라 읽을 새 파일을 찾을 수 없다고 명시하며**, 일반적인 애플리케이션 로그에는 `nocreate`를 쓰지 말고 설정을 확인하라고 안내합니다. `dateext`나 `extension` 옵션으로 회전 파일 이름이 바뀌어도, 새 파일이 만들어지지 않으면 수집은 그 자리에서 멈춥니다.

```text
# /etc/logrotate.d/order-api: in_tail과 잘 맞는 형태
/var/log/order-api/app.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 app app
    sharedscripts
    postrotate
        kill -HUP $(cat /run/order-api.pid)
    endscript
}
```

이 예시는 설명용입니다. `create`로 새 파일을 만들고, `delaycompress`로 가장 최근 회전본은 압축하지 않으며, `postrotate`에서 애플리케이션에 로그 파일을 다시 열게 합니다. 애플리케이션이 HUP를 처리하지 못하더라도 rename 방식이면 `in_tail`이 바뀐 inode를 감지해 새 파일을 읽습니다.

### 4.5 로테이션 관련 파라미터 정리

| 파라미터 | 기본값 | 동작 |
|---|---|---|
| `rotate_wait` | 5초 | 이전 파일을 닫지 않고 유지하는 시간. 그동안 이전 파일에 남은 줄을 이어 읽는다 |
| `follow_inodes` | false | inode를 따라 추적. `pos_file` 필수 |
| `read_from_head` | false | 시작 시 기존 파일을 처음부터 읽을지 결정 |
| `open_on_every_update` | false | 알림마다 파일을 열고 닫는다. 로테이션 시 대기 없이 바로 닫는다 |
| `read_lines_limit` | 1000 | 한 번의 읽기에서 처리할 최대 줄 수 |
| `read_bytes_limit_per_second` | -1 | 초당 읽기 바이트 제한. 8192 이상이어야 하며 미만이면 8192로 올린다 |
| `num_threads` | 1 | 2 이상이면 워커 스레드에서 파싱. 조건이 맞지 않으면 동기 파싱으로 되돌아간다 |

---

## 5. follow_inodes와 `*` 경로, 그리고 exclude_path

### 5.1 `*` 경로에 로테이션이 겹치면 로그가 두 번 들어온다

**공식 문서는 `path`에 `*`나 strftime을 쓰면서 로그 로테이션이 있는 경우 `follow_inodes true`를 반드시 설정하라고 안내합니다.** 기본값(false)에서는 경로가 위치의 키이기 때문에 이런 일이 생깁니다.

```text
# follow_inodes false, path /var/log/order-api/*
# 로테이션 전: app.log (inode 100) 를 5000바이트까지 읽음
# rename 로테이션: app.log.1 (inode 100), app.log (inode 200) 생성
1) app.log의 inode가 200으로 바뀜 -> 새 파일로 인식, pos_file의 app.log 항목을 0으로
2) 60초 뒤 refresh_interval: /var/log/order-api/* 는 app.log.1도 찾음
3) app.log.1은 pos_file에 항목이 없는 새 경로 -> inode 0으로 기록, 처음부터 읽기
4) 결과: app.log.1(원래 app.log) 내용이 다시 이벤트로 들어와 중복
```

특히 2번에서 3번으로 가는 지점은 경로 키의 한계입니다. `app.log.1`은 `pos_file`에 자기 경로 줄이 없으므로, 이전에 `app.log`가 읽어 둔 위치를 이어받지 못합니다. 반면 `follow_inodes true`에서는 위치를 inode 100으로 기억하므로, 나중에 `app.log.1`이 패턴에 다시 걸려도 5000바이트에서 이어 읽습니다.

`follow_inodes false` 상태에서 같은 경로에 다른 inode를 보는 감시자가 남아 있으면 다음 경고도 남습니다.

```text
[warn]: #0 Could not follow a file (inode: 200) because an existing watcher for that filepath follows a different inode: 100 (e.g. keeps watching a already rotated file). If you keep getting this message, please restart Fluentd.
```

이 메시지는 `refresh_watchers_raw`에서 `@tails[path].pe.read_inode`가 현재 경로의 inode와 다를 때 출력되며, 소스 주석에 연결된 이슈가 Fluentd PR #4327입니다. 경고가 반복되면 새 파일에 감시자가 붙지 못하고 이전 파일을 계속 보고 있다는 뜻이므로, 재시작 전에 `follow_inodes` 설정을 먼저 점검하는 편이 좋습니다.

### 5.2 follow_inodes true일 때 새로고침이 하는 일

`follow_inodes true`에서는 추적 목록과 `pos_file` 키가 모두 inode 기준으로 바뀝니다.

```text
# dir_watcher.rb, refresh_watchers_raw (v1.20.1 발췌)
target_paths_hash = expand_paths          # inode를 키로 한 현재 대상
existence_paths_hash = existence_path     # inode를 키로 한 감시 중 대상

removed_hash = existence_paths_hash.reject { |key, value| target_paths_hash.key?(key) }
added_hash = target_paths_hash.reject { |key, value| existence_paths_hash.key?(key) }

if @follow_inodes
  # rotate_wait로 아직 읽고 있는 inode는 새 감시자를 만들지 않는다
  @tails_rotate_wait.each_value do |v|
    added_hash.delete(v[:ino])
  end
end
```

- 로테이션 직후 이전 inode가 `rotate_wait` 대기 중이면 같은 inode로 두 번째 감시자를 만들지 않아 중복 읽기를 막습니다.
- 이름이 바뀐 이전 파일은 `unwatch_removed_inodes`가 현재 대상과 대기 중인 inode를 합쳐 관리하므로, 감시가 끝나면 `pos_file`에서 정리 대상이 됩니다.
- 파일이 사라진 알림(`new_inode`가 nil)은 `@tails`에서 경로를 지우고 이전 inode 감시자를 `rotate_wait` 뒤에 닫습니다. 이전 inode의 위치는 그때까지 `pos_file`에 남습니다.

### 5.3 follow_inodes로도 막지 못하는 copytruncate 복사본

**`follow_inodes true`는 rename으로 이름만 바뀐 파일(같은 inode)의 중복 읽기를 막아 주지만, copytruncate의 복사본은 inode가 새로 생기므로 처음부터 읽힙니다.** 이 복사본을 패턴이 포함하지 않게 하려면 다음 두 방법 중 하나를 씁니다.

```text
# 1) exclude_path로 회전본과 압축본을 뺀다
<source>
  @type tail
  path /var/log/order-api/*
  exclude_path ["/var/log/order-api/*.gz", "/var/log/order-api/*.zip", "/var/log/order-api/app.log.*"]
  pos_file /var/fluentd/pos/order-api.pos
  tag app.order
  follow_inodes true
  <parse>
    @type json
  </parse>
</source>
```

`exclude_path`는 배열로 쓰고 각 요소에 glob을 쓸 수 있습니다. `path`와 달리 **항상 쉼표로 구분**되며, `glob_policy`가 `extended`나 `always`이면 `exclude_path`에도 같은 확장 규칙이 적용됩니다. 기본값에서는 `[]`와 `?`가 패턴 문자가 아니므로 확장 패턴이 필요하면 `glob_policy`도 함께 바꿔야 합니다. 2번 방법은 디렉터리 구조를 바꿔 회전본을 패턴 밖(예: `/var/log/order-api/archive/`)으로 옮기는 것입니다.

### 5.4 limit_recently_modified와 skip_refresh_on_startup

디렉터리에 오래된 파일이 많이 쌓여 있고 `*` 패턴으로 새 파일만 보고 싶다면 `limit_recently_modified`가 유용합니다. 예를 들어 `limit_recently_modified 72h`로 두면 수정 시각이 72시간 이전인 파일은 새로고침 대상에서 빠집니다. 이 값은 `*`로 펼쳐진 파일에만 적용되고, 한 번 빠진 파일은 애플리케이션이 다시 쓰지 않는 한 계속 빠집니다.

`skip_refresh_on_startup true`는 시작 시 최초 새로고침을 건너뜁니다. 공식 문서는 `read_from_head true`와 함께 쓰면 큰 기존 파일을 시작하자마자 읽느라 다른 플러그인의 시작이 늦어지는 것을 피할 수 있다고 안내합니다. 대신 첫 주기 새로고침(`refresh_interval`)까지는 파일이 감시되지 않으므로, 시작 직후의 로그가 급한 파이프라인에서는 `refresh_interval`을 짧게 두거나 이 옵션을 쓰지 않는 편이 좋습니다.

### 5.5 glob_policy와 경로 작성 규칙

| 설정 | 기본값 | 주의점 |
|---|---|---|
| `path` | 필수 | 쉼표로 여러 경로를 구분한다. `*`, `**`, strftime을 쓸 수 있다 |
| `path_delimiter` | `,` | `/`, `*`, `%`는 예약 문자라 구분자로 못 쓴다. `glob_policy always`와 기본 쉼표는 함께 못 쓴다 |
| `glob_policy` | `backward_compatible` | 기본은 `*`만 패턴. `?`, `[]`는 `extended`, `{}`는 `always` |
| `exclude_path` | 빈 배열 | 항상 쉼표 구분. `path`와 별개로 확장된다 |
| `path_timezone` | nil | strftime 경로를 시스템 시간대 대신 지정 시간대로 해석 |

패턴 설계에서 가장 안전한 규칙은 **"회전본 이름은 패턴에 들어오지 않게 하고, 들어와야 하면 `follow_inodes true`와 `exclude_path`를 함께 쓰는 것"**입니다. 예를 들어 `/var/log/app/*.log`는 보통 `app.log.1`과 맞지 않지만, `/var/log/app/*`나 `/var/log/app/app.log*`는 회전본과 압축본까지 모두 잡습니다.
---

## 6. 파일은 읽는데 이벤트가 안 보일 때

### 6.1 unmatched_lines: 파서가 버린 줄

`in_tail`은 줄을 읽어도 `<parse>`가 해석하지 못하면 **기본값으로 그 줄을 버리고 경고만 남깁니다.** 위치는 전진하므로 `pos_file`은 정상처럼 보이고 파일도 계속 읽히는데, 검색에는 그 줄이 없습니다.

```text
2027-01-02 03:10:11 +0900 [warn]: #0 pattern not matched: "WARN  [order-api] retry scheduled"
```

이 경고는 한 줄마다 찍히므로 로그가 크면 양이 많아집니다. `emit_unmatched_lines true`를 설정하면 파서가 맞히지 못한 줄을 버리지 않고 `{"unmatched_line": "..."}` 레코드로 내보냅니다. 공식 문서의 FAQ도 이 옵션을 함께 안내합니다.

```text
<source>
  @type tail
  path /var/log/order-api/app.log
  pos_file /var/fluentd/pos/order-api.pos
  tag app.order
  emit_unmatched_lines true
  <parse>
    @type json
  </parse>
</source>
```

멀티라인 파서(`<parse>`의 `@type`에 `multiline`이 들어간 경우)에는 별도의 경고가 있습니다. `format_firstline`에 맞는 첫 줄이 나오기 전에 이어지는 줄이 먼저 오면 `got incomplete line before first line from <path>`를 남기고 그 줄을 버립니다. 문서는 원인을 세 가지로 정리합니다. 시작 위치가 레코드 중간일 때(일시적이고 무해함), `format_firstline`이 실제 첫 줄과 맞지 않을 때(경고가 계속됨), 서로 다른 형식의 파일에 하나의 `<parse>`를 적용했을 때입니다. 종료 시점에 조립되지 않은 버퍼가 남아 있으면 `got incomplete line at shutdown from <path>`가 남고, `emit_unmatched_lines true`이면 그 내용도 `unmatched_line`로 내보냅니다.

파서 안에서 예외가 나면 `invalid line found` 경고가 파일, 줄, 오류와 함께 남습니다. 예를 들어 JSON 파서가 잘못된 이스케이프를 만난 경우입니다.

### 6.2 긴 줄과 읽기 제한

| 파라미터 | 기본값 | 동작과 주의점 |
|---|---|---|
| `max_line_size` | nil (제한 없음) | 제한보다 긴 줄은 `received line length is longer than N` 경고 후 통째로 건너뛴다. 줄이 끝날 때까지 버퍼를 비우며 다음 줄부터 다시 읽는다 |
| `read_lines_limit` | 1000 | 한 번의 I/O에서 읽는 줄 수 상한. `chunk bytes limit exceeds for an emitted event stream` 로그가 보이면 문서는 이 값을 더 작게 잡으라고 안내한다 |
| `read_bytes_limit_per_second` | -1 | 초당 읽기 바이트 제한. 8192 이상이어야 하고 미만이면 8192로 조정된다. 제한에 걸리면 `files_throttled_total`과 `throttled_log_count`가 늘어난다 |
| `emit_unmatched_lines` | false | 파서가 맞히지 못한 줄을 `unmatched_line` 레코드로 내보낸다 |
| `<group>`의 `limit` | -1 | 경로 패턴으로 묶은 그룹마다 `rate_period`(기본 5초) 동안 읽을 줄 수를 제한한다 |

`max_line_size`는 로그 한 줄에 수 MB짜리 덤프가 섞여 들어오는 환경에서 유용합니다. 다만 그 줄은 조용히 사라지는 것이 아니라 경고를 남기고 사라지며, 위치는 그 줄 이후로 전진합니다. `BufferChunkOverflowError`가 자주 보인다면 문서는 수신 데이터가 너무 긴 것이니 `max_line_size`를 `<buffer>`의 `chunk_limit_size`보다 작게 잡으라고 설명합니다.

### 6.3 버퍼가 수집을 멈추게 하는 접점

`in_tail`이 수집을 멈추는 가장 대표적인 이유는 `in_tail` 자체가 아니라 출력 버퍼입니다. **공식 문서는 `BufferOverflowError`를 받으면 `in_tail`이 새 줄 읽기와 `pos_file` 갱신을 멈추고, 오류가 해소된 뒤에 다시 읽기와 위치 갱신을 재개한다고 명시합니다.**

```text
# 이런 조합이면 in_tail이 멈춘 것처럼 보인다
- /var/log/order-api/app.log 크기는 계속 증가
- pos_file의 위치는 특정 값에서 더 이상 변하지 않음
- Fluentd 프로세스는 정상, in_tail 설정에도 변화 없음
- Fluentd 로그에는 failed to flush the buffer. error_class=... retry.steps=... 가 반복
```

소스에서도 `LineFeeder#emit`이 `BufferOverflowError`를 잡아 false를 돌려주고, `IOHandler`는 그 경우 `@lines`를 비우지도, `pe.update_pos`를 호출하지도 않습니다. 결과적으로 파일에 로그가 쌓이고 버퍼에 자리가 생기면 그때부터 밀린 줄을 다시 읽습니다. 버퍼 한도, `overflow_action`, 재시도 설정을 다루는 방법은 [Fluentd buffer space has too many data 해결](https://find-marshmello.tistory.com/317)에서 다뤘으므로 여기서는 "pos_file이 멈춘 것처럼 보이면 먼저 버퍼 로그를 본다"는 점만 기억하면 됩니다.

### 6.4 권한과 Linux capability

권한 문제는 세 군데에서 드러납니다.

- 설정 시점: `check_dir_permission`이 패턴으로 확장한 경로마다 존재하지 않는 파일의 상위 디렉터리를 거슬러 올라가 실행 권한이 없는 디렉터리를 찾고 `Skip <path> because '<dir>' lacks execute permission.` 경고를 남깁니다.
- 새로고침 시점: `expand_paths_raw`가 읽기 권한 없거나 디렉터리인 경로를 거르면서 `<path> unreadable. It is excluded and would be examined next time.` 경고를 남깁니다. `ignore_repeated_permission_error true`를 주면 같은 경로의 반복 경고를 줄일 수 있습니다.
- 읽기 시점: `IOHandler#open`이 `Errno::EACCES`를 만나면 경고를 남기고 파일 핸들을 열지 않습니다.

공식 문서의 예시가 실무에서 가장 흔한 경우를 잘 보여 줍니다. systemd로 실행한 `td-agent`의 기본 사용자는 `td-agent`인데, Ubuntu의 `/var/log/nginx/access.log`는 기본 권한이 `0640`이고 소유자가 `www-data:adm`입니다. **이대로는 `td-agent`가 읽지 못합니다.** 해결 방법은 문서에 따라 `td-agent` 사용자를 `adm` 그룹에 넣거나(`usermod -aG`), `CAP_DAC_READ_SEARCH` 권한을 주는 것입니다.

```text
# 권한 확인 예시
id td-agent
ls -l /var/log/nginx/access.log
namei -l /var/log/nginx/access.log
```

`in_tail`은 v1.12.0부터 Fluentd의 Linux capability 모듈이 켜져 있으면 `CAP_DAC_READ_SEARCH`와 `CAP_DAC_OVERRIDE`를 인식합니다. 소스의 `have_read_capability?`가 유효 capability에 이 둘 중 하나가 있는지 확인하고, 있으면 `File.readable?`이 false여도 대상을 통과시킵니다. 문서(`deployment/linux-capability`)의 "Capability handling on in_tail" 절이 이 내용을 다룹니다.

### 6.5 파일 디스크립터와 inotify 한계

`in_tail`은 기본적으로 감시 중인 파일마다 파일 디스크립터를 하나씩 열어 둡니다. 로테이션 직후 `rotate_wait` 동안은 이전 파일 핸들과 새 파일 핸들이 함께 존재하고, `open_on_every_update true`일 때만 매번 열고 닫습니다. 파일 수가 많거나 `*` 패턴으로 자주 바뀌는 환경에서는 다음을 확인합니다.

- 한도: `ulimit -n`, systemd 유닛의 `LimitNOFILE`, `/proc/<pid>/limits`의 `open files` 값.
- 현재 사용량: `ls /proc/<pid>/fd | wc -l`과 `ls -l /proc/<pid>/fd | grep -c 'app.log'`처럼 열린 파일 수 확인.
- 한도에 닿으면 `IOHandler#open`이 `Errno::EMFILE` 같은 오류를 던지고, 이는 `with_io`의 일반 예외 처리에 걸려 `log.error`로 기록한 뒤 핸들을 닫습니다. 다음 알림마다 다시 시도하지만 호출자가 핸들을 정리하지 않으면 같은 오류가 반복됩니다.

또 하나의 한계는 inotify 감시 개수입니다. 기본값 `enable_stat_watcher true`는 파일마다 inotify 기반 상태 감시자를 만들고, `enable_dir_watcher true`는 디렉터리에도 감시자를 만듭니다. 공식 문서 FAQ는 `path`에 `*`가 있고 파일이 많을 때 `in_tail`이 멈추는 사례가 보고되었으며 `enable_stat_watcher false`로 inotify 이벤트를 끄면 해결되었다고 안내합니다. 이때 **`enable_dir_watcher`를 켜 두었다면 함께 꺼야 합니다.** 두 옵션을 모두 끄면 일반 설정 검증에서 오류가 나므로, `enable_watch_timer`(기본 true)는 켜 둔 채로 두어야 합니다.

```text
# OS의 inotify 한도와 사용량 확인
sysctl fs.inotify.max_user_watches fs.inotify.max_user_instances
find /proc/<pid>/fd -lname 'anon_inode:inotify' | wc -l
```

참고로 Linux에서 `inotify` 감시자는 파일 내용 변경뿐 아니라 파일이 연결된 디렉터리 항목의 변화를 OS가 알려 주는 방식이고, 감시 개수가 한도에 닿으면 새 감시자가 만들어지지 않습니다. 정확한 한도 값과 동작은 커널 설정에 따르며, Fluentd 문서는 이 문제를 피하는 수단으로 `enable_stat_watcher false`를 제시합니다.

### 6.6 num_threads 워커 파싱의 조건

v1.20.0에서 추가된 `num_threads`를 2 이상 주면 `in_tail`이 줄을 읽는 일은 이벤트 루프에서, 파싱은 워커 스레드에서 나눠 합니다. 하지만 공식 문서의 조건을 모두 만족해야 켜지고, 아니면 시작 로그에 `in_tail worker parsing is unavailable; using synchronous parsing (...)`을 남긴 뒤 동기 파싱으로 돌아갑니다.

- `<parse>`의 `@type`이 `none`, `regexp`, `json`, `csv`, `tsv`, `ltsv`, `msgpack`, `apache`, `apache2`, `apache_error`, `nginx`, `syslog` 중 하나여야 합니다.
- 멀티라인 파서가 아니어야 합니다.
- `open_on_every_update`가 false여야 합니다.
- `in_tail`을 상속한 플러그인이 내부 훅(`receive_lines` 등)이나 파서 인스턴스를 바꾸지 않아야 합니다.

워커 모드에서도 위치 갱신은 이벤트 루프에서 이벤트를 버퍼에 넘긴 뒤에만 이루어집니다. 종료 시 아직 처리 중인 배치의 위치는 전진하지 않으므로, `pos_file`이 있으면 재시작 때 그 줄을 다시 읽을 수 있습니다. 워커가 모두 바쁘면 다른 파일의 처리도 늦어질 수 있고, 공식 문서도 지연 상한이나 처리량 향상을 보장하지 않는다고 명시합니다.

---

## 7. 진단 절차: 로그, 지표, pos_file을 순서대로 본다

### 7.1 in_monitor_agent로 감시 상태를 본다

`in_monitor_agent`를 띄워 두었다면 `in_tail`의 `statistics` 값이 플러그인 정보에 합쳐져 나옵니다. 다음 필드를 먼저 봅니다.

| 필드 | 의미 | 해석 |
|---|---|---|
| `opened_file_count` | 지금까지 연 파일 수 누적 | 새 파일이 생길 때마다 증가하지 않으면 감시 목록에 들어오지 않았다 |
| `closed_file_count` | 닫은 파일 수 누적 | 로테이션 뒤 증가하지 않으면 이전 파일이 계속 열려 있다 |
| `rotated_file_count` | 로테이션 감지 수 누적 | 짧은 시간에 계속 증가하면 로테이션 판정이 반복되고 있다 |
| `throttled_log_count` | 스로틀 횟수 누적 | `read_bytes_limit_per_second`나 `<group>` 제한에 걸린 횟수 |
| `tracked_file_count` | 현재 감시 중인 파일 수 | 기대한 파일 수와 다르면 패턴·권한·exclude 문제 |
| `worker_pending_batch_count` | 처리 대기 배치 수 | `num_threads` 2 이상일 때만 표시 |
| `worker_pending_bytes` | 대기 배치의 추정 바이트 | 위와 같음 |
| `worker_parse_error_count` | 워커 파싱 오류 수 | 위와 같음. 오류 배치는 이벤트 루프에서 다시 파싱한다 |

```bash
# in_monitor_agent가 24220 포트에 있다고 가정한 확인 예시
curl -s http://127.0.0.1:24220/api/plugins.json \
  | jq '.plugins[] | select(.type=="tail") | {plugin_id, tracked_file_count, opened_file_count, rotated_file_count, throttled_log_count, worker_pending_batch_count}'
```

같은 값은 내부 메트릭으로도 노출됩니다. `in_tail`은 `fluentd` 네임스페이스, `input` 서브시스템 아래에 `files_opened_total`, `files_closed_total`, `files_rotated_total`, `files_throttled_total`, `files_tracked_count`를 만들고, 워커 모드에서는 `worker_pending_batches`, `worker_pending_bytes`, `worker_parse_errors_total`도 함께 만듭니다. `files_tracked_count`만 게이지이고 나머지는 카운터입니다.

### 7.2 pos_file과 실제 파일을 나란히 본다

3.5절 명령으로 `pos_file`의 위치와 inode를 10진수로 바꿔 `stat` 결과와 비교하면 다음 표처럼 원인을 좁힐 수 있습니다.

| 관찰 | 가능한 원인 | 다음 확인 |
|---|---|---|
| `tracked_file_count`는 정상인데 위치가 안 움직이고 파일은 커진다 | 버퍼 오버플로, `BufferOverflowError`, 출력 장애 | `failed to flush the buffer.` 로그, `in_tail` 버퍼 상태 |
| 위치가 파일 크기와 같은데 새 줄이 검색에 없다 | 파서가 버린 줄, 필터·출력 단계 문제 | `pattern not matched`, `got incomplete line`, `max_line_size` 경고 |
| 위치가 파일 크기보다 크고 inode가 같다 | 파일이 잘렸는데 감지하지 못했거나 `pos_file`이 오래됐다 | 파일 mtime, 재시작 여부, copytruncate 설정 |
| inode가 다르다 | 로테이션 뒤 새 파일을 못 잡았거나 `follow_inodes`와 시작 분기가 어긋났다 | `detected rotation of`, 2.3절 시작 분기 |
| 항목 자체가 없다 | 패턴 불일치, `exclude_path`, `limit_recently_modified`, 권한 | 디버그 로그의 `target` 목록, `stat` 권한 |

### 7.3 증상별 처방

| 증상 | 먼저 할 일 | 설정 변경 |
|---|---|---|
| 새 파일이 안 잡힘 | 디버그 로그에서 `target`과 `exclude_path` 확인 | `refresh_interval` 줄이기, `enable_dir_watcher true`, 패턴 수정 |
| 로테이션 뒤 같은 로그가 중복 | `pos_file` 키와 패턴 확인 | `follow_inodes true`로 바꾸고 copytruncate 복사본은 `exclude_path` |
| 로테이션 뒤 새 로그가 안 들어옴 | `nocreate` 여부, 새 파일 생성 여부, `detected rotation of` | logrotate에 `create` 추가, `rotate_wait` 조정 |
| 재시작 뒤 그 사이 로그가 비어 있음 | `read_from_head`와 `pos_file` 시작 분기 확인 | 필요하면 `read_from_head true`, 중단 시간 단축 |
| 위치가 멈추고 파일만 커짐 | 출력 버퍼·재시도 로그 확인 | 버퍼 설정 조정, 317번 글 절차 |
| 파싱 경고가 계속됨 | 실제 줄과 `<parse>` 비교 | `emit_unmatched_lines true`, 파서·패턴 수정 |
| 파일이 많은데 수집이 멈춤 | inotify 한도, `opened_file_count` 정지 여부 | `enable_stat_watcher false`, `enable_dir_watcher false`, `LimitNOFILE` 상향 |

### 7.4 pos_file을 안전하게 다시 잡는 절차

위치가 어긋났다고 판단되면 다음 순서로 처리합니다. **실행 중인 `pos_file`을 직접 고치지 않습니다.**

1. Fluentd를 멈춥니다. `pos_file`을 백업합니다(`cp order-api.pos order-api.pos.bak`).
2. `pos_file`에서 문제가 되는 경로나 inode의 줄을 지우거나, 파일 전체를 지울지 결정합니다. 파일 전체를 지우고 `read_from_head false`로 시작하면 기존 파일은 끝에서부터 다시 읽히므로, 시작 이후의 새 로그만 수집됩니다. 과거를 다시 읽어야 하면 `read_from_head true`를 임시로 켭니다.
3. 중복 수집이 걱정되면 `follow_inodes true`와 `exclude_path`를 먼저 고칩니다. `follow_inodes true`는 `pos_file` 항목을 inode로 찾으므로, 경로 기준으로 쓰던 `pos_file`을 그대로 두면 기존 항목이 inode 키로 해석되지 않아 새 파일처럼 취급될 수 있습니다. 설정을 바꿀 때는 `pos_file`을 새 경로로 분리하거나 초기화하는 편이 안전합니다.
4. 시작한 뒤 `following tail of <path>`가 찍히는지, `files_tracked_count`가 기대값인지, 몇 초 뒤 `pos_file`의 위치가 증가하는지 확인합니다.
5. `read_from_head true`를 임시로 켰다면 처리가 끝난 뒤 false로 되돌립니다. 큰 파일이면 시작이 오래 걸릴 수 있습니다.

### 7.5 재시작 없이 해도 되는 것과 안 되는 것

설정 파일의 변경(`follow_inodes`, `read_from_head`, `exclude_path`, `refresh_interval`, `emit_unmatched_lines` 등)은 **Fluentd 재시작이 필요합니다.** 반면 버퍼가 비워지기를 기다리는 것, 출력 대상의 장애를 복구하는 것, 권한을 바꾸는 것은 재시작 없이도 다음 읽기 주기부터 반영됩니다. `Could not follow a file ...` 경고가 반복되는 상황은 감시자 상태 자체가 꼬인 것이므로 소스와 문서 모두 재시작을 권합니다.

---

## 8. 설정 예시, 체크리스트, 정리

### 8.1 운영용 설정 예시

```text
<source>
  @type tail
  @id in_tail_order_api
  path /var/log/order-api/*.log
  exclude_path ["/var/log/order-api/*.gz", "/var/log/order-api/*.zip", "/var/log/order-api/app.log.*"]
  pos_file /var/fluentd/pos/order-api.pos
  pos_file_compaction_interval 72h
  tag app.order
  follow_inodes true
  rotate_wait 10s
  refresh_interval 10s
  enable_dir_watcher true
  limit_recently_modified 72h
  read_from_head false
  emit_unmatched_lines true
  max_line_size 1MB
  num_threads 2
  <parse>
    @type json
  </parse>
</source>
```

이 예시는 설명용입니다. `rotate_wait 10s`는 rename 로테이션에서 이전 파일에 늦게 쓰일 수 있는 애플리케이션 쓰기 지연을 고려해 기본 5초보다 조금 늘린 값이고, `limit_recently_modified 72h`는 디렉터리에 남은 오래된 파일을 제외하기 위한 값입니다. `enable_dir_watcher`와 `num_threads`는 v1.20.0 이상에서만 동작하며, 그 이전 버전 설정에 넣으면 설정 오류가 납니다. `exclude_path`의 패턴은 `glob_policy` 기본값(`backward_compatible`)에서 `*`만 특수문자로 해석하므로 `?`나 `[]`를 쓰려면 `glob_policy extended`가 필요합니다. 위 예시처럼 `app.log.*`처럼 `*`만 쓰는 편이 기본값에서 안전합니다.

### 8.2 체크리스트

| 확인 항목 | 기준 | 확인 방법 |
|---|---|---|
| `pos_file` | source마다 별도 파일이고 경로가 있다 | 설정 검토, 시작 시 경고 확인 |
| `follow_inodes` | `*`나 strftime 경로면 true | 설정과 로테이션 방식 비교 |
| `exclude_path` | 압축본과 copytruncate 복사본을 뺐는가 | 패턴과 실제 파일 이름 대조 |
| `refresh_interval` | 새 파일 발견 지연 허용 범위인가 | 기본 60초, 디렉터리 감시 여부 |
| `rotate_wait` | 애플리케이션이 이전 파일에 쓰는 시간보다 긴가 | 로그의 `detected rotation`과 파일 쓰기 시점 비교 |
| `read_from_head` | 시작 시 기존 내용을 읽어야 하는지 정했는가 | 용도와 `pos_file` 초기화 여부 |
| `nocreate` | logrotate가 새 파일을 만드는가 | `/etc/logrotate.d` 설정 |
| 권한 | `td-agent` 사용자가 읽고 상위 디렉터리를 통과하는가 | `namei -l`, `id td-agent` |
| 버퍼 | 버퍼 오버플로나 재시도가 없는가 | `failed to flush the buffer.`, 317번 글 |
| 파싱 | 파싱 경고 비율을 아는가 | `pattern not matched`, `unmatched_line` |
| 자원 | fd와 inotify 한도에 여유가 있는가 | `/proc/<pid>/limits`, `proc/<pid>/fd`, `sysctl` |
| 모니터링 | tracked, rotated, throttled 수치를 보고 있는가 | `in_monitor_agent` 통계 필드 |

> 요약: `in_tail` 수집 멈춤은 "파일을 찾지 못함, 위치가 어긋남, 로테이션을 놓침, 읽은 줄을 버림, 버퍼가 막음, 자원·권한 한계" 중 하나입니다. 먼저 `tracked_file_count`와 디버그 로그의 `target` 목록으로 파일이 감시 대상인지 확인하고, `pos_file`의 위치·inode를 현재 파일과 비교한 뒤, 로테이션 방식(rename인지 copytruncate인지)에 맞춰 `follow_inodes`, `exclude_path`, `rotate_wait`를 정리합니다. `pos_file`은 실행 중에 고치지 말고, 설정을 바꿀 때는 재시작을 전제로 합니다.

정리하면, `in_tail`은 `refresh_interval`마다 패턴으로 파일을 다시 찾고, 파일마다 inode와 크기를 보며 로테이션을 판정하고, 이벤트를 버퍼에 넘긴 뒤에만 `pos_file`의 위치를 전진시킵니다. 이 구조를 알고 있으면 "로그가 안 들어온다"는 신고를 받았을 때 추측 대신 `tracked_file_count`, `rotated_file_count`, `pos_file`의 16진수 두 필드, 그리고 1.2절의 경고 문구를 순서대로 확인해 원인을 좁힐 수 있습니다.

---

### 참고 문서

- Fluentd tail input 공식 문서: https://docs.fluentd.org/input/tail
- Fluentd Linux Capability 문서: https://docs.fluentd.org/deployment/linux-capability
- Fluentd Multiline Parser 문서: https://docs.fluentd.org/parser/multiline
- Fluentd Parse Section 문서: https://docs.fluentd.org/configuration/parse-section
- Fluentd Logging 문서: https://docs.fluentd.org/deployment/logging
- Fluentd Monitor Agent 문서: https://docs.fluentd.org/input/monitor_agent
- Fluentd Troubleshooting Guide: https://docs.fluentd.org/troubleshooting-guide
- Fluentd Configuration File 문서: https://docs.fluentd.org/configuration/config-file
- Fluentd v1.20.1 릴리스: https://github.com/fluent/fluentd/releases/tag/v1.20.1
- Fluentd v1.20.1 `lib/fluent/plugin/in_tail.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_tail.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_tail/position_file.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_tail/position_file.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_tail/tail_watcher.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_tail/tail_watcher.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_tail/io_handler.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_tail/io_handler.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_tail/line_feeder.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_tail/line_feeder.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_tail/dir_watcher.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_tail/dir_watcher.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_tail/stat_watcher.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_tail/stat_watcher.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_tail/group_watch.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_tail/group_watch.rb
- Fluentd v1.20.1 `lib/fluent/plugin/in_monitor_agent.rb`: https://github.com/fluent/fluentd/blob/v1.20.1/lib/fluent/plugin/in_monitor_agent.rb
- Fluentd v1.20.0 릴리스(`num_threads`, `enable_dir_watcher`): https://github.com/fluent/fluentd/releases/tag/v1.20.0
- Fluentd v1.14.3 릴리스(새 파일 자동 head 읽기): https://github.com/fluent/fluentd/releases/tag/v1.14.3
- Fluentd v1.12.0 릴리스(`follow_inodes`): https://github.com/fluent/fluentd/releases/tag/v1.12.0
- Fluentd PR #4327 (감시자가 다른 inode를 보는 경고 관련): https://github.com/fluent/fluentd/pull/4327
- logrotate(8) man page: https://man7.org/linux/man-pages/man8/logrotate.8.html
