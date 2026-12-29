# Binance

Exchange name in archives and options: `binance` · Markets: spot, USDⓈ-M perp, COIN-M perp and delivery futures

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `@aggTrade`, `@trade` | trade |
| `@depthN` (partial book) | orderbook (snapshot) |
| `@depth` (diff) | orderbook (update) |
| `@bookTicker` | bbo |
| collector best-quote rows `{"c","a","as","b","bs","t",…}` (stream `top`) | bbo |
| `!miniTicker@arr` | ticker |
| `!markPrice@arr`, `@markPrice` | derivative (mark_funding) |
| `@forceOrder` | derivative (liquidation) |
| `@kline_*` | candle |
| events other than the above: full `24hrTicker` (`@ticker`), `avgPrice`, rolling-window tickers and any new `e` type; COIN-M `@kline` (volumes in contracts); elements of `!…@arr` arrays other than `24hrMiniTicker` / `markPriceUpdate`. None in the measured data. (`@forceOrder` liquidations *are* normalized, as derivative) | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `binance_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Combined streams: `{"stream":..,"data":..}` inside the collector envelope.
- File prefix `binancef_` means USDⓈ-M (`market: perp`). Symbols with `_PERP` are perp, with a six-digit date `futures`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` | price / base_qty |
| `m` (buyer is maker) | side -1 when true, 1 when false |
| `a` (aggTrade) / `t` (trade) | trade_id |
| `T`, else `E` | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids`/`asks` or `b`/`a` | levels |
| `U` / `u` / `lastUpdateId` | seq_start / seq_end |
| `pu` | seq_prev |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `p` / `i` / `r` / `T` | mark_px / index_px / funding_rate / next_funding_ts_us |
| `o.S` (SELL / BUY) | liq_side 1 (a long closed) / -1 |
| `o.ap`, else `o.p` | liq_px |
| `o.z`, else `o.q` | liq_base_qty (COIN-M counts contracts: `liq_contracts`) |

**ticker (miniTicker)**

| Exchange field | Canonical field |
|---|---|
| `c` / `o` / `h` / `l` | last_px / open_24h / high_24h / low_24h |
| `v` / `q` | vol_24h_base / turnover_24h_quote (COIN-M: `q` is base, turnover null) |

**candle**

| Exchange field | Canonical field |
|---|---|
| `k.t` | open_ts_us |
| `k.o` `h` `l` `c` | OHLC |
| `k.v` / `k.q` / `k.n` / `k.x` | vol_base / turnover_quote / trade_count / is_closed |

**bbo** (`@bookTicker`)

| Exchange field | Canonical field |
|---|---|
| `s` | symbol / raw_symbol |
| `b` / `B` | bid_px / bid_qty (0 → `null` side) |
| `a` / `A` | ask_px / ask_qty |
| `u` | update_id |
| `T`, else `E` | event_ts_us (spot sends neither: receive time) |

**bbo** (collector best-quote rows, stream `top`)

| Row field | Canonical field |
|---|---|
| `c` | symbol / raw_symbol (`SHELLUSDT` → `SHELL-USDT`) |
| `b` / `bs` | bid_px / bid_qty (that side `null` when its price or size is 0) |
| `a` / `as` | ask_px / ask_qty (likewise) |
| (computed) | mid_px / spread, with both sides |
| `t` (ms; `null` on spot) | event_ts_us; the receive time when `null` |
| `tas`, `tbs` | not used (kept in the raw row) |

## Known limits

- COIN-M klines (volumes in contracts) and monthly (`1M`) klines are not normalized (raw rows kept losslessly).
- Partial depth rows of spot carry no exchange time: `event_ts_us` is the receive time. Futures rows use `T`.
- COIN-M liquidation sizes are contracts (100 USD each for BTC, 10 USD for the others). They go to `liq_contracts`; `liq_base_qty` is null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- Spot uses `wss://stream.binance.com:9443/stream`. Futures are split by channel: trades, candles, mark prices and liquidations at `wss://fstream.binance.com/market/stream`, order books at `wss://fstream.binance.com/public/stream`.
- The built-in collector asks for every symbol with the status `TRADING` (2026-12-28: 1,389 spot, 838 futures).
- For each symbol it takes `@aggTrade`, `@kline_1m` and 20 book levels: `@depth20@1000ms` on spot, `@depth20@500ms` on futures.
- It also takes the streams that cover all symbols at once: `!miniTicker@arr`, and for futures `!markPrice@arr@1s` and `!forceOrder@arr`. The futures arrays also hold COIN-M symbols.
- One connection holds up to 1,000 streams, one subscribe request up to 200.
- The server often closes connections itself: one book connection was closed 99 times in 8 days. The collector waits about 30 s at most before it connects again; after a 429 or 418 it waits at least 60 s.
- Book messages may have no symbol inside. Keep the outer `stream` name with them.
- `@depth20` of futures is named `depthUpdate`, but it is a full snapshot, not a change.
- The same coin can have different names and units on spot and futures (`PEPEUSDT` and `1000PEPEUSDT`).

## History

- The public archive `data.binance.vision` holds files. Trades of spot and USDⓈ-M come one file a day, candles (1, 5 and 15 minutes, 1 and 4 hours, day, week, month) one file a month. Where a monthly file is missing, daily files are used.
- The oldest candles are from 2017. Months before a listing answer 404, so read the file listing first.
- Delisted symbols stay in the archive (`XMRUSDT`, `SRMUSDT`, `MCOBTC`).
- Some monthly files are 0 bytes long.
- Listings read too fast answer 503 `Slow Down`. wsvault waits 15 s and doubles the wait each time.
- Open interest and long/short ratios of perps are in daily files with 5-minute steps (`metrics`). REST gives only the latest 30 days.
- The archive has no past liquidations. What is not collected live is lost.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 31% | 15% | 100% | 14% | 14% | 3.7% | 3.7% | 8.5× smaller |
| spot, order book | 32.3 MB | 36% | 16% | 100% | 15% | 5.3% | 4.5% | 4.5% | 8.2× smaller |
| spot, trades | 15.8 MB | 22% | 12% | 100% | 11% | 3.4% | 2.6% | 2.6% | 8.8× smaller |
| spot, candles | 18.4 MB | 23% | 10% | 100% | 8.7% | 3.8% | 2.8% | 2.8% | 8.0× smaller |
| **perpetual, all channels** | 67.1 MB | 31% | 14% | 100% | 12% | 3.4% | 2.9% | 2.9% | 11× smaller |
| perpetual, order book | 8.31 MB | 38% | 16% | 100% | 16% | 6.2% | 5.3% | 5.3% | 7.3× smaller |
| perpetual, trades | 22.2 MB | 24% | 12% | 100% | 12% | 2.9% | 2.2% | 2.2% | 11× smaller |
| perpetual, funding, open interest | 24.3 MB | 29% | 6.4% | 100% | 6.5% | 2.0% | 1.6% | 1.6% | 18× smaller |
| perpetual, candles | 11.9 MB | 32% | 13% | 100% | 12% | 4.8% | 3.7% | 3.7% | 8.6× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 21.1 | 0.20 | 123 | 0.08 | 335 |
| Parquet zstd | 9.74 | 0.34 | 144 | 0.11 | 335 |
| WSVault level 1 | 67.1 | 1.0 | 245 | 1.1 | 204 |
| WSVault level 2 | 9.24 | 3.2 | 155 | 1.1 | 226 |
| WSVault level 3 | 9.24 | 5.7 | 284 | 1.2 | 226 |
| WSVault level 4 | 2.48 | 38.0 | 328 | 1.4 | 264 |
| WSVault level 5 | 2.48 | 35.3 | 330 | 1.1 | 264 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 21.1 | 0.18 | 145 | 0.06 | 312 |
| Parquet zstd | 9.35 | 0.23 | 145 | 0.08 | 310 |
| WSVault level 1 | 67.1 | 0.91 | 247 | 0.55 | 204 |
| WSVault level 2 | 8.05 | 2.7 | 166 | 0.70 | 226 |
| WSVault level 3 | 2.29 | 7.9 | 421 | 1.2 | 290 |
| WSVault level 4 | 1.98 | 21.7 | 399 | 1.1 | 292 |
| WSVault level 5 | 1.92 | 73.0 | 436 | 1.2 | 288 |
<!-- /size-table -->

## Examples

```sh
wsvault pack binance_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst -o binance.wsvault
wsvault read --summary binance.wsvault
wsvault read binance.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("binance.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('binance.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
