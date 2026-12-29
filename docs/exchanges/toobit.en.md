# Toobit

Exchange name in archives and options: `toobit` · Market: spot · Symbols: `BTCUSDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trade` | trade | `v` / `p` / `q` / `t` → trade_id / price / base_qty / event_ts_us |
| `depth` | orderbook (snapshot) | `b` / `a` / `t` → bids / asks / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. Spot only: the perpetuals of the same list (`BTC-SWAP-USDT`) are not taken.
- A socket carries 150 symbols with two channels each; a request names one symbol, and one goes out every 0.1 seconds. The documents name no limit; the numbers are the built-in collector's own choice.
- `{"ping":milliseconds}` goes out every 20 seconds. A socket silent for 75 seconds is opened again.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Trades are never thinned.
- Unthinned, all symbols bring about 51 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- `side` is always 0 (unknown). The documents contradict each other: `m` is "true = buy" in one place and "buyer is maker" in another. Over 580,000 trades `m` had no relation to the price either (checked 2026-12-28).
- Trades of the first message, with `f` `true`, are from before the subscription. They can repeat at every reconnect; their `is_snapshot` is `true`.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 48% | 10.0% | 100% | 9.4% | 2.7% | 2.1% | 2.0% | 23× smaller |
| order book | 63.4 MB | 49% | 9.2% | 100% | 8.9% | 2.6% | 1.9% | 1.9% | 25× smaller |
| trades | 3.75 MB | 23% | 13% | 100% | 13% | 4.7% | 3.8% | 3.8% | 6.0× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 32.3 | 0.38 | 131 | 0.10 | 317 |
| Parquet zstd | 6.70 | 0.21 | 130 | 0.08 | 336 |
| WSVault level 1 | 67.1 | 2.8 | 268 | 0.64 | 204 |
| WSVault level 2 | 6.30 | 4.6 | 165 | 0.77 | 224 |
| WSVault level 3 | 1.83 | 7.6 | 333 | 0.83 | 320 |
| WSVault level 4 | 1.44 | 17.2 | 440 | 0.83 | 357 |
| WSVault level 5 | 1.35 | 88.4 | 429 | 0.81 | 344 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary toobit_spot_20261228T030000Z.jsonl
wsvault read toobit_spot_20261228T030000Z.jsonl --limit 5
```
