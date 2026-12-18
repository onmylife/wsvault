# MEXC

Exchange name in archives and options: `mexc` · Markets: spot

## Support matrix

| Channel | Canonical record |
|---|---|
| `spot@public.aggre.deals.v3.api.pb` (protobuf 314) | trade |
| `spot@public.limit.depth.v3.api.pb@SYM@N` (303) | orderbook (snapshot) |
| `spot@public.miniTicker(s)` (309 / 310) | ticker |
| REST backfill rows (`"source":"rest-agg"`) | trade with `is_backfill: true` (left out unless `--include-backfill`) |
| collector best-quote rows | bbo |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

## Collection and envelope

- File name: `mexc_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- The binary frame is kept as `{"protobufBase64":".."}` in the envelope and decoded on read.
- Backfill rows: `{"r","event_ms","symbol","source":"rest-agg","m":{"p","q","T","m",..}}`.

## Field mapping

**trade (deals)**

| Exchange field | Canonical field |
|---|---|
| field 1 / 2 | price / base_qty |
| field 3 (1 buy, 2 sell) | side |
| field 4 | event_ts_us |
| field 5 | trade_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| field 1 / 2 levels | asks / bids |
| field 4 (version) | seq_start / seq_end |

**ticker**

| Exchange field | Canonical field |
|---|---|
| fields 2 / 5 / 6 | last_px / high_24h / low_24h |
| fields 8 / 7 | vol_24h_base / turnover_24h_quote |

**backfill trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` | price / base_qty |
| `m` (buyer is maker) | side |
| `T` (cut to the second) | event_ts_us |
| — | trade_id `bf_{event_ts_us}_{recv_seq}_{sub_idx}` |

## Known limits

- Backfill trades may repeat WebSocket trades of the same hour; they are left out by default (`backfill_excluded` in the summary).
- Mini tickers send no open: `open_24h` is null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack mexc_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o mexc.wsvault
wsvault read --summary mexc.wsvault
wsvault read mexc.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("mexc.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('mexc.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
