# 자료 찾고 읽기

자료를 읽는 길은 셋입니다.

| 명령 | 언제 쓰나 |
|---|---|
| `wsvault get` | 거래소·종류·종목·날짜만 알 때. 파일은 프로그램이 찾습니다. 없는 것은 내려받을 수도 있습니다. |
| `wsvault read` | 읽을 파일이나 폴더를 알 때 |
| `wsvault table` | 데이터베이스에서 떠 온 표를 읽을 때 |

`get`과 `read`의 결과는 같은 모양의 레코드입니다. 필드 설명은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

## 1. 폴더 등록하기 {#folders}

`get`은 등록한 폴더 안에서 찾습니다. 등록은 한 번이면 됩니다. 원본 파일은 읽기만 합니다.

```sh
wsvault library use  catalog/                  # 목록을 둘 폴더. 그 뒤로는 --home이 필요 없음
wsvault library add  archive/ --name live      # 아카이브가 있는 폴더
wsvault library sync                           # 새 파일, 바뀐 파일, 없어진 파일만 반영
wsvault library list                           # 등록한 폴더와 날짜
wsvault library report                         # 거래소·자료·폴더마다 파일, 행, 용량, 레벨, 기간 (JSON)
wsvault library find BTC                       # 어느 거래소에 무엇이 언제부터 언제까지 있나
```

- 거래소에서 받은 과거 자료 폴더는 `--provenance official_archive`처럼 출처를 적습니다. 값은 `ws_live`(기본),
  `official_archive`, `dex_onchain`, `oracle_paid`입니다.
- 압축하지 않은 `.jsonl.zst` 수집 파일도 넣으려면 `--raw`를 붙입니다.
- Windows에서는 드라이브를 문자가 아니라 일련번호로 기억합니다. 드라이브 문자가 바뀌어도 찾습니다. 드라이브가
  빠져 있으면 목록은 남겨 두고 연결하라고 알립니다.
- 훑는 데 1.5초가 안 걸리는 폴더는 읽을 때 알아서 새로 봅니다(5분에 한 번). 더 큰 폴더는 `sync`를 따로
  실행하세요.
- 파일을 다른 곳으로 옮겼으면 새 폴더를 `add`하고 `sync`한 다음, 하루치를 실제로 읽어 보세요.
- 거래소가 코인 이름을 바꾸면 `library link`로 옛 이름과 새 이름을 잇습니다. 그 뒤에는 어느 이름으로 물어도 둘
  다 읽습니다.

## 2. 한 줄로 읽기: `get`

```sh
wsvault get upbit trade BTC 2026-12-24                     # 하루
wsvault get binance:perp trade BTC 2026-12-24              # 거래소:시장
wsvault get bithumb 1h BTC 2026-12-20 2026-12-21 --fetch   # 캔들은 종류 자리에 길이. 없으면 받아서 읽음
wsvault get hyperliquid trade cash:TSLA 2026-07-02         # Hyperliquid는 기본이 perp
```

- **종류:** `trade`, `bbo`, `ticker`, `orderbook`, `derivative`, `option_trade`, 또는 캔들 길이 `1m` `5m` `1h` `1d`.
- **종목:** `BTC`, `KRW-BTC`, `BTCUSDT`, `ETHBTC` 가운데 편한 것을 씁니다. 거래소 표기로 바꿔 찾습니다.
- **시장:** 기본은 `spot`이고 Hyperliquid만 `perp`입니다. `--market`이나 `거래소:시장`으로 바꿉니다.
- **날짜:** UTC 하루 단위이고 끝 날을 포함합니다. 거래소 시각으로 고르며, 캔들은 시작 시각으로 고릅니다.
  수신 시각으로 고르는 `read --from / --to`와 다릅니다.

| 옵션 | 뜻 |
|---|---|
| `--plan` | 읽지 않고, 무엇을 읽고 무엇을 받게 되는지만 JSON으로 알려 줍니다. 종목을 `A,B,C`나 `@파일`로 여럿 줄 수 있고, 종목마다 `held`, `can_download`, `nothing_there`, `cannot` 중 하나로 답합니다. |
| `--fetch` | 없는 것 가운데 받을 수 있는 것을 먼저 받은 뒤 읽습니다. |
| `--source` | `auto`(기본), `live`(수집한 것만), `archive`(받은 것만), `all`(둘 다, 겹치는 것 포함). 거래소가 내려받기를 제공하는 캔들은 `auto`에서 받은 것만 읽습니다. 수집 파일에는 모든 종목의 모든 채널이 섞여 있어 한 종목의 캔들을 찾는 데 오래 걸리기 때문입니다. 아직 받지 않은 기간은 `--fetch`로 받거나 `--source all`로 수집 파일까지 읽으세요. |
| `--refilled` | 수집이 끊긴 동안을 나중에 REST로 다시 받은 체결도 냅니다(`is_backfill: true`). `read`에서는 `--include-backfill`입니다. |
| `--limit`, `-j` | 레코드 수, 동시에 푸는 블록 수(기본 3) |

여러 파일이 같은 시간을 담고 있으면 이렇게 고릅니다.

- 한 시간씩 정합니다. 받은 과거 자료가 있으면 그것을, 없으면 그 시간을 가장 많이 담은 수집 자료를 씁니다.
- 체결은 여러 수집 자료를 시각순으로 합치고, 같은 체결은 한 번만 냅니다.
- 캔들은 같은 것이 여러 번 있어도 한 번만 냅니다.
- 자료가 없는 시간이 있으면 몇 시간인지 표준 오류로 알립니다.

## 3. 받아서 읽기: `--fetch`

없는 자료를 거래소에서 받아 레벨 4로 압축하고, 전체를 검증하고, 등록한 뒤에 읽습니다. 받은 원문은 그대로 남아
`read --raw`로 볼 수 있습니다.

| 종류 | 받을 수 있는 거래소 |
|---|---|
| 캔들 | upbit, bithumb, coinone, korbit, mexc, binance, okx, bybit, bitget, gate, coinbase, kraken, kucoin, htx, bitfinex, hyperliquid, deribit, bingx (18곳) |
| 체결 | binance, bybit, gate |
| 호가창 | okx, bybit, gate |

- 거래소마다 되는 시장과 캔들 길이, 주의할 점, 압축 크기는 [차트와 과거 자료](../history/index.md)에 있습니다.
- Binance 자료에는 비상업 조건 표시(`binance-nc`)가 붙습니다.
- 한 번 물어본 날은 기억합니다. 자료가 없다고 답한 날을 매번 다시 묻지 않습니다.
- 429나 418을 받으면 그 자리에서 멈춥니다.
- 캔들은 끝난 날까지만 셉니다. 오늘 캔들은 아직 바뀔 수 있습니다.
- 캔들 레코드에는 시작 시각(`open_ts_us`)이 있습니다. 과거 시험에 쓸 때는 시작 시각에 `interval_sec`을 더한
  끝 시각부터 아는 값으로 다루세요. 시작 시각에 쓰면 종가를 미리 본 셈이 됩니다.

## 4. 파일을 알 때: `read`

```sh
wsvault read archive/ -t trade -s BTC-KRW --from 2026-12-24T05:00Z --to 2026-12-24T06:00Z
wsvault read --raw archive/upbit_spot_20261224_raw.wsvault --limit 5    # 받은 원래 줄
```

### 시간으로 건너뛰기

`--from`과 `--to`를 주면 그 범위에서 앞뒤 1분을 벗어난 블록은 풀지 않습니다. 묶음 안의 파일별 수신 시각과
블록마다 있는 종목 목록도 함께 봅니다. 결과는 전체를 읽고 거른 것과 같습니다.

| 읽은 것 | 전 | 후 |
|---|---|---|
| Bitso 한 달 묶음(298 MB)에서 1시간 (2026-12-25) | 52.1초 | 8.4초 |
| 업비트 30분 체결 37,158건 (2026-12-25) | 42.2초 | 7.2초 |
| MEXC 한 달 묶음에서 한 종목 1시간 (2026-12-28) | 151초 | 9초 |
| MEXC 1시간의 모든 체결 (2026-12-28) | 45초 | 9초 |
| Bybit 403 MB 묶음에서 체결 2건 (2026-12-28) | 100초 넘음 | 5초 |

- **처음부터 풀어야 하는 곳:** 앞줄을 알아야 뒷줄을 읽을 수 있는 거래소입니다. Bitfinex, Independent Reserve,
  GMO Coin은 늘 그렇고, Bybit과 Phemex는 티커나 파생상품 값을 물을 때만 그렇습니다.
- **호가를 묻지 않을 때:** 업비트, 빗썸, MEXC의 섞인 블록에서는 호가 줄을 풀지 않습니다. 이때는 블록 전체의
  SHA-256을 대조할 수 없어 부분마다 CRC만 확인합니다. 원문까지 확인하려면 `verify`를 쓰세요.
- **쓰는 중인 묶음:** 덧붙이기가 끝날 때까지 최대 60초 기다린 뒤 읽습니다.
- 환경 변수 `WSVAULT_READ_NO_INDEX=1`은 이 건너뛰기를 끕니다. 결과를 견줄 때 씁니다.

## 5. 표 읽기: `table`

데이터베이스에서 떠 온 표를 데이터베이스 없이 읽습니다.

```sh
wsvault table                                              # 무슨 표가 있고 열이 무엇인지, 언제 뜬 것인지
wsvault table candle_day --where market=KRW-BTC --from 2026-12-01 --to 2026-12-24
wsvault table macro_daily --where series=DGS10 --columns obs_date,value --jsonl
```

- 결과는 CSV이고 `--jsonl`을 주면 한 줄에 JSON 하나입니다.
- `--where`에 같은 열을 여러 번 쓰면 그 값들 중 하나인 줄을 고릅니다.
- 표는 뜬 순간의 사본입니다. 그 뒤에 바뀐 것은 들어 있지 않습니다.
- 표 폴더는 `--tables`, 환경 변수 `WSVAULT_TABLES`, 목록 폴더 옆의 `wsvault_tables` 순서로 찾습니다.

웹소켓이 아니라 REST로 모은 공지·지표 같은 자료는 [수집기 규격](collector-spec.md#rest-sources)을 보세요.

## 아직 안 되는 것

- 한 번에 여러 종목을 읽는 `get`은 없습니다. `--plan`만 여러 종목을 받습니다.
- 체결로 캔들을 만드는 기능은 없습니다.
- `--source all`은 겹치는 자료를 그대로 냅니다. 체결과 캔들 밖의 종류는 중복을 빼지 않습니다.
- 수집기를 교체하는 동안에는 두 벌이 함께 받습니다. 그때의 호가창은 두 번 나올 수 있습니다.
- LBank는 웹소켓과 REST에 같은 체결이 있어 한 번만 냅니다. 다만 파일마다 따로 세므로, 파일이 이어지는
  자리에서는 `read`에 같은 체결이 다시 나올 수 있습니다. `get`은 걸러 냅니다.
- Hyperliquid 온체인 체결 파일(`fills_*`)은 이름만 보고 등록하므로 `library find`에 종목별로 나오지 않습니다.
  `get`은 됩니다.
- Python과 Node.js에는 `get`과 `table`이 없습니다. 명령을 실행해 출력을 읽으세요.
