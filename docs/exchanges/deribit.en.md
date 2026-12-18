# Deribit

Exchange name in archives and options: `deribit` · Markets: perps: inverse (`BTC-PERPETUAL`, USD) and linear (`BTC_USDC-PERPETUAL`)

## Support matrix

| Channel | Canonical record |
|---|---|
| `trades.INST.*` | trade |
| `quote.INST` | bbo |
| `book.INST.*` (linear) | orderbook |
| `ticker.INST.*` | ticker + derivative + open interest |
| `chart.trades.INST.N` | candle |
| `deribit_price_index.*` | derivative (index) |
| `book` of inverse perps | unsupported (sizes in USD) |
| `deribit_volatility_index`, option channels (`trades.option.*`) | unsupported |
| JSON-RPC replies | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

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

## Known limits

- Options are not covered.
- Inverse best quotes have no base quantity: `bid_qty` / `ask_qty` are null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack deribit_deriv_20261216T140000Z_raw_run-1-1.jsonl.zst -o deribit.wsvault
wsvault read --summary deribit.wsvault
wsvault read deribit.wsvault -t trade --limit 5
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
