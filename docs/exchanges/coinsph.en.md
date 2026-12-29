# Coins.ph

Exchange name in archives and options: `coinsph` · Market: spot · Symbols: `BTCPHP` → `BTC-PHP`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `@trade` | trade | `t` / `p` / `q` / `m` / `T` → trade_id / price / base_qty / side / event_ts_us |
| `@depth20@100ms` | orderbook (snapshot, 20 levels) | `bids` / `asks` / `lastUpdateId` / `E` → bids / asks / seq_start, seq_end / event_ts_us |

Messages resemble those of [Binance](binance.md) spot. `m` true gives side -1.

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries up to 400 symbols with two channels each. The documented limit is 1,024 streams a connection.
- The symbol list writes the trading status in small letters (`trading`), while the documents show capitals.
- A ping goes out every 25 seconds; a socket silent for 75 seconds is opened again.
- The book comes whole each time. Unless set otherwise every BTC-USDT and BTC-PHP book is kept, and for the other symbols one book a minute. Trades are never thinned.
- Unthinned, all symbols bring about 3 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 35% | 13% | 100% | 13% | 5.6% | 4.7% | 4.6% | 7.5× smaller |
| order book | 63.1 MB | 35% | 12% | 100% | 12% | 5.5% | 4.4% | 4.4% | 7.8× smaller |
| trades | 4.04 MB | 31% | 19% | 100% | 18% | 6.1% | 4.9% | 4.9% | 6.3× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 23.5 | 0.23 | 120 | 0.07 | 311 |
| Parquet zstd | 8.79 | 0.29 | 121 | 0.09 | 246 |
| WSVault level 1 | 67.1 | 0.75 | 216 | 0.58 | 204 |
| WSVault level 2 | 8.51 | 2.2 | 151 | 0.61 | 225 |
| WSVault level 3 | 3.72 | 5.3 | 352 | 0.95 | 329 |
| WSVault level 4 | 3.15 | 20.3 | 443 | 0.83 | 330 |
| WSVault level 5 | 3.11 | 50.7 | 439 | 1.0 | 329 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary coinsph_spot_20261228T030000Z.jsonl
wsvault read coinsph_spot_20261228T030000Z.jsonl --limit 5
```
