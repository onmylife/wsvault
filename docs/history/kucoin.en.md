# KuCoin · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the KuCoin exchange page](../exchanges/kucoin.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | REST requests | `api.kucoin.com` |
| perpetual futures | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | REST requests | `api-futures.kucoin.com` |

Candles can be asked for from 2017-10-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get kucoin 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue kucoin --market spot --kind candle_1h --symbol BTC-USDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue kucoin --market perp --kind candle_1h --symbol XBTUSDTM --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- The volume `vol_base` of perpetual candles is a number of contracts, not of coins.
- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week (spot and perps).
- Requests 0.35 s apart are refused with 429. wsvault sends them 0.7 s apart.
- The answer does not name the symbol.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 969 | 97.7 MB | 21.5 MB | 22.0% |
| perpetual futures | `1d` | 727 | 33.7 MB | 8.4 MB | 25.0% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,319 | 364.8 KB | 70.6 KB | 19.3% |
| spot | BTC `1h` | 1,392 | 124.8 KB | 35.2 KB | 28.2% |
| spot | BTC `1d` | 362 | 37.4 KB | 12.0 KB | 32.2% |
| perpetual futures | BTC `1m` | 4,297 | 270.7 KB | 33.2 KB | 12.3% |
| perpetual futures | BTC `1h` | 1,392 | 95.3 KB | 18.7 KB | 19.7% |
| perpetual futures | BTC `1d` | 362 | 26.4 KB | 7.4 KB | 28.0% |
