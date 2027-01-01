# Upbit · charts and history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the Upbit exchange page](../exchanges/upbit.md).

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | candles `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M`, `1y` | REST requests | `api.upbit.com` |

Candles can be asked for from 2017-09-25 on. The first day of a symbol depends on its listing and on what the exchange still keeps.

## How to download

```sh
wsvault get upbit 1h BTC 2026-12-01 2026-12-20 --fetch   # download what is missing, then read
wsvault catalog backfill --venue upbit --market spot --kind candle_1h --symbol KRW-BTC --start 2026-12-01 --end 2026-12-20
```

`--dry-run` only counts, `--all-symbols` takes every symbol. The answers are stored as received at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

## Good to know

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month, year. One answer gives 200.
- The limit is per IP. The documentation gives 10 candle requests a second; the header `Remaining-Req` tells what is left.
- A minute without trades has no candle at all. An empty stretch is not necessarily a gap.
- A delisted market answers 404. When a coin was renamed, the old name answers 404 and the old candles are under the new name (`MATIC`→`POL`, `EOS`→`A`, `TON`→`TOKAMAK`).
- Swaps that were not 1:1 change the base of prices and quantities: `NPXS`→`PUNDIX` 1000:1, `MKR`→`SKY` 1:24000, `OM`→`MANTRA` 1:4.
- Coins merged into another (`OGV`→`OGN`, `STG`→`ZRO`, `AQT`→`HPP`) may have no old candles.
- Numbers may come in exponent form, such as `1E-8` or `0E-8`.
- The `timestamp` of a candle can be slightly later than the end of the candle (5.5% of BTC candles, 66 ms at most).

## Stored size

Candles of every symbol as downloaded and stored (level 4).

| Market | Candle | Symbols | Received | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | `1d` | 941 | 351.7 MB | 24.8 MB | 7.1% |

A small test (2027-01-01, one symbol, against the unpacked original). The smaller the file, the larger the ratio.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC `1m` | 4,320 | 1.5 MB | 54.7 KB | 3.6% |
| spot | BTC `1h` | 1,392 | 498.4 KB | 25.2 KB | 5.1% |
| spot | BTC `1d` | 362 | 163.5 KB | 11.6 KB | 7.1% |
