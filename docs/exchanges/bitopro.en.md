# BitoPro

`bitopro` · `BTC_TWD → BTC-TWD, BTC_USDT → BTC-USDT`

## Channels and source fields

- `ORDER_BOOK → orderbook (snapshot)`
- `pair / limit / timestamp / bids / asks`
- `price / amount → price / qty_base`
- `TRADE → trade`
- `data[]: timestamp / price / amount / isBuyer`
- `TICKER → ticker`
- `lastPrice / volume24hr / timestamp`

`limit` tells the number of book levels. Use individual amount values because cumulative total can differ by rounding. `isBuyer` true means buy and false means sell. The ticker's high and low fields repeat the last price, so they are left `null`.

## Collecting notes

- There is no subscribe message. The address names the pairs.
- **Put one kind in one address.** With books, trades and tickers in the same address only the books come, without an error (seen 2026-12-29). The built-in collector opens `order-books`, `trades` and `tickers` separately. Files it collected before that date hold no trades and no tickers.
- The built-in collector takes trades and tickers of every pair that is not under maintenance. Books are taken for `btc_twd` and `btc_usdt` only, 20 levels.
- On 2026-12-29 all 35 pairs were asked in one address and none was refused.
- The collector reconnects after 75 seconds without data. Trade and ticker connections may stay quiet for up to 30 minutes while the exchange answers pings.
- Every book message is the whole book.

## Reading notes

- A `TRADE` message is not one new trade but **the whole list of recent trades**, newest first. Counting the raw entries counts the same trade many times. `read` gives each trade once.
- Older trades in the first list of a file are marked `is_snapshot`.
- Trades carry no id and only whole seconds. `trade_id` is built as `{second}_{count in that second}`.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitopro_spot_20261218T030000Z.jsonl
wsvault read bitopro_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 16% | 5.2% | 100% | 4.9% | 2.1% | 1.5% | 1.4% | 11× smaller |
| order book | 58.0 MB | 15% | 5.0% | 100% | 4.8% | 1.8% | 1.3% | 1.3% | 12× smaller |
| trades | 7.33 MB | 14% | 1.7% | 100% | 1.7% | 1.7% | 0.78% | 0.78% | 18× smaller |
| ticker | 1.67 MB | 28% | 13% | 100% | 13% | 11% | 6.9% | 6.9% | 4.1× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 11.1 | 0.10 | 120 | 0.04 | 377 |
| Parquet zstd | 3.51 | 0.09 | 117 | 0.05 | 374 |
| WSVault level 1 | 67.1 | 0.78 | 278 | 1.2 | 204 |
| WSVault level 2 | 3.30 | 1.3 | 208 | 1.4 | 223 |
| WSVault level 3 | 1.40 | 7.4 | 393 | 1.4 | 344 |
| WSVault level 4 | 1.00 | 18.4 | 374 | 1.9 | 360 |
| WSVault level 5 | 0.97 | 61.7 | 404 | 1.6 | 360 |
<!-- /size-table -->
