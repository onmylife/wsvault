# MAX

Exchange name in archives and options: `max` · Markets: spot (`btctwd`, `btcusdt` → `BTC-TWD`, `BTC-USDT`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `book` `snapshot` / `update` | orderbook (snapshot / updates) |
| `trade` | trade (`snapshot`: recent trades, `is_snapshot`) |
| `ticker` | ticker |
| `kline` | candle |
| `subscribed` | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 10:00 UTC hour): 49,366 rows, 0 rows not normalized.

## Collection and envelope

- File name: `max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"c","e","M",..,"T"}`: `c` the channel, `e` `snapshot` / `update`, `M` the market, `T` ms.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `v` / `T` | price / base_qty / event_ts_us |
| `tr`: up → buy, down → sell (the taker) | side |
| no trade id: `<T>_<index in the message>` | trade_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `fi` / `li` | seq_start / seq_end |
| `b` / `a` (quantity 0 deletes the price) | levels |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `tk`: `C`, `O`, `H`, `L`, `v` | last_px, open_24h, high_24h, low_24h, vol_24h_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `k`: `ST` / `R` / `O`, `H`, `L`, `C` / `v` / `qv` / `x` | open_ts_us / interval / open, high, low, close / vol_base / turnover_quote / is_closed |

## Known limits

- That `tr` gives the taker's side was checked by the book side that shrank in the update right after each trade (up: ask shrank 849 times, bid 0; down: bid 663, ask 0). A 1-minute candle's volume equals the minute's trades (248 of 327 minutes).
- Trades carry no id, so `trade_id` is `<T>_<index>` and may repeat across messages of the same millisecond. Tickers have no best quotes and no turnover: `null`. The `rpi` flag is not carried over.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o max.wsvault
wsvault read --summary max.wsvault
wsvault read max.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("max.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('max.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
