# Bybit

Exchange name in archives and options: `bybit` · Markets: spot, linear perp (USDT), inverse perp (USD)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `publicTrade` | trade |
| `orderbook.1` | bbo |
| `orderbook.N` (N > 1) | orderbook (snapshot / update) |
| `tickers` | ticker (+ derivative on perps) |
| `kline.*` | candle |
| `allLiquidation` | derivative (liquidation) |
| `op` / `success` replies | not normalized (raw kept losslessly) |
| Inverse books | orderbook · `qty_quote` (USD) |
| inverse liquidations | not normalized |

Before inverse book support · Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 80,000 rows, 15,497 not normalized: inverse `orderbook.50` (sizes in USD) 15,432, `op: ping` replies 65.

## Collection and envelope

- File name: `bybit_deriv_20261216T230000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"topic","type","ts","data"}`. The collector envelope field `c` names the category of the row (`spot`, `linear`, `inverse`); one file may hold all three. Without it the file name gives the market.
- Linear tickers send a snapshot and then deltas of changed fields: the reader keeps the merged state per symbol, so reading must start at the snapshot of the connection.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `v` | price / base_qty (inverse: `v` is quote_qty and raw_contracts) |
| `S` | side |
| `i` / `T` | trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `b` / `a` | levels |
| `u` | seq_start / seq_end |
| `cts`, else `ts` | event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `lastPrice`, `bid1Price` `bid1Size`, `ask1Price` `ask1Size` | last, bid, ask |
| `prevPrice24h` / `highPrice24h` / `lowPrice24h` | 24h fields |
| `volume24h` / `turnover24h` | vol_24h_base / turnover_24h_quote (inverse: swapped) |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPrice` / `indexPrice` / `fundingRate` | mark_px / index_px / funding_rate |
| `nextFundingTime` / `fundingIntervalHour` | next_funding_ts_us / funding_interval_sec |
| `openInterest` / `openInterestValue` | open_interest_base / _quote (inverse: swapped) |
| `allLiquidation` `S`, `p`, `v` | liq_side, liq_px, liq_base_qty |

**candle**

| Exchange field | Canonical field |
|---|---|
| `start` / OHLC / `volume` / `turnover` / `confirm` | open_ts_us / OHLC / vol_base / turnover_quote / is_closed |

**bbo** (`orderbook.1`)

| Exchange field | Canonical field |
|---|---|
| `data.s` | symbol |
| `b[0]` / `a[0]` `[price, size]` | bid / ask; inverse: size in USD → qty `null` |
| `u` | update_id |
| `cts`, else `ts` | event_ts_us |

## Known limits

- The bid and ask quantities of inverse tickers are null. Inverse book sizes are in USD (`qty_quote`).
- Monthly klines have no fixed interval: `interval_sec` null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://stream.bybit.com/v5/public/` followed by `linear`, `spot` or `inverse`. The messages do not say which one it is, so the envelope notes it in `c`.
- The built-in collector asks for `publicTrade` of every trading linear and spot symbol.
- Only BTC, ETH, SOL and XRPUSDT get `orderbook.50` (a snapshot and then changes). The others get `orderbook.1`, the best quotes alone, and one a minute is kept for each symbol.
- `tickers` and `kline.1` are taken for BTC only. On inverse the symbol is `BTCUSD`.
- There is no topic for all liquidations. `allLiquidation.{symbol}` is asked for each linear and inverse symbol.
- One connection holds 150 symbols. Documented limits: 21,000 characters of arguments per connection, 10 arguments per spot request, 500 connections in 5 minutes.
- `{"op":"ping"}` keeps a connection open.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- At 18:00 and 21:00 UTC the connections of several exchanges were cut at the same moment two days in a row (2026-12-28 and 29). They were usually back within 1 to 2 s.
- A linear ticker is complete only in the first message; later ones hold the changed fields. Read from the first message of the connection.
- Trade ids have no order. They cannot be used for sorting or for finding gaps.
- `S` = `Buy` of a liquidation means that a long position was liquidated. Its price is the bankruptcy price, not the price of the fill.
- The open of a 1-minute spot candle is the close of the candle before, not the first trade of the minute.

## History

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month (spot and linear), 200 in one answer. The documented limit is 600 requests per 5 s.
- Trades come from `public.bybit.com`, one file a day (spot and perps).
- Order books also come one file a day, with 200 levels; for perps the 500-level file is used where the 200-level one is missing.
- The funding history gives 200 entries in one answer.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 29% | 17% | 100% | 17% | 6.9% | 5.0% | 5.0% | 5.7× smaller |
| spot, order book | 51.0 MB | 29% | 17% | 100% | 17% | 7.7% | 5.5% | 5.5% | 5.3× smaller |
| spot, trades | 12.5 MB | 20% | 12% | 100% | 12% | 3.5% | 3.0% | 3.0% | 6.9× smaller |
| spot, best bid/ask | 2.29 MB | 33% | 19% | 100% | 19% | 7.4% | 5.5% | 5.5% | 6.0× smaller |
| **perpetual, all channels** | 67.1 MB | 32% | 18% | 100% | 19% | 9.3% | 7.4% | 7.4% | 4.3× smaller |
| perpetual, order book | 31.2 MB | 30% | 17% | 100% | 17% | 6.8% | 5.1% | 5.1% | 5.8× smaller |
| perpetual, trades | 32.1 MB | 30% | 18% | 100% | 18% | 12% | 9.8% | 9.8% | 3.1× smaller |
| perpetual, ticker | 1.68 MB | 22% | 14% | 100% | 12% | 7.9% | 3.3% | 3.3% | 6.8× smaller |
| perpetual, best bid/ask | 1.86 MB | 32% | 19% | 100% | 19% | 8.0% | 5.9% | 5.9% | 5.4× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 19.4 | 0.19 | 164 | 0.06 | 362 |
| Parquet zstd | 11.3 | 0.29 | 163 | 0.11 | 336 |
| WSVault level 1 | 67.1 | 0.86 | 274 | 0.42 | 204 |
| WSVault level 2 | 11.3 | 1.6 | 186 | 0.55 | 220 |
| WSVault level 3 | 4.64 | 5.2 | 366 | 1.0 | 333 |
| WSVault level 4 | 3.37 | 18.1 | 372 | 1.1 | 276 |
| WSVault level 5 | 3.34 | 85.4 | 393 | 0.67 | 276 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 21.5 | 0.14 | 125 | 0.04 | 312 |
| Parquet zstd | 12.4 | 0.21 | 124 | 0.08 | 303 |
| WSVault level 1 | 67.1 | 0.81 | 250 | 0.48 | 204 |
| WSVault level 2 | 12.4 | 1.7 | 166 | 0.52 | 222 |
| WSVault level 3 | 6.27 | 5.9 | 338 | 0.89 | 324 |
| WSVault level 4 | 4.97 | 29.2 | 398 | 0.84 | 262 |
| WSVault level 5 | 4.97 | 109.4 | 446 | 1.0 | 261 |
<!-- /size-table -->

## Examples

```sh
wsvault pack bybit_deriv_20261216T230000Z_raw_run-1-1.jsonl.zst -o bybit.wsvault
wsvault read --summary bybit.wsvault
wsvault read bybit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bybit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bybit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
