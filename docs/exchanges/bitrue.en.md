# Bitrue

Exchange name in archives and options: `bitrue` · Market: spot · Symbols: `btcusdt` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `market_{symbol}_trade_ticker` | trade | `id` / `price` / `vol` / `ts` → trade_id / price / base_qty / event_ts_us |
| `market_{symbol}_depth_step0` | orderbook (snapshot) | `buys` / `asks` / `ts` → bids / asks / event_ts_us |
| `market_{symbol}_ticker`, and tickers mixed into the trade channel | ticker | `close` / `open` / `high` / `low` / `vol` / `amount` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries 150 symbols with two channels each (`depth_step0`, `trade_ticker`); a request goes out every 0.1 seconds. The documents name no limit for this address; these numbers are the built-in collector's own choice.
- Messages come compressed. The server's `{"ping":…}` is answered with `{"pong":…}`.
- A message holds at most 50 trades, and each connection gets different ones: of 5,355 trades one was missing on the other connection (2026-12-27).
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Trades are never thinned.
- Unthinned, all symbols bring about 333 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day). Nearly all of it is order books.

## Known limits

- `side` is always 0 (unknown). On BTC-USDT nearly all `BUY` trades lie at the bid and `SELL` trades at the ask, the reverse of a taker side; on other symbols the word has no relation to the quote. The documents do not say whose side it is.
- A level is `[price, quantity, running quantity, amount, average price, running amount]`. The last four follow from the first two, so records hold price and quantity only.
- The `amount` of a trade is rounded to three decimals and is not used.
- There are many quote currencies; `XRP`, `BTR`, `XDC`, `ADA` and `SOL` are quotes too (`solxdc` → `SOL-XDC`).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 57% | 32% | 100% | 31% | 28% | 3.1% | 3.0% | 19× smaller |
| order book | 48.1 MB | 68% | 37% | 100% | 37% | 37% | 2.9% | 2.9% | 23× smaller |
| trades | 18.9 MB | 26% | 14% | 100% | 13% | 7.2% | 3.2% | 3.2% | 8.2× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 38.2 | 0.34 | 126 | 0.11 | 344 |
| Parquet zstd | 21.5 | 0.61 | 125 | 0.14 | 323 |
| WSVault level 1 | 67.1 | 1.1 | 237 | 1.0 | 202 |
| WSVault level 2 | 21.1 | 2.1 | 187 | 1.5 | 224 |
| WSVault level 3 | 19.1 | 8.3 | 447 | 1.4 | 357 |
| WSVault level 4 | 2.06 | 18.0 | 431 | 1.8 | 360 |
| WSVault level 5 | 2.02 | 39.3 | 434 | 1.6 | 359 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary bitrue_spot_20261228T030000Z.jsonl
wsvault read bitrue_spot_20261228T030000Z.jsonl --limit 5
```
