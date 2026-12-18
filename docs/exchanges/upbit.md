# Upbit

Exchange name in archives and options: `upbit` · Markets: spot (KRW, BTC, USDT quotes)

## Support matrix

| Channel | Canonical record |
|---|---|
| `trade` (`ty`) | trade |
| `ticker` | ticker |
| `orderbook` | orderbook (snapshot) |
| `candle.1s`, `candle.1m` | candle |
| collector best-quote rows (`c`, `a`/`b`) | bbo |
| other `ty` values | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

## Collection and envelope

- File name: `upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Rows are the collector envelope `{"r":ms,"m":{..}}` (or `us` / `local_ts_us`), with the abbreviated (`SIMPLE`) payload format: `ty`, `cd`, `tp`, `tv`, …
- Symbols arrive as `KRW-BTC` and become `BTC-KRW`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `cd` | symbol / raw_symbol |
| `tp` | price |
| `tv` | base_qty |
| `ab` (`BID`/`ASK`) | side 1 / -1 |
| `sid` | trade_id (else `{event_ts_us}_0`) |
| `ttms` or `tms` | event_ts_us |
| `st` = `SNAPSHOT` | is_snapshot |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `tp` / `tv` | last_px / last_qty |
| `op` / `hp` / `lp` | open_24h / high_24h / low_24h (see limits) |
| `atv24h` / `atp24h` | vol_24h_base / turnover_24h_quote |
| `tms` | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `obu[].bp` / `bs` | bids |
| `obu[].ap` / `as` | asks |
| count of `obu` | depth_limit |

**candle**

| Exchange field | Canonical field |
|---|---|
| `cdttmu` | open_ts_us |
| `op` / `hp` / `lp` / `tp` | open / high / low / close |
| `catv` / `catp` | vol_base / turnover_quote |

## Known limits

- `open_24h`, `high_24h`, `low_24h` are the exchange trading day from 00:00 UTC, not a rolling 24 hours; the volumes are rolling 24 hours. `window_type` is `rolling_24h`.
- Order books are full snapshots; no sequence numbers are sent.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o upbit.wsvault
wsvault read --summary upbit.wsvault
wsvault read upbit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("upbit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('upbit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
