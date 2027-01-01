# HTX · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the HTX exchange page](../exchanges/htx.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api.huobi.pro` |
| perpetual futures | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api.hbdm.com` |

Candles can be asked for from 2017-10-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get htx 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue htx --market spot --kind candle_1h --symbol btcusdt --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue htx --market perp --kind candle_1h --symbol BTC-USDT --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Swaps accept at most 2,000 candles in one question. A longer period and one before the listing are refused with the same words, `invalid from to`. wsvault asks for 1,999 at a time.
- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month.
- Spot ignores the period asked for and always gives the newest 2,000 candles. Older spot candles cannot be had this way. Swaps accept a start and an end.
- The last spot candle is not finished yet, and daily candles begin at 16:00 UTC.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 616 | 902.2 MB | 146.7 MB | 16.3% |
| perpetual futures | `1d` | 438 | 20.3 MB | 3.2 MB | 16.0% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 2,000 | 266.5 KB | 38.7 KB | 14.5% |
| spot | BTC `1h` | 2,000 | 292.2 KB | 49.8 KB | 17.1% |
| spot | BTC `1d` | 2,000 | 300.3 KB | 52.6 KB | 17.5% |
| perpetual futures | BTC `1m` | 4,320 | 613.6 KB | 36.1 KB | 5.9% |
| perpetual futures | BTC `1h` | 1,392 | 212.5 KB | 21.4 KB | 10.1% |
| perpetual futures | BTC `1d` | 363 | 57.9 KB | 8.3 KB | 14.3% |
