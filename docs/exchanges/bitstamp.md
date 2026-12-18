# Bitstamp

Exchange name in archives and options: `bitstamp` · Markets: spot

## Support matrix

| Channel | Canonical record |
|---|---|
| `live_trades_*` `trade` | trade |
| `order_book_*` `data` | orderbook (snapshot) |
| `diff_order_book_*` `data` | orderbook (update) |
| `bts:*` events | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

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
