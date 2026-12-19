# Coincheck

Exchange name in archives and options: `coincheck` · Markets: spot (`btc_jpy` → `BTC-JPY`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `["btc_jpy",{"bids","asks","last_update_at"}]` | orderbook (updates) |
| trade arrays `[[..], ..]` | trade |

A1 sample (2026-12-18, 10:00 UTC hour): 11,170 rows, 0 rows not normalized.

## Collection and envelope

- File name: `coincheck_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Books are `[pair, {..}]`; trades are an array of arrays (newest first within a message).

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `[time (s), id, pair, rate, amount, taker side, taker order id, maker order id, ..]` | event_ts_us, trade_id, raw_symbol, price, base_qty, side |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` (quantity `"0"` deletes the price) | levels |
| `last_update_at` (s) | event_ts_us |

## Known limits

- The side was checked by the book side that shrank in the update right after each trade (buy: ask shrank 5,121 times, bid 112).
- Times are whole seconds. There is no book snapshot and no sequence number.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack coincheck_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o coincheck.wsvault
wsvault read --summary coincheck.wsvault
wsvault read coincheck.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coincheck.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coincheck.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
