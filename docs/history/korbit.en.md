# Korbit · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Korbit exchange page](../exchanges/korbit.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | REST requests | `api.korbit.co.kr` |

Candles can be asked for from 2018-01-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get korbit 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue korbit --market spot --kind candle_1h --symbol btc_krw --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week. One answer gives 200. There are no 3-minute and no monthly candles.
- Daily candles begin at 15:00 UTC (00:00 KST).
- The answer does not name the market.
- Answers hold candles from outside the period asked for: 27% of the rows when asking year by year. Filter them by time.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 229 | 34.7 MB | 4.2 MB | 12.0% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 3,400 | 413.1 KB | 20.0 KB | 4.8% |
| spot | BTC `1h` | 1,400 | 171.9 KB | 13.8 KB | 8.1% |
| spot | BTC `1d` | 400 | 50.2 KB | 6.0 KB | 11.9% |
