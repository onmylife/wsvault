# Bitfinex

아카이브와 옵션에서 쓰는 거래소 이름: `bitfinex` · 시장: 현물, 무기한(`F0`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades` (`te`, snapshots) | trade |
| `trades` `tu` | 정규화 미변환 (원본 무손실 저장) · 같은 체결의 반복 |
| `ticker` | ticker |
| `book` | orderbook (스냅샷 / 업데이트) |
| `candles` | candle |
| `status` `deriv:*` | derivative (마크 가격, 미결제약정) |
| `status` `liq:global` | derivative (liquidation) |
| `hb`(하트비트), `cs`(체크섬), `event` 행 | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 80,000행 중 1,233행 정규화 미변환: 체결 업데이트 `tu` 713, 하트비트 `hb` 453, `pong` 50, `subscribed` 17.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bitfinex_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 데이터 행은 `[chanId, payload]`이고, 채널은 `{"event":"subscribed","chanId",..}` 행으로만 알 수 있습니다. **수집기는 파일마다 시작 부분에 구독 응답을 다시 써야 합니다.** 그렇지 않으면 그 파일의 행은 `unknown`이 됩니다.
- `tBTCUSD`는 `BTC-USD`가 되고, `UST`(테더)는 `USDT`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[ID, MTS, AMOUNT, PRICE]` | trade_id, event_ts_us, base_qty = abs(AMOUNT), side = 부호, price |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[BID, BID_SIZE, ASK, ASK_SIZE, CHANGE, _, LAST, VOLUME, HIGH, LOW]` | ticker 필드, open_24h = LAST − CHANGE |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[PRICE, COUNT, AMOUNT]` | 호가 레벨, AMOUNT > 0이면 매수, < 0이면 매도, COUNT 0이면 삭제 |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| status `[14]` / `[7]` / `[17]` | mark_px / next_funding_ts_us / open_interest_base |
| 청산 `[5]` / `[11]` | liq_side와 liq_base_qty / liq_px |

**candle** (`candles`, key `trade:1m:tBTCUSD`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| key `trade:INTERVAL:SYMBOL` | interval / interval_sec, symbol |
| `[MTS, OPEN, CLOSE, HIGH, LOW, VOLUME]` | open_ts_us, open, close, high, low, vol_base |
| — | turnover_quote, trade_count, is_closed `null`. 스냅샷 배열은 캔들마다 레코드 하나 |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797432407191,"local_ts_us":1797432407191696,"m":[510317,"te",[2031777060,1797432407077,0.01,1346.3]]}
```

```json
{"record_type":"trade","exchange":"bitfinex","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"tETHF0:USTF0","recv_ts_ns":1797432407191696000,"event_ts_us":1797432407077000,"recv_seq":16,"sub_idx":0,"trade_id":"2031777060","price":"1346.3","base_qty":"0.01","quote_qty":"13.463","side":1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1797432408485,"local_ts_us":1797432408485017,"m":[510315,[43592,0,1]]}
```

```json
{"record_type":"orderbook","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1797432408485017000,"event_ts_us":1797432408485017,"recv_seq":29,"sub_idx":0,"is_snapshot":false,"bids":[["43592","0"]],"asks":[]}
```

**무기한 · ticker**

```json
{"r":1797432407074,"local_ts_us":1797432407074802,"m":[510314,[43554,14.86404984,43578,35.62102434,-1619,-0.03583682,43558,2433.75207403,45881,43278,1562164542332]]}
```

```json
{"record_type":"ticker","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1797432407074802000,"event_ts_us":1797432407074802,"recv_seq":2,"sub_idx":0,"last_px":"43558","bid_px":"43554","bid_qty":"14.86404984","ask_px":"43578","ask_qty":"35.62102434","open_24h":"45177","high_24h":"45881","low_24h":"43278","vol_24h_base":"2433.75207403","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1797432407075,"local_ts_us":1797432407075736,"m":[2506,[["pos",196060209,1797431172040,null,"tETHF0:USTF0",7.91024115,1367.6,null,1,1,null,1344.3]]]}
```

```json
{"record_type":"derivative","exchange":"bitfinex","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"tETHF0:USTF0","recv_ts_ns":1797432407075736000,"event_ts_us":1797431172040000,"recv_seq":10,"sub_idx":0,"sub_event":"liquidation","liq_side":1,"liq_px":"1344.3","liq_base_qty":"7.91024115"}
```

**무기한 · candle**

```json
{"t":1797467267696098,"v":"bitfinex","s":"btc","p":"[463105,[1797467160000,43910,43941,43951,43910,0.7782222]]"}
```

```json
{"record_type":"candle","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1797467267696098000,"event_ts_us":1797467267696098,"recv_seq":30,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797467160000000,"open":"43910","high":"43951","low":"43910","close":"43941","vol_base":"0.7782222"}
```

**현물 · trade**

```json
{"t":1797467267764104,"v":"bitfinex","s":"btc","p":"[455625,\"te\",[2031967646,1797467267633,-0.00182124,43926]]"}
```

```json
{"record_type":"trade","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"tBTCUST","recv_ts_ns":1797467267764104000,"event_ts_us":1797467267633000,"recv_seq":32,"sub_idx":0,"trade_id":"2031967646","price":"43926","base_qty":"0.00182124","quote_qty":"79.99978824","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"t":1797467268360925,"v":"bitfinex","s":"btc","p":"[458550,[43950,0,1]]"}
```

```json
{"record_type":"orderbook","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USD","raw_symbol":"tBTCUSD","recv_ts_ns":1797467268360925000,"event_ts_us":1797467268360925,"recv_seq":53,"sub_idx":0,"is_snapshot":false,"bids":[["43950","0"]],"asks":[]}
```

**현물 · ticker**

```json
{"t":1797467267152089,"v":"bitfinex","s":"btc","p":"[463102,[34214,6.6830989,34611,0.02204063,-400,-0.01149029,34412,0.04636,35216,33432,1522334457000]]"}
```

```json
{"record_type":"ticker","exchange":"bitfinex","market_type":"spot","symbol":"BTC-GBP","raw_symbol":"tBTCGBP","recv_ts_ns":1797467267152089000,"event_ts_us":1797467267152089,"recv_seq":12,"sub_idx":0,"last_px":"34412","bid_px":"34214","bid_qty":"6.6830989","ask_px":"34611","ask_qty":"0.02204063","open_24h":"34812","high_24h":"35216","low_24h":"33432","vol_24h_base":"0.04636","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"t":1797467267297949,"v":"bitfinex","s":"btc","p":"[463104,[[1797467220000,43951,43949,43951,43938,0.12795726999999998],[1797467160000,43950,43947,4396… (12569 characters)"}
```

```json
{"record_type":"candle","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USD","raw_symbol":"tBTCUSD","recv_ts_ns":1797467267297949000,"event_ts_us":1797467267297949,"recv_seq":25,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797467220000000,"open":"43951","high":"43951","low":"43938","close":"43949","vol_base":"0.12795726999999998"}
```
<!-- /samples -->

## 알려진 한계

- `status`의 펀딩 필드(누적인지 현재 값인지)는 데이터로 확정할 수 없어 매핑하지 않습니다.
- 티커에는 거래소 시각이 없어 `event_ts_us`는 수신 시각입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://api-pub.bitfinex.com/ws/2`입니다. 수집기는 25초마다 ping을 보냅니다.

| 채널 | 종목 |
|---|---|
| `trades` | 현물 전부(196개)와 무기한 전부(94개), 2026-12-29 |
| `book` (25단계), `ticker` | 현물 tBTCUSD, tBTCEUR, tBTCGBP, tBTCUST와 무기한 tBTCF0:USTF0 |
| 1분 `candles` | tBTCUSD, tBTCF0:USTF0 |
| `status` `liq:global` | 모든 청산 |

- `status` `deriv:*`는 읽을 수 있지만 수집기가 묻지 않습니다.
- 문서의 한도는 1분에 새 연결 20개, 연결마다 채널 25개입니다. 실제로는 연결 10개에 30개씩, 채널 290개가 모두 받아들여졌습니다(2026-12-29). 수집기는 연결마다 30개를 넣고, 새 연결을 3.5초 간격으로 엽니다.
- 호가는 처음 한 번만 전체이고 그 뒤는 변경분입니다.
- `liq:global`은 조용할 수 있습니다. 90초 동안 한 행도 오지 않은 적이 있습니다(2026-12-27).

데이터에서 조심할 점:

- 채널 번호(`chanId`)는 연결마다 다릅니다. 다른 연결의 행과 섞어 읽으면 안 됩니다.
- 수집기는 시간마다 새 파일의 첫머리에 구독 응답을 다시 쓰며, 받은 시각은 처음 받은 그대로입니다. 파일의 시간 범위를 잴 때 이 행은 빼십시오.
- 하트비트(`hb`)는 채널마다 15초에 한 번 오며, 수집기는 저장하지 않습니다.
- 구독하면 지난 체결이 먼저 옵니다. 이 체결은 `is_snapshot`이 참입니다.
- 봉의 순서는 시가, 종가, 고가, 저가입니다. 흔한 순서와 다릅니다.
- 1분봉의 가격은 체결과 모두 맞았지만, 거래량이 맞은 비율은 83.05–88.18%였습니다(2026-12-24 표본).

## 과거 자료

- 현물과 무기한 봉: 1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w, 1M이 있습니다. 한 번에 1,000개를 오래된 것부터 줍니다. WSVault는 2013-04-01부터 요청합니다.
- 너무 자주 요청하면 429가 옵니다(2026-12-26 확인). 그래서 WSVault는 요청 사이를 2.2초 띄웁니다. 문서에는 요청 종류에 따라 1분에 10–90번으로 적혀 있습니다.
- 응답에 종목 이름이 없습니다. 이름은 파일 이름으로만 알 수 있습니다. 무기한은 파일 이름에 `BTCF0_USTF0`처럼 적힙니다.
- 마진 롱·숏 규모의 과거 값도 있습니다(`stats1`의 `pos.size`). `tickers?symbols=ALL`은 그 순간의 값뿐입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 23% | 13% | 100% | 12% | 7.7% | 5.2% | 5.1% | 4.3배 작음 |
| 현물 변환하지 않는 메시지 | 67.0 MB | 23% | 13% | 100% | 12% | 7.7% | 5.2% | 5.1% | 4.3배 작음 |
| **선물 모든 채널** | 53.3 MB | 21% | 13% | 100% | 12% | 7.3% | 5.2% | 5.1% | 4.0배 작음 |
| 선물 변환하지 않는 메시지 | 53.3 MB | 21% | 13% | 100% | 12% | 7.3% | 5.2% | 5.1% | 4.0배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 15.2 | 0.16 | 129 | 0.06 | 312 |
| Parquet zstd | 8.83 | 0.26 | 137 | 0.13 | 305 |
| WSVault 레벨 1 | 67.1 | 0.80 | 146 | 0.59 | 141 |
| WSVault 레벨 2 | 8.09 | 1.3 | 116 | 0.70 | 221 |
| WSVault 레벨 3 | 5.20 | 2.8 | 378 | 0.75 | 288 |
| WSVault 레벨 4 | 3.51 | 57.6 | 330 | 1.1 | 257 |
| WSVault 레벨 5 | 3.43 | 114.9 | 406 | 0.89 | 285 |

선물 모든 채널 53.3 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 11.3 | 0.12 | 115 | 0.06 | 296 |
| Parquet zstd | 6.80 | 0.21 | 121 | 0.10 | 296 |
| WSVault 레벨 1 | 53.3 | 0.75 | 171 | 0.44 | 127 |
| WSVault 레벨 2 | 6.19 | 1.0 | 130 | 0.61 | 194 |
| WSVault 레벨 3 | 3.88 | 2.7 | 302 | 0.75 | 251 |
| WSVault 레벨 4 | 2.80 | 55.6 | 394 | 0.84 | 253 |
| WSVault 레벨 5 | 2.72 | 134.0 | 393 | 0.69 | 253 |
<!-- /size-table -->

## 예제

```sh
wsvault pack bitfinex_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitfinex.wsvault
wsvault read --summary bitfinex.wsvault
wsvault read bitfinex.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitfinex.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitfinex.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
