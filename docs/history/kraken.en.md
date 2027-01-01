# Kraken · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Kraken exchange page](../exchanges/kraken.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | REST requests | `api.kraken.com` |

Candles can be asked for from 2013-10-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get kraken 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue kraken --market spot --kind candle_1h --symbol XBTUSD --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Only spot candles can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week.
- Only the newest 720 candles are given, which is 12 hours of 1-minute candles. No end time can be asked for, so older candles cannot be had this way.
- The last candle is not finished yet.
- Candles name pairs otherwise than the live feed: old pairs have a letter before the coin and the money (`XXBTZUSD`, `XETHXXBT`), the others are written in one word (`XBTUSDT`, `ADAUSD`); bitcoin is `XBT` and dogecoin `XDG`. Since the 0.8.0 development version all are read and found as `BTC-USD`, `BTC-USDT` and so on.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 1,441 | 925.6 MB | 136.2 MB | 14.7% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 721 | 57.6 KB | 9.3 KB | 16.2% |
| spot | BTC `1h` | 721 | 59.9 KB | 11.9 KB | 19.8% |
| spot | BTC `1d` | 366 | 31.2 KB | 7.8 KB | 24.9% |
