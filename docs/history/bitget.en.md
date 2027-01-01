# Bitget · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Bitget exchange page](../exchanges/bitget.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api.bitget.com` |
| perpetual futures | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api.bitget.com` |

Candles can be asked for from 2020-01-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get bitget 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue bitget --market spot --kind candle_1h --symbol BTCUSDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue bitget --market perp --kind candle_1h --symbol BTCUSDT --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Perpetual daily and weekly candles come at most 90 days an answer (seen 2027-01-01).
- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month (spot and perps). One answer gives 200.
- Requests 0.35 s apart get the connection cut without any refusal message. wsvault sends them 0.5 s apart.
- Daily spot candles begin at 16:00 UTC; daily perp candles are taken with days from 00:00 UTC. Do not compare the two by date.
- Stock tokens, whose names begin with R (`RAAPLUSDT` for example), are listed as opened on 2026-06-01, yet their daily candles go back as far as 2007. Those before the opening appear to be the share's, not trades of the token (seen 2027-01-01).
- The exchange has a page for downloading past trades. Whether it can be used automatically is not confirmed.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 3,650 | 736.6 MB | 128.5 MB | 17.4% |
| perpetual futures | `1d` | 924 | 12.8 MB | 3.4 MB | 26.4% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,400 | 468.2 KB | 50.9 KB | 10.9% |
| spot | BTC `1h` | 1,400 | 157.6 KB | 24.1 KB | 15.3% |
| spot | BTC `1d` | 400 | 46.4 KB | 9.3 KB | 20.0% |
| perpetual futures | BTC `1m` | 4,400 | 359.8 KB | 41.6 KB | 11.6% |
| perpetual futures | BTC `1h` | 1,400 | 120.0 KB | 20.4 KB | 17.0% |
| perpetual futures | BTC `1d` | 450 | 40.1 KB | 9.4 KB | 23.3% |
