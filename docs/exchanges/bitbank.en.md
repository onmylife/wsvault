# bitbank

`bitbank` · `btc_jpy → BTC-JPY`

## Channels and source fields

- `transactions_* → trade`
- `transaction_id / price / amount / side / executed_at`
- `depth_whole_* → orderbook (snapshot, sequenceId)`
- `depth_diff_* → orderbook (delta, b / a / s / t)`
- `ticker_* → ticker`
- `last / buy / sell / open / high / low / vol`
- `candlestick_*` → not converted (raw kept)

Read room_name and message.data from Socket.IO `42`. Buy and sell describe the taker. Zero size deletes a level in a delta.

## Collecting notes

- The built-in collector takes trades of every trading pair. Books (`depth_whole`, `depth_diff`), ticker and candles are taken for `btc_jpy` only.
- We found no subscription limit in the exchange's documents. On 2026-12-29 all 62 pairs were asked on one connection and none was refused.
- The feed is Socket.IO. Answer the server's `0` with `40`, and send `join-room` after its `40` arrives. Answer its `2` with `3`.
- The collector reconnects after 90 seconds without data.
- `depth_whole` is the whole book and `depth_diff` only the changed prices. `sequenceId` and `s` link the two; records carry both as `seq_start` and `seq_end`.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitbank_spot_20261218T030000Z.jsonl
wsvault read bitbank_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 51.4 MB | 24% | 12% | 100% | 11% | 7.7% | 5.6% | 5.6% | 4.3× smaller |
| order book | 42.7 MB | 25% | 12% | 100% | 12% | 8.2% | 6.1% | 6.1% | 4.0× smaller |
| trades | 2.07 MB | 17% | 10.0% | 100% | 9.3% | 8.1% | 5.3% | 5.3% | 3.2× smaller |
| ticker | 6.57 MB | 11% | 5.4% | 100% | 5.5% | 3.6% | 2.0% | 2.0% | 5.6× smaller |

Time and memory for the 51.4 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 12.3 | 0.10 | 109 | 0.04 | 270 |
| Parquet zstd | 5.98 | 0.17 | 107 | 0.06 | 265 |
| WSVault level 1 | 51.4 | 0.72 | 180 | 0.50 | 160 |
| WSVault level 2 | 5.80 | 1.5 | 121 | 0.64 | 176 |
| WSVault level 3 | 3.97 | 6.0 | 382 | 1.1 | 358 |
| WSVault level 4 | 2.89 | 66.5 | 447 | 1.2 | 359 |
| WSVault level 5 | 2.89 | 70.8 | 445 | 1.3 | 326 |
<!-- /size-table -->
