# DigiFinex

Exchange name in archives and options: `digifinex` · Market: spot · Symbols: `BTC_USDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trades.update` | trade | `id` / `price` / `amount` / `type` / `time` → trade_id / price / base_qty / side / event_ts_us |
| `depth.update` | orderbook (snapshot, update) | `params[0]` / `bids` / `asks` → is_snapshot / bids / asks |
| `ticker.update` | ticker | `last` / `last_qty` / `best_bid` / `best_bid_size` / `best_ask` / `best_ask_size` / `open_24h` / `high_24h` / `low_24h` / `base_volume_24h` / `quote_volume_24h` |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. The list writes `btc_usdt`, subscriptions `BTC_USDT`.
- **The server closes a connection whose requests add up to more than 512 bytes.** The documents do not name this limit: 512 bytes were served, 514 were cut (2026-12-27). So a socket carries 8 symbols with three channels, about 400 bytes. On 2026-12-28 all symbols came over 37 sockets.
- **Every connection is cut on the hour.** More than some ten new ones in ten seconds are refused with 401. Opened one every 1.2 seconds, all are back within about a minute.
- Depending on where you connect from, the answer may be 451 (seen from one place, 2026-12-27).
- Messages come compressed. `server.ping` goes out every 20 seconds.
- The book comes whole once, then only as changes. It cannot be rebuilt if rows are left out, so unless set otherwise only BTC-USDT has its book subscribed. The others give trades and tickers, which hold the best bid and ask. Of the tickers one every ten seconds is kept for every symbol.

## Known limits

- Trades with `params[0]` `true` are past ones sent right after subscribing. They can repeat at every reconnect; their `is_snapshot` is `true`.
- Trade times have whole seconds only.
- Books carry no exchange time, so `event_ts_us` is the receive time.
- In a book update a quantity of 0 means the price is gone.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 37% | 19% | 100% | 18% | 11% | 8.3% | 8.2% | 4.4× smaller |
| order book | 30.3 MB | 45% | 25% | 100% | 25% | 18% | 15% | 15% | 3.0× smaller |
| trades | 14.8 MB | 21% | 13% | 100% | 12% | 5.7% | 2.9% | 2.9% | 7.1× smaller |
| ticker | 21.4 MB | 32% | 10.0% | 100% | 9.1% | 3.5% | 2.6% | 2.6% | 12× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 24.7 | 0.21 | 126 | 0.07 | 314 |
| Parquet zstd | 12.9 | 0.34 | 127 | 0.11 | 280 |
| WSVault level 1 | 67.1 | 1.0 | 277 | 1.3 | 204 |
| WSVault level 2 | 12.4 | 2.3 | 222 | 1.3 | 221 |
| WSVault level 3 | 7.28 | 9.5 | 371 | 1.5 | 295 |
| WSVault level 4 | 5.60 | 39.0 | 353 | 1.4 | 292 |
| WSVault level 5 | 5.52 | 110.8 | 411 | 1.8 | 291 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary digifinex_spot_20261228T030000Z.jsonl
wsvault read digifinex_spot_20261228T030000Z.jsonl --limit 5
```
