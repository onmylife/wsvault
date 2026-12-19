# Independent Reserve

Exchange name in archives and options: `indepres` · Markets: spot (`xbt-aud`, `xbt-sgd` and others → `BTC-AUD`, `BTC-SGD`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `ticker-*` `Trade` | trade |
| the second copy of a trade (see below) | not normalized (raw kept losslessly) |
| `orderbook-*` `NewOrder` / `OrderChanged` / `OrderCanceled` | not normalized (raw kept losslessly) · changes of single orders, with no snapshot to apply them to |
| `Subscriptions` | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 10:00 UTC hour): of 487,378 rows, 46 trades give records; the rest (order events and second copies of trades) are not normalized.

## Collection and envelope

- File name: `indepres_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"Channel","Nonce","Data","Time","Event"}`.
- A trade comes once on every subscribed ticker channel, the copies back to back (trades of unsubscribed pairs such as `xbt-usd` and `xbt-nzd` too). A copy with the `TradeGuid` of the trade just before is skipped. In three days of A1 data all 2,739 trades came twice, always adjacent.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `TradeGuid` / `Price` / `Volume` | trade_id / price / base_qty |
| `Side` (the taker's) | side |
| `Pair` (not the channel name) | raw_symbol |
| `TradeDate` (with its local offset) | event_ts_us |

## Known limits

- That `Side` is the taker's was checked by which of the two orders rested first (61 of 64).
- The book is not normalized (order events only, no snapshot).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack indepres_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o indepres.wsvault
wsvault read --summary indepres.wsvault
wsvault read indepres.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("indepres.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('indepres.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
