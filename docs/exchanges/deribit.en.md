# Deribit

Exchange name in archives and options: `deribit` · Markets: perps: inverse (`BTC-PERPETUAL`, USD) and linear (`BTC_USDC-PERPETUAL`); option trades: inverse (`BTC-26FEB27-56000-C`, premium in BTC) and linear (`ETH_USDC-…`, USDC)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades.INST.*` (perps) | trade |
| `trades.option.CCY.*`, `trades.OPTION.*` | option_trade |
| `quote.INST` | bbo |
| `book.INST.*` (linear) | orderbook |
| `ticker.INST.*` | ticker + derivative + open interest |
| `chart.trades.INST.N` | candle |
| `deribit_price_index.*` | derivative (index) |
| Inverse books | orderbook · `qty_quote` (USD) |
| `perpetual.INST.*`, `deribit_volatility_index`, option tickers and books, `trades.option_combo.*` | not normalized (raw kept losslessly) |
| JSON-RPC replies | not normalized (raw kept losslessly) |

Before inverse book support · sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 38,802 rows, 14,647 not normalized: inverse-perp `book.*` 10,872, `deribit_volatility_index` 3,596, JSON-RPC replies 179.

## Collection and envelope

- File name: `deribit_deriv_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"method":"subscription","params":{"channel","data"}}`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `amount` (inverse) | quote_qty; `contracts` → raw_contracts |
| `amount` (linear) | base_qty |
| `direction` / `trade_id` / `timestamp` | side / trade_id / event_ts_us |
| `liquidation` present | is_liquidation true |

**option_trade** (`trades.option.CCY.*`, `trades.OPTION.*`)

| Exchange field | Canonical field |
|---|---|
| `instrument_name` | symbol (`BTC-26FEB27-56000-C` → `BTC-USD-270226-56000-C`), underlying, strike, option_type, expiry_ts_us (expiry date at 08:00 UTC), price_ccy (inverse: the coin; `_USDC`: USDC) |
| `price` / `amount` / `contracts` | price (in price_ccy) / base_qty / raw_contracts; premium = price × base_qty |
| `iv` | iv_pct (percent; 0 and ≥ 999 → null) |
| `index_price` / `mark_price` | index_px / mark_px |
| `block_trade_id`, `block_trade_leg_count` | block_trade_id, block_trade_leg_count |
| `combo_id`, `combo_trade_id` | combo_id, combo_trade_id |
| `direction` / `trade_id` / `timestamp` / `liquidation` | side / trade_id / event_ts_us / is_liquidation |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `last_price`, `best_bid_price`, `best_ask_price` (amounts on linear only) | ticker fields |
| `stats.high` / `low` / `volume` / `volume_usd` | 24h fields |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `mark_price` / `index_price` / `funding_8h` | mark_px / index_px / funding_rate (interval 28,800 s) |
| `open_interest` | open_interest_quote (inverse) / open_interest_base (linear) |

**candle**

| Exchange field | Canonical field |
|---|---|
| `tick` / OHLC / `volume` / `cost` | open_ts_us / OHLC / vol_base / turnover_quote |

**bbo** (`quote.INST`)

| Exchange field | Canonical field |
|---|---|
| `best_bid_price` / `best_bid_amount` | bid_px / bid_qty (qty only on linear perps; inverse amounts are USD → `null`) |
| `best_ask_price` / `best_ask_amount` | ask_px / ask_qty (likewise) |
| `timestamp` | event_ts_us; update_id `null` |

**orderbook** (`book.INST.*`, perps)

| Exchange field | Canonical field |
|---|---|
| `type` `snapshot` / `change` | is_snapshot |
| `bids` / `asks` `[action, price, amount]` | levels; `delete` → quantity 0. Quantities are `qty_base` on linear, `qty_quote` (USD) on inverse perps |
| `change_id` / `prev_change_id` | seq_start = seq_end / seq_prev |
| grouped `book.INST.N.M` (no `type`) | snapshot of `[price, amount]` levels, depth_limit N |
| `timestamp` | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**option · option_trade**

```json
{"r":1797458403631,"us":1797458403631977,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"trades.option.BTC.100ms","data":[{"timestamp":1797458403219,"iv":66.18,"price":0.008,"direction":"sell","index_price":43916.72,"instrument_name":"BTC-17DEC26-44000-C","trade_seq":65,"amount":0.1,"mark_price":0.00855688,"tick_direction":1,"starbase_match_id":259077138416676864,"trade_id":"490740160","contracts":0.1,"starbase_timestamp":1797458403219238777}]}}}
```

```json
{"record_type":"option_trade","exchange":"deribit","market_type":"option","symbol":"BTC-USD-261217-44000-C","raw_symbol":"BTC-17DEC26-44000-C","recv_ts_ns":1797458403631977000,"event_ts_us":1797458403219000,"recv_seq":12,"sub_idx":0,"trade_id":"490740160","price":"0.008","price_ccy":"BTC","base_qty":"0.1","premium":"0.0008","side":-1,"raw_contracts":"0.1","underlying":"BTC","strike":"44000","option_type":"C","expiry_ts_us":1797494400000000,"iv_pct":"66.18","index_px":"43916.72","mark_px":"0.00855688"}
```

**perp · trade**

```json
{"r":1797458400816,"us":1797458400816933,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"trades.BTC-PERPETUAL.100ms","data":[{"timestamp":1797458400578,"price":43921.5,"direction":"buy","index_price":43914.7,"instrument_name":"BTC-PERPETUAL","trade_seq":341760479,"amount":10.0,"mark_price":43918.87,"tick_direction":1,"starbase_match_id":259077127339520001,"trade_id":"490740155","contracts":1.0,"starbase_timestamp":1797458400578405994},{"timestamp":1797458400621,"price":43921.5,"direction":"buy","index_price":43914.7,"instrument_name":"BTC-PERPETUAL","trade_seq":341760480,"amount":1.0e3,"mark_price":43918.87,"tick_direction":1,"starbase_match_id":259077127519875072,"trade_id":"490740156","contracts":100.0,"starbase_timestamp":1797458400621352985}]}}}
```

```json
{"record_type":"trade","exchange":"deribit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-PERPETUAL","recv_ts_ns":1797458400816933000,"event_ts_us":1797458400578000,"recv_seq":5,"sub_idx":0,"trade_id":"490740155","price":"43921.5","quote_qty":"10.0","side":1,"is_snapshot":false,"raw_contracts":"1.0"}
```

**perp · orderbook**

```json
{"r":1797458400346,"us":1797458400346553,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"book.BTC-PERPETUAL.100ms","data":{"timestamp":1797458399918,"type":"change","change_id":187671420632,"instrument_name":"BTC-PERPETUAL","bids":[["change",43921.0,1.19e4],["delete",43920.5,0.0],"… 26 more"],"asks":[["change",43921.5,32560.0],["change",43922.0,21830.0],"… 25 more"],"prev_change_id":187671420341}}}}
```

```json
{"record_type":"orderbook","exchange":"deribit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-PERPETUAL","recv_ts_ns":1797458400346553000,"event_ts_us":1797458399918000,"recv_seq":1,"sub_idx":0,"is_snapshot":false,"seq_start":187671420632,"seq_end":187671420632,"seq_prev":187671420341,"bids":[["43921.0",null,{"qty_quote":"11900"}],["43920.5",null,{"qty_quote":"0"}],"… 26 more"],"asks":[["43921.5",null,{"qty_quote":"32560.0"}],["43922.0",null,{"qty_quote":"21830.0"}],"… 25 more"]}
```

**perp · ticker**

```json
{"r":1797458400279,"us":1797458400279265,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"ticker.BTC-PERPETUAL.100ms","data":{"timestamp":1797458399904,"state":"open","stats":{"high":45325.0,"low":42433.0,"volume":60147.12784898,"price_change":-2.7468,"volume_delayed":0.0,"volume_realtime":60147.12784898,"volume_delayed_usd":0.0,"volume_realtime_usd":2.637141e9,"volume_usd":2.637141e9,"volume_delayed_notional":0.0,"volume_notional":2.637141e9,"volume_realtime_notional":2.637141e9},"index_price":43914.7,"instrument_name":"BTC-PERPETUAL","last_price":43921.5,"settlement_price":44499.42,"min_price":43260.0,"max_price":44578.0,"open_interest":788007070,"mark_price":43918.87,"interest_value":-0.10927523358080085,"best_ask_price":43921.5,"best_bid_price":43921.0,"estimated_delivery_price":43914.7,"current_funding":0.0,"funding_8h":-6.713e-5,"best_ask_amount":32560.0,"best_bid_amount":1.19e4}}}}
```

```json
{"record_type":"ticker","exchange":"deribit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-PERPETUAL","recv_ts_ns":1797458400279265000,"event_ts_us":1797458399904000,"recv_seq":0,"sub_idx":0,"last_px":"43921.5","bid_px":"43921.0","ask_px":"43921.5","high_24h":"45325.0","low_24h":"42433.0","vol_24h_base":"60147.12784898","turnover_24h_quote":"2637141000","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1797458400950,"us":1797458400950450,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"deribit_price_index.btc_usd","data":{"timestamp":1797458400831,"price":43916.12,"index_name":"btc_usd"}}}}
```

```json
{"record_type":"derivative","exchange":"deribit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"btc_usd","recv_ts_ns":1797458400950450000,"event_ts_us":1797458400831000,"recv_seq":6,"sub_idx":0,"sub_event":"mark_funding","index_px":"43916.12"}
```

**perp · candle**

```json
{"r":1797458401120,"us":1797458401120169,"v":"deribit","c":"btc","m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"chart.trades.BTC-PERPETUAL.1","data":{"close":43921.5,"high":43921.5,"low":43921.5,"open":43921.5,"tick":1797458400000,"cost":1010.0,"volume":0.02299557}}}}
```

```json
{"record_type":"candle","exchange":"deribit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-PERPETUAL","recv_ts_ns":1797458401120169000,"event_ts_us":1797458401120169,"recv_seq":7,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797458400000000,"open":"43921.5","high":"43921.5","low":"43921.5","close":"43921.5","vol_base":"0.02299557","turnover_quote":"1010.0"}
```

**perp · bbo**

```json
{"r":1797432407835,"local_ts_us":1797432407835818,"m":{"jsonrpc":"2.0","method":"subscription","params":{"channel":"quote.ETH-PERPETUAL","data":{"timestamp":1797432407696,"instrument_name":"ETH-PERPETUAL","best_ask_price":1344.05,"best_bid_price":1344.0,"best_ask_amount":447.0,"best_bid_amount":364.0}}}}
```

```json
{"record_type":"bbo","exchange":"deribit","market_type":"perp","symbol":"ETH-USD","raw_symbol":"ETH-PERPETUAL","recv_ts_ns":1797432407835818000,"event_ts_us":1797432407696000,"recv_seq":35,"sub_idx":0,"bid_px":"1344.0","ask_px":"1344.05","mid_px":"1344.025","spread":"0.05"}
```
<!-- /samples -->

## Known limits

- Options: trades only ([`option_trade`](../spec/canonical.md#option_trade)). Option tickers and books and
  combo instruments (`trades.option_combo.*`) are `rows_unsupported`. Each leg of a block or combo
  trade is its own record, marked by `block_trade_id` / `combo_id`.
- Block trades on perpetuals are ordinary `trade` records: the perpetual trade carries no block
  marker in the schema (0–3 such rows an hour in the sample).
- Inverse best quotes have no base quantity: `bid_qty` / `ask_qty` are null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://www.deribit.com/ws/api/v2`. Send `public/test` every 20 seconds.
- The built-in collector asks for bitcoin only, all in one request: `trades`, `book`, `ticker` and `perpetual` of `BTC-PERPETUAL` (all `100ms`), 1-minute `chart.trades`, `trades.option.BTC.100ms`, `deribit_price_index.btc_usd` and `deribit_volatility_index.btc_usd`.
- The documents give a limit of 20 requests a second for accounts. They name none for use without an account.

Traps in the data:

- The book is whole only once, then comes as changes. If `prev_change_id` differs from the `change_id` of the row before, a row is missing.
- Quantities are USD on inverse contracts and coins on linear ones. Do not add the two as they are.
- In option trades an `iv` of 0 or 999 means "not computed".
- One `ticker` row gives a funding record and an open interest record with the same `sub_idx`. Tell them apart by `sub_event`.

## History

- Perp candles: `get_tradingview_chart_data`, in 1m, 3m, 5m, 15m, 30m, 1h, 4h and 1d. WSVault asks from 2018-08-01 on. How many candles one answer can hold is not confirmed.
- A daily candle starts at 08:00 UTC. Do not compare it directly with daily candles of other exchanges.
- The answer does not name the instrument. Only the file name does.
- Past values of the volatility index (DVOL): `get_volatility_index_data`, for BTC and ETH.
- The option summary (`get_book_summary_by_currency`) gives only the values of the moment.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 23% | 13% | 100% | 13% | 7.6% | 6.2% | 6.1% | 3.8× smaller |
| order book | 44.3 MB | 29% | 18% | 100% | 18% | 11% | 9.0% | 9.0% | 3.2× smaller |
| trades | 21.8 MB | 16% | 9.0% | 100% | 8.9% | 3.4% | 2.5% | 2.5% | 6.6× smaller |
| ticker | 24.1 MB | 13% | 5.9% | 100% | 5.8% | 2.0% | 1.5% | 1.5% | 8.9× smaller |
| funding, open interest | 2.07 MB | 17% | 9.5% | 100% | 8.3% | 2.0% | 1.6% | 1.6% | 11× smaller |
| candles | 3.16 MB | 18% | 10% | 100% | 9.5% | 4.0% | 3.1% | 3.1% | 5.7× smaller |
| messages without records | 4.14 MB | 18% | 10% | 100% | 9.7% | 4.3% | 3.2% | 3.2% | 5.6× smaller |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 23.4 | 0.15 | 125 | 0.05 | 314 |
| Parquet zstd | 12.8 | 0.24 | 126 | 0.09 | 273 |
| WSVault level 1 | 100 | 1.1 | 220 | 0.66 | 205 |
| WSVault level 2 | 12.8 | 1.7 | 220 | 0.66 | 227 |
| WSVault level 3 | 7.57 | 5.2 | 303 | 0.86 | 263 |
| WSVault level 4 | 6.21 | 29.5 | 362 | 1.3 | 283 |
| WSVault level 5 | 6.13 | 124.5 | 370 | 1.3 | 264 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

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
