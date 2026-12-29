# Bitunix

Exchange name in archives and options: `bitunix` · Market: perp · Symbols: `BTCUSDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trade` | trade | `p` / `v` / `s` / `t` → price / base_qty / side / event_ts_us |
| `depth_book15` | orderbook (snapshot, 15 levels) | `b` / `a` / `ts` → bids / asks / event_ts_us |
| `ticker` | ticker | `la` / `o` / `h` / `l` / `b` / `q` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| `depth_book15` of coin-margined contracts (`BTCUSD`, ..) | not normalized (raw kept) |  |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries 90 symbols with three channels each, 270 subscriptions. The documented limits are 300 a connection and five messages a second, pings included. A request goes out every 0.5 seconds.
- `{"op":"ping","ping":seconds}` goes out every 20 seconds. A socket silent for 75 seconds is opened again.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Of the tickers one every ten seconds is kept for every symbol, BTC-USDT too. Trades are never thinned.
- Unthinned, all symbols bring about 175 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- The quantity unit of coin-margined contracts (`BTCUSD`, ..) could not be proved. Their trades have a price and a `null` `base_qty`, their tickers no volume, and their books give no record.
- Trade times have whole seconds only. The trades of a message are listed newest first.
- The feed sends no trade id, so `trade_id` is made as `{event_ts_us}_{place in the message}`.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 37% | 15% | 100% | 15% | 5.3% | 4.1% | 4.0% | 9.0× smaller |
| order book | 35.6 MB | 35% | 14% | 100% | 13% | 5.1% | 4.0% | 4.0% | 8.8× smaller |
| trades | 13.1 MB | 22% | 13% | 100% | 13% | 5.2% | 3.2% | 3.2% | 6.9× smaller |
| ticker | 6.50 MB | 40% | 20% | 100% | 19% | 7.2% | 5.1% | 5.1% | 7.8× smaller |
| messages without records | 11.9 MB | 27% | 12% | 100% | 12% | 5.0% | 4.2% | 4.2% | 6.4× smaller |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 25.1 | 0.20 | 127 | 0.08 | 366 |
| Parquet zstd | 10.3 | 0.31 | 126 | 0.09 | 326 |
| WSVault level 1 | 67.1 | 0.94 | 267 | 0.66 | 204 |
| WSVault level 2 | 10.00 | 2.2 | 171 | 0.84 | 220 |
| WSVault level 3 | 3.55 | 6.2 | 337 | 1.0 | 278 |
| WSVault level 4 | 2.78 | 16.8 | 346 | 0.92 | 301 |
| WSVault level 5 | 2.65 | 64.3 | 351 | 1.0 | 313 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary bitunix_perp_20261228T030000Z.jsonl
wsvault read bitunix_perp_20261228T030000Z.jsonl --limit 5
```
