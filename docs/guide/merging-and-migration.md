# 병합과 이전

## 번들 관리

`--max-bundle-size` 기본값 `4G`는 4 GiB입니다. 더 큰 번들은 `8G` 또는 `unlimited`를 지정합니다. 배치 경계에서 분할하며 블록 복사 시 멤버와 블록이 함께 끝나는 지점에서만 나눕니다. 실제 크기는 기준을 넘을 수 있습니다. 단일 출력은 `jan.wsvault`입니다. 첫 분할 시 `--append`는 저널을 남기고 `jan.part001.wsvault`로 이름을 바꾼 뒤 `jan.part002.wsvault`를 공개합니다. 중단되면 같은 명령을 다시 실행합니다. 이후에도 원래 이름을 지정하면 마지막 파트를 이어 쓰며 구형 `_part02`도 인식합니다. 999 이후에는 번호를 숫자로 정렬합니다.

새 폴더로 합치거나 재분할할 때, 또는 `--append`로 아카이브를 더할 때 `-l`과 인코딩 옵션을 생략하면 독립된 WSA3/4 블록을 그대로 복사합니다. 검증과 목차 생성을 위해 복원하며 원본 멤버 해시와 출처 이력은 유지합니다. 그대로 복사한 블록 수는 보고서의 `blocks_copied`에 나옵니다. 스트림 간 참조가 있는 파일은 압축 단계를 명시해 다시 인코딩해야 합니다.

기본 `verify`는 전체를 검사합니다. `--last`는 지정한 실제 파일의 마지막 멤버를, `--member`는 정확히 일치하는 이름을 선택합니다. 푸터와 저장된 목차, 해당 블록과 멤버 SHA-256을 확인합니다. JSON의 `scope`, `members_verified`로 범위를 확인합니다. 메타데이터 비용은 목차 크기에 비례합니다. 부분 검증은 다른 블록과 파일 전체 해시를 검사하지 않으므로 원본 정리 전에는 전체 검증을 실행합니다.

```sh
wsvault pack jan.wsvault jan_part02.wsvault -o merged/jan.wsvault --max-bundle-size 4G
wsvault pack merged/jan.wsvault -o split/jan.wsvault --max-bundle-size 2G
wsvault verify split/jan.part002.wsvault --last --json
wsvault verify merged/jan.wsvault --member day01.data
wsvault verify merged/jan.wsvault
```

## 압축 입력

`pack`과 `read`는 `.gz`, `.zip`, `.tar.gz`를 디스크에 풀지 않고 읽습니다.
ZIP과 TAR에서는 일반 파일인 `.jsonl`, `.data`를 저장 순서로 처리합니다. 경로를 뺀 파일명이
서로 달라야 합니다. gzip은 헤더의 파일명을 쓰고 없으면 `.gz`를 뺍니다.
`orig_sha256`은 압축을 푼 각 멤버를, `source_sha256`과 `source_size`는 공통 입력인
압축 파일 자체를 기준으로 합니다. TAR는 멤버 목록을 확인할 때 한 번 더 순차적으로 읽습니다.

폴더 그룹화는 내부 파일명의 날짜를 씁니다. 한 컨테이너의 모든 멤버는 같은 그룹에 속해야 합니다.
파일명으로 거래소를 알 수 없으면 `--exchange`를 지정하세요. 한 입력에는 시장과 거래소를 하나씩만 담습니다.

```sh
wsvault pack 2023-01-18_BTCUSDT_ob500.data.zip -l 4 -o bybit.wsvault
wsvault read BTC-USDT-L2orderbook-400lv-2023-01-01.tar.gz --summary
wsvault pack downloads/ --group-by month -o monthly/ -l 4
```

## 번들

입력이 여러 개면 **번들**이 됩니다. 각 파일은 멤버가 되어 바이트 단위로 복원되며, 그 행들은 자기만의
블록에 들어갑니다. 번들 하나에는 거래소 하나, 시장 하나만 담기고, 스트림은 달라도 됩니다. 일반 수집기 파일은 줄바꿈으로 끝나야 합니다. .data 파일이나 압축 멤버의 마지막 줄에 줄바꿈이 없으면 그 행에서 블록을 끝냅니다.

```sh
wsvault pack h00.jsonl h01.jsonl -o day.wsvault
wsvault unpack day.wsvault -o day/                 # 모든 멤버
wsvault unpack day.wsvault -o day/ --member T01    # 이름에 T01이 들어간 멤버
wsvault unpack day.wsvault -o day/ --from 2026-12-17T03:00Z --to 2026-12-17T06:00Z
```

선택한 멤버의 블록만 디코딩합니다.

## 덧붙이기

```sh
wsvault pack h02.jsonl -o day.wsvault --append
```

- 이름과 바이트가 같은 멤버가 이미 있으면 건너뜁니다. 이름은 같은데 바이트가 다르면 `--replace` 없이는
  오류입니다.
- 새 멤버는 항상 새 블록에서 시작하고, 기존 블록은 다시 쓰지 않습니다.
- `-l` 없이 아카이브를 넣으면 그 블록을 지금 레벨 그대로 복사하고, 나중에 `wsvault upgrade`가 레벨을 올립니다.
  다른 입력은 레벨 4로 압축합니다.
- **저널을 쓰는 제자리 덧붙이기:** 무엇이든 쓰기 전에 파일 끝의 기존 카탈로그와 푸터를 (바이트, 오프셋,
  원래 길이, SHA-256과 함께) `ARCHIVE.append-journal`에 저장하고 디스크에 동기화합니다. 그다음 새 블록,
  카탈로그, 푸터를 쓰고, 파일을 동기화한 뒤 다시 열어 새 블록을 검증하고 나서 저널을 지웁니다.
- **실행이 중간에 끊기면** 그 아카이브에 다음 `pack --append`를 실행할 때 저장해 둔 바이트를 되돌려 쓰고
  원래 길이로 자르므로, 아카이브는 덧붙이기 전 상태로 돌아갑니다. 저널이 남아 있는 아카이브는 `verify`와
  `unpack`이 거부합니다.
- `--copy`, `--replace`, 라벨 변경, 카탈로그 없는 아카이브의 경우에는 검증된 사본을 쓴 뒤 그 사본으로
  아카이브를 바꿔치기합니다.

## 폴더 묶기

```sh
wsvault pack collector/ -o archive/ --group-by day --append
wsvault pack archive/ -o yearly/ --group-by year --append -l 5
```

- 거래소·시장·스트림·기간마다 번들 하나: `{exchange}_{market}_{period}_{stream}.wsvault`
  (`period`는 `YYYYMMDD`, `YYYYMM`, `YYYY`).
- 번들이 `--max-bundle-size`(기본 `4G`)나 멤버 60,000개에 이르면 `.part002`, `.part003`, …으로 이어집니다.
  파일 끝의 푸터는 8 MiB까지이므로, 작은 파일이 아주 많으면 그보다 먼저(블록 하나짜리 멤버 약 29,000개) 다음 파트로
  넘어갑니다. 한 단계에 최대 4,000개씩 더합니다.
- 이름에 소문자 `_meta_`가 든 수집기 보조 파일과 `*.tmp`는 넣지 않습니다.
- 어느 파트에든 이미 들어 있는 입력(이름과 SHA-256이 같음)은 건너뛰므로, 새 시간 파일이 들어올 때마다
  같은 명령을 다시 실행하면 됩니다.
- 입력은 JSONL, zstd JSONL, 아카이브(번들 포함) 모두 됩니다. 출력은 멤버 이름순으로 정렬됩니다.

## 폴더 한꺼번에 올리기: `upgrade` {#upgrade}

`upgrade`는 폴더 안의 아카이브 가운데 레벨이 낮거나 옛 방법으로 압축된 것을 찾아 지금 방법으로 다시 압축합니다.

```sh
wsvault upgrade archive/ --dry-run --why      # 무엇을 왜 다시 압축할지만 보기
wsvault upgrade archive/                      # 레벨 4로, -j auto
wsvault upgrade archive/ -l 5 --seconds 3600  # 한 시간이 지나면 새 아카이브를 시작하지 않음
```

- **다시 하는 블록:** 레벨이 목표보다 낮은 블록과, 지금 프로그램이 시험해 볼 방법과 견준 적이 없는 블록입니다. 블록마다 어떤
  방법으로 만들었는지 적혀 있어서 알 수 있습니다. 이미 맞는 멤버는 그대로 복사합니다.
- **바꾸기 전에 확인합니다.** 옆에 새 파일을 만들고, 멤버와 해시를 원래 것과 대조한 다음에만 바꿉니다. 새 파일이 더 작지
  않으면 원래 것을 두고 견주었다는 표시만 남깁니다.
- **건너뛰는 것:** 최근 24시간 안에 바뀐 파일(`--settled-hours`), 점으로 시작하는 폴더, 이름 없는 멤버가 여럿인
  묶음입니다.
- 다시 실행하면 남은 것부터 이어 갑니다. `--limit N`은 아카이브 수를 정합니다.

새 버전의 압축 방법이 나오면 전에 만든 아카이브도 다시 할 대상이 됩니다. 그대로 두어도 읽는 데는 문제가 없습니다.

## 연결 메시지 빼고 다시 쓰기: `clean-replies` {#clean-replies}

수집한 원본은 시장의 줄입니다. 연결에 관한 메시지 (핑 · 퐁 · 하트비트, 구독 응답, 거절, 접속 인사, 상태 안내) 는 원본이 아니며
지금의 수집기는 저장하지 않습니다. 예전에 모은 아카이브에 남은 그런 줄은 이 명령으로 뺍니다.

```sh
wsvault clean-replies bybit_spot_202612_live.part002.wsvault --dry-run
wsvault clean-replies D:\ws\gate -o E:\cleaned --report cleaned.jsonl -j 4
```

- 멤버, 이름, 순서, 레벨은 그대로이고 나머지 줄은 한 바이트도 바뀌지 않습니다. 수집기가 쓰는 것과 같은 규칙으로 줄을 가립니다.
- 입력은 읽기만 합니다. 새 아카이브는 `-o` 폴더에 쓰고, 끝까지 풀어 멤버마다 견준 다음에야 이름을 얻습니다. 실패하면 아무것도
  남기지 않습니다. 그런 줄이 없는 아카이브는 새로 쓰지 않습니다.
- `--dry-run` 은 무엇이 빠질지 멤버별 · 모양별로 알려 주기만 합니다. `--report` 는 아카이브마다 JSON 한 줄을 덧붙입니다.
- `--bitfinex-names`: 2026-12-30 전의 Bitfinex (줄에 채널 번호만 있음) 는 구독 응답을 빼면 번호의 뜻이 사라지므로, 이 옵션을 주면
  지금 수집기가 쓰는 꼴 (봉투의 `c` 에 `채널:종목`) 로 고쳐 쓰고 응답과 `hb` 줄을 뺍니다. 주지 않으면 그런 멤버는 그대로 둡니다.
- `--drop-empty`: 연결 메시지뿐인 멤버를 빼도 된다고 알립니다. 주지 않으면 그런 아카이브는 실패로 끝납니다.
- 손댄 멤버는 지금의 부호화기로 다시 담기므로 파일은 빠진 줄보다 더 줄 수 있습니다.

## 원천 증명과 영수증 {#source-provenance}

`pack`은 입력 파일을 읽는 그 한 번의 읽기 안에서 **파일 자체 바이트**(압축을 풀기 전)의 SHA-256과 크기를
계산해, 그 파일에서 나온 멤버마다 목차에 남깁니다. 압축을 풀어 복원되는 행의 해시(`sha256`, `verify`가
확인하는 값)와는 별개입니다.

| 멤버 키 | 뜻 |
|---|---|
| `source_name` | 입력 파일 이름(폴더 경로 제외) |
| `source_sha256`, `source_size` | 입력 파일 자체 바이트의 SHA-256과 크기 |
| `source_chain` | 그 입력보다 앞선 파일들, 오래된 것부터: `[{name, sha256, size}]` |

- **다시 압축할 때 이력이 이어집니다.** 아카이브를 다시 `pack`하면(레벨 올리기, 월간 번들로 합치기) 그
  아카이브 파일이 새 `source_*`가 되고, 거기 기록돼 있던 source는 `source_chain` 끝에 붙습니다.
  `.jsonl.zst` → L3 `.wsvault` → 월간 L4 번들이면 L4 멤버의 `source_*`는 L3 파일,
  `source_chain[0]`은 처음의 `.jsonl.zst`입니다.
- **새 입력 없이 다시 쓰면 그대로입니다.** `--append`의 기존 멤버(제자리든 `--copy`든), 레벨 없이 아카이브
  하나를 다시 쓰는 라벨 변경, `--fast`(레인만 다시 코딩)는 기록된 값을 바꾸지 않습니다. `--replace`로 바뀐
  멤버는 새 입력의 값을 받습니다.
- 이 키가 없는 아카이브(이전 0.6.0 빌드로 쓴 것)도 그대로 읽힙니다. 키가 없으면 출처가 기록되지 않은
  것입니다. 0.5.1과 WASI 복원기는 목차를 읽지 않으므로 영향이 없습니다.
- WSA1·WSA2 입력은 예전 형식 리더가 파일을 직접 열기 때문에 해시를 위해 한 번 더 읽습니다.

`pack`의 JSON 보고서에는 입력 멤버마다 영수증이 `entries`로 들어갑니다(`pack`은 늘 JSON을 출력하며,
`--json`은 받아 두기만 합니다). 단일 파일, 여러 입력, 폴더, `--append`, `--group-by`(파트 분할 포함) 모두
같습니다. 라벨 변경과 `--fast`는 입력을 새로 읽지 않으므로 `entries`가 없습니다.

| 키 | 뜻 |
|---|---|
| `source_path` | 주어진 입력 파일 경로 |
| `source_sha256`, `source_size`, `source_chain` | 위와 같음 |
| `bundle_path` | 멤버가 들어 있는 아카이브. 분할되면 실제 파트 파일(`....part002.wsvault`) |
| `member_name` | 아카이브 안의 멤버 이름 |
| `orig_sha256`, `orig_size` | 멤버 행(`unpack`이 복원하는 바이트)의 SHA-256과 크기 |
| `status` | `added`, `skipped`(같은 행이 이미 있음), `replaced` |

원본을 지우기 전 확인 예(별도 저널 없이):

```sh
wsvault pack incoming/ -o archive/ --group-by month --append --json > receipt.json
```

`entries`의 각 항목에서 ① `source_sha256`·`source_size`가 지우려는 파일과 같고, ② `bundle_path`의
`inspect --members` 목록에 `member_name`이 같은 `sha256`(= `orig_sha256`)과 `source_sha256`으로 있으며,
③ `wsvault verify bundle_path`가 `ok`이면, 그 파일의 내용(행)은 아카이브에서 그대로 복원됩니다. 다만
복원되는 것은 행(`orig_sha256`)이지 압축 파일 자체의 바이트가 아닙니다. `source_sha256`은 어느 파일을
읽었는지를 증명할 뿐, 그 압축 파일을 바이트 그대로 다시 만들 수 있다는 뜻은 아닙니다.

`inspect FILE --members`는 멤버별 값을 보여 주고, `inspect 폴더 --json --members`는 아카이브마다
`member_list`로 보여 줍니다.

## 예전 아카이브

모든 명령이 WSA1, WSA2, WSA3, WSA4 아카이브를 읽습니다. 0.6.0 이전에 쓴 아카이브에는 카탈로그가
없습니다. `inspect`는 이런 파일을 형식, 크기, 이름 속 시각으로 나열하고(`"catalog": false`), 심볼이나
레코드 종류 필터에서는 알 수 없음으로 셉니다.

```sh
wsvault pack old.wsvault -o new.wsvault           # 카탈로그 추가: 블록 복사, 재인코딩 없음
wsvault pack old.wsvault --in-place -l 4          # 현재 레벨로 재인코딩
wsvault pack old_hours/ -o archive/ --group-by day --append   # 일 단위 번들로 옮기기
```

0.5.1의 리더와 WASI 복원기는 0.6.0이 쓴 아카이브를 읽습니다. 0.4.0 이하의 리더는 WSA4를 읽지
못합니다. 0.7.0과 0.8.0은 새 압축 방법을 더했으므로, 그 버전이 쓴 블록은 이전 버전이 읽지 못할 수 있습니다.

## 0.5의 명령 {#commands-of-05}

| 0.5 | 지금 |
|---|---|
| `pack-v3`, `bundle` | `pack` |
| `wrap` (WSV1 `.wsv` → 멤버 목록을 살린 WSA2) | 그대로 대응하는 명령 없음. [아래](#wrap-and-wsv) 참고 |
| `restore`, `unpack-v3`, `unbundle` | `unpack` |
| `cat` | `read --raw` |
| `normalize` | `read` |
| `info`, `list`, `inspect-v3` | `inspect`, `inspect --members` |
| `verify-v3` | `verify` |
| `recode`, `repack-v3` | `pack ARCHIVE -l N [--fast]` |
| `remux` | `pack ARCHIVE -o NEW --exchange …` (`-l` 없이) |
| `upgrade`, `convert`, `upgrade-dir` | [`upgrade`](#upgrade)(0.8.0), 파일 하나면 `pack … --in-place` |
| `search`, `index` | 필터를 준 `inspect DIR` (그리고 `--cache`), 또는 [`library find`](reading.md#folders) |

### `wrap`과 `.wsv` {#wrap-and-wsv}

0.5의 `wrap`은 WSV1 컨테이너(`.wsv`, 여러 JSONL을 담은 zstd 스트림)를 멤버 목록을 살린 WSA2로 감쌌습니다.
0.6.0에는 WSA2 쓰기가 없고, `pack`은 `.wsv`를 **멤버별로 나누지 않습니다.**

| 입력 | 0.6.0 `pack` 결과 |
|---|---|
| `.wsv` 파일을 직접 | 첫 바이트로 zstd 파일로 판단해 **멤버 하나**로 저장합니다. 이름은 파일 이름(`day.wsv`), 내용은 zstd를 푼 WSV1 컨테이너 바이트입니다. JSONL이 아니므로 `read`가 레코드를 내지 못하고(목차 `parser_version` 0), `unpack`은 `.wsv` 파일이 아니라 풀린 WSV1 바이트를 돌려줍니다. |
| `.wsv`가 든 폴더 | `.wsv`는 입력으로 고르지 않습니다(`.wsvault`, `.jsonl`, `.jsonl.zst`, `.data`, `.gz`, `.zip`은 포함). |
| `wrap`이 만든 WSA2(또는 WSA1) 파일 | WSV1 멤버마다 번들 멤버가 됩니다(이름 끝의 `.zst`는 빠짐). 행 단위로 복원·정규화됩니다. |

그래서 `.wsv`를 멤버별 번들로 옮기려면, 이미 있는 WSA2 파일을 `pack`에 주거나, `.wsv`를 0.5.1의 `wrap`으로
WSA2로 만든 뒤 `pack`하세요.
