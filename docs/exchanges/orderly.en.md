# Orderly

Exchange name in archives and options: `orderly` · Market: perp · Symbols: `PERP_BTC_USDC` → `BTC-USDC`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `{symbol}@trade` | trade | `price` / `size` / `side` / `ts` → price / base_qty / side / event_ts_us |
| `{symbol}@orderbook` | orderbook (snapshot) | `bids` / `asks` / `ts` → bids / asks / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries 45 symbols with two channels each, 90 topics. At about the 100th topic the server answered `your subscribed topics have reached limit` (2026-12-27); the documents name no such limit.
- A request names one topic, and one goes out every 0.1 seconds.
- The server's `{"event":"ping"}` must be answered with `{"event":"pong","ts":milliseconds}`. A socket silent for 75 seconds is opened again.
- `orderbook` sends the best 100 levels whole every second.
- The book comes whole each time. Unless set otherwise every BTC-USDC book is kept, and for the other symbols one book a minute. Trades are never thinned.
- Unthinned, all symbols bring about 4 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- A trade has no time of its own; `event_ts_us` is the time of the message.
- The feed sends no trade id, so `trade_id` is made as `{event_ts_us}_{place in the message}`.
- Markets opened by other operators carry one more word (`PERP_BTC_USDC_mythos` → `BTC-USDC-MYTHOS`).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 34% | 3.9% | 100% | 3.6% | 3.6% | 0.80% | 0.80% | 43× smaller |
| order book | 67.1 MB | 34% | 3.9% | 100% | 3.6% | 3.6% | 0.80% | 0.80% | 43× smaller |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 23.0 | 0.27 | 157 | 0.07 | 316 |
| Parquet zstd | 2.62 | 0.12 | 153 | 0.04 | 249 |
| WSVault level 1 | 67.1 | 0.91 | 222 | 0.48 | 201 |
| WSVault level 2 | 2.44 | 2.7 | 146 | 0.53 | 218 |
| WSVault level 3 | 2.44 | 3.5 | 272 | 0.55 | 218 |
| WSVault level 4 | 0.54 | 18.4 | 538 | 0.83 | 437 |
| WSVault level 5 | 0.54 | 19.3 | 535 | 0.91 | 437 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary orderly_perp_20261228T030000Z.jsonl
wsvault read orderly_perp_20261228T030000Z.jsonl --limit 5
```
