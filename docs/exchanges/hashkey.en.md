# HashKey Global

Exchange name in archives and options: `hashkey` · Market: spot · Symbols: `BTCUSDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trade` | trade | `v` / `p` / `q` / `m` / `t` → trade_id / price / base_qty / side / event_ts_us |
| `depth` | orderbook (snapshot) | `b` / `a` / `t` → bids / asks / event_ts_us |

`m` true means that the buyer was the maker and gives side -1; this was checked against the quotes.

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. Spot only: the perpetuals of the same list (`BTCUSDT-PERPETUAL`) are not taken.
- A socket carries up to 150 symbols with two channels each, one symbol a request. The documents name no limit; the number is the built-in collector's own choice.
- `{"ping":milliseconds}` goes out every 20 seconds. A socket silent for 75 seconds is opened again.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Trades are never thinned.
- Unthinned, all symbols bring about 3 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- Trades of the first message, with `f` `true`, are from before the subscription. They can repeat at every reconnect; their `is_snapshot` is `true`.
- The quotes `FDUSD`, `USDT`, `USDC`, `HKD` and `USD` are recognised (`BTCHKD` → `BTC-HKD`).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 25% | 4.2% | 100% | 3.9% | 1.7% | 1.2% | 1.2% | 21× smaller |
| order book | 66.9 MB | 25% | 4.2% | 100% | 3.9% | 1.6% | 1.2% | 1.2% | 21× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 16.6 | 0.12 | 125 | 0.05 | 274 |
| Parquet zstd | 2.81 | 0.10 | 120 | 0.03 | 296 |
| WSVault level 1 | 67.1 | 0.55 | 257 | 0.44 | 204 |
| WSVault level 2 | 2.63 | 1.4 | 159 | 0.38 | 223 |
| WSVault level 3 | 1.11 | 2.4 | 199 | 0.50 | 180 |
| WSVault level 4 | 0.78 | 59.7 | 424 | 0.92 | 343 |
| WSVault level 5 | 0.78 | 66.9 | 412 | 0.78 | 343 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary hashkey_spot_20261228T030000Z.jsonl
wsvault read hashkey_spot_20261228T030000Z.jsonl --limit 5
```
