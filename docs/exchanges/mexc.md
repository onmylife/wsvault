# MEXC

아카이브와 옵션에서 쓰는 거래소 이름: `mexc` · 시장: 현물(`BTCUSDT` → `BTC-USDT`), 무기한 선물(`BTC_USDT` → `BTC-USDT`, 코인으로 정산하는 `BTC_USD` → `BTC-USD`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `spot@public.aggre.deals.v3.api.pb` (protobuf 314) | trade |
| `spot@public.limit.depth.v3.api.pb@SYM@N` (303) | orderbook (스냅샷) |
| `spot@public.miniTicker(s)` (309 / 310) | ticker |
| REST 백필 행 (`"source":"rest-agg"`) | `is_backfill: true`인 trade (`--include-backfill` 없으면 제외) |
| 수집기 최우선 호가 행 | bbo |
| 선물 `push.deal` | trade · 수량은 계약 수(`raw_contracts`), 기초자산 수량 없음 |
| 선물 `push.depth` | orderbook (변경분) · `qty_contracts` |
| 선물 `push.depth.full` | orderbook (스냅샷, 20단계) · `qty_contracts` |
| 선물 `push.ticker` | ticker + derivative (마크, 지수, 펀딩 비율) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `mexc_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 바이너리 프레임은 봉투 안에 `{"protobufBase64":".."}`로 보관되고 읽을 때 디코딩됩니다.
- 백필 행: `{"r","event_ms","symbol","source":"rest-agg","m":{"p","q","T","m",..}}`.

## 필드 매핑

**trade (deals)**

| 거래소 필드 | Canonical 필드 |
|---|---|
| field 1 / 2 | price / base_qty |
| field 3 (1 buy, 2 sell) | side |
| field 4 | event_ts_us |
| field 5 | trade_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 필드 1 / 2 레벨 | asks / bids |
| field 4 (version) | seq_start / seq_end |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 필드 2 / 5 / 6 | last_px / high_24h / low_24h |
| 필드 8 / 7 | vol_24h_base / turnover_24h_quote |

**백필 trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` | price / base_qty |
| `m` (매수자가 메이커) | side |
| `T` (초 단위로 절삭) | event_ts_us |
| — | trade_id `bf_{event_ts_us}_{recv_seq}_{sub_idx}` |

**선물 trade** (`push.deal`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` | price |
| `v` (계약 수) | raw_contracts. base_qty와 quote_qty는 `null` |
| `T` (1 매수, 2 매도) | side |
| `t` (ms) | event_ts_us |
| `i` | trade_id |

**선물 orderbook** (`push.depth`, `push.depth.full`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks`: `[가격, 계약 수, 주문 수]` | 레벨, 수량은 `qty_contracts`. 변경분에서 계약 수 0은 그 가격을 지움 |
| `begin` / `end` (`push.depth`) | seq_start / seq_end |
| `version` (`push.depth.full`) | seq_start, seq_end |
| `cts` (ms) | event_ts_us |

**선물 ticker와 derivative** (`push.ticker`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastPrice` / `bid1` / `ask1` | last_px / bid_px / ask_px |
| `high24Price` / `lower24Price` | high_24h / low_24h |
| `amount24` | turnover_24h_quote. 코인으로 정산하는 계약(`BTC_USD`)은 vol_24h_base |
| `fairPrice` / `indexPrice` / `fundingRate` | mark_px / index_px / funding_rate |
| `timestamp` (ms) | event_ts_us |

**bbo** (수집기 최우선 호가 행)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c` | symbol / raw_symbol |
| `b` / `bs` | bid_px / bid_qty (가격이나 수량이 0이면 그쪽 `null`) |
| `a` / `as` | ask_px / ask_qty (같음) |
| (계산) | mid_px / spread, 양쪽이 있을 때 |
| `t` | event_ts_us |
| — | update_id `null` |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798258959907,"us":1798258959907425,"v":"mexc","c":"public38","m":{"channel":"spot@public.aggre.deals.v3.api.pb@100ms@KTAUSDT","protobufBase64":"Ci9zcG90QHB1YmxpYy5hZ2dyZS5kZWFscy52My5hcGkucGJAMTAwbXNAS1RBVVNEVBoHS1RBVVNEVDCUzNiEqzTSE28KRAoHMC4w… (240 characters)","publicAggreDeals":{"deals":[{"price":"0.03217","quantity":"82.65","time":1798258959879,"tradeId":"765362853451386880X0_765362853451386881X0","tradeType":2}],"eventType":"spot@public.aggre.deals.v3.api.pb@100ms"},"sendTime":1798258959892,"symbol":"KTAUSDT"}}
```

```json
{"record_type":"trade","exchange":"mexc","market_type":"spot","symbol":"KTA-USDT","raw_symbol":"KTAUSDT","recv_ts_ns":1798258959907425000,"event_ts_us":1798258959879000,"recv_seq":7,"sub_idx":0,"trade_id":"765362853451386880X0_765362853451386881X0","price":"0.03217","base_qty":"82.65","quote_qty":"2.6588505","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798258959761,"us":1798258959761286,"v":"mexc","c":"public51","m":{"channel":"spot@public.limit.depth.v3.api.pb@PEARLUSDT@20","protobufBase64":"Ci5zcG90QHB1YmxpYy5saW1pdC5kZXB0aC52My5hcGkucGJAUEVBUkxVU0RUQDIwGglQRUFSTFVTRFQwgcvYhKs0+hKgBQoNCgUx… (992 characters)","publicLimitDepths":{"asks":[{"price":"1.460","quantity":"0.92"},{"price":"1.463","quantity":"1.16"},"… 18 more"],"bids":[{"price":"1.448","quantity":"13.84"},{"price":"1.447","quantity":"1.48"},"… 18 more"],"eventType":"spot@public.limit.depth.v3.api.pb","lastOrderCreateTime":1798258959607,"version":"6233632"},"sendTime":1798258959745,"symbol":"PEARLUSDT"}}
```

```json
{"record_type":"orderbook","exchange":"mexc","market_type":"spot","symbol":"PEARL-USDT","raw_symbol":"PEARLUSDT","recv_ts_ns":1798258959761286000,"event_ts_us":1798258959745000,"recv_seq":42,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":6233632,"seq_end":6233632,"bids":[["1.448","13.84"],["1.447","1.48"],"… 18 more"],"asks":[["1.460","0.92"],["1.463","1.16"],"… 18 more"]}
```

**현물 · ticker**

```json
{"r":1798258964098,"us":1798258964098664,"v":"mexc","c":"tickers","m":{"channel":"spot@public.miniTickers.v3.api.pb@UTC+0","protobufBase64":"CidzcG90QHB1YmxpYy5taW5pVGlja2Vycy52My5hcGkucGJAVVRDKzAw3uzYhKs0shP9DgpcCgdVTlBVU0RUEgcwLjEzMDAxGgct… (2628 characters)","publicMiniTickers":{"items":[{"high":"0.131","lastCloseHigh":"0.131","lastCloseLow":"0.13","lastCloseRate":"-0.0001","lastCloseZonedRate":"0","low":"0.13","price":"0.13001","quantity":"758906.87","rate":"-0.0001","symbol":"UNPUSDT","volume":"98669.38531","zonedRate":"0"},{"high":"0.1367","lastCloseHigh":"0.1367","lastCloseLow":"0.1317","lastCloseRate":"0.0022","lastCloseZonedRate":"-0.0081","low":"0.1317","price":"0.1332","quantity":"460015.87","rate":"0.0015","symbol":"SUSHIUSDT","volume":"61441.3912","zonedRate":"-0.0089"},"… 15 more"]},"sendTime":1798258964062}}
```

```json
{"record_type":"ticker","exchange":"mexc","market_type":"spot","symbol":"UNP-USDT","raw_symbol":"UNPUSDT","recv_ts_ns":1798258964098664000,"event_ts_us":1798258964062000,"recv_seq":65,"sub_idx":0,"last_px":"0.13001","high_24h":"0.131","low_24h":"0.13","vol_24h_base":"758906.87","turnover_24h_quote":"98669.38531","window_type":"rolling_24h"}
```

**무기한 · trade**

```json
{"r":1798538347311,"us":1798538347311979,"v":"mexcperp","c":"perp4","m":{"symbol":"BTC_USD","data":[{"p":48586.7,"v":20,"T":2,"O":2,"M":2,"t":1798538347303,"i":"17575002743","cts":"1798538347303"}],"channel":"push.deal","ts":1798538347303}}
```

```json
{"record_type":"trade","exchange":"mexc","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC_USD","recv_ts_ns":1798538347311979000,"event_ts_us":1798538347303000,"recv_seq":10,"sub_idx":0,"trade_id":"17575002743","price":"48586.7","side":-1,"is_snapshot":false,"raw_contracts":"20"}
```

**무기한 · orderbook**

```json
{"r":1798538347011,"us":1798538347011787,"v":"mexcperp","c":"perp7","m":{"symbol":"ETH_USD1","data":{"cts":1798538346997,"asks":[[1576.99,12777,1]],"bids":[],"end":7299747195,"begin":7299747195,"version":7299747195},"channel":"push.depth","ts":1798538347000}}
```

```json
{"record_type":"orderbook","exchange":"mexc","market_type":"perp","symbol":"ETH-USD1","raw_symbol":"ETH_USD1","recv_ts_ns":1798538347011787000,"event_ts_us":1798538346997000,"recv_seq":5,"sub_idx":0,"is_snapshot":false,"seq_start":7299747195,"seq_end":7299747195,"bids":[],"asks":[["1576.99",null,{"qty_contracts":"12777"}]]}
```

**무기한 · ticker**

```json
{"r":1798538346757,"us":1798538346757693,"v":"mexcperp","c":"perp3","m":{"symbol":"BBSTOCK_USDT","data":{"symbol":"BBSTOCK_USDT","lastPrice":13.1,"riseFallRate":0.0046,"fairPrice":13.1,"indexPrice":13.11,"volume24":93193,"amount24":120835.779,"maxBidPrice":15.73,"minAskPrice":10.48,"lower24Price":12.52,"high24Price":13.24,"timestamp":1798538343302,"bid1":13.1,"ask1":13.11,"holdVol":60110,"riseFallValue":0.06,"fundingRate":0,"zone":"UTC+8","riseFallRates":[0.0046,0.0084,0.4620,0.5197,-0.0157,null],"riseFallRatesOfTimezone":[0.0363,0.0046,0.0046]},"channel":"push.ticker","ts":1798538343302}}
```

```json
{"record_type":"ticker","exchange":"mexc","market_type":"perp","symbol":"BBSTOCK-USDT","raw_symbol":"BBSTOCK_USDT","recv_ts_ns":1798538346757693000,"event_ts_us":1798538343302000,"recv_seq":0,"sub_idx":0,"last_px":"13.1","bid_px":"13.1","ask_px":"13.11","high_24h":"13.24","low_24h":"12.52","turnover_24h_quote":"120835.779","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1798538346757,"us":1798538346757693,"v":"mexcperp","c":"perp3","m":{"symbol":"BBSTOCK_USDT","data":{"symbol":"BBSTOCK_USDT","lastPrice":13.1,"riseFallRate":0.0046,"fairPrice":13.1,"indexPrice":13.11,"volume24":93193,"amount24":120835.779,"maxBidPrice":15.73,"minAskPrice":10.48,"lower24Price":12.52,"high24Price":13.24,"timestamp":1798538343302,"bid1":13.1,"ask1":13.11,"holdVol":60110,"riseFallValue":0.06,"fundingRate":0,"zone":"UTC+8","riseFallRates":[0.0046,0.0084,0.4620,0.5197,-0.0157,null],"riseFallRatesOfTimezone":[0.0363,0.0046,0.0046]},"channel":"push.ticker","ts":1798538343302}}
```

```json
{"record_type":"derivative","exchange":"mexc","market_type":"perp","symbol":"BBSTOCK-USDT","raw_symbol":"BBSTOCK_USDT","recv_ts_ns":1798538346757693000,"event_ts_us":1798538343302000,"recv_seq":0,"sub_idx":1,"sub_event":"mark_funding","mark_px":"13.1","index_px":"13.11","funding_rate":"0"}
```
<!-- /samples -->

## 알려진 한계

- 백필 체결은 같은 시간대의 WebSocket 체결과 겹칠 수 있어 기본으로 제외합니다(요약의 `backfill_excluded`).
- 미니 티커는 시가를 보내지 않아 `open_24h`가 null입니다.
- 선물 수량은 계약 수입니다. 계약 하나의 크기는 계약마다 다르고(`BTC_USDT`는 0.0001 BTC, `BTC_USD`는 100 USD) 메시지가 아니라 거래소의 계약 목록에 있습니다. 그래서 선물 체결에는 `raw_contracts`만 있고 `base_qty`는 없으며, 호가창은 `qty_contracts`로 적고, 24시간 계약 수(`volume24`)와 미결제약정(`holdVol`)은 바꾸지 않습니다.
- 선물 호가 레벨은 `[가격, 계약 수, 주문 수]`입니다. 거래소 문서는 뒤의 둘을 반대로 읽히게 적었지만, 자료에서는 둘째 값이 셋째 값보다 작은 적이 없고 `[가격, 0, 0]`이 그 가격을 지웁니다(레벨 997,539개, 2026-12-29).
- `push.depth`는 버전 `begin`부터 `end`까지의 변경분이고, 다음 메시지는 `end` + 1에서 시작합니다. `push.depth.full`은 전체 호가창이 아니라 양쪽 최우선 20단계입니다.
- 선물 `amount24`는 견적 통화 금액입니다. 코인으로 정산하는 계약(`BTC_USD`, `ETH_USD`)에서는 그 코인의 수량입니다(`amount24` × 가격 ÷ `volume24`가 계약 하나의 100 USD, 10 USD와 맞습니다).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 현물 주소는 `wss://wbs-api.mexc.com/ws`이고 메시지는 바이너리(protobuf)입니다.
- 내장 수집기는 거래할 수 있는 모든 USDT 현물의 체결(`aggre.deals`, 100 ms)과 20단계 호가창(`limit.depth`)을 구독합니다. 전체 심볼의 `miniTickers`는 연결 하나로 받습니다.
- USDT가 아닌 현물은 받지 않습니다. 1,503개 중 299개이고 거래 대금의 약 3%입니다(2026-12-28).
- 연결 하나에 심볼 15개(구독 30개)를 넣어 80개 남짓한 연결을 씁니다. 한 IP에서 95~117개 연결이 한계였습니다(2026-12-27).
- 거절되면 `{"id":0,"code":0,"msg":"IP cannot access."}`가 오거나 `Bye`와 함께 닫힙니다. 수집기는 연결을 1초에 하나씩 열고, 거절되면 최소 60초 쉽니다.
- 거래소가 연결 수십 개를 한꺼번에 끊기도 합니다.
- UTC 18:00과 21:00에 여러 거래소의 연결이 같은 순간에 끊기는 일을 이틀 연속 보았습니다(2026-12-28, 29). 다른 거래소는 대개 1~2초 안에 다시 붙지만, MEXC는 60~70초 동안 접속을 거절하기도 합니다.
- 연결을 유지하려면 `{"method":"PING"}`을 보냅니다.
- REST `aggTrades`는 같은 가격의 체결을 합쳐서 줍니다. 실시간으로 받은 체결과 건수로 비교하면 안 됩니다. 초·가격·방향별 수량 합으로 비교하세요.
- 체결 번호가 `X0_X0`처럼 의미 없는 값일 때가 있습니다. 번호로 중복을 지우면 안 됩니다.
- 심볼에 한자나 괄호가 들어 있는 것이 있습니다(`GOLD(PAXG)USDT`).
- 선물은 `mexcperp`라는 이름으로 따로 저장합니다. `read`는 이 이름을 알지 못하므로 그런 파일에는 `--exchange mexc --market perp`를 줍니다. 주소는 `wss://contract.mexc.com/edge`이고 `sub.deal`, `sub.ticker`, 호가창을 받습니다. 호가창은 `BTC_USDT`만 변경분을, 나머지는 20단계를 1분에 한 번 저장합니다. 연결 하나에 계약 60개를 넣습니다.

## 과거 자료

- 현물 봉: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월. 한 번에 1,000개씩 옵니다. 선물도 같은 종류를 받을 수 있고, 한 번에 봉 1,900개 길이의 기간을 요청합니다.
- 실시간 현물 체결이 빠진 구간은 REST `aggTrades`로 메울 수 있습니다. BTC로 견주었을 때 250분 모두 1분봉과 맞았습니다(2026-12-28). 이 자료에는 체결 번호가 없고 시각은 초 단위입니다. 선물에는 쓸 수 없습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 30% | 13% | 100% | 11% | 2.0% | 1.7% | 1.7% | 18배 작음 |
| 현물 호가창 | 79.6 MB | 29% | 11% | 100% | 9.8% | 1.5% | 1.3% | 1.3% | 22배 작음 |
| 현물 체결 | 19.9 MB | 26% | 15% | 100% | 14% | 4.2% | 3.1% | 3.1% | 8.5배 작음 |
| **선물 모든 채널** | 67.0 MB | 36% | 22% | 100% | 21% | 6.7% | 5.4% | 5.3% | 6.8배 작음 |
| 선물 변환하지 않는 메시지 | 67.0 MB | 36% | 22% | 100% | 21% | 6.7% | 5.4% | 5.3% | 6.8배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 29.7 | 0.23 | 122 | 0.07 | 345 |
| Parquet zstd | 13.3 | 0.29 | 123 | 0.10 | 343 |
| WSVault 레벨 1 | 100.0 | 1.0 | 267 | 0.57 | 204 |
| WSVault 레벨 2 | 11.3 | 1.7 | 196 | 0.72 | 226 |
| WSVault 레벨 3 | 2.05 | 3.2 | 380 | 0.58 | 340 |
| WSVault 레벨 4 | 1.69 | 10.8 | 365 | 1.00 | 339 |
| WSVault 레벨 5 | 1.68 | 33.0 | 364 | 0.82 | 336 |

선물 모든 채널 67.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 24.4 | 0.19 | 143 | 0.05 | 368 |
| Parquet zstd | 14.9 | 0.32 | 144 | 0.09 | 338 |
| WSVault 레벨 1 | 67.0 | 0.70 | 291 | 0.28 | 205 |
| WSVault 레벨 2 | 13.8 | 1.6 | 210 | 0.41 | 223 |
| WSVault 레벨 3 | 4.47 | 10.8 | 608 | 0.91 | 557 |
| WSVault 레벨 4 | 3.60 | 16.7 | 464 | 1.1 | 400 |
| WSVault 레벨 5 | 3.58 | 26.3 | 490 | 0.98 | 401 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack mexc_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o mexc.wsvault
wsvault read --summary mexc.wsvault
wsvault read mexc.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("mexc.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('mexc.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
