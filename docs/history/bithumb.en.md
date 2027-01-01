# Bithumb · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Bithumb exchange page](../exchanges/bithumb.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api.bithumb.com` |

Candles can be asked for from 2013-12-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get bithumb 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue bithumb --market spot --kind candle_1h --symbol KRW-BTC --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month. One answer gives 200. There is no yearly candle.
- The `to` time of a request is read as KST. A UTC time is off by nine hours.
- Daily candles begin at 15:00 UTC (00:00 KST). Daily candles back to 2019 were received; anything earlier is not confirmed.
- The documented limit for public requests is 150 a second.
- A delisted market answers 404. The list held 504 markets (2026-12-26).
- Daily volumes do not add up exactly to the weekly or monthly volume.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 504 | 221.7 MB | 20.5 MB | 9.2% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,309 | 1.4 MB | 54.5 KB | 4.0% |
| spot | BTC `1h` | 1,387 | 441.5 KB | 24.9 KB | 5.6% |
| spot | BTC `1d` | 363 | 142.8 KB | 11.2 KB | 7.9% |
