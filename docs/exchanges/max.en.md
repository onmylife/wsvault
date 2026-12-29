# MAX

Exchange name in archives and options: `max` · Markets: spot (`btctwd`, `btcusdt` → `BTC-TWD`, `BTC-USDT` and others)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `book` `snapshot` / `update` | orderbook (snapshot / updates) |
| `trade` | trade (`snapshot`: recent trades, `is_snapshot`) |
| `ticker` | ticker |
| `kline` | candle |
| `subscribed` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 10:00 UTC hour): 49,366 rows, 0 rows not normalized.

## Collection and envelope

- File name: `max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"c","e","M",..,"T"}`: `c` the channel, `e` `snapshot` / `update`, `M` the market, `T` ms.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `v` / `T` | price / base_qty / event_ts_us |
| `tr`: up → buy, down → sell (the taker) | side |
| no trade id: `<T>_<index in the message>` | trade_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `fi` / `li` | seq_start / seq_end |
| `b` / `a` (quantity 0 deletes the price) | levels |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `tk`: `C`, `O`, `H`, `L`, `v` | last_px, open_24h, high_24h, low_24h, vol_24h_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `k`: `ST` / `R` / `O`, `H`, `L`, `C` / `v` / `qv` / `x` | open_ts_us / interval / open, high, low, close / vol_base / turnover_quote / is_closed |

## Known limits

- That `tr` gives the taker's side was checked by the book side that shrank in the update right after each trade (up: ask shrank 849 times, bid 0; down: bid 663, ask 0). A 1-minute candle's volume equals the minute's trades (248 of 327 minutes).
- Trades carry no id, so `trade_id` is `<T>_<index>` and may repeat across messages of the same millisecond. Tickers have no best quotes and no turnover: `null`. The `rpi` flag is not carried over.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The built-in collector takes trades of every active market. Books (`depth` 20), tickers and 1-minute candles are taken for `btctwd` and `btcusdt` only.
- We found no subscription limit in the exchange's documents. The collector puts up to 100 markets on one connection and 50 in one request; 94 markets were taken this way on 2026-12-29.
- The collector reconnects after 60 seconds without data. Connections of rarely traded markets may stay quiet for up to 30 minutes while the exchange answers pings.
- The whole book comes once after subscribing, then only the changed prices. A book with rows thinned out cannot be rebuilt.
- The trade channel sends a list of recent trades (`snapshot`) after every subscription, so trades you already have may come again after a reconnect.
- Trades carry no id. Two trades in one message with the same time, price and quantity are two trades; do not merge them.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 62.4 MB | 23% | 14% | 100% | 15% | 5.3% | 3.0% | 3.0% | 7.6× smaller |
| order book | 58.5 MB | 23% | 14% | 100% | 15% | 4.9% | 2.9% | 2.9% | 7.7× smaller |
| trades | 1.30 MB | 26% | 17% | 100% | 16% | 9.1% | 6.4% | 6.4% | 4.1× smaller |
| ticker | 2.03 MB | 14% | 7.9% | 100% | 6.9% | 2.1% | 1.3% | 1.3% | 11× smaller |

Time and memory for the 62.4 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 14.2 | 0.14 | 150 | 0.05 | 297 |
| Parquet zstd | 8.68 | 0.23 | 149 | 0.08 | 279 |
| WSVault level 1 | 62.4 | 0.64 | 256 | 0.80 | 191 |
| WSVault level 2 | 9.20 | 1.3 | 194 | 1.0 | 189 |
| WSVault level 3 | 3.30 | 4.6 | 368 | 1.6 | 291 |
| WSVault level 4 | 1.87 | 37.6 | 383 | 1.4 | 259 |
| WSVault level 5 | 1.87 | 38.0 | 389 | 1.1 | 259 |
<!-- /size-table -->

## Examples

```sh
wsvault pack max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o max.wsvault
wsvault read --summary max.wsvault
wsvault read max.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("max.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('max.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
