# Binance · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Binance exchange page](../exchanges/binance.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | trades | one file a day | `data.binance.vision` |
| perpetual futures | trades | one file a day | `data.binance.vision` |
| spot | candles `1m`, `5m`, `15m`, `1h`, `4h`, `1d`, `1w`, `1M` | one file a month | `data.binance.vision` |
| perpetual futures | candles `1m`, `5m`, `15m`, `1h`, `4h`, `1d`, `1w`, `1M` | one file a month | `data.binance.vision` |

Downloads are marked with non-commercial terms (`binance-nc`).

## How to download

```sh
wsvault get binance 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue binance --market spot --kind candle_1h --symbol BTCUSDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue binance --market perp --kind candle_1h --symbol BTCUSDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue binance --market spot --kind trade --symbol DOTUSDT --start 2026-12-20 --end 2026-12-20
wsvault catalog backfill --venue binance --market perp --kind trade --symbol DOTUSDT --start 2026-12-20 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- The public archive `data.binance.vision` holds files. Trades of spot and USDⓈ-M come one file a day, candles (1, 5 and 15 minutes, 1 and 4 hours, day, week, month) one file a month. Where a monthly file is missing, daily files are used.
- The oldest candles are from 2017. Months before a listing answer 404, so read the file listing first.
- Delisted symbols stay in the archive (`XMRUSDT`, `SRMUSDT`, `MCOBTC`).
- Some monthly files are 0 bytes long.
- Listings read too fast answer 503 `Slow Down`. wsvault waits 15 s and doubles the wait each time.
- Open interest and long/short ratios of perps are in daily files with 5-minute steps (`metrics`). REST gives only the latest 30 days.
- The archive has no past liquidations. What is not collected live is lost.
- The lines of a `metrics` file may be out of time order. Sort by `create_time` before taking the last value of a day.
- `metrics` files are sometimes made anew (files of old days changed in November and December 2026). Keep the hash of what you downloaded.
- The monthly files of daily candles lack 2022-02-26 to 28 or 2022-04-01 to 02 for 49 perpetual contracts (`SOLUSDT`, `XRPUSDT`, `LTCUSDT` and others). The REST API has them: 237 of the 242 missing days; the other five are of `LITUSDT`, which the API no longer has.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1m` | 3,457 | 78.34 GB | 22.32 GB | 28.5% |
| spot | `5m` | 3,762 | 26.39 GB | 8.30 GB | 31.4% |
| spot | `1h` | 3,762 | 3.23 GB | 1.33 GB | 41.2% |
| spot | `1d` | 3,762 | 187.9 MB | 95.4 MB | 50.8% |
| perpetual futures | `1m` | 1,076 | 31.39 GB | 11.80 GB | 37.6% |
| perpetual futures | `5m` | 1,089 | 7.76 GB | 2.98 GB | 38.4% |
| perpetual futures | `1h` | 1,089 | 762.6 MB | 332.3 MB | 43.6% |
| perpetual futures | `1d` | 1,089 | 44.8 MB | 26.6 MB | 59.5% |

Binance serves files that are already zipped. The ratio is against those zips, so it looks larger than elsewhere.

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 43,200 | 6.7 MB | 841.1 KB | 12.5% |
| spot | BTC `1h` | 720 | 118.8 KB | 21.9 KB | 18.4% |
| spot | BTC `1d` | 30 | 5.2 KB | 3.0 KB | 58.0% |
| perpetual futures | BTC `1m` | 43,200 | 4.9 MB | 707.3 KB | 14.5% |
| perpetual futures | BTC `1h` | 720 | 88.5 KB | 19.2 KB | 21.7% |
| perpetual futures | BTC `1d` | 30 | 4.0 KB | 3.0 KB | 73.9% |
| spot | DOT trades, 2026-12-20 | 19,241 | 1.4 MB | 79.3 KB | 5.7% |
| perpetual futures | DOT trades, 2026-12-20 | 297,143 | 15.1 MB | 583.3 KB | 3.9% |
