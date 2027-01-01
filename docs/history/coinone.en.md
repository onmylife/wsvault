# Coinone · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Coinone exchange page](../exchanges/coinone.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api.coinone.co.kr` |

Candles can be asked for from 2014-08-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get coinone 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue coinone --market spot --kind candle_1h --symbol BTC --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- The symbol in a candle record is `KRW-BTC`; candles of the other Korean exchanges have `BTC-KRW`.
- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month. One answer gives 200.
- The documented limit is 1,200 requests a minute.
- The answer does not name the coin. Keep a note of which request it belongs to.
- The last candle is not finished yet.
- A coin that was listed again returns the candles from before the delisting and from after it as one series, with nothing in between (PayCoin: none from 2023-04-24 to 2024-04-18).
- Some old weekly candles begin on a Thursday (996 of them).

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 336 | 66.9 MB | 6.8 MB | 10.2% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,400 | 738.7 KB | 39.2 KB | 5.3% |
| spot | BTC `1h` | 1,400 | 240.5 KB | 19.3 KB | 8.0% |
| spot | BTC `1d` | 400 | 69.8 KB | 7.7 KB | 11.0% |
