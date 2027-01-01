# Coinbase · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Coinbase exchange page](../exchanges/coinbase.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `5m`, `15m`, `1h`, `1d` | REST requests | `api.exchange.coinbase.com` |

Candles can be asked for from 2015-07-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get coinbase 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue coinbase --market spot --kind candle_1h --symbol BTC-USD --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Candles that can be downloaded: 1, 5 and 15 minutes, 1 hour, day. There are no 30-minute, 4-hour, weekly or monthly candles.
- `PYUSD-USD` answers with candles of volume 0 and price 1 for any day, even in 2000, so it is not in the table of listing periods (seen 2027-01-01).
- wsvault asks for a period of 290 candles at a time.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 852 | 51.5 MB | 9.8 MB | 19.0% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,320 | 256.4 KB | 39.5 KB | 15.4% |
| spot | BTC `1h` | 1,391 | 84.8 KB | 18.1 KB | 21.3% |
| spot | BTC `1d` | 362 | 22.2 KB | 6.7 KB | 30.3% |
