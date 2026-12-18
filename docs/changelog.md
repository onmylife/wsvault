# 변경 이력

## 0.6.0 (미출시)

**명령줄이 새로 바뀌었습니다:** 데이터용 명령 다섯 개(`pack`, `unpack`, `read`, `verify`, `inspect`)와 진단용 세
개(`events`, `explain`, `diff`). 0.5의 나머지 명령은 제거되었습니다. [명령 대응표](guide/merging-and-migration.md#commands-of-05)
참고. 0.5 이하의 아카이브는 전처럼 읽히고, 0.5.1은 0.6.0 아카이브를 읽습니다.

- `pack -l 1–5`: 레벨 raw, fast, edge, archive(기본), cold. 입력이 하나면 아카이브, 여럿이면 번들이 됩니다.
  아카이브 입력은 `-l`이 있으면 재인코딩하고(`--fast`: 레인만 다시 압축), `-l`이 없으면 블록은 그대로 두고 라벨과
  카탈로그만 다시 씁니다. `--in-place`는 왕복 확인 뒤 입력을 교체합니다.
- `pack --append`는 제자리에서 멤버를 추가하며, 저널로 보호해 중간에 끊긴 실행을 다음 실행이 되돌립니다.
  `--copy`와 `--replace`는 대신 검증된 사본을 씁니다.
- `pack DIR -o OUT --group-by day|month|year [--max-bundle-size 2G]`: 거래소·시장·스트림·기간마다 번들 하나,
  이름과 SHA-256으로 중복 제거.
- **카탈로그:** 모든 아카이브의 블록과 푸터 사이에 내용 요약(심볼, 레코드 종류, 종류별 행 수, 시각 범위, 분 단위
  커버리지)이 들어갑니다. `inspect DIR`은 파일 끝만 병렬로 읽으며 필터와 선택적 캐시를 지원합니다.
- `unpack --member / --from / --to`는 번들의 일부만 해당 블록만 디코딩해 복원합니다.
- `read`(예전 `normalize`, `read --raw`는 예전 `cat`), `verify`, `events`, `explain`, `diff`의 출력은 그대로입니다.
- `.wsvault-protect` 파일로 표시한 폴더 안에는 출력하지 않습니다.
- Python과 Node.js: `pack`, `unpack`, `verify`, `inspect`, `scan`, `read`, `rows`, `events`, `explain`,
  `source_row` / `sourceRow`.
- 제거: WSA2 쓰기, `search`와 `index`(SQLite 의존성 포함).

## 0.5.1 (2026-12-17)

- `pack --threads N`은 블록을 최대 N개 동시에 인코딩합니다. N과 관계없이 아카이브는 바이트 단위로 같습니다.
- `normalize`가 단일 행 스트림의 WSA1 / WSA2 아카이브를 읽습니다.

## 0.5.0 (2026-12-17)

**리더를 먼저 업데이트하세요:** 0.4.0 이하는 WSA4를 열지 못합니다.

- `pack`이 WSA4를 씁니다: WSA3 블록에 옵션이나 수집기 파일 이름에서 가져온 라벨(거래소, 시장, 스트림, 원본 이름,
  `--meta`)을 더한 형식.
- `normalize`: 24개 거래소의 Canonical 스키마 v1 레코드(정확한 소수), Python·Node.js 바인딩.
- 인코더: Hyperliquid 어댑터, 범용 컬럼 부호화기의 따옴표 소수와 컬럼 간 예측기, 호가창 부호화기의 상대 레벨,
  더 큰 블록, 블록 1개짜리 파일용 brotli와 레인 탐색.
