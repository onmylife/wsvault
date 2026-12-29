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

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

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
| `c`, `L`, `B` `b`, `A` `a`, `h`, `l`, `v`, `q` | ticker fields |
| `o` | open_24h, only when `O` is one day before `E`; otherwise `null` |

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

## Collecting notes

- The built-in collector takes perps only. The address is `wss://open-api-swap.bingx.com/swap-market`. Messages arrive compressed with gzip.
- The exchange sends a ping that must be answered. The collector sends none of its own.

| Channel | Symbols |
|---|---|
| `@trade` | every contract open for trading (1,310 on 15 connections, 2026-12-29) |
| `@depth20@500ms` | the USDT contracts of BTC, ETH, SOL, XRP |
| `@ticker`, `@kline_1m` | BTC-USDT |

- We found no documented limit on connections or subscriptions. The collector puts 100 symbols on a connection, sends subscriptions 0.05 seconds apart and opens connections 1 second apart. These values are our own choice.
- `depth20` is the whole top 20 every time, not changes.

Traps in the data:

- On perps `o` of `ticker` is the price of 1–3 minutes ago, not of 24 hours ago. `open_24h` is therefore left empty.
- 1-minute candles matched the trades of their minute in only 38.17% of cases (2026-12-24). Do not use them to judge whether trades are missing.

## History

- Perp candles: 1m, 3m, 5m, 15m, 30m, 1h, 4h, 1d, 1w and 1M. One answer gives 1,000, read backwards from the end. WSVault asks from 2020-01-01 on.
- The answer does not name the symbol. Only the file name does.
- WSVault does not download spot candles.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 26% | 13% | 100% | 12% | 8.2% | 5.3% | 5.3% | 4.9× smaller |
| order book | 13.6 MB | 19% | 8.1% | 100% | 7.8% | 4.6% | 3.8% | 3.8% | 5.2× smaller |
| trades | 52.6 MB | 24% | 14% | 100% | 12% | 3.6% | 3.1% | 3.0% | 7.8× smaller |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 17.3 | 0.27 | 123 | 0.08 | 318 |
| Parquet zstd | 8.61 | 0.31 | 124 | 0.11 | 308 |
| WSVault level 1 | 67.1 | 0.84 | 305 | 0.58 | 204 |
| WSVault level 2 | 7.93 | 1.7 | 169 | 0.69 | 226 |
| WSVault level 3 | 5.53 | 5.4 | 452 | 1.1 | 419 |
| WSVault level 4 | 3.57 | 175.1 | 476 | 1.2 | 431 |
| WSVault level 5 | 3.57 | 183.1 | 514 | 1.4 | 431 |
<!-- /size-table -->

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
