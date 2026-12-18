# Gemini

Exchange name in archives and options: `gemini` · Markets: spot

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `l2_updates` | orderbook (the first per symbol is the whole book) and its recent trades |
| `trade` | trade |
| `candles_*_updates` | candle |
| `heartbeat` | not normalized (raw kept losslessly) |

## Collection and envelope

- File name: `gemini_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Market data v2 rows `{"type",..}`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `quantity` / `side` / `tid` / `timestamp` | price / base_qty / side / trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `changes` `[side, price, quantity]` | levels |

**candle**

| Exchange field | Canonical field |
|---|---|
| `changes` `[MTS, OPEN, HIGH, LOW, CLOSE, VOLUME]` | candle fields |

## Known limits

- Order book rows carry no exchange time or sequence.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack gemini_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o gemini.wsvault
wsvault read --summary gemini.wsvault
wsvault read gemini.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("gemini.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('gemini.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
