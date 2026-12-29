# CoinDCX

`coindcx` · `I-BTC_INR, BTCINR → BTC-INR · B-BTC_USDT, BTCUSDT → BTC-USDT`

## Channels and source fields

- `new-trade → trade`
- `p / q / m / T`
- `depth-snapshot → orderbook (snapshot)`
- `depth-update → orderbook (delta)`
- `bids / asks / vs / ts`

Decode the data string inside Socket.IO `42`. m=0 means buy and 1 means sell. Books map prices to sizes and vs supplies the sequence. Only messages whose `pr` is `spot` are converted.

## Collecting notes

- The prefix of a pair tells the market. `I-` is CoinDCX's own rupee market; `B-`, `KC-` and `G-` are markets of Binance, KuCoin and Gate.
- The built-in collector takes trades of every active `I-` pair and of `B-BTC_USDT`. Books are taken for `I-BTC_INR` and `B-BTC_USDT` only, 20 levels (`@orderbook@20`). No ticker channel is taken.
- We found no subscription limit in the exchange's documents. On 2026-12-29 all 331 pairs were asked on one connection and none was refused.
- The feed is Socket.IO. Answer the server's `0` with `40`, and send `join` after its `40` arrives. Answer its `2` with `3`.
- The collector reconnects after 90 seconds without data.
- Trades carry no id. `trade_id` is built as `{trade time in µs}_{count at that time}`. Many trades share one time: removing duplicates by time alone lost about 69% of the trades in a sample (2026-12-25).

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary coindcx_spot_20261218T030000Z.jsonl
wsvault read coindcx_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 17% | 8.0% | 100% | 7.9% | 6.6% | 4.6% | 4.0% | 3.6× smaller |
| order book | 34.6 MB | 19% | 9.5% | 100% | 9.3% | 9.3% | 6.0% | 5.4% | 3.1× smaller |
| trades | 32.0 MB | 12% | 5.5% | 100% | 5.5% | 3.9% | 2.3% | 2.3% | 5.0× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 11.1 | 0.10 | 126 | 0.05 | 338 |
| Parquet zstd | 5.38 | 0.17 | 125 | 0.06 | 306 |
| WSVault level 1 | 67.1 | 0.59 | 223 | 0.45 | 172 |
| WSVault level 2 | 5.28 | 1.3 | 140 | 0.56 | 219 |
| WSVault level 3 | 4.44 | 4.3 | 245 | 0.77 | 233 |
| WSVault level 4 | 3.06 | 63.0 | 292 | 0.80 | 220 |
| WSVault level 5 | 2.71 | 187.9 | 339 | 0.73 | 221 |
<!-- /size-table -->
