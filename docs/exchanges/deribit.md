# Deribit

아카이브와 옵션에서 쓰는 거래소 이름: `deribit` · 시장: 무기한: 인버스(`BTC-PERPETUAL`, USD)와 선형(`BTC_USDC-PERPETUAL`). 옵션 체결: 인버스(`BTC-26FEB27-56000-C`, 프리미엄 BTC)와 리니어(`ETH_USDC-…`, USDC)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades.INST.*` (무기한) | trade |
| `trades.option.CCY.*`, `trades.OPTION.*` | option_trade |
| `quote.INST` | bbo |
| `book.INST.*` (선형) | orderbook |
| `ticker.INST.*` | ticker + derivative + 미결제약정 |
| `chart.trades.INST.N` | candle |
| `deribit_price_index.*` | derivative (index) |
| 인버스 호가창 | orderbook · `qty_quote` (USD) |
| `perpetual.INST.*`, `deribit_volatility_index`, 옵션 티커·호가창, `trades.option_combo.*` | 정규화 미변환 (원본 무손실 저장) |
| JSON-RPC 응답 | 정규화 미변환 (원본 무손실 저장) |

인버스 호가 지원 이전 · 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 38,802행 중 14,647행 정규화 미변환: 인버스 무기한 `book.*` 10,872, `deribit_volatility_index` 3,596, JSON-RPC 응답 179.

## 수집 파일과 봉투(envelope)

- 파일 이름: `deribit_deriv_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"method":"subscription","params":{"channel","data"}}`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `amount` (inverse) | quote_qty; `contracts` → raw_contracts |
| `amount` (linear) | base_qty |
| `direction` / `trade_id` / `timestamp` | side / trade_id / event_ts_us |
| `liquidation` 있음 | is_liquidation true |

**option_trade** (`trades.option.CCY.*`, `trades.OPTION.*`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `instrument_name` | symbol (`BTC-26FEB27-56000-C` → `BTC-USD-270226-56000-C`), underlying, strike, option_type, expiry_ts_us (만기일 08:00 UTC), price_ccy (인버스: 코인, `_USDC`: USDC) |
| `price` / `amount` / `contracts` | price (price_ccy 단위) / base_qty / raw_contracts; premium = price × base_qty |
| `iv` | iv_pct (백분율. 0과 999 이상 → null) |
| `index_price` / `mark_price` | index_px / mark_px |
| `block_trade_id`, `block_trade_leg_count` | block_trade_id, block_trade_leg_count |
| `combo_id`, `combo_trade_id` | combo_id, combo_trade_id |
| `direction` / `trade_id` / `timestamp` / `liquidation` | side / trade_id / event_ts_us / is_liquidation |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `last_price`, `best_bid_price`, `best_ask_price` (수량은 선형만) | ticker 필드 |
| `stats.high` / `low` / `volume` / `volume_usd` | 24시간 필드 |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `mark_price` / `index_price` / `funding_8h` | mark_px / index_px / funding_rate (interval 28,800 s) |
| `open_interest` | open_interest_quote (inverse) / open_interest_base (linear) |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `tick` / OHLC / `volume` / `cost` | open_ts_us / OHLC / vol_base / turnover_quote |

**bbo** (`quote.INST`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `best_bid_price` / `best_bid_amount` | bid_px / bid_qty (수량은 선형만. 인버스는 USD라 `null`) |
| `best_ask_price` / `best_ask_amount` | ask_px / ask_qty (같음) |
| `timestamp` | event_ts_us. update_id `null` |

**orderbook** (`book.INST.*`, 무기한)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `type` `snapshot` / `change` | is_snapshot |
| `bids` / `asks` `[action, price, amount]` | 단계. `delete` → 수량 0. 수량은 선형이 `qty_base`, 인버스가 `qty_quote`(USD) |
| `change_id` / `prev_change_id` | seq_start = seq_end / seq_prev |
| grouped `book.INST.N.M` (no `type`) | `[가격, 수량]` 스냅샷, depth_limit N |
| `timestamp` | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**옵션 · option_trade**

```json
{"r":1797458403631,"us":1797458403631977,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"trades.option.BTC.100ms","data":[{"timestamp":1797458403219,"iv":66.18,"price":0.008,"direction":"sell","index_price":43916.72,"instrument_name":"BTC-17DEC26-44000-C","trade_seq":65,"amount":0.1,"mark_price":0.00855688,"tick_direction":1,"starbase_match_id":259077138416676864,"trade_id":"490740160","contracts":0.1,"starbase_timestamp":1797458403219238777}]}}}
```

```json
{"record_type":"option_trade","exchange":"deribit","market_type":"option","symbol":"BTC-USD-261217-44000-C","raw_symbol":"BTC-17DEC26-44000-C","recv_ts_ns":1797458403631977000,"event_ts_us":1797458403219000,"recv_seq":12,"sub_idx":0,"trade_id":"490740160","price":"0.008","price_ccy":"BTC","base_qty":"0.1","premium":"0.0008","side":-1,"raw_contracts":"0.1","underlying":"BTC","strike":"44000","option_type":"C","expiry_ts_us":1797494400000000,"iv_pct":"66.18","index_px":"43916.72","mark_px":"0.00855688"}
```

**무기한 · trade**

```json
{"r":1797458400816,"us":1797458400816933,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"trades.BTC-PERPETUAL.100ms","data":[{"timestamp":1797458400578,"price":43921.5,"direction":"buy","index_price":43914.7,"instrument_name":"BTC-PERPETUAL","trade_seq":341760479,"amount":10.0,"mark_price":43918.87,"tick_direction":1,"starbase_match_id":259077127339520001,"trade_id":"490740155","contracts":1.0,"starbase_timestamp":1797458400578405994},{"timestamp":1797458400621,"price":43921.5,"direction":"buy","index_price":43914.7,"instrument_name":"BTC-PERPETUAL","trade_seq":341760480,"amount":1.0e3,"mark_price":43918.87,"tick_direction":1,"starbase_match_id":259077127519875072,"trade_id":"490740156","contracts":100.0,"starbase_timestamp":1797458400621352985}]}}}
```

```json
{"record_type":"trade","exchange":"deribit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-PERPETUAL","recv_ts_ns":1797458400816933000,"event_ts_us":1797458400578000,"recv_seq":5,"sub_idx":0,"trade_id":"490740155","price":"43921.5","quote_qty":"10.0","side":1,"is_snapshot":false,"raw_contracts":"1.0"}
```

**무기한 · orderbook**

```json
{"r":1797458400346,"us":1797458400346553,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"book.BTC-PERPETUAL.100ms","data":{"timestamp":1797458399918,"type":"change","change_id":187671420632,"instrument_name":"BTC-PERPETUAL","bids":[["change",43921.0,1.19e4],["delete",43920.5,0.0],"… 26 more"],"asks":[["change",43921.5,32560.0],["change",43922.0,21830.0],"… 25 more"],"prev_change_id":187671420341}}}}
```

```json
{"record_type":"orderbook","exchange":"deribit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-PERPETUAL","recv_ts_ns":1797458400346553000,"event_ts_us":1797458399918000,"recv_seq":1,"sub_idx":0,"is_snapshot":false,"seq_start":187671420632,"seq_end":187671420632,"seq_prev":187671420341,"bids":[["43921.0",null,{"qty_quote":"11900"}],["43920.5",null,{"qty_quote":"0"}],"… 26 more"],"asks":[["43921.5",null,{"qty_quote":"32560.0"}],["43922.0",null,{"qty_quote":"21830.0"}],"… 25 more"]}
```

**무기한 · ticker**

```json
{"r":1797458400279,"us":1797458400279265,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"ticker.BTC-PERPETUAL.100ms","data":{"timestamp":1797458399904,"state":"open","stats":{"high":45325.0,"low":42433.0,"volume":60147.12784898,"price_change":-2.7468,"volume_delayed":0.0,"volume_realtime":60147.12784898,"volume_delayed_usd":0.0,"volume_realtime_usd":2.637141e9,"volume_usd":2.637141e9,"volume_delayed_notional":0.0,"volume_notional":2.637141e9,"volume_realtime_notional":2.637141e9},"index_price":43914.7,"instrument_name":"BTC-PERPETUAL","last_price":43921.5,"settlement_price":44499.42,"min_price":43260.0,"max_price":44578.0,"open_interest":788007070,"mark_price":43918.87,"interest_value":-0.10927523358080085,"best_ask_price":43921.5,"best_bid_price":43921.0,"estimated_delivery_price":43914.7,"current_funding":0.0,"funding_8h":-6.713e-5,"best_ask_amount":32560.0,"best_bid_amount":1.19e4}}}}
```

```json
{"record_type":"ticker","exchange":"deribit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-PERPETUAL","recv_ts_ns":1797458400279265000,"event_ts_us":1797458399904000,"recv_seq":0,"sub_idx":0,"last_px":"43921.5","bid_px":"43921.0","ask_px":"43921.5","high_24h":"45325.0","low_24h":"42433.0","vol_24h_base":"60147.12784898","turnover_24h_quote":"2637141000","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1797458400950,"us":1797458400950450,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"deribit_price_index.btc_usd","data":{"timestamp":1797458400831,"price":43916.12,"index_name":"btc_usd"}}}}
```

```json
{"record_type":"derivative","exchange":"deribit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"btc_usd","recv_ts_ns":1797458400950450000,"event_ts_us":1797458400831000,"recv_seq":6,"sub_idx":0,"sub_event":"mark_funding","index_px":"43916.12"}
```

**무기한 · candle**

```json
{"r":1797458401120,"us":1797458401120169,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"chart.trades.BTC-PERPETUAL.1","data":{"close":43921.5,"high":43921.5,"low":43921.5,"open":43921.5,"tick":1797458400000,"cost":1010.0,"volume":0.02299557}}}}
```

```json
{"record_type":"candle","exchange":"deribit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-PERPETUAL","recv_ts_ns":1797458401120169000,"event_ts_us":1797458401120169,"recv_seq":7,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797458400000000,"open":"43921.5","high":"43921.5","low":"43921.5","close":"43921.5","vol_base":"0.02299557","turnover_quote":"1010.0"}
```

**무기한 · bbo**

```json
{"r":1797432407835,"local_ts_us":1797432407835818,"m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"quote.ETH-PERPETUAL","data":{"timestamp":1797432407696,"instrument_name":"ETH-PERPETUAL","best_ask_price":1344.05,"best_bid_price":1344.0,"best_ask_amount":447.0,"best_bid_amount":364.0}}}}
```

```json
{"record_type":"bbo","exchange":"deribit","market_type":"perp","symbol":"ETH-USD","raw_symbol":"ETH-PERPETUAL","recv_ts_ns":1797432407835818000,"event_ts_us":1797432407696000,"recv_seq":35,"sub_idx":0,"bid_px":"1344.0","ask_px":"1344.05","mid_px":"1344.025","spread":"0.05"}
```
<!-- /samples -->

## 알려진 한계

- 옵션은 체결만 지원합니다([`option_trade`](../spec/canonical.md#option_trade)). 옵션 티커·호가창과 콤보 상품
  (`trades.option_combo.*`)은 `rows_unsupported`입니다. 블록·콤보 체결의 각 레그는 별도 레코드이고
  `block_trade_id` / `combo_id`로 표시됩니다.
- 무기한의 블록 체결은 일반 `trade` 레코드입니다. 스키마의 trade에는 블록 표시가 없습니다(실측에서 시간당 0–3행).
- 인버스 최우선 호가에는 기준 수량이 없어 `bid_qty` / `ask_qty`가 null입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://www.deribit.com/ws/api/v2`입니다. 20초마다 `public/test`를 보냅니다.
- 내장 수집기는 비트코인만 묻고, 모두 요청 하나에 넣습니다: `BTC-PERPETUAL`의 `trades`, `book`, `ticker`, `perpetual`(모두 `100ms`), 1분 `chart.trades`, `trades.option.BTC.100ms`, `deribit_price_index.btc_usd`, `deribit_volatility_index.btc_usd`.
- 요청 한도는 문서에 계정 기준 1초에 20번으로 적혀 있습니다. 계정 없이 쓸 때의 한도는 적혀 있지 않습니다.

데이터에서 조심할 점:

- 호가는 처음 한 번만 전체이고 그 뒤는 변경분입니다. `prev_change_id`가 바로 앞 행의 `change_id`와 다르면 빠진 행이 있는 것입니다.
- 인버스 계약의 수량은 USD, 선형 계약의 수량은 코인입니다. 두 시장의 수량을 그대로 더하면 안 됩니다.
- 옵션 체결의 `iv`에서 0과 999는 "계산하지 못함"이라는 뜻입니다.
- `ticker` 한 행에서 펀딩과 미결제약정 레코드가 나오며 `sub_idx`가 같습니다. 둘은 `sub_event`로 구분합니다.

## 과거 자료

- 무기한 봉: `get_tradingview_chart_data`. 1m, 3m, 5m, 15m, 30m, 1h, 4h, 1d가 있습니다. WSVault는 2018-08-01부터 요청합니다. 한 번에 봉을 몇 개까지 주는지는 확인 안 됨.
- 일봉의 하루는 08:00 UTC에 시작합니다. 다른 거래소의 일봉과 바로 비교하면 안 됩니다.
- 응답에 종목 이름이 없습니다. 이름은 파일 이름으로만 알 수 있습니다.
- 변동성 지수(DVOL)의 과거 값: `get_volatility_index_data`. BTC와 ETH가 있습니다.
- 옵션 요약(`get_book_summary_by_currency`)은 그 순간의 값뿐입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 23% | 13% | 100% | 13% | 7.6% | 6.2% | 6.1% | 3.8배 작음 |
| 호가창 | 44.3 MB | 29% | 18% | 100% | 18% | 11% | 9.0% | 9.0% | 3.2배 작음 |
| 체결 | 21.8 MB | 16% | 9.0% | 100% | 8.9% | 3.4% | 2.5% | 2.5% | 6.6배 작음 |
| 티커 | 24.1 MB | 13% | 5.9% | 100% | 5.8% | 2.0% | 1.5% | 1.5% | 8.9배 작음 |
| 펀딩·미결제약정 | 2.07 MB | 17% | 9.5% | 100% | 8.3% | 2.0% | 1.6% | 1.6% | 11배 작음 |
| 캔들 | 3.16 MB | 18% | 10% | 100% | 9.5% | 4.0% | 3.1% | 3.1% | 5.7배 작음 |
| 변환하지 않는 메시지 | 4.14 MB | 18% | 10% | 100% | 9.7% | 4.3% | 3.2% | 3.2% | 5.6배 작음 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 23.4 | 0.15 | 125 | 0.05 | 314 |
| Parquet zstd | 12.8 | 0.24 | 126 | 0.09 | 273 |
| WSVault 레벨 1 | 100 | 1.1 | 220 | 0.66 | 205 |
| WSVault 레벨 2 | 12.8 | 1.7 | 220 | 0.66 | 227 |
| WSVault 레벨 3 | 7.57 | 5.2 | 303 | 0.86 | 263 |
| WSVault 레벨 4 | 6.21 | 29.5 | 362 | 1.3 | 283 |
| WSVault 레벨 5 | 6.13 | 124.5 | 370 | 1.3 | 264 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack deribit_deriv_20261216T140000Z_raw_run-1-1.jsonl.zst -o deribit.wsvault
wsvault read --summary deribit.wsvault
wsvault read deribit.wsvault -t trade --limit 5
wsvault read deribit.wsvault -t option_trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("deribit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('deribit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
