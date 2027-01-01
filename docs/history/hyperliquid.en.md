# Hyperliquid · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Hyperliquid exchange page](../exchanges/hyperliquid.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| perpetual futures | candles `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api.hyperliquid.xyz` |

Candles can be asked for from 2023-06-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get hyperliquid 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue hyperliquid --market perp --kind candle_1h --symbol BTC --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Only recent 1-minute candles are kept: asked on 2027-01-01 from 2026-12-26 on, they began at 2026-12-28 12:20 (about 5,200 up to then). About the newest 5,000 of each interval is the limit: 1-hour candles asked for from 2023 on began at 2026-06-06.
- Perp candles: `candleSnapshot` of `POST /info`, in 1m, 3m, 5m, 15m, 30m, 1h, 4h, 1d, 1w and 1M. WSVault asks from 2023-06-01 on.
- Hourly funding: `fundingHistory`, up to 500 rows an answer. A request weighs 20 plus 1 for every 20 rows; the limit is 1,200 a minute per address.
- A candle request weighs 20, and one more for every 60 candles. wsvault waits by the number of candles received, to stay below the limit of 1,200 a minute.
- Past open interest is not served. `metaAndAssetCtxs` gives only the value of the moment.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| perpetual futures | `1d` | 228 | 26.9 MB | 3.0 MB | 11.3% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| perpetual futures | BTC `1m` | 700 | 95.0 KB | 6.5 KB | 6.9% |
| perpetual futures | BTC `1h` | 1,392 | 194.2 KB | 15.7 KB | 8.1% |
| perpetual futures | BTC `1d` | 362 | 51.3 KB | 6.3 KB | 12.3% |
