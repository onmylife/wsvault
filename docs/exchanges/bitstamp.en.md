# Bitstamp

Exchange name in archives and options: `bitstamp` · Markets: spot

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `live_trades_*` `trade` | trade |
| `order_book_*` `data` | orderbook (snapshot) |
| `diff_order_book_*` `data` | orderbook (update) |
| `bts:*` events | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `bitstamp_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"event","channel","data"}`; the symbol is the channel suffix (`btcusd`).

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price_str` / `amount_str` / `id` | price / base_qty / trade_id |
| `type` (0 buy, 1 sell) | side |
| `microtimestamp` | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` | levels |

## Known limits

- No sequence numbers.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack bitstamp_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitstamp.wsvault
wsvault read --summary bitstamp.wsvault
wsvault read bitstamp.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitstamp.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitstamp.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
