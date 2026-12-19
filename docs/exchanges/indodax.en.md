# Indodax

Exchange name in archives and options: `indodax` · Markets: spot (`btcidr`, `btcusdt` → `BTC-IDR`, `BTC-USDT`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `market:trade-activity-<pair>` | trade |
| `market:order-book-<pair>` | orderbook (snapshot) |
| connect / subscribe replies (`id`) | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 10:00 UTC hour): 10,303 rows, 0 rows not normalized.

## Collection and envelope

- File name: `indodax_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Centrifugo layout `{"result":{"channel","data":{"data":..,"offset"}}}`.
- When one WebSocket frame carries two messages separated by a space, the collector keeps the frame as one row (`"m":{..} {..}`). `read` reads both messages, `sub_idx` running on (1,762 of 509,446 rows in three days of A1 data).

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `[pair, time (s), id, taker side, price, quote amount, base amount]` | raw_symbol, event_ts_us, trade_id, side, price, -, base_qty |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `price` and `<base>_volume` (such as `btc_volume`) of `bid` / `ask` | levels |
| `offset` (the channel's publication number) | seq_start, seq_end |

## Known limits

- `quote_qty` is price × base (the row's quote amount is cut to whole units). The side was checked by the price direction of trades at one time (2 of 473 the other way).
- Times are whole seconds; book rows carry no exchange time (the receive time is used).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack indodax_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o indodax.wsvault
wsvault read --summary indodax.wsvault
wsvault read indodax.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("indodax.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('indodax.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
