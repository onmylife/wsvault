# OKX · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the OKX exchange page](../exchanges/okx.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | order book | one file a day | `static.okx.com` |
| perpetual futures | order book | one file a day | `static.okx.com` |
| spot | candles `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `www.okx.com` |
| perpetual futures | candles `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `www.okx.com` |

## How to download

```sh
wsvault get okx 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue okx --market spot --kind candle_1h --symbol BTC-USDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue okx --market perp --kind candle_1h --symbol BTC-USDT-SWAP --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue okx --market spot --kind orderbook --symbol DOT-USDT --start 2026-12-20 --end 2026-12-20
wsvault catalog backfill --venue okx --market perp --kind orderbook --symbol DOT-USDT-SWAP --start 2026-12-20 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month (spot and perps). One answer gives 100. Days, weeks and months are taken by UTC date.
- The answer does not name the symbol.
- Order books come as one file a day (400 levels, tar.gz) for spot and perps. From the file of 2026-08-05 on the format is a CSV with many columns.
- Funding rates reach back only about 3 months. The documented limit is 10 requests per 2 s.
- The BTC long/short ratio covers the latest 180 days.
- Past lending rates (`finance/savings/lending-rate-history`) have one row an hour, up to 100 an answer. `before` and `after` leave out the moment you name: give one millisecond earlier, or the row at each window's edge is lost. The documented limit is 6 requests a second.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 1,260 | 77.1 MB | 14.4 MB | 18.7% |
| perpetual futures | `1d` | 573 | 36.4 MB | 6.9 MB | 18.9% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,400 | 487.1 KB | 57.0 KB | 11.7% |
| spot | BTC `1h` | 1,400 | 164.3 KB | 25.5 KB | 15.5% |
| spot | BTC `1d` | 400 | 48.1 KB | 9.6 KB | 20.0% |
| perpetual futures | BTC `1m` | 4,400 | 425.3 KB | 44.0 KB | 10.3% |
| perpetual futures | BTC `1h` | 1,400 | 143.3 KB | 21.3 KB | 14.8% |
| perpetual futures | BTC `1d` | 400 | 42.3 KB | 8.5 KB | 20.2% |
| spot | DOT order book, 2026-12-20 | — | 1.40 GB | 19.5 MB | 1.4% |
| perpetual futures | DOT order book, 2026-12-20 | — | 2.15 GB | 25.3 MB | 1.2% |
