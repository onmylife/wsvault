# Gate · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Gate exchange page](../exchanges/gate.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles (1m, file) | one file a month | `download.gatedata.org` |
| spot | order book | one file an hour | `download.gatedata.org` |
| perpetual futures | order book | one file an hour | `download.gatedata.org` |
| spot | trades | one file a month | `download.gatedata.org` |
| perpetual futures | funding rate, mark price | one file a month | `download.gatedata.org` |
| spot | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | REST requests | `api.gateio.ws` |
| perpetual futures | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | REST requests | `api.gateio.ws` |

## How to download

```sh
wsvault get gate 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue gate --market spot --kind candle_1h --symbol BTC_USDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue gate --market perp --kind candle_1h --symbol BTC_USDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue gate --market spot --kind trade --symbol DOT_USDT --start 2026-11-01 --end 2026-11-30
wsvault catalog backfill --venue gate --market perp --kind funding --symbol BTC_USDT --start 2026-11-01 --end 2026-11-30
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- The volume `vol_base` of perpetual candles is a number of contracts, not of coins.
- A monthly file that is not there yet answers "no archive file" (on 2027-01-01 the spot 1-minute file of 2026-11 was missing). Take `candle_1m` over REST instead.
- The funding file holds mark price, index price and funding rate once a minute (43,200 rows for BTC_USDT in 2026-11).
- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week. wsvault asks for a period of 900 candles at a time. With less than 0.5 s between requests the connection is cut.
- `download.gatedata.org` also holds files: spot 1-minute candles, spot trades and futures funding rates by month, spot and futures order books by hour.
- The side of downloaded spot trades is 1 = buy, 2 = sell: 19 trades of 2026-11-30 matched `side` of `/api/v4/spot/trades` by trade id. The spot order book files are the reverse: 1 = ask, 2 = bid.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 2,088 | 220.1 MB | 43.2 MB | 19.6% |
| perpetual futures | `1d` | 1,026 | 61.8 MB | 9.8 MB | 15.9% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,324 | 399.3 KB | 49.4 KB | 12.4% |
| spot | BTC `1h` | 1,393 | 134.0 KB | 24.5 KB | 18.3% |
| spot | BTC `1d` | 362 | 35.6 KB | 8.7 KB | 24.5% |
| perpetual futures | BTC `1m` | 4,324 | 450.0 KB | 43.8 KB | 9.7% |
| perpetual futures | BTC `1h` | 1,393 | 150.3 KB | 21.1 KB | 14.0% |
| perpetual futures | BTC `1d` | 362 | 39.8 KB | 7.9 KB | 19.8% |
| spot | DOT trades, 2026-11 | 957,482 | 38.7 MB | 3.8 MB | 9.9% |
| perpetual futures | BTC funding rate, mark price, 2026-11 | 43,200 | 2.4 MB | 404.1 KB | 16.6% |
