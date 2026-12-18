# BingX

Exchange name in archives and options: `bingx` · Markets: spot, USDT-M perp

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `SYM@trade` | trade |
| `SYM@bookTicker` | bbo |
| `SYM@depthN` | orderbook (snapshot) |
| `SYM@ticker` | ticker |
| `SYM@markPrice` | derivative |
| `SYM@kline_*` | candle |
| `SYM@lastPrice`, `ping`, replies | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `bingx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- The collector stores the gunzipped JSON `{"code","dataType":"SYM@kind","data"}`. The market comes from the file name.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` / `t` / `T` | price / base_qty / trade_id / event_ts_us |
| `m` (buyer is maker) | side on perps; 0 on spot |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `c`, `L`, `B` `b`, `A` `a`, `o`, `h`, `l`, `v`, `q` | ticker fields |

**candle**

| Exchange field | Canonical field |
|---|---|
| perp `[{o,h,l,c,v,T}]`, spot `K{t,o,h,l,c,v,q,n}` | candle fields |

**bbo** (`SYM@bookTicker`)

| Exchange field | Canonical field |
|---|---|
| `b` / `B`, `a` / `A` | bid / ask |
| `u` | update_id |
| `T`, else `E` | event_ts_us |

**orderbook** (`SYM@depthN`)

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` `[price, qty]` | snapshot, depth_limit N |
| `ts`, else `timestamp` | event_ts_us |

**derivative** (`SYM@markPrice`)

| Exchange field | Canonical field |
|---|---|
| `p` | mark_px |
| `E` | event_ts_us |

## Known limits

- Spot trade sides: the data does not settle what `m` means on spot, so `side` is 0.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack bingx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o bingx.wsvault
wsvault read --summary bingx.wsvault
wsvault read bingx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bingx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bingx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
