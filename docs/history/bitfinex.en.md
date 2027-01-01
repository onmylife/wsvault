# Bitfinex · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Bitfinex exchange page](../exchanges/bitfinex.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api-pub.bitfinex.com` |
| perpetual futures | candles `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST requests | `api-pub.bitfinex.com` |

Candles can be asked for from 2013-04-01 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get bitfinex 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue bitfinex --market spot --kind candle_1h --symbol BTCUSD --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue bitfinex --market perp --kind candle_1h --symbol BTCF0_USTF0 --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- The symbol in a perpetual candle record stays `BTCF0_USTF0`.
- Spot and perp candles: 1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w and 1M. One answer gives 1,000, oldest first. WSVault asks from 2013-04-01 on.
- Asking too often brings 429 (seen 2026-12-26), so WSVault leaves 2.2 seconds between requests. The documents say 10–90 requests a minute, depending on the kind.
- The answer does not name the symbol. Only the file name does. A perp is written there as `BTCF0_USTF0`.
- Past sizes of margin longs and shorts are available too (`pos.size` of `stats1`). `tickers?symbols=ALL` gives only the values of the moment.
- Lending rates of USD and USDT come as candles too (`trade:1D:fUSD:p2`, or `trade:1D:fUSD:a30:p2:p30` for 2 to 30 days together), up to 10,000 an answer. The value is a fraction for one day.

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 191 | 17.9 MB | 4.4 MB | 24.6% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,201 | 219.7 KB | 42.9 KB | 19.5% |
| spot | BTC `1h` | 1,392 | 72.4 KB | 17.8 KB | 24.6% |
| spot | BTC `1d` | 362 | 19.4 KB | 6.2 KB | 32.1% |
| perpetual futures | BTC `1m` | 4,248 | 221.6 KB | 44.8 KB | 20.2% |
| perpetual futures | BTC `1h` | 1,392 | 72.5 KB | 17.9 KB | 24.6% |
| perpetual futures | BTC `1d` | 362 | 19.3 KB | 6.4 KB | 33.1% |
