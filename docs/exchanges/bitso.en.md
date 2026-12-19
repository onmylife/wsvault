# Bitso

Exchange name in archives and options: `bitso` · Markets: spot (`btc_mxn`, `btc_usd`, `btc_usdt`, `btc_ars`, `btc_usds` → `BTC-MXN` and so on)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades` | trade |
| REST book snapshots `{"success":true,"payload":{..}}` (recorded by the collector on connecting) | orderbook (snapshot) |
| `diff-orders`: changes of single orders (order id, amount left) | not normalized (raw kept losslessly) · not price levels, and the amount left of an order already resting is unknown, so they cannot be applied to a book |
| `orders`: the 20 best orders | not normalized (raw kept losslessly) |
| `ka` (keep-alive), subscription replies | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 10:00 UTC hour): of 240,094 rows the 74 trade rows give records; 239,840 `diff-orders` rows and 180 `ka` rows are not normalized.

## Collection and envelope

- File name: `bitso_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"type","book","payload"}`. REST snapshots carry `sequence`, `updated_at` and `bids` / `asks` (`{"book","price","amount"}`) in `payload`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `r` / `a` / `i` | price / base_qty / trade_id |
| `t` (the taker's side: 0 buy, 1 sell) | side |
| `x` (ms) | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `price` / `amount` | levels |
| `sequence` | seq_start, seq_end |
| `updated_at` | event_ts_us |

## Known limits

- That `t` is the taker's side was checked by finding the trade's maker order id (`mo`) in `diff-orders`: in all 146 cases the maker order is on the other side. `a` is in the base currency (`v` = `a` × `r`).
- The book is only the REST snapshot taken on connecting; later changes (`diff-orders`) are per order and are not converted.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack bitso_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o bitso.wsvault
wsvault read --summary bitso.wsvault
wsvault read bitso.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitso.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitso.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
