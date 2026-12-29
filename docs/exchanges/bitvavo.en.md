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

Sample (2026-12-18, 10:00 UTC hour): 43,028 rows, 0 rows not normalized.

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

## Collecting notes

- The address is `wss://ws.bitvavo.com/v2/`.

| Channel | Symbols |
|---|---|
| `trades` | every market open for trading (423 on 6 connections, 2026-12-28) |
| `book` | BTC-EUR, ETH-EUR, SOL-EUR, XRP-EUR |
| `ticker24h`, 1-minute `candles` | BTC-EUR |

- The documents name no limit on connections or subscriptions. The collector puts 100 markets on a connection and 50 in a request, and sends requests 0.2 seconds apart.
- `book` sends changes only. It never gives the whole book first, so the full book cannot be built from this channel alone.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 32% | 19% | 100% | 18% | 12% | 7.8% | 7.8% | 4.1× smaller |
| order book | 62.6 MB | 32% | 19% | 100% | 19% | 13% | 8.0% | 8.0% | 4.0× smaller |
| trades | 3.17 MB | 23% | 14% | 100% | 13% | 7.6% | 5.5% | 5.5% | 4.2× smaller |
| ticker | 1.32 MB | 9.3% | 5.8% | 100% | 5.7% | 2.2% | 1.6% | 1.6% | 5.7× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 21.5 | 0.17 | 170 | 0.06 | 353 |
| Parquet zstd | 12.5 | 0.30 | 154 | 0.11 | 336 |
| WSVault level 1 | 67.1 | 0.70 | 266 | 1.2 | 203 |
| WSVault level 2 | 12.4 | 1.8 | 176 | 1.2 | 220 |
| WSVault level 3 | 8.36 | 7.3 | 433 | 2.4 | 399 |
| WSVault level 4 | 5.26 | 15.8 | 355 | 1.7 | 291 |
| WSVault level 5 | 5.22 | 31.3 | 349 | 1.7 | 284 |
<!-- /size-table -->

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
