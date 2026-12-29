# Poloniex

Exchange name in archives and options: `poloniex` · Market: spot · Symbols: `BTC_USDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trades` | trade | `id` / `price` / `quantity` / `takerSide` / `createTime` → trade_id / price / base_qty / side / event_ts_us |
| `book` | orderbook (snapshot, 5 levels) | `bids` / `asks` / `id` / `createTime` → bids / asks / seq_start, seq_end / event_ts_us |
| `ticker` | ticker | `close` / `open` / `high` / `low` / `quantity` / `amount` / `ts` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries up to 200 symbols with three channels each; a request names one channel and 100 symbols. The documented limits are 2,000 connections an address and 500 requests a second a connection. No limit of symbols is named.
- `{"event":"ping"}` goes out every 20 seconds. A socket silent for 75 seconds is opened again.
- `book` sends five levels whole each time. The channel of changes is `book_lv2`, which the built-in collector does not use.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Of the tickers one every ten seconds is kept for every symbol, BTC-USDT too. Trades are never thinned.
- Unthinned, all symbols bring about 45 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- The `ts` of a trade is the time it was sent and differs between connections for the same trade. Compare files by `id` or `createTime`; `event_ts_us` is `createTime`.
- `book_lv2` is not normalized and counts as `rows_unknown` (raw kept).

## History

- Daily candles are served over REST (`/markets/{symbol}/candles`). The built-in list of sources asks for those of LTC, XRP, DOGE, DASH, XMR, XLM, ETH, ETC and ZEC in BTC, up to 500 a request. The earliest day is not confirmed.
- The documented limits are 200 requests a second for one symbol and 30 for all symbols. None is named for candles, so one request a second is sent.
- No way to download past trades or books is confirmed.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 26% | 12% | 100% | 11% | 4.0% | 2.9% | 2.8% | 9.1× smaller |
| order book | 28.5 MB | 25% | 12% | 100% | 12% | 4.1% | 3.5% | 3.5% | 7.3× smaller |
| trades | 15.7 MB | 24% | 13% | 100% | 13% | 5.2% | 2.4% | 2.4% | 9.8× smaller |
| ticker | 22.9 MB | 22% | 6.6% | 100% | 5.3% | 1.7% | 1.1% | 1.1% | 21× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 17.6 | 0.19 | 139 | 0.06 | 332 |
| Parquet zstd | 8.36 | 0.24 | 141 | 0.08 | 312 |
| WSVault level 1 | 67.1 | 0.78 | 270 | 0.53 | 204 |
| WSVault level 2 | 7.43 | 1.5 | 176 | 0.61 | 226 |
| WSVault level 3 | 2.68 | 5.0 | 325 | 0.88 | 278 |
| WSVault level 4 | 1.93 | 19.2 | 319 | 1.0 | 259 |
| WSVault level 5 | 1.91 | 75.0 | 339 | 0.88 | 261 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary poloniex_spot_20261228T030000Z.jsonl
wsvault read poloniex_spot_20261228T030000Z.jsonl --limit 5
```
