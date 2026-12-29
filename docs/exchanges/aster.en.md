# Aster

Exchange name in archives and options: `aster` · Market: perp · Symbols: `BTCUSDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `@aggTrade` | trade | `a` / `p` / `q` / `m` / `T` → trade_id / price / base_qty / side / event_ts_us |
| `@depth20@500ms` | orderbook (snapshot, 20 levels) | `b` / `a` / `U` / `u` / `pu` → bids / asks / seq_start / seq_end / seq_prev |
| `@markPrice@1s` | derivative (mark_funding) | `p` / `i` / `r` / `T` → mark_px / index_px / funding_rate / next_funding_ts_us |
| `!forceOrder@arr` | derivative (liquidation) | `o.S` / `o.ap` (`o.p`) / `o.z` (`o.q`) → liq_side / liq_px / liq_base_qty |

Messages have the shape of [Binance](binance.md) futures. `m` true gives side -1. A `SELL` liquidation order closes a long (`liq_side` 1), `BUY` a short (-1).

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries 60 symbols with three channels each and the liquidation channel of all symbols, 181 streams. The documented limits are 200 streams a connection and 10 requests a second. Requests go out every 0.25 seconds.
- A ping goes out every 25 seconds; a socket silent for 75 seconds is opened again.
- On two days in a row connections were cut at 18 and 21 h UTC in the same second as those of other exchanges (noted 2026-12-29). They were mostly back within one or two seconds.
- A few trades can be missed at the moment of a reconnect: 6 of 1,330 in one hour compared.
- Liquidations are rare: none came in a 90-second test (2026-12-27).
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Trades are never thinned. Mark prices are not thinned either.
- Unthinned, all symbols bring about 82 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- A `depthUpdate` is read as a whole book of 20 levels. A row with a zero quantity or more than 20 levels belongs to the channel of changes and counts as `rows_unknown`.
- The quotes `USDT`, `USDC`, `USD1` and `U` are recognised (`BTCU` → `BTC-U`).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 29% | 10% | 100% | 9.9% | 4.5% | 2.2% | 2.2% | 13× smaller |
| order book | 16.4 MB | 32% | 13% | 100% | 13% | 4.7% | 3.5% | 3.5% | 9.3× smaller |
| trades | 1.07 MB | 28% | 17% | 100% | 15% | 5.0% | 3.7% | 3.7% | 7.5× smaller |
| funding, open interest | 49.6 MB | 25% | 8.4% | 100% | 8.3% | 2.6% | 1.6% | 1.6% | 15× smaller |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 19.4 | 0.17 | 123 | 0.06 | 285 |
| Parquet zstd | 6.87 | 0.20 | 126 | 0.07 | 248 |
| WSVault level 1 | 67.1 | 0.92 | 222 | 0.47 | 170 |
| WSVault level 2 | 6.65 | 1.7 | 144 | 0.56 | 218 |
| WSVault level 3 | 3.01 | 7.3 | 293 | 0.73 | 143 |
| WSVault level 4 | 1.48 | 54.9 | 530 | 0.61 | 283 |
| WSVault level 5 | 1.48 | 54.2 | 531 | 0.70 | 283 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary aster_perp_20261228T030000Z.jsonl
wsvault read aster_perp_20261228T030000Z.jsonl --limit 5
```
