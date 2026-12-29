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

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 23% | 13% | 100% | 13% | 7.6% | 6.2% | 6.1% | 3.8× smaller |
| order book | 29.8 MB | 29% | 18% | 100% | 18% | 11% | 9.0% | 9.0% | 3.2× smaller |
| trades | 14.6 MB | 16% | 9.0% | 100% | 8.9% | 3.4% | 2.5% | 2.5% | 6.6× smaller |
| ticker | 16.2 MB | 13% | 5.9% | 100% | 5.8% | 2.0% | 1.5% | 1.5% | 8.9× smaller |
| funding, open interest | 1.39 MB | 17% | 9.5% | 100% | 8.3% | 2.2% | 1.6% | 1.6% | 11× smaller |
| candles | 2.12 MB | 18% | 10% | 100% | 9.5% | 4.0% | 3.1% | 3.1% | 5.7× smaller |
| messages without records | 2.78 MB | 18% | 10% | 100% | 9.7% | 4.5% | 3.2% | 3.2% | 5.6× smaller |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 15.7 | 0.17 | 125 | 0.06 | 314 |
| Parquet zstd | 8.57 | 0.28 | 125 | 0.10 | 273 |
| WSVault level 1 | 67.1 | 1.3 | 221 | 1.3 | 202 |
| WSVault level 2 | 8.58 | 1.9 | 208 | 1.6 | 225 |
| WSVault level 3 | 5.08 | 10.9 | 313 | 1.8 | 263 |
| WSVault level 4 | 4.16 | 28.1 | 363 | 2.3 | 246 |
| WSVault level 5 | 4.11 | 102.6 | 369 | 2.1 | 250 |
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
