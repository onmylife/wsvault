# OKX

아카이브와 옵션에서 쓰는 거래소 이름: `okx` · 시장: 현물, USDT 마진 스왑, 코인 마진 스왑(`-USD-SWAP`), 선물

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades` | trade |
| `bbo-tbt` | bbo |
| `books5` | orderbook (스냅샷, 5단계) |
| `books`, `books-l2-tbt`, `books50-l2-tbt` | orderbook (스냅샷 / 업데이트) |
| `tickers` | ticker |
| `mark-price`, `index-tickers`, `funding-rate`, `open-interest` | derivative |
| `liquidation-orders` | derivative (liquidation) |
| `candle*` | candle |
| `event` 응답 | 정규화 미변환 (원본 무손실 저장) |
| 인버스 호가창 | orderbook · `qty_contracts` |

인버스 호가 지원 이전 · 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 80,000행 중 4,854행 정규화 미변환: 코인 마진 스왑(`-USD-SWAP`)의 `books5`(수량이 USD 계약).

## 수집 파일과 봉투(envelope)

- 파일 이름: `okx_deriv_20261216T220000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기 봉투 안의 `{"arg":{"channel","instId"},"action"?,"data":[..]}`. 레코드마다 `instId`로 시장을 정하므로(`-SWAP`이면 무기한, 하이픈 두 개면 선물) 한 파일에 시장이 섞여도 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `px` | price |
| `sz` (spot) | base_qty |
| `sz` (선형 스왑) | raw_contracts, base_qty = sz × 계약 크기 |
| `sz` (`BTC-USD-SWAP`) | raw_contracts, quote_qty = sz × 100 USD |
| `side` | side |
| `tradeId` / `ts` | trade_id / event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` | 호가 레벨 (스왑은 × 계약 크기, 크기를 모르면 계약 수 `qty_contracts`) |
| `seqId` / `prevSeqId` | seq_start, seq_end / seq_prev |
| `checksum` (전체 호가창만) | checksum |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `last`, `lastSz`, `bidPx` `bidSz`, `askPx` `askSz` | last_px, last_qty, 매수 호가, 매도 호가 |
| `open24h` / `high24h` / `low24h` | 24시간 필드 |
| spot `vol24h` / `volCcy24h` | vol_24h_base / turnover_24h_quote |
| swap `volCcy24h` | vol_24h_base |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `markPx` / `idxPx` | mark_px / index_px |
| `fundingRate` / `nextFundingRate` | funding_rate / next_funding_rate |
| `fundingTime`, `nextFundingTime` | next_funding_ts_us, funding_interval_sec |
| `oiCcy` | open_interest_base |
| `details[].side`, `bkPx`, `sz` | liq_side (sell은 롱 청산), liq_px, liq_base_qty |

**bbo** (`bbo-tbt`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids[0]` / `asks[0]` `[px, sz, …]` | bid / ask. 스왑 수량은 계약 수 × 확인된 계약 크기 |
| `seqId` | update_id |
| `ts` | event_ts_us |

**candle** (`candle1m`, `candle1H`, …)

| 거래소 필드 | Canonical 필드 |
|---|---|
| 채널 이름 | interval / interval_sec |
| `[ts, o, h, l, c, vol, volCcy, volCcyQuote, confirm]` | open_ts_us, open, high, low, close |
| `vol` (spot) / `volCcy` (swaps) | vol_base |
| `volCcyQuote` | turnover_quote |
| `confirm` = `1` | is_closed |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · orderbook**

```json
{"instId":"BTC-USDT","action":"update","ts":"1672444800177","asks":[["16100.0","0.96904562","6"],["16454.2","0.34905394","9"],"… 3 more"],"bids":[["16462.0","0.43074960","7"],["16543.7","0.40959581","2"],"… 3 more"]}
```

```json
{"record_type":"orderbook","exchange":"okx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1672444800177000000,"event_ts_us":1672444800177000,"recv_seq":17,"sub_idx":0,"is_snapshot":false,"bids":[["16896.7","0.77632476"],["16543.7","0.40959581"],"… 3 more"],"asks":[["16100.0","0.96904562"],["16454.2","0.34905394"],"… 3 more"]}
```

**무기한 · candle**

```json
{"r":1797432406896,"local_ts_us":1797432406896988,"m":{"arg":{"channel":"candle1m","instId":"BTC-USDT-SWAP"},"data":[["1797432360000","43513.9","43555.0","43494.7","43548.8","9730.86","97.3086","4235372.38205000","0"]]}}
```

```json
{"record_type":"candle","exchange":"okx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT-SWAP","recv_ts_ns":1797432406896988000,"event_ts_us":1797432406896988,"recv_seq":4,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43513.9","high":"43555.0","low":"43494.7","close":"43548.8","vol_base":"97.3086","turnover_quote":"4235372.38205000","is_closed":false}
```

**현물 · candle**

```json
{"r":1797432406896,"local_ts_us":1797432406896975,"m":{"arg":{"channel":"candle1m","instId":"ETH-USDT"},"data":[["1797432360000","1343.34","1345.12","1342.83","1345.12","58.481716","78585.24555280","78585.24555280","0"]]}}
```

```json
{"record_type":"candle","exchange":"okx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432406896975000,"event_ts_us":1797432406896975,"recv_seq":2,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1343.34","high":"1345.12","low":"1342.83","close":"1345.12","vol_base":"58.481716","turnover_quote":"78585.24555280","is_closed":false}
```

**무기한 · trade**

```json
{"r":1797458400278,"us":1797458400278952,"v":"okx","c":"pub","m":{"arg":{"channel":"trades","instId":"BTC-USD-SWAP"},"data":[{"instId":"BTC-USD-SWAP","tradeId":"494898149","px":"43898.2","sz":"4","side":"buy","ts":"1797458400057","count":"1","source":"0","seqId":105041572226}]}}
```

```json
{"record_type":"trade","exchange":"okx","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD-SWAP","recv_ts_ns":1797458400278952000,"event_ts_us":1797458400057000,"recv_seq":1,"sub_idx":0,"trade_id":"494898149","price":"43898.2","quote_qty":"400","side":1,"is_snapshot":false,"raw_contracts":"4"}
```

**무기한 · orderbook**

```json
{"r":1797458400279,"us":1797458400279071,"v":"okx","c":"pub","m":{"arg":{"channel":"books5","instId":"BTC-USD-SWAP"},"data":[{"asks":[["43898.2","97.9","0","7"],["43901.5","6.7","0","2"],"… 3 more"],"bids":[["43898.1","30","0","6"],["43896","3","0","1"],"… 3 more"],"instId":"BTC-USD-SWAP","ts":"1797458400100","seqId":105041572279}]}}
```

```json
{"record_type":"orderbook","exchange":"okx","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD-SWAP","recv_ts_ns":1797458400279071000,"event_ts_us":1797458400100000,"recv_seq":7,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"seq_start":105041572279,"seq_end":105041572279,"bids":[["43898.1",null,{"qty_contracts":"30"}],["43896",null,{"qty_contracts":"3"}],"… 3 more"],"asks":[["43898.2",null,{"qty_contracts":"97.9"}],["43901.5",null,{"qty_contracts":"6.7"}],"… 3 more"]}
```

**무기한 · ticker**

```json
{"r":1797458400279,"us":1797458400279015,"v":"okx","c":"pub","m":{"arg":{"channel":"tickers","instId":"BTC-USDT-SWAP"},"data":[{"instType":"SWAP","instId":"BTC-USDT-SWAP","last":"43960.4","lastSz":"0.38","askPx":"43960.5","askSz":"849.41","bidPx":"43960.4","bidSz":"158.96","open24h":"45214.3","high24h":"45373.7","low24h":"42466.4","sodUtc0":"44281.2","sodUtc8":"42824.5","volCcy24h":"211302.9237","vol24h":"21130292.37","ts":"1797458399969"}]}}
```

```json
{"record_type":"ticker","exchange":"okx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT-SWAP","recv_ts_ns":1797458400279015000,"event_ts_us":1797458399969000,"recv_seq":4,"sub_idx":0,"last_px":"43960.4","last_qty":"0.0038","bid_px":"43960.4","bid_qty":"1.5896","ask_px":"43960.5","ask_qty":"8.4941","open_24h":"45214.3","high_24h":"45373.7","low_24h":"42466.4","vol_24h_base":"211302.9237","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1797458437676,"us":1797458437676761,"v":"okx","c":"pub","m":{"arg":{"channel":"open-interest","instId":"BTC-USD-SWAP"},"data":[{"instId":"BTC-USD-SWAP","instType":"SWAP","oi":"5523854.8999999995","oiCcy":"12574.7639893371202032","oiUsd":"552385489.99999995","ts":"1797458437658"}]}}
```

```json
{"record_type":"derivative","exchange":"okx","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD-SWAP","recv_ts_ns":1797458437676761000,"event_ts_us":1797458437658000,"recv_seq":27,"sub_idx":0,"sub_event":"open_interest","open_interest_base":"12574.7639893371202032"}
```

**현물 · trade**

```json
{"r":1797458400279,"us":1797458400279222,"v":"okx","c":"pub","m":{"arg":{"channel":"trades","instId":"BTC-USDT"},"data":[{"instId":"BTC-USDT","tradeId":"1108022575","px":"43979.4","sz":"0.05","side":"sell","ts":"1797458400156","count":"1","source":"0","seqId":87458668680}]}}
```

```json
{"record_type":"trade","exchange":"okx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797458400279222000,"event_ts_us":1797458400156000,"recv_seq":13,"sub_idx":0,"trade_id":"1108022575","price":"43979.4","base_qty":"0.05","quote_qty":"2198.97","side":-1,"is_snapshot":false}
```

**현물 · ticker**

```json
{"r":1797458400278,"us":1797458400278997,"v":"okx","c":"pub","m":{"arg":{"channel":"tickers","instId":"BTC-USDT"},"data":[{"instType":"SPOT","instId":"BTC-USDT","last":"43979.5","lastSz":"0.00001","askPx":"43979.5","askSz":"0.91000154","bidPx":"43979.4","bidSz":"1.12708981","open24h":"45233.8","high24h":"45395.8","low24h":"42511.6","sodUtc0":"44306.4","sodUtc8":"42842.9","volCcy24h":"673641434.067448346","vol24h":"15362.39437712","ts":"1797458399969"}]}}
```

```json
{"record_type":"ticker","exchange":"okx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797458400278997000,"event_ts_us":1797458399969000,"recv_seq":3,"sub_idx":0,"last_px":"43979.5","last_qty":"0.00001","bid_px":"43979.4","bid_qty":"1.12708981","ask_px":"43979.5","ask_qty":"0.91000154","open_24h":"45233.8","high_24h":"45395.8","low_24h":"42511.6","vol_24h_base":"15362.39437712","turnover_24h_quote":"673641434.067448346","window_type":"rolling_24h"}
```

**무기한 · bbo**

```json
{"r":1797432407143,"local_ts_us":1797432407143401,"m":{"arg":{"channel":"bbo-tbt","instId":"ETH-USDT-SWAP"},"data":[{"asks":[["1345","5608.73","0","16"]],"bids":[["1344.99","1634.6","0","33"]],"ts":"1797432407135","seqId":364378436546}]}}
```

```json
{"record_type":"bbo","exchange":"okx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT-SWAP","recv_ts_ns":1797432407143401000,"event_ts_us":1797432407135000,"recv_seq":47,"sub_idx":0,"bid_px":"1344.99","bid_qty":"163.46","ask_px":"1345","ask_qty":"560.873","mid_px":"1344.995","spread":"0.01","update_id":364378436546}
```

**현물 · bbo**

```json
{"r":1797432407111,"local_ts_us":1797432407111554,"m":{"arg":{"channel":"bbo-tbt","instId":"BTC-USDT"},"data":[{"asks":[["43575","0.155","0","1"]],"bids":[["43574.9","1.22430808","0","13"]],"ts":"1797432407102","seqId":87408673702}]}}
```

```json
{"record_type":"bbo","exchange":"okx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797432407111554000,"event_ts_us":1797432407102000,"recv_seq":21,"sub_idx":0,"bid_px":"43574.9","bid_qty":"1.22430808","ask_px":"43575","ask_qty":"0.155","mid_px":"43574.95","spread":"0.1","update_id":87408673702}
```
<!-- /samples -->

## 알려진 한계

- 확인된 계약 크기: `BTC-USDT-SWAP` 0.01, `ETH-USDT-SWAP` 0.1(기준 통화), `BTC-USD-SWAP` 100 USD.
- 그 밖의 스왑은 크기를 추측하지 않습니다. 체결은 `raw_contracts`만 있고 `base_qty`는 null, 호가창은 계약 수(`["price", null, {"qty_contracts":"..."}]`), 티커의 체결·호가 수량과 청산 수량은 null입니다. `bbo-tbt`는 레코드를 만들지 않습니다(`rows_bad`로 집계). 원본은 모두 남습니다.
- 인버스 스왑의 `bbo-tbt`는 정규화 미변환입니다.
- `books5`는 checksum 0을 보내므로 null로 기록합니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws.okx.com/ws/v5/public`이고, 봉만 `wss://ws.okx.com/ws/v5/business`입니다.
- 내장 수집기는 거래 중인 모든 현물과 스왑의 `trades`, 모든 스왑의 `funding-rate`와 `open-interest`를 구독합니다.
- 전체 호가창(`books`, 스냅샷 뒤 변경분)은 BTC·ETH·SOL·XRP의 USDT 현물과 스왑, `BTC-USD-SWAP`만 받습니다. 나머지는 5단계 스냅샷 `books5`를 받아 심볼마다 1분에 한 번만 저장합니다.
- `tickers`, `mark-price`, `candle1m`은 BTC만 받습니다. `liquidation-orders`는 스왑, 만기 선물, 마진, 옵션을 받습니다.
- 연결 하나에 심볼 100개, 구독 요청 하나에 50개를 넣고 연결은 0.5초 간격으로 엽니다.
- 문서에 적힌 제한: 접속은 주소당 초당 3번, 구독 요청은 연결당 시간당 480번, 요청 하나는 64 KB까지.
- 연결을 유지하려면 글자 그대로 `ping`을 보냅니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 체크섬은 늘 0으로 와서 호가창 검사에 쓸 수 없습니다. 빠진 메시지는 `seqId`와 `prevSeqId`가 이어지는지로 확인하세요.

## 과거 자료

- 받을 수 있는 봉: 1분, 3분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월(현물과 무기한). 한 번에 100개씩 옵니다. 일·주·월은 UTC 날짜 기준으로 받습니다.
- 응답 안에 심볼이 없습니다.
- 호가창은 하루 한 파일(400단계, tar.gz)로 현물과 무기한을 받을 수 있습니다. 2026-08-05 파일부터 형식이 열이 많은 CSV로 바뀌었습니다.
- 펀딩비는 최근 약 3개월만 줍니다. 문서에 적힌 제한은 2초에 10번입니다.
- BTC 롱·숏 비율은 최근 180일을 줍니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 32% | 18% | 100% | 18% | 6.9% | 6.0% | 6.0% | 5.3배 작음 |
| 현물 호가창 | 66.2 MB | 36% | 21% | 100% | 21% | 10% | 7.7% | 7.7% | 4.7배 작음 |
| 현물 체결 | 29.0 MB | 19% | 10% | 100% | 9.9% | 3.0% | 2.4% | 2.4% | 8.0배 작음 |
| 현물 티커 | 4.43 MB | 14% | 7.4% | 100% | 7.1% | 2.9% | 2.5% | 2.5% | 5.7배 작음 |
| **선물 모든 채널** | 100.0 MB | 27% | 15% | 100% | 14% | 4.7% | 4.0% | 3.9% | 6.7배 작음 |
| 선물 호가창 | 36.6 MB | 34% | 20% | 100% | 19% | 8.3% | 7.2% | 7.2% | 4.7배 작음 |
| 선물 체결 | 41.0 MB | 19% | 9.4% | 100% | 9.1% | 2.3% | 1.8% | 1.8% | 10배 작음 |
| 선물 티커 | 2.32 MB | 13% | 6.8% | 100% | 6.2% | 2.1% | 1.7% | 1.7% | 7.7배 작음 |
| 선물 펀딩·미결제약정 | 19.8 MB | 22% | 10% | 100% | 10% | 2.8% | 2.2% | 2.2% | 9.8배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 31.7 | 0.26 | 130 | 0.08 | 340 |
| Parquet zstd | 18.2 | 0.43 | 129 | 0.12 | 329 |
| WSVault 레벨 1 | 100 | 1.2 | 250 | 0.57 | 204 |
| WSVault 레벨 2 | 18.0 | 2.2 | 198 | 0.74 | 221 |
| WSVault 레벨 3 | 6.94 | 7.4 | 615 | 0.79 | 496 |
| WSVault 레벨 4 | 6.00 | 15.9 | 475 | 0.95 | 361 |
| WSVault 레벨 5 | 5.95 | 42.4 | 472 | 0.91 | 359 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 26.6 | 0.19 | 141 | 0.07 | 317 |
| Parquet zstd | 14.8 | 0.31 | 139 | 0.12 | 305 |
| WSVault 레벨 1 | 100 | 1.00 | 256 | 0.63 | 204 |
| WSVault 레벨 2 | 14.2 | 1.8 | 201 | 0.79 | 220 |
| WSVault 레벨 3 | 4.72 | 8.7 | 501 | 0.98 | 429 |
| WSVault 레벨 4 | 3.98 | 10.4 | 348 | 1.1 | 302 |
| WSVault 레벨 5 | 3.94 | 35.3 | 347 | 1.1 | 303 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack okx_deriv_20261216T220000Z_raw_run-1-1.jsonl.zst -o okx.wsvault
wsvault read --summary okx.wsvault
wsvault read okx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("okx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('okx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
