# Pionex

Exchange name in archives and options: `pionex` · Market: spot · Symbols: `BTC_USDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `TRADE` | trade | `tradeId` / `price` / `size` / `side` / `timestamp` → trade_id / price / base_qty / side / event_ts_us |
| `DEPTH` | orderbook (snapshot, 20 levels) | `bids` / `asks` / `timestamp` → bids / asks / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. At most 450 symbols fit on the nine sockets.
- A socket carries 50 symbols with two channels each. The documents allow 10 connections an address. There is also a limit of topics a connection (`SUBSCRIBED_TOPICS_EXCEED_LIMIT`), but its number is not published.
- The server's `{"op":"PING"}` is answered with `{"op":"PONG","timestamp":milliseconds}`. A socket silent for 75 seconds is opened again.
- Depending on where you connect from, the answer may be 451 (seen from one place, 2026-12-27).
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Trades are never thinned.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 39% | 14% | 100% | 14% | 4.5% | 4.0% | 3.8% | 9.9× smaller |
| order book | 54.1 MB | 40% | 13% | 100% | 13% | 4.8% | 4.1% | 4.1% | 9.8× smaller |
| trades | 13.0 MB | 23% | 12% | 100% | 12% | 3.1% | 2.3% | 2.3% | 10.0× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 26.4 | 0.23 | 123 | 0.07 | 310 |
| Parquet zstd | 9.23 | 0.25 | 125 | 0.07 | 253 |
| WSVault level 1 | 67.1 | 1.1 | 246 | 0.64 | 204 |
| WSVault level 2 | 9.21 | 2.4 | 160 | 0.70 | 227 |
| WSVault level 3 | 2.99 | 5.2 | 335 | 0.98 | 318 |
| WSVault level 4 | 2.68 | 16.6 | 380 | 1.2 | 318 |
| WSVault level 5 | 2.58 | 50.4 | 369 | 0.97 | 316 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary pionex_spot_20261228T030000Z.jsonl
wsvault read pionex_spot_20261228T030000Z.jsonl --limit 5
```
