# LBank

Exchange name in archives and options: `lbank` · Market: spot · Symbols: `btc_usdt` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trade` | trade | `price` / `volume` / `direction` / `TS` → price / base_qty / side / event_ts_us |
| `rest_trades` | trade | `price` / `amount` / `type` / `date_ms` → price / base_qty / side / event_ts_us |
| `depth` | orderbook (snapshot) | `bids` / `asks` / `count` / `TS` → bids / asks / depth_limit / event_ts_us |
| `tick` | ticker | `latest` / `high` / `low` / `vol` / `turnover` → last_px / high_24h / low_24h / vol_24h_base / turnover_24h_quote |

`rest_trades` is not a channel of the exchange. The built-in collector writes these rows from the new trades of the REST list.

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries 30 symbols, each with `trade`, `depth` (10 levels) and `tick`. Sockets with 100 symbols were cut within two minutes; those with 30 lasted the whole three-minute test (2026-12-27).
- Connections open one a second. Opened half a second apart, some were refused.
- **The sockets alone leave trades out.** The server stops sending every minute or two, sometimes for up to two minutes without closing, even with a single subscription. Of 2,362 BTC trades in one hour, 1,158 came over the socket (2026-12-27).
- So the built-in collector also asks the REST trade list (`/v2/trades.do`), up to eight times a second, and busier symbols more often. The first check found all 12,967 trades (2026-12-28). After a REST refusal it stays away for at least ten minutes.
- A socket that is silent for 20 seconds is opened again.
- The server sends `{"action":"ping","ping":"…"}` and wants `{"action":"pong","pong":"…"}`. Echoing `{"ping":…}` with only the name changed gives a `Missing parameter` error.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Of the tickers one every ten seconds is kept for every symbol, BTC-USDT too. Trades are never thinned.
- The V2 socket used now is due to end in January 2027.

## Known limits

- `side` is filled only for orders with a suffix, such as `buy_market`, `sell_ioc` or `buy_fok`. A plain `buy` or `sell` has no relation to the quote, so it is 0 (unknown).
- The clock text `TS` is China time (UTC+8) without a zone; `read` turns it into UTC. The REST `date_ms` is used as it is.
- A trade told by both the socket and REST is given once. Each file is counted by itself, so a trade can appear again where two files meet.
- `trade_id` is made as `{event_ts_us}_{place among the trades of that time}`. The REST `tid` is a long random value and the collector does not store it.
- Small prices come as `9.579E-4`; `read` gives `0.0009579`.
- When one side of the book is empty its field is left out.

## History

- The REST trade list holds the last 600 trades only, some 12 minutes of BTC. It moves on faster when the price jumps, so a gap cannot be filled later.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 28% | 16% | 100% | 16% | 9.9% | 3.8% | 3.7% | 7.5× smaller |
| order book | 11.6 MB | 34% | 19% | 100% | 18% | 9.8% | 6.0% | 6.0% | 5.8× smaller |
| trades | 43.8 MB | 24% | 15% | 100% | 15% | 9.5% | 3.2% | 3.2% | 7.6× smaller |
| ticker | 9.69 MB | 30% | 14% | 100% | 13% | 11% | 3.4% | 3.4% | 8.8× smaller |
| messages without records | 2.05 MB | 25% | 15% | 100% | 15% | 10% | 4.3% | 4.3% | 5.7× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 18.9 | 0.21 | 144 | 0.08 | 369 |
| Parquet zstd | 11.0 | 0.40 | 125 | 0.10 | 335 |
| WSVault level 1 | 67.1 | 1.0 | 227 | 1.4 | 205 |
| WSVault level 2 | 11.0 | 2.1 | 172 | 1.4 | 220 |
| WSVault level 3 | 6.63 | 10.0 | 476 | 1.7 | 352 |
| WSVault level 4 | 2.52 | 46.9 | 495 | 1.4 | 253 |
| WSVault level 5 | 2.49 | 69.8 | 495 | 1.5 | 240 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary lbank_spot_20261228T030000Z.jsonl
wsvault read lbank_spot_20261228T030000Z.jsonl --limit 5
```
