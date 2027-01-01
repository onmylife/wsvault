# MEXC · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the MEXC exchange page](../exchanges/mexc.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api.mexc.com` |
| perpetual futures | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `contract.mexc.com` |

Candles can be asked for from 2019-01-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get mexc 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue mexc --market spot --kind candle_1h --symbol BTCUSDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue mexc --market perp --kind candle_1h --symbol BTC_USDT --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Spot 1-minute candles of two months before (2026-11-01) came back empty. How far back they reach is not confirmed.
- The volume `vol_base` of perpetual candles is a number of contracts, not of coins.
- Spot candles: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month, up to 500 in one answer. Futures have the same kinds; a period of 1,900 candles is asked for at a time.
- Gaps in the live spot trades can be filled from REST `aggTrades`. For BTC all 250 minutes compared agreed with the 1-minute candles (2026-12-28). These rows have no trade id and their time is cut to the second. This does not work for futures.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 1,490 | 125.1 MB | 22.4 MB | 17.9% |
| perpetual futures | `1d` | 1,153 | 58.2 MB | 10.1 MB | 17.4% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,320 | 420.0 KB | 41.6 KB | 9.9% |
| spot | BTC `1h` | 1,392 | 140.0 KB | 21.1 KB | 15.1% |
| spot | BTC `1d` | 362 | 37.5 KB | 7.9 KB | 21.2% |
| perpetual futures | BTC `1m` | 4,320 | 421.6 KB | 43.8 KB | 10.4% |
| perpetual futures | BTC `1h` | 1,392 | 145.0 KB | 21.2 KB | 14.6% |
| perpetual futures | BTC `1d` | 362 | 38.9 KB | 7.9 KB | 20.4% |
