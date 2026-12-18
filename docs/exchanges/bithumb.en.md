# Bithumb

Exchange name in archives and options: `bithumb` · Markets: spot (KRW, BTC quotes)

## Support matrix

| Channel | Canonical record |
|---|---|
| `trade` (`ty`) | trade |
| `ticker` | ticker |
| `orderbook` | orderbook (snapshot) |
| collector best-quote rows | bbo |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

## Collection and envelope

- File name: `bithumb_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Same payload shape as Upbit (`ty`, `cd`, …), in the collector envelope.
- Symbols arrive as `KRW-BTC` and become `BTC-KRW`.

## Field mapping

**trade, ticker, orderbook**

| Exchange field | Canonical field |
|---|---|
| as Upbit | see the [Upbit](upbit.md) page |

## Known limits

- The ticker day starts at 00:00 KST (15:00 UTC); its first tick of the day sends `op` = `lp` = 0. Prices of 0 are written as `null`.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack bithumb_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst -o bithumb.wsvault
wsvault read --summary bithumb.wsvault
wsvault read bithumb.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bithumb.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bithumb.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
