# GMO Coin

`gmocoin` · `BTC, BTC_JPY → BTC-JPY` · `SOL, SOL_JPY → SOL-JPY`

## Channels and source fields

- `trades → trade`
- `price / size / side / timestamp`
- `orderbooks → orderbook (snapshot)`
- `ticker → ticker`
- `last / bid / ask / high / low / volume`

A bare coin name such as `BTC` is spot. A name with `_JPY`, such as `BTC_JPY`, is a leveraged product and uses the market bucket `perp`. For consecutive trades per product with identical timestamp, price and size and opposite sides, keep the first leg once. A missing leg at a file boundary cannot be identified.

## Collecting notes

- The built-in collector takes trades of every trading symbol. Books and tickers are taken for `BTC` and `BTC_JPY` only. There were 33 symbols on 2026-12-29.
- The exchange's documents allow one subscribe request a second per IP address. The collector sends them 1.6 seconds apart on one connection, so it takes about a minute after connecting until every symbol is in.
- The collector reconnects after 75 seconds without data.
- Every `orderbooks` message is the whole book.
- Trades carry no id. `trade_id` is built as `{trade time in µs}_{count at that time}`. It is not the exchange's number, so do not use it to match trades of two separately collected files.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary gmocoin_spot_20261218T030000Z.jsonl
wsvault read gmocoin_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 13% | 6.5% | 100% | 6.4% | 2.9% | 2.3% | 2.3% | 5.8× smaller |
| order book | 63.6 MB | 13% | 6.3% | 100% | 6.1% | 2.8% | 2.2% | 2.2% | 6.0× smaller |
| trades | 1.45 MB | 20% | 13% | 100% | 11% | 5.9% | 3.9% | 3.9% | 5.0× smaller |
| messages without records | 1.36 MB | 20% | 12% | 100% | 11% | 5.9% | 3.9% | 3.9% | 5.0× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 8.90 | 0.11 | 125 | 0.04 | 248 |
| Parquet zstd | 4.33 | 0.16 | 123 | 0.06 | 242 |
| WSVault level 1 | 67.1 | 0.75 | 219 | 0.75 | 204 |
| WSVault level 2 | 4.30 | 1.5 | 153 | 0.80 | 222 |
| WSVault level 3 | 1.92 | 5.2 | 341 | 1.1 | 316 |
| WSVault level 4 | 1.55 | 11.7 | 330 | 0.97 | 315 |
| WSVault level 5 | 1.52 | 41.7 | 338 | 0.94 | 306 |
<!-- /size-table -->
