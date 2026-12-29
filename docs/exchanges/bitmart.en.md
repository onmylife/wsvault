# BitMart

Exchange name in archives and options: `bitmart` · Market: spot · Symbols: `BTC_USDT` → `BTC-USDT`

!!! warning "This exchange has closed"
    BitMart ended trading on 2026-08-26 according to its own notice. Its socket still sent prices that follow the market (seen 2026-12-27 and 28), but they are not trades of customers. Use this page to read files you already have.

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `spot/trade` | trade | `price` / `size` / `side` / `ms_t` → price / base_qty / side / event_ts_us |
| `spot/depth5` | orderbook (snapshot, 5 levels) | `bids` / `asks` / `ms_t` → bids / asks / event_ts_us |
| `spot/ticker` | ticker | `last_price` / `bid_px` / `bid_sz` / `ask_px` / `ask_sz` / `open_24h` / `high_24h` / `low_24h` / `base_volume_24h` / `quote_volume_24h` |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- The host of the symbol list (`api-cloud.bitmart.com`) has no address in public DNS (2026-12-27), so the built-in collector subscribes BTC-USDT only.
- Documented limits: 115 channels a connection, 20 in one request, 20 connections an address, 30 connection requests a minute.
- Messages come compressed. The text `ping` goes out every 15 seconds.

## Known limits

- The feed sends no trade id, so `trade_id` is made as `{event_ts_us}_{place in the message}`.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 13.5 MB | 24% | 13% | 100% | 13% | 4.9% | 4.0% | 3.7% | 5.9× smaller |
| order book | 8.26 MB | 25% | 13% | 100% | 13% | 5.1% | 4.2% | 4.2% | 5.8× smaller |
| trades | 4.34 MB | 21% | 13% | 100% | 11% | 3.2% | 2.3% | 2.3% | 9.1× smaller |

Time and memory for the 13.5 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 3.20 | 0.04 | 79 | 0.01 | 130 |
| Parquet zstd | 1.74 | 0.06 | 77 | 0.02 | 128 |
| WSVault level 1 | 13.5 | 0.25 | 75 | 0.17 | 62 |
| WSVault level 2 | 1.76 | 0.47 | 60 | 0.14 | 50 |
| WSVault level 3 | 0.65 | 1.1 | 96 | 0.17 | 74 |
| WSVault level 4 | 0.54 | 4.0 | 117 | 0.31 | 77 |
| WSVault level 5 | 0.50 | 13.7 | 113 | 0.19 | 65 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary bitmart_spot_20261228T030000Z.jsonl
wsvault read bitmart_spot_20261228T030000Z.jsonl --limit 5
```
