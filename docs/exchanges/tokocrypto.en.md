# Tokocrypto

Exchange name in archives and options: `tokocrypto` · Markets: spot (`btcidr`, `btcusdt` → `BTC-IDR`, `BTC-USDT`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `<symbol>@aggTrade` | trade |
| `<symbol>@depth20@1000ms` | orderbook (snapshot, 20 levels) |
| `<symbol>@miniTicker` | ticker |

A1 sample (2026-12-18, 10:00 UTC hour): 68,208 rows, 0 rows not normalized.

## Collection and envelope

- File name: `tokocrypto_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Binance-style combined streams `{"stream","data"}`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `a` / `p` / `q` / `T` | trade_id / price / base_qty / event_ts_us |
| `m` (the buyer is the maker): true → sell, false → buy | side |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `lastUpdateId` | seq_start, seq_end |
| `bids` / `asks` | levels |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `c`, `o`, `h`, `l` / `v` / `q` | last_px, open_24h, high_24h, low_24h / vol_24h_base / turnover_24h_quote |

## Known limits

- That `m` sets the side was checked against the 1-second book just before each trade (about 91% on the expected side; the rest is the book moving within the second). The ticker's `q` / `v` is near the price, so `v` is the base volume.
- Book rows carry no exchange time (the receive time is used).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack tokocrypto_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o tokocrypto.wsvault
wsvault read --summary tokocrypto.wsvault
wsvault read tokocrypto.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("tokocrypto.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('tokocrypto.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```

Depth and trade records use uppercase `raw_symbol` (BTCIDR) and canonical `symbol` (BTC-IDR).
