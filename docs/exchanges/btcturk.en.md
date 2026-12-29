# BtcTurk

`btcturk` · `spot` · BTCTRY → BTC-TRY · BTCUSDT → BTC-USDT

| Channel | Record | Source fields |
|---|---|---|
| `421 / 422` | `trade` | I → trade_id, P → price, A → base_qty, D → event_ts_us, S → side |
| `402` | `ticker` | LA, B/BA, A/AA, O/H/L, V |
| `431` | `orderbook` | BO/AO → bids/asks, P/A → price/qty_base |

The numeric code must match the object type. 421 carries historical trades and 422 live trades. S=0 means buy and 1 means sell. 431 is a price-level snapshot in BTC. Ticker D describes a price change. Tickers and books use receive time. Codes 100 and 991 are controls.

## Collecting notes

- The built-in collector takes trades of every trading pair. Books and tickers are taken for `BTCTRY` and `BTCUSDT` only.
- We could not confirm a subscription limit. The collector puts trades of up to 200 pairs on one connection; 393 pairs were taken this way on 2026-12-29. Requests go out 0.05 seconds apart for trades and books, 0.15 for tickers.
- The collector reconnects after 60 seconds without data. Connections of rarely traded pairs may stay quiet for up to 30 minutes while the exchange answers pings.
- Every `431` message is the whole book. The book number `CS` is not carried into records; use `read --raw` if you need it.
- `421` is a list of past trades. After subscribing again, trades you already have may come once more; records mark them `is_snapshot`.

[Canonical schema](../spec/canonical.md) · Use `read --raw` to inspect skipped rows.

```sh
wsvault read --summary btcturk_spot_20261218T030000Z.jsonl
wsvault read btcturk_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 14% | 2.1% | 100% | 2.0% | 0.87% | 0.71% | 0.68% | 20× smaller |
| order book | 62.4 MB | 13% | 1.5% | 100% | 1.4% | 0.60% | 0.49% | 0.49% | 26× smaller |
| ticker | 3.96 MB | 12% | 6.0% | 100% | 6.1% | 2.6% | 1.3% | 1.3% | 9.2× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 9.33 | 0.07 | 125 | 0.04 | 346 |
| Parquet zstd | 1.38 | 0.08 | 123 | 0.03 | 296 |
| WSVault level 1 | 67.1 | 0.86 | 267 | 1.6 | 204 |
| WSVault level 2 | 1.33 | 1.5 | 172 | 1.7 | 219 |
| WSVault level 3 | 0.58 | 11.0 | 390 | 1.9 | 322 |
| WSVault level 4 | 0.48 | 16.0 | 402 | 2.0 | 323 |
| WSVault level 5 | 0.46 | 39.6 | 383 | 1.6 | 320 |
<!-- /size-table -->
