# bitFlyer

`bitflyer` · `BTC_JPY, FX_BTC_JPY → BTC-JPY`

## Channels and source fields

- `lightning_executions_* → trade`
- `id / price / size / side / exec_date`
- `lightning_board_snapshot_* → orderbook (snapshot)`
- `lightning_board_* → orderbook (delta)`
- `lightning_ticker_* → ticker`
- `ltp / best_bid / best_ask / volume_by_product`

Read JSON-RPC `params.message`. The `FX_` product uses the `perp` bucket for leveraged markets. Executions retain array order and BUY/SELL denote the taker. Books use receive time.

## Collecting notes

- The built-in collector takes trades of every listed product. Books and tickers are taken for `BTC_JPY` and `FX_BTC_JPY` only.
- We found no subscription limit in the exchange's documents. On 2026-12-29 all nine products were asked on one connection and none was refused. Requests go out 0.15 seconds apart.
- The collector reconnects after 60 seconds without data.
- `board_snapshot` is the whole book; in a sample of 2026-12-25 it came about every 0.3 seconds with 300 levels. `board` holds only the changed prices, and size 0 deletes a level.
- Book messages carry no exchange time and no sequence number. A lost change cannot be found by number, so start again from the next snapshot.
- `BTC_JPY` and `FX_BTC_JPY` both have the `symbol` `BTC-JPY`. Use `market_type` or `raw_symbol` to tell them apart.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitflyer_spot_20261218T030000Z.jsonl
wsvault read bitflyer_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 24% | 6.8% | 100% | 6.6% | 3.6% | 2.7% | 2.6% | 8.9× smaller |
| order book | 56.9 MB | 24% | 6.1% | 100% | 5.9% | 3.0% | 2.4% | 2.4% | 9.8× smaller |
| trades | 1.71 MB | 17% | 10% | 100% | 9.9% | 7.2% | 4.5% | 4.5% | 3.8× smaller |
| ticker | 8.49 MB | 18% | 9.4% | 100% | 9.5% | 6.7% | 3.9% | 3.9% | 4.6× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 16.1 | 0.17 | 123 | 0.05 | 328 |
| Parquet zstd | 4.58 | 0.18 | 124 | 0.08 | 334 |
| WSVault level 1 | 67.1 | 0.94 | 270 | 1.5 | 205 |
| WSVault level 2 | 4.43 | 1.6 | 176 | 1.5 | 223 |
| WSVault level 3 | 2.44 | 8.1 | 354 | 1.8 | 307 |
| WSVault level 4 | 1.80 | 15.3 | 355 | 1.7 | 248 |
| WSVault level 5 | 1.77 | 66.2 | 353 | 1.5 | 248 |
<!-- /size-table -->
