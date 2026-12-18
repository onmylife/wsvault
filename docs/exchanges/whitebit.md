# WhiteBIT

Exchange name in archives and options: `whitebit` · Markets: spot, perps (`_PERP`, settled in USDT)

## Support matrix

| Channel | Canonical record |
|---|---|
| `trades_update` | trade |
| `market_update` (period 86400) | ticker |
| `bookTicker_update` | bbo |
| `depth_update` | orderbook (snapshot on a full reload) |
| `candles_update` | unsupported (no interval in the row) |
| replies | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

## Collection and envelope

- File name: `whitebit_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- JSON-RPC `{"method":"…_update","params":[..]}`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `amount` / `type` / `id` / `time` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `last`, `open`, `high`, `low`, `volume`, `deal` | ticker fields |

**bbo**

| Exchange field | Canonical field |
|---|---|
| `[time, msg time, market, update id, bid, bid qty, ask, ask qty]` | bbo fields |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `update_id` / `past_update_id` | seq_start, seq_end / seq_prev |

## Known limits

- Candles give no record.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack whitebit_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o whitebit.wsvault
wsvault read --summary whitebit.wsvault
wsvault read whitebit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("whitebit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('whitebit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
