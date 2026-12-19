# Bitvavo

Exchange name in archives and options: `bitvavo` · Markets: spot (`BTC-EUR`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade` | trade |
| `book` | orderbook (updates) |
| `ticker24h` | ticker |
| `candle` | candle |
| `subscribed` | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 10:00 UTC hour): 43,028 rows, 0 rows not normalized.

## Collection and envelope

- File name: `bitvavo_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"event",..}`, the market in `market`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `amount` / `id` | price / base_qty / trade_id |
| `side` (the taker's) | side |
| `timestampNs` (else `timestamp`) | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `nonce` | seq_start, seq_end |
| `bids` / `asks` (quantity 0 deletes the price) | levels |
| `timestamp` (ns) | event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `last`, `bid`/`bidSize`, `ask`/`askSize`, `open`, `high`, `low` | ticker fields |
| `volume` / `volumeQuote` | vol_24h_base / turnover_24h_quote |

**candle**

| Exchange field | Canonical field |
|---|---|
| `interval` | interval |
| `[open time, open, high, low, close, volume]` | open_ts_us, open, high, low, close, vol_base |

## Known limits

- That `side` is the taker's was checked by the price direction of trades at one time (6 of 2,827 the other way). A 1-minute candle's volume equals the minute's trades (335 of 361 minutes).
- The collected `book` rows are updates only, with no snapshot. Whether a candle is closed is not in the row: `null`.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack bitvavo_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o bitvavo.wsvault
wsvault read --summary bitvavo.wsvault
wsvault read bitvavo.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitvavo.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitvavo.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
