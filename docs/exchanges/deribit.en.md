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
| `book` of inverse perps | not normalized (raw kept losslessly) · sizes in USD |
| `deribit_volatility_index`, option tickers and books, `trades.option_combo.*` | not normalized (raw kept losslessly) |
| JSON-RPC replies | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 38,802 rows, 14,647 not normalized: inverse-perp `book.*` 10,872, `deribit_volatility_index` 3,596, JSON-RPC replies 179.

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

**orderbook** (`book.INST.*`, linear perps only)

| Exchange field | Canonical field |
|---|---|
| `type` `snapshot` / `change` | is_snapshot |
| `bids` / `asks` `[action, price, amount]` | levels; `delete` → quantity 0 |
| `change_id` / `prev_change_id` | seq_start = seq_end / seq_prev |
| grouped `book.INST.N.M` (no `type`) | snapshot of `[price, amount]` levels, depth_limit N |
| `timestamp` | event_ts_us |

## Known limits

- Options: trades only ([`option_trade`](../spec/canonical.md#option_trade)). Option tickers and books and
  combo instruments (`trades.option_combo.*`) are `rows_unsupported`. Each leg of a block or combo
  trade is its own record, marked by `block_trade_id` / `combo_id`.
- Block trades on perpetuals are ordinary `trade` records: the perpetual trade carries no block
  marker in the schema (A1: 0–3 such rows an hour).
- Inverse best quotes have no base quantity: `bid_qty` / `ask_qty` are null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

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
