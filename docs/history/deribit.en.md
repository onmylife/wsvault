# Deribit · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Deribit exchange page](../exchanges/deribit.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| perpetual futures | candles `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d` | REST requests | `www.deribit.com` |

Candles can be asked for from 2018-08-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get deribit:perp 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue deribit --market perp --kind candle_1h --symbol BTC-PERPETUAL --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- One answer holds the newest 5,001 candles of the period and does not say that there are more (seen 2027-01-01). wsvault goes on backwards from there.
- Perp candles: `get_tradingview_chart_data`, in 1m, 3m, 5m, 15m, 30m, 1h, 4h and 1d. WSVault asks from 2018-08-01 on.
- A daily candle starts at 08:00 UTC. Do not compare it directly with daily candles of other exchanges.
- The answer does not name the instrument. Only the file name does.
- Past values of the volatility index (DVOL): `get_volatility_index_data`, for BTC and ETH.
- The option summary (`get_book_summary_by_currency`) gives only the values of the moment.
- DVOL also comes by the hour (`resolution=3600`).
- Past deliveries: `get_last_settlements_by_currency`, up to 1,000 an answer, continued with `continuation`.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| perpetual futures | `1d` | 207 | 3.1 MB | 0.9 MB | 28.2% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| perpetual futures | BTC `1m` | 4,320 | 292.6 KB | 41.5 KB | 14.2% |
| perpetual futures | BTC `1h` | 1,392 | 98.8 KB | 19.6 KB | 19.9% |
| perpetual futures | BTC `1d` | 363 | 26.5 KB | 7.4 KB | 28.0% |
