# Gate

아카이브와 옵션에서 쓰는 거래소 이름: `gate` · 시장: 현물, USDT 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `spot.trades`, `futures.trades` | trade |
| `*.book_ticker` | bbo |
| `spot.order_book`, `futures.order_book` | orderbook (스냅샷) |
| `*.order_book_update` | orderbook (업데이트, `full`이면 스냅샷) |
| `spot.tickers` | ticker |
| `futures.tickers` | ticker + derivative + 미결제약정 |
| `*.candlesticks` | candle |
| `futures.public_liquidates` | derivative (liquidation) |
| `subscribe` 응답, `*.pong` | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `gate_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"time","time_ms","channel","event","result"}`. `event`가 `update` / `all`인 행만 데이터를 담습니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| spot `amount` | base_qty |
| 선물 `size` (부호 있는 계약 수) | 부호로 side, raw_contracts, base_qty = abs(size) × 계약 크기 |
| `id` / `create_time_ms` | trade_id / event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` 또는 `b` / `a` | 호가 레벨 (선물은 × 계약 크기, 크기를 모르면 계약 수 `qty_contracts`) |
| `U` / `u` / `lastUpdateId` / `id` | seq_start / seq_end |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `last`, `highest_bid`, `lowest_ask`, `high_24h`, `low_24h`, `base_volume`, `quote_volume` | ticker 필드 |
| futures `volume_24h_base` / `volume_24h_quote` | vol_24h_base / turnover_24h_quote |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `mark_price` / `index_price` / `funding_rate` / `funding_rate_indicative` | mark_funding 필드 |
| `funding_interval` / `funding_next_apply` | funding_interval_sec / next_funding_ts_us |
| `total_size` | open_interest_base (× 계약 크기) |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| spot `a` / `v` | vol_base / turnover_quote |
| futures `v` / `a` | vol_base (× size) / turnover_quote |
| `w` | is_closed |

**bbo** (`*.book_ticker`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `s` | symbol |
| `b` / `B`, `a` / `A` | bid / ask. 선물 수량은 계약 수 × 확인된 계약 크기 |
| `u` | update_id |
| `t` (ms) | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797432406906,"local_ts_us":1797432406906462,"m":{"time":1797432406,"time_ms":1797432406900,"channel":"futures.trades","event":"update","result":[{"id":943775203,"size":1,"create_time":1797432406,"create_time_ms":1797432406889,"price":"43549.6","contract":"BTC_USDT"}]}}
```

```json
{"record_type":"trade","exchange":"gate","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406906462000,"event_ts_us":1797432406889000,"recv_seq":10,"sub_idx":0,"trade_id":"943775203","price":"43549.6","base_qty":"0.0001","quote_qty":"4.35496","side":1,"is_snapshot":false,"raw_contracts":"1"}
```

**무기한 · bbo**

```json
{"r":1797432406913,"local_ts_us":1797432406913658,"m":{"time":1797432406,"time_ms":1797432406906,"channel":"futures.book_ticker","event":"update","result":{"t":1797432406900,"u":120725619993,"s":"ETH_USDT","b":"1344.9","B":3459,"a":"1344.91","A":3}}}
```

```json
{"record_type":"bbo","exchange":"gate","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432406913658000,"event_ts_us":1797432406900000,"recv_seq":14,"sub_idx":0,"bid_px":"1344.9","bid_qty":"34.59","ask_px":"1344.91","ask_qty":"0.03","mid_px":"1344.905","spread":"0.01","update_id":120725619993}
```

**무기한 · orderbook**

```json
{"r":1797432406948,"local_ts_us":1797432406948598,"m":{"time":1797432406,"time_ms":1797432406942,"channel":"futures.order_book","event":"all","result":{"t":1797432406941,"id":141381908806,"contract":"BTC_USDT","asks":[{"p":"43550","s":173},{"p":"43551","s":1},"… 18 more"],"bids":[{"p":"43549.9","s":12119},{"p":"43549.8","s":111},"… 18 more"],"l":"20"}}}
```

```json
{"record_type":"orderbook","exchange":"gate","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406948598000,"event_ts_us":1797432406941000,"recv_seq":16,"sub_idx":0,"is_snapshot":true,"seq_start":141381908806,"seq_end":141381908806,"bids":[["43549.9","1.2119"],["43549.8","0.0111"],"… 18 more"],"asks":[["43550","0.0173"],["43551","0.0001"],"… 18 more"]}
```

**무기한 · ticker**

```json
{"r":1797432407247,"local_ts_us":1797432407247244,"m":{"time":1797432407,"time_ms":1797432407241,"channel":"futures.tickers","event":"update","result":[{"contract":"BTC_USDT","last":"43555.1","change_percentage":"-3.4660","total_size":"783974420","volume_24h":"946045600","volume_24h_base":"94604.56","volume_24h_quote":"4120511070","volume_24h_settle":"4120511070","mark_price":"43548","funding_rate":"0.0000444","funding_rate_indicative":"0.0000444","funding_interval":28800,"funding_offset":0,"funding_next_apply":1797436800,"index_price":"43554.45","quanto_base_rate":"","low_24h":"43230.1","high_24h":"45866.8","price_type":"last","change_from":"24h","change_price":"-1563.8","t":1797432407174}]}}
```

```json
{"record_type":"ticker","exchange":"gate","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432407247244000,"event_ts_us":1797432407174000,"recv_seq":23,"sub_idx":0,"last_px":"43555.1","high_24h":"45866.8","low_24h":"43230.1","vol_24h_base":"94604.56","turnover_24h_quote":"4120511070","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1797432418283,"local_ts_us":1797432418283120,"m":{"time":1797432418,"time_ms":1797432418272,"channel":"futures.public_liquidates","event":"update","result":[{"contract":"ETH_USDT","price":"1349.9","time":1797432417808,"size":411}]}}
```

```json
{"record_type":"derivative","exchange":"gate","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432418283120000,"event_ts_us":1797432417808000,"recv_seq":28,"sub_idx":0,"sub_event":"liquidation","liq_side":-1,"liq_px":"1349.9","liq_base_qty":"4.11"}
```

**무기한 · candle**

```json
{"r":1797432407390,"local_ts_us":1797432407390297,"m":{"time":1797432407,"time_ms":1797432407384,"channel":"futures.candlesticks","event":"update","result":[{"t":1797432360,"c":"43553.6","h":"43554.9","l":"43491.7","o":"43511.4","a":"1925002.4807","n":"1m_BTC_USDT","w":false,"v":442378}]}}
```

```json
{"record_type":"candle","exchange":"gate","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432407390297000,"event_ts_us":1797432407384000,"recv_seq":25,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43511.4","high":"43554.9","low":"43491.7","close":"43553.6","vol_base":"44.2378","turnover_quote":"1925002.4807","is_closed":false}
```

**현물 · trade**

```json
{"r":1797432406902,"local_ts_us":1797432406902528,"m":{"time":1797432406,"time_ms":1797432406894,"channel":"spot.trades","event":"update","result":{"id":241994867,"id_market":241994867,"create_time":1797432406,"create_time_ms":"1797432406894.258000","side":"buy","currency_pair":"BTC_USDT","amount":"0.0015","price":"43569.1","range":"241994867-241994867","stock":"BTC","money":"USDT","trade_mode":0}}}
```

```json
{"record_type":"trade","exchange":"gate","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406902528000,"event_ts_us":1797432406894258,"recv_seq":15,"sub_idx":0,"trade_id":"241994867","price":"43569.1","base_qty":"0.0015","quote_qty":"65.35365","side":1,"is_snapshot":false}
```

**현물 · bbo**

```json
{"r":1797432406902,"local_ts_us":1797432406902513,"m":{"time":1797432406,"time_ms":1797432406894,"channel":"spot.book_ticker","event":"update","result":{"t":1797432406886,"u":42940100967,"s":"BTC_USDT","b":"43569","B":"0.016413","a":"43569.1","A":"0.003"}}}
```

```json
{"record_type":"bbo","exchange":"gate","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406902513000,"event_ts_us":1797432406886000,"recv_seq":14,"sub_idx":0,"bid_px":"43569","bid_qty":"0.016413","ask_px":"43569.1","ask_qty":"0.003","mid_px":"43569.05","spread":"0.1","update_id":42940100967}
```

**현물 · orderbook**

```json
{"r":1797432406896,"local_ts_us":1797432406896689,"m":{"time":1797432406,"time_ms":1797432406863,"channel":"spot.order_book_update","event":"update","result":{"t":1797432406861,"l":"100","e":"depthUpdate","E":1797432406,"s":"BTC_USDT","U":42940100911,"u":42940100957,"b":[["43566.4","0"],["43565.2","0.082001"],"… 10 more"],"a":[["43569.6","0"],["43572.1","0"],"… 4 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"gate","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406896689000,"event_ts_us":1797432406861000,"recv_seq":10,"sub_idx":0,"is_snapshot":false,"depth_limit":100,"seq_start":42940100911,"seq_end":42940100957,"bids":[["43566.4","0"],["43565.2","0.082001"],"… 10 more"],"asks":[["43569.6","0"],["43572.1","0"],"… 4 more"]}
```

**현물 · ticker**

```json
{"r":1797432406990,"local_ts_us":1797432406990202,"m":{"time":1797432406,"time_ms":1797432406984,"channel":"spot.tickers","event":"update","result":{"currency_pair":"BTC_USDT","last":"43569","lowest_ask":"43570","highest_bid":"43569.9","change_percentage":"-3.4704","base_volume":"20290.173166","quote_volume":"904967653.4567712","high_24h":"45866.6","low_24h":"43265.9"}}}
```

```json
{"record_type":"ticker","exchange":"gate","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406990202000,"event_ts_us":1797432406984000,"recv_seq":22,"sub_idx":0,"last_px":"43569","bid_px":"43569.9","ask_px":"43570","high_24h":"45866.6","low_24h":"43265.9","vol_24h_base":"20290.173166","turnover_24h_quote":"904967653.4567712","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797432409987,"local_ts_us":1797432409987877,"m":{"time":1797432409,"time_ms":1797432409981,"channel":"spot.candlesticks","event":"update","result":{"t":"1797432360","v":"1003891.2847104","c":"43582.3","h":"43582.3","l":"43511","o":"43527.3","n":"1m_BTC_USDT","a":"23.057","w":false}}}
```

```json
{"record_type":"candle","exchange":"gate","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432409987877000,"event_ts_us":1797432409981000,"recv_seq":26,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43527.3","high":"43582.3","low":"43511","close":"43582.3","vol_base":"23.057","turnover_quote":"1003891.2847104","is_closed":false}
```
<!-- /samples -->

## 알려진 한계

- 확인된 계약 크기: `BTC_USDT` 0.0001, `ETH_USDT` 0.01.
- 그 밖의 계약은 크기를 추측하지 않습니다. 체결은 `raw_contracts`만 있고, 호가창은 계약 수로 주며, 미결제약정과 청산 수량은 null입니다. `futures.book_ticker`와 `futures.candlesticks`는 레코드를 만들지 않습니다(`rows_bad`로 집계). 원본은 모두 남습니다.
- 1계약 미만 선물 체결은 size 0으로 들어오므로 수량이 null입니다.
- 현물 티커는 시가를 보내지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 현물 주소는 `wss://api.gateio.ws/ws/v4/`, 선물 주소는 `wss://fx-ws.gateio.ws/v4/ws/usdt`입니다. 내장 수집기는 모든 현물과 USDT 무기한의 체결을 구독합니다.
- 호가창 변경분(`order_book_update`)은 BTC·ETH·SOL·XRP_USDT만 받습니다. 나머지 현물은 20단계 스냅샷 `spot.order_book`을 받아 심볼마다 1분에 한 번만 저장합니다. 나머지 선물의 호가창은 받지 않습니다.
- 모든 계약의 전체 호가창을 요청하면 선물 서버가 연결을 닫습니다(2026-12-28).
- 티커와 봉은 BTC만 받습니다. 청산은 `futures.public_liquidates`에 `!all`을 넣어 전체를 받습니다.
- 선물은 연결당 100개씩 0.15초 간격, 현물은 연결당 200개씩 0.05초 간격으로 구독합니다. 문서에서 구독 수 제한은 찾지 못했습니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 선물 호가의 단계는 배열이 아니라 `{"p","s"}` 객체입니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주. wsvault는 한 번에 봉 900개 길이의 기간을 요청합니다. 요청 간격이 0.5초보다 짧으면 연결이 끊깁니다.
- `download.gatedata.org`에서 파일로도 받습니다: 현물 1분봉, 현물 체결, 선물 펀딩비는 한 달 파일, 현물·선물 호가창은 한 시간 파일입니다.
- 내려받은 현물 체결의 방향은 1이 매수, 2가 매도입니다. 2026-11-30 자료의 19건을 `/api/v4/spot/trades`의 `side`와 체결 번호로 맞춰 모두 같은 것을 확인했습니다. 현물 호가창 파일은 반대로 1이 매도 호가, 2가 매수 호가입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 33% | 20% | 100% | 20% | 4.8% | 3.6% | 3.6% | 9.1배 작음 |
| 현물 호가창 | 60.5 MB | 40% | 26% | 100% | 26% | 5.3% | 4.2% | 4.2% | 9.5배 작음 |
| 현물 체결 | 38.7 MB | 18% | 10% | 100% | 9.6% | 3.8% | 2.6% | 2.6% | 7.1배 작음 |
| **선물 모든 채널** | 100.0 MB | 19% | 11% | 100% | 10% | 2.8% | 2.2% | 2.2% | 8.6배 작음 |
| 선물 호가창 | 35.7 MB | 23% | 14% | 100% | 14% | 4.0% | 3.4% | 3.4% | 6.9배 작음 |
| 선물 체결 | 62.4 MB | 15% | 8.2% | 100% | 7.9% | 1.9% | 1.4% | 1.4% | 10배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 32.9 | 0.23 | 125 | 0.08 | 348 |
| Parquet zstd | 20.3 | 0.40 | 125 | 0.12 | 333 |
| WSVault 레벨 1 | 100 | 1.1 | 272 | 0.46 | 205 |
| WSVault 레벨 2 | 20.2 | 2.2 | 212 | 0.54 | 223 |
| WSVault 레벨 3 | 4.76 | 9.4 | 478 | 1.00 | 433 |
| WSVault 레벨 4 | 3.61 | 12.3 | 325 | 0.91 | 274 |
| WSVault 레벨 5 | 3.61 | 47.0 | 327 | 0.86 | 273 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 19.3 | 0.21 | 163 | 0.07 | 267 |
| Parquet zstd | 10.7 | 0.35 | 164 | 0.13 | 255 |
| WSVault 레벨 1 | 100 | 1.2 | 267 | 0.86 | 205 |
| WSVault 레벨 2 | 10.4 | 2.2 | 230 | 0.95 | 226 |
| WSVault 레벨 3 | 2.84 | 5.6 | 427 | 0.79 | 358 |
| WSVault 레벨 4 | 2.24 | 6.6 | 284 | 0.91 | 252 |
| WSVault 레벨 5 | 2.20 | 20.0 | 298 | 0.67 | 234 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack gate_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o gate.wsvault
wsvault read --summary gate.wsvault
wsvault read gate.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("gate.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('gate.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
