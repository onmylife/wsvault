# Bithumb

아카이브와 옵션에서 쓰는 거래소 이름: `bithumb` · 시장: 현물 (KRW 마켓, BTC 마켓)

!!! info "업비트와 같은 프로토콜·스키마"
    빗썸 공개 WebSocket은 업비트와 같은 SIMPLE 형식(`ty`, `cd`, `tp`, `tv`, …)을 쓰고, wsvault도 같은 파서로
    읽습니다. 다만 이 페이지는 빗썸만으로 완결되도록 채널, 필드, 단위, 예외를 모두 따로 적습니다. 업비트와
    다른 점(거래일 시작 시각, 호가창 시각 단위 등)은 [알려진 한계](#known-limits)에 있습니다.

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 (`ty`) / 수집 스트림 | Canonical 레코드 (`read`) |
|---|---|
| `trade` (스트림 `trade`) | trade |
| `ticker` (스트림 `ticker`) | ticker |
| `orderbook` (스트림 `orderbook`) | orderbook (스냅샷) |
| 수집기 최우선 호가 행 `{"c","a","as","b","bs","t",…}` (스트림 `top`) | bbo |
| 위 네 가지 외의 `ty` 값 | 정규화 미변환 (원본 무손실 저장). 실측 데이터에는 없음 |
| `candle.*` | 실시간으로 수집하지 않음 (실측 데이터 없음, 확인 안 됨) |

실측(2026-12-18 03:00 UTC 한 시간, 파일 전체): `trade` 34,292행 → trade 34,292, `ticker` 9,358행 →
ticker 9,358, `orderbook` 237,475행 → orderbook 237,475, `top` 790,572행 → bbo 790,572. 정규화 미변환·미인식·
불량 행은 모두 0입니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: 스트림마다 한 시간 파일 하나.
  `bithumb_spot_20261218T030000Z_trade_run-1-1.jsonl.zst`, `…_ticker_…`, `…_orderbook_…`, `…_top_…`
  ([수집기 규격](../guide/collector-spec.md) 참고). 접두어 `bithumb_spot`에서 거래소 `bithumb`, 시장 `spot`이
  정해집니다.
- 행 형태: 수집기 봉투 `{"r":수신시각_ms,"m":{…}}`. `m`이 빗썸이 보낸 메시지 그대로입니다
  (`us` / `local_ts_us`가 있으면 그쪽이 수신 시각으로 쓰입니다).
- 메시지 형식: SIMPLE 축약 키. 예: `{"ty":"trade","cd":"KRW-BTC","tp":…,"tv":…,"ab":"BID","sid":…,"ttms":…,"tms":…,"st":"REALTIME"}`.
- `top` 스트림은 빗썸 메시지가 아니라 수집기가 쓰는 최우선 호가 행입니다:
  `{"c":"KRW-PUNDIX","b":85.74,"bs":5832.5169,"a":86,"as":161.1286,"t":1797562799955318,"tas":…,"tbs":…}`.
- 심볼: `cd`(또는 `c`)가 `호가통화-기준통화`로 오며 `기준통화-호가통화`로 바뀝니다. `KRW-BTC` → `BTC-KRW`,
  `BTC-ETH` → `ETH-BTC`. `raw_symbol`에는 보낸 그대로 남습니다.

## 필드 매핑

모든 수치는 빗썸이 보낸 자릿수 그대로의 문자열(decimal)입니다. 가격은 호가통화(KRW 마켓은 KRW, BTC 마켓은
BTC), 수량은 기준통화 단위입니다.

**trade**

| 거래소 필드 | Canonical 필드 | 단위·규칙 |
|---|---|---|
| `cd` | symbol / raw_symbol | `KRW-BTC` → `BTC-KRW` |
| `tp` | price | 호가통화 |
| `tv` | base_qty | 기준통화 |
| (계산) | quote_qty | `tp × tv`, 정확한 고정소수점 |
| `ab` (`BID` / `ASK`) | side `1` / `-1` | 테이커 방향(`BID` = 매수 테이커) |
| `sid` | trade_id | 없으면 `{event_ts_us}_0` |
| `ttms` (ms), 없으면 `tms` | event_ts_us | µs로 변환 |
| `st` = `SNAPSHOT` | is_snapshot | 실측한 체결은 모두 `REALTIME` |
| — | is_liquidation, raw_contracts | 현물이므로 `null` |
| `pcp`, `c`, `cp`, `td`, `ttm` | (쓰지 않음) | 전일 종가·변동 정보, 원본에만 보존 |

**ticker**

| 거래소 필드 | Canonical 필드 | 단위·규칙 |
|---|---|---|
| `tp` / `tv` | last_px / last_qty | 0인 가격은 `null` |
| `op` / `hp` / `lp` | open_24h / high_24h / low_24h | 빗썸 거래일(00:00 KST = 15:00 UTC 시작) 기준, 0이면 `null` |
| `atv24h` | vol_24h_base | 롤링 24시간, 기준통화 |
| `atp24h` | turnover_24h_quote | 롤링 24시간, 호가통화 |
| `tms` (ms), 없으면 `ttms` | event_ts_us | |
| — | bid_px, bid_qty, ask_px, ask_qty | 티커에 최우선 호가가 없어 `null` |
| — | window_type | `rolling_24h` |
| `atv`, `atp`, `pcp`, `c`, `cp`, `scp`, `cr`, `scr`, `aav`, `abv`, `h52wp`, `h52wdt`, `l52wp`, `l52wdt`, `ms`, `its`, `dd`, `mw`, `tdt`, `ttm`, `ttms`, `ab` | (쓰지 않음) | 원본에만 보존 |

**orderbook**

| 거래소 필드 | Canonical 필드 | 단위·규칙 |
|---|---|---|
| `obu[].bp` / `obu[].bs` | bids `[가격, 수량]` | 가격 내림차순 |
| `obu[].ap` / `obu[].as` | asks `[가격, 수량]` | 가격 오름차순 |
| `obu` 개수 | depth_limit | 실측 데이터에서는 15 |
| `tms` (**µs**) | event_ts_us | 빗썸 호가창은 µs로 보냄(체결·티커는 ms) |
| — | is_snapshot | 항상 `true`(매 메시지가 전체 스냅샷) |
| — | seq_start, seq_end, seq_prev, checksum | 보내지 않아 `null` |
| 가격 또는 수량이 0인 단계 | (버림) | 빈 자리 채움값. 예: 1단계 `as: 0.0000` |
| `tas`, `tbs`, `lv`, `st` | (쓰지 않음) | 총 잔량·묶음 단위, 원본에만 보존 |

**bbo** (수집기 최우선 호가 행, 스트림 `top`)

| 행 필드 | Canonical 필드 | 단위·규칙 |
|---|---|---|
| `c` | symbol / raw_symbol | `KRW-PUNDIX` → `PUNDIX-KRW` |
| `b` / `bs` | bid_px / bid_qty | 가격이나 수량이 0이면 그쪽 호가는 `null` |
| `a` / `as` | ask_px / ask_qty | 같음 |
| (계산) | mid_px / spread | 양쪽이 있을 때만 |
| `t` (µs) | event_ts_us | |
| — | update_id | `null` |
| `tas`, `tbs` | (쓰지 않음) | 원본에만 보존 |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · orderbook**

```json
{"r":1797300000138,"m":{"ty":"orderbook","cd":"KRW-GRAM","tas":9865.7758,"tbs":14387.9561,"obu":[{"ap":976,"bp":973,"as":229.2849,"bs":2804.2821},{"ap":978,"bp":972,"as":147.4447,"bs":5565.8598},"… 13 more"],"lv":1,"tms":1797300000093409,"st":"REALTIME"}}
```

```json
{"record_type":"orderbook","exchange":"bithumb","market_type":"spot","symbol":"GRAM-KRW","raw_symbol":"KRW-GRAM","recv_ts_ns":1797300000138000000,"event_ts_us":1797300000093409,"recv_seq":8,"sub_idx":0,"is_snapshot":true,"depth_limit":15,"bids":[["973","2804.2821"],["972","5565.8598"],"… 13 more"],"asks":[["976","229.2849"],["978","147.4447"],"… 13 more"]}
```

**현물 · trade**

```json
{"r":1798530221256,"us":1798530221256439,"v":"bithumb","c":"trade+orderbook3","m":{"ty":"trade","cd":"KRW-CC","tp":116,"tv":636,"ab":"ASK","pcp":116,"c":"EVEN","cp":0,"td":"2026-12-29","ttm":"16:43:41","ttms":1798530221193,"sid":1798530221193602,"tms":1798530221237,"st":"REALTIME"}}
```

```json
{"record_type":"trade","exchange":"bithumb","market_type":"spot","symbol":"CC-KRW","raw_symbol":"KRW-CC","recv_ts_ns":1798530221256439000,"event_ts_us":1798530221193000,"recv_seq":0,"sub_idx":0,"trade_id":"1798530221193602","price":"116","base_qty":"636","quote_qty":"73776","side":-1,"is_snapshot":false}
```

**현물 · ticker**

```json
{"r":1798530233405,"us":1798530233405222,"v":"bithumb","c":"ticker1","m":{"ty":"ticker","cd":"KRW-MTL","op":235,"hp":240,"lp":231,"tp":234,"pcp":234,"c":"EVEN","cp":0,"scp":0,"cr":0E-8,"scr":0E-8,"tv":22,"atv":17815.44438267,"atv24h":185161.85731608,"atp":4173356.60508377,"atp24h":42245034.13755464,"tdt":"20261229","ttm":"164353","ttms":1798530233344,"ab":"BID","aav":12750.87763766,"abv":5064.56674501,"h52wp":677,"h52wdt":"2026-01-13","l52wp":199,"l52wdt":"2026-12-28","ms":"ACTIVE","its":false,"dd":"","mw":"NONE","tms":1798530233386,"st":"REALTIME"}}
```

```json
{"record_type":"ticker","exchange":"bithumb","market_type":"spot","symbol":"MTL-KRW","raw_symbol":"KRW-MTL","recv_ts_ns":1798530233405222000,"event_ts_us":1798530233386000,"recv_seq":1,"sub_idx":0,"last_px":"234","last_qty":"22","open_24h":"235","high_24h":"240","low_24h":"231","vol_24h_base":"185161.85731608","turnover_24h_quote":"42245034.13755464","window_type":"rolling_24h"}
```
<!-- /samples -->

## 알려진 한계 {#known-limits}

- **티커 시가·고가·저가는 빗썸 거래일 기준**입니다. 거래일은 00:00 KST(15:00 UTC)에 시작하며(업비트는
  00:00 UTC), 그날 첫 틱은 `op` = `lp` = 0을 보냅니다. 0인 가격은 `null`로 기록합니다. 거래량(`atv24h`,
  `atp24h`)은 롤링 24시간이라 `window_type`은 `rolling_24h`입니다.
- **시각 단위가 채널마다 다릅니다.** 호가창 `tms`는 µs, 체결·티커 `tms` / `ttms`는 ms입니다. 크기로 판별해
  모두 µs로 맞춥니다.
- **호가창은 매번 전체 스냅샷**이고 순번·체크섬이 없어 연속성 검증은 할 수 없습니다.
- **티커에는 최우선 호가가 없습니다.** 최우선 호가는 `top` 스트림의 bbo 레코드로 보세요.
- 정규화 미변환 행도 원본은 모두 아카이브에 그대로 있습니다(`read --raw`).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws-api.bithumb.com/websocket/v1`입니다. 내장 수집기는 `trade`와 `orderbook`을 한 연결에 함께, `ticker`는 다른 연결에 구독합니다.
- 2026-12-29 17:00 KST부터 한 연결에 넣을 수 있는 `codes`는 `ticker`, `trade`, `orderbook`을 모두 더해 250개까지입니다. 수집기는 200개를 기준으로 나누고 220개를 넘기지 않습니다. 체결과 호가를 함께 받는 연결 하나에 약 100개 마켓이 들어갑니다.
- 접속 요청이 초당 10번을 넘으면 429가 오고 그 IP는 10분 동안 막힙니다. 수집기는 거절을 받으면 600초 동안 다시 접속하지 않습니다.
- 최우선 단계에 가격은 있는데 수량이 `0.0000`인 호가창이 있습니다(5,412개 중 202개). 이런 단계는 레코드에서 뺍니다.
- 티커의 거래일은 KST 기준입니다. [알려진 한계](#known-limits)를 보세요.

## 과거 자료

- 받을 수 있는 봉: 1분, 3분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월. 한 번에 200개씩 옵니다. 년봉은 없습니다.
- 요청에 넣는 `to` 시각은 KST로 읽힙니다. UTC로 넣으면 9시간 어긋납니다.
- 일봉은 15:00 UTC(00:00 KST)에 시작합니다. 2019년 일봉까지 받아 보았습니다. 더 앞은 확인 안 됨.
- 문서에 적힌 공개 요청 제한은 초당 150번입니다.
- 상장 폐지된 마켓은 404입니다. 목록에는 504개 마켓이 있었습니다(2026-12-26).
- 일봉 거래량을 더해도 주봉·월봉 거래량과 정확히 같지 않습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 27% | 9.8% | 100% | 9.5% | 2.3% | 2.0% | 1.9% | 14배 작음 |
| 호가창 | 91.5 MB | 26% | 8.9% | 100% | 8.7% | 1.9% | 1.6% | 1.6% | 16배 작음 |
| 체결 | 5.99 MB | 22% | 13% | 100% | 12% | 4.7% | 4.1% | 4.1% | 5.3배 작음 |
| 티커 | 2.50 MB | 41% | 20% | 100% | 19% | 11% | 10% | 10% | 4.1배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 27.0 | 0.15 | 123 | 0.05 | 288 |
| Parquet zstd | 9.78 | 0.19 | 123 | 0.07 | 285 |
| WSVault 레벨 1 | 100 | 0.74 | 213 | 0.49 | 201 |
| WSVault 레벨 2 | 9.48 | 2.2 | 206 | 0.51 | 223 |
| WSVault 레벨 3 | 2.33 | 5.2 | 401 | 0.91 | 378 |
| WSVault 레벨 4 | 1.97 | 17.0 | 409 | 1.4 | 380 |
| WSVault 레벨 5 | 1.93 | 40.7 | 415 | 1.00 | 386 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
# 압축(원본 100% 무손실) 후 검증
wsvault pack bithumb_spot_20261218T030000Z_trade_run-1-1.jsonl.zst -o bithumb_trade.wsvault
wsvault verify bithumb_trade.wsvault

# 행 수와 레코드 종류별 집계
wsvault read --summary bithumb_trade.wsvault

# 표준 레코드: 체결 5건, 특정 심볼(표준 표기나 빗썸 표기 모두 가능)
wsvault read bithumb_trade.wsvault -t trade --limit 5
wsvault read bithumb_trade.wsvault -s KRW-BTC --limit 5

# 원본 행 그대로, 레코드의 원본 행 찾기, 원래 파일로 복원
wsvault read --raw bithumb_trade.wsvault --limit 3
wsvault read bithumb_trade.wsvault --source-row 0
wsvault unpack bithumb_trade.wsvault -o restored.jsonl
```

```python
import wsvault
for rec in wsvault.read("bithumb_trade.wsvault", types="trade", symbols="BTC-KRW", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["quote_qty"], rec["side"])

for rec in wsvault.read("bithumb_top.wsvault", types="bbo", limit=3):
    print(rec["symbol"], rec["bid_px"], rec["ask_px"], rec["spread"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bithumb_trade.wsvault', { types: 'trade', symbols: 'BTC-KRW', limit: 5 }))
  console.log(rec.symbol, rec.price, rec.base_qty, rec.side);
for await (const rec of w.read('bithumb_orderbook.wsvault', { types: 'orderbook', limit: 1 }))
  console.log(rec.symbol, rec.depth_limit, rec.bids[0], rec.asks[0]);
```
