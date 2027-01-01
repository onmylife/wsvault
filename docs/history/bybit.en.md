# Bybit · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Bybit exchange page](../exchanges/bybit.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| perpetual futures | order book | one file a day | `quote-saver.bycsi.com` |
| perpetual futures | trades | one file a day | `public.bybit.com` |
| spot | order book | one file a day | `quote-saver.bycsi.com` |
| spot | trades | one file a day | `public.bybit.com` |
| spot | candles `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api.bybit.com` |
| perpetual futures | candles `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api.bybit.com` |

## How to download

```sh
wsvault get bybit 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue bybit --market spot --kind candle_1h --symbol BTCUSDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue bybit --market perp --kind candle_1h --symbol BTCUSDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue bybit --market spot --kind trade --symbol DOTUSDT --start 2026-12-20 --end 2026-12-20
wsvault catalog backfill --venue bybit --market perp --kind trade --symbol DOTUSDT --start 2026-12-20 --end 2026-12-20
wsvault catalog backfill --venue bybit --market spot --kind orderbook --symbol DOTUSDT --start 2026-12-20 --end 2026-12-20
wsvault catalog backfill --venue bybit --market perp --kind orderbook --symbol DOTUSDT --start 2026-12-20 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month (spot and linear), 200 in one answer. The documented limit is 600 requests per 5 s.
- Trades come from `public.bybit.com`, one file a day (spot and perps).
- Order books also come one file a day, with 200 levels; for perps the 500-level file is used where the 200-level one is missing.
- The funding history gives 200 entries in one answer.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 489 | 42.8 MB | 8.4 MB | 19.7% |
| perpetual futures | `1d` | 932 | 46.8 MB | 9.9 MB | 21.1% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,320 | 371.2 KB | 49.0 KB | 13.2% |
| spot | BTC `1h` | 1,392 | 125.7 KB | 23.5 KB | 18.7% |
| spot | BTC `1d` | 362 | 33.7 KB | 8.5 KB | 25.3% |
| perpetual futures | BTC `1m` | 4,320 | 349.2 KB | 37.7 KB | 10.8% |
| perpetual futures | BTC `1h` | 1,392 | 117.7 KB | 19.4 KB | 16.5% |
| perpetual futures | BTC `1d` | 362 | 31.4 KB | 7.4 KB | 23.6% |
| spot | DOT trades, 2026-12-20 | 14,064 | 553.1 KB | 51.2 KB | 9.3% |
| perpetual futures | DOT trades, 2026-12-20 | 80,583 | 10.1 MB | 2.0 MB | 19.4% |
| spot | DOT order book, 2026-12-20 | — | 51.6 MB | 3.2 MB | 6.2% |
| perpetual futures | DOT order book, 2026-12-20 | — | 116.4 MB | 7.4 MB | 6.4% |
