# BingX · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the BingX exchange page](../exchanges/bingx.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| perpetual futures | candles `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `open-api.bingx.com` |

Candles can be asked for from 2020-01-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get bingx:perp 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue bingx --market perp --kind candle_1h --symbol BTC-USDT --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Perp candles: 1m, 3m, 5m, 15m, 30m, 1h, 4h, 1d, 1w and 1M. One answer gives 1,000, read backwards from the end. WSVault asks from 2020-01-01 on.
- The answer does not name the symbol. Only the file name does.
- WSVault does not download spot candles.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| perpetual futures | `1d` | 878 | 54.4 MB | 6.5 MB | 11.9% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| perpetual futures | BTC `1m` | 4,320 | 472.5 KB | 25.2 KB | 5.3% |
| perpetual futures | BTC `1h` | 1,392 | 155.0 KB | 13.2 KB | 8.5% |
| perpetual futures | BTC `1d` | 362 | 40.9 KB | 5.6 KB | 13.7% |
