# BingX

Exchange name in archives and options: `bingx` · Markets: spot, USDT-M perp

## Support matrix

| Channel | Canonical record |
|---|---|
| `SYM@trade` | trade |
| `SYM@bookTicker` | bbo |
| `SYM@depthN` | orderbook (snapshot) |
| `SYM@ticker` | ticker |
| `SYM@markPrice` | derivative |
| `SYM@kline_*` | candle |
| `SYM@lastPrice`, `ping`, replies | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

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
