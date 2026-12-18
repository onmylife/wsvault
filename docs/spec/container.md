# 컨테이너 형식 (WSA4)

아카이브는 각각 독립적으로 압축된 **블록**들, 그 블록들을 설명하는 **카탈로그**, 블록 위치를 가리키는
**푸터**로 이루어집니다. 확장자는 항상 `.wsvault`이며, 리더는 첫 4바이트만 보고 컨테이너 종류를
구분합니다.

| 매직 | 쓰는 버전 | 비고 |
|---|---|---|
| `WSA1`, `WSA2` | 0.1–0.4 (`wrap`, `repack`) | 단일 객체 컨테이너. 지금도 모든 명령이 읽음 |
| `WSA3` | 0.3–0.4 | 블록과 푸터, 라벨 없음 |
| `WSA4` | 0.5 이후 | WSA3 블록에 라벨 추가, 0.6.0부터 카탈로그 포함 |

**핵심 불변 조건:** 모든 아카이브는 원본 바이트를 정확히(SHA-256 동일) 복원하며, 외부 사전, 데이터베이스,
설정 같은 바깥의 어떤 것도 필요로 하지 않습니다.

## 배치

```text
| Preamble (16 B): "WSA4\0\4\0\0" | u64 feature flags                          |
| Meta header (8 B): u32 meta_len (<= 1 MiB) | u32 CRC32C(meta)              |
| Meta (meta_len B): canonical JSON object (labels)                          |
| Block 0: fixed header (128 B) | lane groups (each with its CRC32C)        |
| Block 1 ...                                                                |
| Catalog: summary (zstd) | detail (zstd) | catalog trailer (48 B)           |
| Global footer: block table | member manifest | file SHA-256 | meta SHA-256 |
| Trailer (16 B): footer_len u32 | footer CRC32C u32 | block_count u32 | "4ASW" |
```

리더는 파일 끝에서 푸터를 찾고, 푸터의 절대 오프셋으로 블록을 찾습니다. 마지막 블록과 푸터 사이의
바이트(카탈로그)는 복원에 필요하지 않으므로, 카탈로그가 생기기 전에 만든 리더도 이 아카이브를 그대로
읽습니다.

## 기능 플래그

프리앰블에 있는 `u64`입니다. 비트 0–31은 **필수**입니다. 리더가 모르는 필수 비트를 만나면 그 비트를
밝히는 오류로 멈춰야 합니다. 비트 32–63은 **선택**이며 무시해도 됩니다.

| 비트 | 이름 | 의미 |
|---|---|---|
| 0 | `HAS_SYM_GROUP` | 블록 안에서 행을 심볼별로 묶음 |
| 1 | `HAS_SPARSE_LANE` | 희소 보정 레인 |
| 2 | `HAS_FALLBACK_SIDE_LANE` | 행을 원문 그대로 보조 레인에 보관 |
| 3 | `HAS_MEXC_PB_UNPACK` | MEXC protobuf 프레임을 레인으로 풀어 저장 |
| 4 | `HAS_OB_DIFF3_LRU` | 호가창 차분 부호화 |
| 5 | `HAS_COLUMNAR3` | 범용 JSON 컬럼 부호화 |
| 6 | `HAS_ZERO_PARSE_SUBBLOCKS` | 병합된 서브블록 |
| 7 | `HAS_SEEK_CHECKPOINTS` | 블록 안의 탐색 체크포인트 |
| 8 | `HAS_4GROUP_LANES` | 블록당 독립 레인 그룹 4개 |
| 9 | `HAS_XSTREAM_REF` | 일부 블록을 같은 파일의 앞선 블록을 참조해 부호화 |
| 32 | `HAS_SYMBOL_BLOOM_128` | 블록마다 128비트 심볼 필터 |
| 33 | `HAS_VIRTUAL_MANIFEST` | 멤버 목록(번들) |
| 34 | `HAS_CANONICAL_MODE` | 원본 이름·생성 시각 없음: 같은 입력이면 같은 바이트 |
| 35 | `HAS_DRIFT_TELEMETRY` | 블록마다 빠른 경로 적중률 |

## 메타

정규화된 JSON(모든 단계에서 키를 바이트 순으로 정렬, 공백 없는 구분자)이며, CRC32C와 푸터의
`meta_sha256`으로 확인하므로 둘 중 하나만 바꿔치기할 수 없습니다.

| 키 | 값 |
|---|---|
| `wsa_meta` | `1` |
| `exchange` | 소문자 거래소 이름 |
| `market` | `spot`, `perp`, `futures`, `deriv`(여러 시장, 행마다 자기 시장을 밝힘) |
| `stream` | `trade`, `orderbook`, `raw`, `trade+ticker`, … |
| `source_name` | 원본 파일 이름(`--canonical`이면 생략) |
| `labels_from` | `file_name`, `options`, `file_name+options` |
| 그 밖의 키 | `pack --meta KEY=VALUE`로 준 자유 라벨(문자열 값) |

리더는 모르는 키를 무시합니다.

## 블록

블록마다 온전한 행들이 들어 있고, 블록 하나만으로 복원됩니다. 고정 128바이트 헤더는 다음과 같습니다.

| 필드 | 타입 |
|---|---|
| `ts_min_us`, `ts_max_us` | i64, 수신 시각 범위 |
| `raw_bytes`, `comp_bytes` | u64 |
| `row_count` | u32 |
| `tier_counts` | 3 × u32 |
| `transform_id` (어댑터), `codec_id` | u8, u8 |
| `group_count`, `subblock_count` | u8, u8 |
| `fast_path_hit_ppm` | u32 |
| `sym_count` | u32 |
| `symbol_bloom` | 16바이트 |
| `orig_block_sha256` | 32바이트, 블록 원본 행의 SHA-256 |
| `recipe` | 16바이트, 인코더 기록(디코딩에는 불필요) |
| `header_crc32c` | u32, 앞 124바이트의 CRC32C |

페이로드는 최대 4개의 레인 그룹이며, 각각 블록의 코덱으로 압축됩니다.

| `codec_id` | 코덱 |
|---|---|
| 0 | 없음 |
| 1 | zstd 19, 장거리 매칭 |
| 2 | zstd 3 |
| 3 | LZMA2 (raw 스트림, lc 1 lp 0 pb 0) |
| 4 | zstd 22, 장거리 매칭 |
| 5 | 텍스트용 LZMA2 (lc 3 lp 0 pb 2) |
| 6 | brotli, 품질 11 (윈도 ≤ 2^24) |
| 7 | 레인 그룹마다: 1바이트(3 또는 6) 뒤에 그 코덱의 스트림 |

어댑터(`transform_id`)는 행을 레인으로 바꿉니다. `0`은 행을 그대로 두고, 나머지는 거래소 행을 컬럼(심볼,
정수와 스케일로 나눈 소수, 델타로 표현한 시각, JSON 골격)으로 나눕니다. 어댑터가 바이트 단위로 재현할 수
없는 행은 원문 그대로 폴백 레인에 들어가므로 어떤 입력이든 받아들입니다. 어댑터 버전은 페이로드 안에
기록되며, 리더는 모르는 버전을 추측하지 않고 거부합니다.

## 카탈로그

```text
| summary (zstd 19, JSON) | detail (zstd 9, JSON) | trailer (48 B) |
trailer: u64 summary_len | u64 detail_len | u32 CRC32C(summary) | u32 CRC32C(detail)
         | u32 catalog_ver (1) | u32 parser_version | 8 B reserved | "WSC1\0\0\0\0"
```

- **요약(summary):** `catalog_ver`, `parser_version`, `footer_digest`(인코딩된 푸터의 SHA-256이라 카탈로그가
  다른 푸터를 설명하는 일이 없음), 거래소, 시장, 스트림, 멤버·블록·행 수, 원본 바이트, 수신 시각
  범위(`recv_ms`)와 이벤트 시각 범위(`event_us`), 타입별 레코드 수, 종류별 행 수(`records`, `unsupported`,
  `unknown`, `bad`, `backfill_excluded`), `recv_outliers`, 분 단위 커버리지 비트맵,
  `symbols: [[name, records, first_ms, last_ms]]`. `inspect`는 이 부분(몇 KB)만 읽습니다.
- **상세(detail):** 멤버마다 이름, 스트림, 시간, 원본 바이트, SHA-256, 행 수, 같은 집계, 커버리지, 심볼 id,
  첫 블록과 블록 수. 블록마다 정확한 심볼 id. 그리고 복원된 전체 스트림의 SHA-256 상태인 `stream_sha`가
  있어, 덧붙일 때 예전 블록을 읽지 않고도 파일 SHA-256을 이어서 계산합니다.
- **원천 증명(선택 키, 멤버마다):** `source_name`(폴더 제외), `source_sha256`·`source_size`(입력 파일
  자체 바이트, 압축 해제 전), `source_chain`(그 앞의 파일들, 오래된 것부터 `[{name, sha256, size}]`).
  없으면 기록되지 않은 것이며 리더는 없는 키를 `null`로 읽습니다. 형식 버전(`catalog_ver`)은 그대로이고,
  예전 리더는 모르는 키를 무시합니다. 채우는 규칙은 [원천 증명과 영수증](../guide/merging-and-migration.md#source-provenance)에
  있습니다.
- **커버리지**는 수신 시각 기준입니다. q01과 q99를 행 수신 시각의 1·99 백분위수라 하고
  `m = max(q99 − q01, 60분)`이라 할 때, `[q01 − m, q99 + m]` 안의 분(중앙값 ± 31일로 제한)을 표시합니다.
  그 밖의 행은 개수만 셉니다(`recv_outliers`). 그래서 시계 하나가 틀려도 비트맵이 비대해지지 않습니다.
- `parser_version: 0`은 그 거래소에 Canonical 파서가 없다는 뜻입니다. 심볼과 레코드 종류는 비고, 행 수,
  시각, 커버리지는 채워집니다.

## 푸터

블록 표(블록마다 오프셋, 길이, 시각 범위, 행 수, 코덱, 어댑터, 심볼 필터, SHA-256), 번들의 멤버 목록(멤버마다
이름, 첫 행, 행 수, SHA-256), 원본 스트림 전체의 SHA-256, 그리고 `meta_sha256`이 들어 있습니다. 그 뒤에
16바이트 트레일러(푸터 길이, 푸터 CRC32C, 블록 수, 매직 `4ASW`)가 오므로 리더는 마지막 16바이트로 한 번만
탐색하면 모든 것을 찾습니다.

## 덧붙이기

`pack --append`는 제자리에서 멤버를 추가합니다.

1. 마지막 블록의 끝부터 파일 끝까지의 바이트(기존 카탈로그와 푸터)를 그 오프셋, 원래 파일 길이,
   SHA-256과 함께 `ARCHIVE.append-journal`(`"WSAJRNL1" | orig_len | offset | sha256 | bytes`)에 저장하고
   동기화합니다.
2. 그 오프셋부터 새 멤버를 새 블록으로 씁니다. 기존의 마지막 블록은 다시 열지 않습니다.
3. 새 카탈로그와 푸터를 쓰고, 파일을 동기화한 뒤 다시 열어 새 블록을 검증합니다.
4. 저널을 지웁니다.

실행 시 저널이 있으면 먼저 저장된 바이트를 되돌려 쓰고 저장된 길이로 잘라 아카이브를 정확히 원래대로
되돌립니다. 저널이 있는 아카이브는 `verify`와 `unpack`이 거부합니다.

## 무결성

- 블록(원본 행), 멤버, 전체 스트림마다 SHA-256. 모든 헤더, 메타, 카탈로그 각 부분, 푸터에 CRC32C.
- SHA-256은 손상을 찾아낼 뿐 인증은 하지 않습니다. 아카이브는 암호화되지 않습니다.
- 리더는 모르는 필수 기능 비트, 코덱 id, 어댑터 버전을 만나면 잘못 복원하지 않고 오류로 거부합니다.
  장기 보관 아카이브 옆에는 리더(또는 WASI 복원기)를 함께 두세요.
