# Hyperliquid

Exchange name in archives and options: `hyperliquid` · Markets: perp (USDC), spot pairs (`PURR/USDC`, `@107`)

## Support matrix

| Channel | Canonical record |
|---|---|
| `trades` | trade |
| `bbo` | bbo |
| `l2Book`, `l2Book_REF` | orderbook (snapshot) |
| `candle` | candle |
| `activeAssetCtx` (perp) | derivative (mark_funding, open_interest) |
| `l2Book_AGG*`, `subscriptionResponse`, `pong` | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

## Collection and envelope

- File name: `hyperliquid_perp_20261217T000000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Either the collector envelope `{"r","us","m":{"channel","data"}}` or recorder rows `{"stream","ts_utc","raw"}`.
- Perp coins (`BTC`) become `BTC-USDC`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `px` / `sz` | price / base_qty |
| `side` (`B` / `A`) | side 1 / -1 |
| `tid` | trade_id |
| `time` | event_ts_us |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `ctx.markPx` / `oraclePx` / `funding` | mark_px / index_px / funding_rate |
| `ctx.openInterest` | open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `t` / `o h l c` / `v` / `n` | open_ts_us / OHLC / vol_base / trade_count |

## Known limits

- 24-hour context fields (`prevDayPx`, `dayBaseVlm`, `dayNtlVlm`) are not mapped: their window is not settled by the data.
- Candles carry no closed flag.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack hyperliquid_perp_20261217T000000Z_raw_run-1-1.jsonl.zst -o hyperliquid.wsvault
wsvault read --summary hyperliquid.wsvault
wsvault read hyperliquid.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("hyperliquid.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('hyperliquid.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
