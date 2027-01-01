# 변경 이력

## 0.8.0 (준비 중, 2026-12-29 기준)

**먼저 볼 것:** 0.8.0이 쓴 아카이브는 0.7.1 이하의 프로그램이 읽지 못할 수 있습니다. 읽는 쪽을 먼저 바꾸고 쓰는 쪽을 바꾸세요.
이전 버전의 아카이브는 모두 그대로 읽힙니다.

- **가이드의 크기·속도 표는 스스로 고쳐집니다.** 예약 작업이 [기준 자료](reference/samples.md)를 Parquet과 레벨 1~5로 재서 거래소 페이지와 [벤치마크](reference/benchmarks.md)의 표를 고칩니다. 사람이 한 번 재서 적어 둔 표는 모두 뺐고, 아직 재지 않은 칸은 `–`로 나옵니다.
- **레벨 5가 줄에 이미 들어 있는 값을 계산해 냅니다.** 어떤 필드는 나머지 줄에서 정해집니다. Hyperliquid 의 체결 해시, 업비트·빗썸 호가의 합계, Kraken 호가의 체크섬이 그렇습니다. 레벨 5 는 이런 값을 빼고 담았다가 읽을 때 다시 계산합니다. 같은 바이트로 돌아오고 파일이 작아질 때만 그렇게 합니다. 전체 표본 5개가 합쳐서 26.7% 작아졌습니다: Hyperliquid 선물 42.2%, Kraken 현물 22.0%, Kraken 선물 18.6%, 업비트 현물 16.3%, 빗썸 현물 10.7%. 다른 거래소의 파일 크기는 그대로입니다. 이런 파일은 담는 데 최대 두 배 걸립니다. 이 판보다 오래된 프로그램은 이런 파일을 읽지 못합니다.
- **레벨 5가 약 5분의 1 더 작아집니다.** 줄을 한 번 더 다른 방식(코덱 9)으로 담아 작은 쪽을 남깁니다. 표본 20개에서 평균 21.8% 작았고 커진 것은 없습니다. 대신 담기는 약 9배 오래 걸리고 읽기는 초당 0.1~0.5 MB입니다. 이 판보다 앞선 프로그램은 그런 파일을 읽지 못합니다. 다른 레벨과 전에 쓴 레벨 5 파일은 그대로입니다.
- **거래소 16곳을 더해 59곳을 레코드로 읽습니다:** Aster, BitMart, Bitrue, Bitunix, CoinEx, Coins.ph, DigiFinex, HashKey, LBank,
  NDAX, Orderly, Pionex, Poloniex, Polymarket, Toobit, WEEX. 확인하지 못한 값은 비워 둡니다
  ([스키마](spec/canonical.md#new-venues)). BitoPro의 체결과 티커도 읽습니다. 카탈로그 `parser_version`은 8입니다.
- **파일을 고르지 않고 읽습니다:** `library`로 폴더를 등록하면 `get`이 거래소, 종류, 종목, 날짜로 찾아 읽습니다. `--fetch`는 없는
  과거 자료를 내려받습니다. `table`은 데이터베이스에서 떠 온 표를 읽습니다. [자료 찾고 읽기](guide/reading.md) 참고.
- **시간 범위와 종목 읽기가 빨라졌습니다.** 필요 없는 블록은 풀지 않습니다. 시각으로 고를 때 KuCoin 선물의 체결과 BloFin의 펀딩비가
  빠지던 문제도 고쳤습니다.
- **값 수정:** 여러 거래소에서 틀리던 단위, 시각, 심볼을 고쳤습니다. 원본은 멀쩡하므로 다시 읽기만 하면 됩니다.
- **레벨 4와 5가 더 작고, 레벨 4는 몇 배 빠릅니다.** 거래소를 가리지 않고 행을 필드로 나누는 배치를 더했습니다.
  [압축 레벨](guide/compression-levels.md) 참고.
- **레벨 1은 `.jsonl.zst` 파일을 바이트 그대로 넣습니다.** `unpack --as-is`로 원래 파일을 다시 꺼냅니다.
- **`-j auto`**는 빈 코어, 남은 메모리, 디스크 상태에 맞춰 동시에 하는 수를 바꿉니다.
- **`upgrade`**는 폴더에서 레벨이 낮거나 옛 방법으로 압축된 블록만 다시 압축합니다.
- **`pack --append`는 아카이브 입력의 블록을 그대로 복사합니다**(`-l`이 없을 때). 전에는 레벨 4로 다시 압축했습니다. 작은 파일이 아주
  많은 폴더도 파트를 나눠 묶습니다.
- **`pack`이 되돌릴 수 없는 블록을 쓰지 않습니다.** 변환한 블록을 쓰기 전에 되돌려 원문과 견줍니다.
- **허브와 수집기:** 중앙 허브, 보관 PC가 직접 가져가기, 공백 없는 수집기 교체, 전 종목 수집과 솎아내기, 시장 데이터 화면을
  더했습니다. [통합 허브](integration/hub.md) 참고.
- **REST 자료:** `sources`가 공지와 지표 같은 자료를 정해진 주기로 모읍니다. [수집기 규격](guide/collector-spec.md#rest-sources) 참고.
- **캔들 조회가 몇 배 빠릅니다:** `get`이 줄을 한 번만 읽고, 종목 색인으로 파일을 찾고, 이웃 달 파일을 열지 않습니다. 거래소가 내려받기를 제공하는 캔들은 받은 것만 읽습니다(수집 파일까지 읽으려면 `--source all`). [자료 찾고 읽기](guide/reading.md) 참고.
- **작은 파일 합치기:** `library gather`가 종목별로 흩어진 캔들 파일을 달마다 하나로 합치고, `--years`로 끝난 해를
  분기·반기·한 해·여러 해 단위로 더 묶습니다. 이때 일봉·1시간봉처럼 블록이 작은 파일은 다시 싸서 더 줄입니다.
  [작은 파일 합치기](guide/storage.md) 참고.
- **보관 위치:** `library shelve`가 끝난 달을 다른 드라이브나 Google Drive로 옮깁니다. [보관 위치 나누기](guide/storage.md) 참고.

## 0.7.1 (2026-12-20)

- Bitkub `depthchanged`를 L2 스냅샷으로 변환하고 목차 `parser_version`을 6으로 올렸습니다.
- 기본 분할 기준은 4 GiB입니다. 분할 파일은 `.part001`, `.part002`로 저장하고 첫 분할 중단 시 추가 명령으로 복구합니다. 기존 파트도 인식합니다.
- 독립 압축 블록을 재압축 없이 합치거나 나눕니다. `verify --last`와 `verify --member NAME`으로 부분 검증을 지원합니다. 컨테이너와 코덱은 0.7.0과 호환됩니다.

## 0.7.0 (2026-12-20)

- **43개 거래소 모두 Canonical 정규화를 지원합니다.** 24곳에서 세 단계에 걸쳐 43곳으로 확대했습니다. 0.6.1에서 Backpack, Bitso, Bitvavo, Coincheck, Independent Reserve, Indodax, MAX, Tokocrypto 8곳을 추가했습니다. 이번에는 APAC 7곳(bitFlyer, GMO Coin, bitbank, BitoPro, Bitkub, BTC Markets, CoinDCX)과 나머지 4곳(BtcTurk, Foxbit, BloFin, Lighter)을 추가했습니다. 보관 전용은 0곳이며 미지원 채널도 `read --raw`로 읽을 수 있습니다.
- 카탈로그 `parser_version`을 5로 올리고 Tokocrypto 체결과 호가 심볼을 대문자로 통일했습니다.
- Bybit·OKX·Deribit 인버스 호가를 `["price", null, {"qty_contracts":"..."}]` 또는 `["price", null, {"qty_quote":"..."}]`로 출력합니다. 기초자산 수량은 추정하지 않습니다.
- `pack`과 `read`에서 `.gz`·`.zip`·`.tar.gz`를 디스크에 풀지 않고 스트리밍합니다. 수집기 봉투가 없는 공식 Bybit·OKX 호가에는 거래소 시각을 씁니다. 카탈로그를 만들 때 전체 호가 목록을 생성하지 않고 레벨을 검증합니다.
- `okx_l2(26)` v3, `bybit_ob(27)` v2, `derived_amounts(28)` v1을 추가했습니다. Bybit CSV와 Bitso의 금액 예측값이 원문과 다르면 원래 표기를 저장합니다.
- **0.6.x 이하 리더는 새 어댑터를 사용한 블록을 읽지 못합니다.** 리더를 먼저 업그레이드하세요. 기존 어댑터 24도 계속 읽습니다. 기본 SHA-256 검증은 엄격하게 유지합니다. 파생 필드 블록의 해시가 다를 때 `unpack --allow-derived-mismatch`를 명시해야만 검증되지 않은 단일 파일을 남길 수 있습니다. CRC 오류와 디코딩 오류는 계속 실패로 처리합니다.

## 0.6.1 (2026-12-19)

- **`read`가 거래소 8곳을 더 정규화합니다:** Backpack(현물·무기한: 체결, 최우선 호가, 호가창 업데이트, 마크
  가격·펀딩, 미결제약정, 캔들), Bitso(체결, REST 호가 스냅샷), Bitvavo(체결, 호가창 업데이트, 24시간 티커,
  캔들), Coincheck(체결, 호가창 업데이트), Independent Reserve(체결: ticker 채널마다 오는 사본은 한 번만),
  Indodax(체결, 호가창 스냅샷), MAX(체결, 호가창, 티커, 캔들), Tokocrypto(체결, 20단계 호가창, 티커).
  체결 방향과 단위는 수집 데이터로 확인했고, 스냅샷 없는 주문 단위 피드(Bitso `diff-orders`, Independent
  Reserve 주문 이벤트)는 정규화 미변환입니다(원본 무손실 저장). 전에 압축한 이 거래소들의 아카이브는 그대로
  읽히며, 카탈로그는 `pack ARCHIVE -o NEW`(`-l` 없이)로 갱신합니다.
- 웹소켓 프레임 하나의 메시지 여러 개가 든 행(`"m":{..} {..}`, Indodax)은 `rows_unknown`이 아니라 모든 메시지의
  레코드를 냅니다.
- `IDR`, `TWD`로 끝나는 심볼을 나눕니다(`BTCIDR` → `BTC-IDR`).

## 0.6.0 (2026-12-19)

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
- **원천 증명:** 멤버마다 자기를 만든 입력 파일(`source_name`, 같은 읽기에서 계산한 파일 자체 바이트의
  `source_sha256`·`source_size`)과 그 앞의 파일들(`source_chain`)을 기록하며, 새 입력 없이 다시 쓸 때는
  그대로 둡니다. `pack`은 입력 멤버마다 영수증을 `entries`로 보고합니다(출처, 실제 파트까지의 `bundle_path`,
  `member_name`, `orig_sha256`, `status`). `inspect --members`가 이 키를 보여 주고 `--json`에서는
  `member_list`로 보여 줍니다. [원천 증명과 영수증](guide/merging-and-migration.md#source-provenance) 참고.
- **카탈로그:** 모든 아카이브의 블록과 푸터 사이에 내용 요약(심볼, 레코드 종류, 종류별 행 수, 시각 범위, 분 단위
  커버리지)이 들어갑니다. `inspect DIR`은 파일 끝만 병렬로 읽으며 필터와 선택적 캐시를 지원합니다.
- `unpack --member / --from / --to`는 번들의 일부만 해당 블록만 디코딩해 복원합니다.
- `read`(예전 `normalize`, `read --raw`는 예전 `cat`), `verify`, `events`, `explain`, `diff`의 출력은 그대로입니다.
- `.wsvault-protect` 파일로 표시한 폴더 안에는 출력하지 않습니다.
- Python과 Node.js: `pack`, `unpack`, `verify`, `inspect`, `scan`, `read`, `rows`, `events`, `explain`,
  `source_row` / `sourceRow`.
- **`option_trade`:** Deribit 옵션 체결을 별도 레코드 타입으로 냅니다(`market_type` `option`, 심볼
  `BTC-USD-270226-56000-C`). `trade`와 섞이지 않습니다. `price_ccy`는 심볼에서 판별(인버스 BTC / ETH, 리니어
  USDC), `premium`, 행사가, 콜·풋, 만기 08:00 UTC, 백분율 단위 `iv_pct`(0과 999 → null), 지수·마크 가격,
  블록·콤보 레그는 `block_trade_id` / `combo_id`로 표시합니다. 예전에는 `rows_unsupported`였습니다. 카탈로그의
  파서 버전은 2입니다.
- `read --raw`가 일반 JSONL과 zstd JSONL(`.jsonl`, `.jsonl.zst`)도 아카이브처럼 읽습니다. 파일 하나든
  아카이브와 섞인 폴더든 같은 필터(`--limit`, `--symbol`, `--from` / `--to`, `--grep`, `--merge-ts`)가 그대로
  동작하며 Python·Node `rows`도 같습니다. 이런 파일에 `--member`를 주면 분명한 오류로 안내합니다.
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
