# Hyperliquid

Exchange name in archives and options: `hyperliquid` · Markets: perp (USDC), spot pairs (`PURR/USDC`, `@107`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades` | trade |
| `bbo` | bbo |
| `l2Book`, `l2Book_REF` | orderbook (snapshot) |
| `candle` | candle |
| `activeAssetCtx` (perp) | derivative (mark_funding, open_interest) |
| `l2Book_AGG*`, `subscriptionResponse`, `pong` | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 14,540 rows, 4 not normalized: `subscriptionResponse`.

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

**bbo** (`bbo`)

| Exchange field | Canonical field |
|---|---|
| `bbo[0]` / `bbo[1]` `{px, sz}` | bid / ask (`null` or 0 → that side `null`) |
| `time` | event_ts_us; update_id `null` |

**orderbook** (`l2Book`, `l2Book_REF`)

| Exchange field | Canonical field |
|---|---|
| `levels[0]` / `levels[1]` `{px, sz}` | bids / asks (snapshot) |
| — | depth_limit = the longer side; seq_*, checksum `null` |
| `time` | event_ts_us |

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
