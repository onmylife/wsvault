# Phemex

Exchange name in archives and options: `phemex` · Markets: spot (scaled integers), USDT perps (real values, `_p` channels)

## Support matrix

| Channel | Canonical record |
|---|---|
| spot `trades`, perp `trades_p` | trade |
| spot `book`, perp `orderbook_p` | orderbook |
| spot `kline`, perp `kline_p` | candle |
| `spot_market24h` | ticker |
| `perp_market24h_pack_p` | ticker + derivative |
| `tick_p` (`.M<SYM>`) | derivative (mark price) |
| `result` / `error` replies | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

## Collection and envelope

- File name: `phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Spot values are scaled integers (`Ep`, `Ev`); the scale comes from the row (`priceScale`, `qtyScale`, `valueScale`) or a known symbol.
- The 24-hour pack sends its field names only in its snapshot: reading must start at that row.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `[ts_ns, side, price, qty]` | event_ts_us, side, price, base_qty; trade_id `{ts_ns}_{i}` (none is sent) |

**ticker and derivative (pack)**

| Exchange field | Canonical field |
|---|---|
| `lastRp`, `bidRp`, `askRp`, `openRp`, `highRp`, `lowRp`, `volumeRq`, `turnoverRv` | ticker fields |
| `markRp`, `indexRp`, `fundingRateRr`, `predFundingRateRr` | derivative fields |

**candle**

| Exchange field | Canonical field |
|---|---|
| `[ts, interval, lastClose, open, high, low, close, volume, turnover]` | candle fields |

## Known limits

- Spot symbols without a scale in the row or in the known table (`sBTCUSDT`) give no record.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o phemex.wsvault
wsvault read --summary phemex.wsvault
wsvault read phemex.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("phemex.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('phemex.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
