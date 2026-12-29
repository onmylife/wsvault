# BTC Markets

`btcmarkets` · `BTC-AUD → BTC-AUD`

## Channels and source fields

- `trade → trade`
- `tradeId / price / volume / side / timestamp`
- `orderbookUpdate → orderbook`
- `snapshot / snapshotId / checksum`
- `tick → ticker`
- `lastPrice / bestBid / bestAsk / high24h / low24h / volume24h / volumeQte24h`

Bid means buy and Ask means sell. Only snapshot=true starts a snapshot. Other updates report price-level changes. Skip heartbeat.

## Collecting notes

- The built-in collector takes trades of every online market. Books are taken for `BTC-AUD`, `ETH-AUD`, `SOL-AUD` and `XRP-AUD`, the ticker for `BTC-AUD` only.
- We found no stated subscription limit. The collector puts up to 60 markets on one connection; 49 markets were taken this way on 2026-12-29.
- The first request is `subscribe`; `addSubscription` adds channels to the same connection. The `heartbeat` channel is subscribed as well.
- The collector reconnects after 45 seconds without data. Connections of rarely traded markets may stay quiet for up to 30 minutes while the exchange answers pings.
- The whole book comes once, then only the changed prices. A book with rows thinned out cannot be rebuilt.
- `checksum` is the CRC32 of the top 10 levels. In stretches that begin with a snapshot every computed value matched, so it can tell whether a change was lost.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary btcmarkets_spot_20261218T030000Z.jsonl
wsvault read btcmarkets_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 17% | 9.9% | 100% | 10% | 5.6% | 3.5% | 3.5% | 5.0× smaller |
| order book | 62.5 MB | 17% | 10% | 100% | 11% | 5.6% | 3.6% | 3.6% | 4.8× smaller |
| ticker | 4.37 MB | 12% | 6.1% | 100% | 5.9% | 2.9% | 1.7% | 1.7% | 7.4× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 11.7 | 0.14 | 163 | 0.05 | 332 |
| Parquet zstd | 6.64 | 0.22 | 164 | 0.08 | 290 |
| WSVault level 1 | 67.1 | 0.77 | 222 | 0.98 | 204 |
| WSVault level 2 | 6.91 | 1.2 | 169 | 1.1 | 225 |
| WSVault level 3 | 3.77 | 7.5 | 403 | 1.6 | 326 |
| WSVault level 4 | 2.34 | 84.6 | 455 | 1.1 | 209 |
| WSVault level 5 | 2.34 | 87.4 | 466 | 1.1 | 209 |
<!-- /size-table -->
