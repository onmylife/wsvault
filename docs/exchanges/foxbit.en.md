# Foxbit

`foxbit` · `spot` · btcbrl → BTC-BRL · ethbrl → ETH-BRL

| Channel | Record | Source fields |
|---|---|---|
| `SubscribeTrades / TradeDataUpdateEvent` | `trade` | [0] trade_id, [2] base_qty, [3] price, [6] event_ts_us, [8] side |
| `SubscribeLevel1 / Level1UpdateEvent` | `ticker` | LastTradedPx, LastTradedQty, BestBid, BestOffer, Rolling24HrVolume |
| `SubscribeLevel2 / Level2UpdateEvent` | `orderbook` | [0] seq, [2] event_ts_us, [3] action, [6] price, [8] qty_base, [9] side |

The channel is n and o contains JSON text. Messages name an instrument only by its number (InstrumentId). Names come from the exchange's public list of 2026-12-29; a number not in the list stays a number. Indices start at zero. Trade [8] is 0 for buy and 1 for sell. Book [9] is 0 for bid and 1 for ask. Subscription rows form snapshots. Deltas retain event order and deletions require action=2 with zero size. Session highs and lows do not populate rolling fields.

## Collecting notes

- The built-in collector takes trades of every running instrument. Ticker and book (20 levels) are taken for bitcoin (number 1) only.
- Subscriptions name an instrument by its number. The `GetInstruments` list holds numbers and names together. The raw files alone do not tell the names, so keep that list as well.
- We found no subscription limit in the exchange's documents. On 2026-12-29 all 133 instruments were asked on one connection and none was refused. Requests go out 0.25 seconds apart.
- The collector reconnects after 90 seconds without data.
- A trade subscription first brings up to 50 past trades of the instrument. The same trades may come again after a reconnect; records mark them `is_snapshot`.
- The whole book comes once on subscribing, then only the changed prices. In the whole book, [0] is the place in the list and not a sequence number, so `seq_start` and `seq_end` are `null`.

[Canonical schema](../spec/canonical.md) · Use `read --raw` to inspect skipped rows.

```sh
wsvault read --summary foxbit_spot_20261218T030000Z.jsonl
wsvault read foxbit_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 22% | 13% | 100% | 14% | 14% | 7.5% | 7.4% | 2.9× smaller |
| order book | 56.2 MB | 23% | 15% | 100% | 16% | 16% | 6.0% | 5.9% | 3.8× smaller |
| ticker | 9.90 MB | 11% | 4.5% | 100% | 4.4% | 4.4% | 2.2% | 2.2% | 4.9× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 14.5 | 0.21 | 155 | 0.08 | 298 |
| Parquet zstd | 8.88 | 0.41 | 156 | 0.11 | 293 |
| WSVault level 1 | 67.1 | 0.86 | 150 | 1.1 | 172 |
| WSVault level 2 | 9.61 | 1.8 | 121 | 1.2 | 254 |
| WSVault level 3 | 9.61 | 4.8 | 307 | 1.2 | 254 |
| WSVault level 4 | 5.01 | 81.1 | 315 | 1.6 | 231 |
| WSVault level 5 | 4.94 | 189.1 | 393 | 1.4 | 231 |
<!-- /size-table -->
