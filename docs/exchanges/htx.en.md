# HTX

Exchange name in archives and options: `htx` · Markets: spot, USDT linear swaps

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `market.*.trade.detail` | trade |
| `market.*.bbo` | bbo |
| `market.*.depth.*`, `market.*.mbp.refresh.N` | orderbook (snapshot) |
| `market.*.ticker` (spot), `market.*.detail` | ticker |
| `market.*.kline.*` | candle |
| `market.*.mark_price.*`, `market.*.index.*` | derivative (the close is the current value) |
| notify `funding_rate`, `liquidation_orders` | derivative |
| `ping`, `subbed`, `op` replies | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 51,786 rows, 8 not normalized: subscription replies (`id`).

## Collection and envelope

- File name: `htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- The collector stores the gunzipped JSON. `{"ch","ts","tick"}`; swap notifications `{"op":"notify","topic","data"}`. A symbol with a hyphen (`BTC-USDT`) is a swap.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| spot `amount` / `tradeId` | base_qty / trade_id |
| swap `quantity` / `amount` / `id` | base_qty / raw_contracts / trade_id |
| `direction` | side |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `lastPrice` or `close`, `bid`, `ask`, `open`, `high`, `low` | ticker fields (open, high and low of swaps are null, see limits) |
| `amount` / `vol` (swap: `trade_turnover`) | vol_24h_base / turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `funding_rate` / `estimated_rate` / `settlement_time` | funding_rate / next_funding_rate / next_funding_ts_us |
| `direction`, `price`, `amount` | liq_side (sell closes a long), liq_px, liq_base_qty |

**candle**

| Exchange field | Canonical field |
|---|---|
| `id` / OHLC / `amount` / `vol` / `count` | open_ts_us / OHLC / vol_base / turnover_quote / trade_count |

**bbo** (`market.SYM.bbo`)

| Exchange field | Canonical field |
|---|---|
| spot `bid` / `bidSize`, `ask` / `askSize` | bid / ask |
| perp `bid` / `ask` `[price, contracts]` | bid / ask; contracts × the confirmed size |
| spot `seqId`, perp `version` | update_id |
| `quoteTime`, else `ts` | event_ts_us |

**orderbook** (`depth.*`, `mbp.refresh.N`)

| Exchange field | Canonical field |
|---|---|
| `tick.bids` / `tick.asks` `[price, qty]` | snapshot levels (perp: contracts × the confirmed size; contracts, `qty_contracts`, where the size is unknown) |
| `mbp.refresh.N` | depth_limit N |
| spot `seqNum`, else `version`; perp `mrid` | seq_start = seq_end |
| `tick.ts`, else `ts` | event_ts_us |

## Known limits

- Contract sizes used: `BTC-USDT` 0.001, `ETH-USDT` 0.01; other swaps still give trades, mark prices and indexes, and their `depth.*` books in contracts. Their `bbo`, `detail` and `kline` give no record (counted as `rows_bad`; raw rows kept losslessly).
- Open, high and low of a swap `detail` belong to the day that begins at 16:00 UTC, not to the last 24 hours, so they are null. The volumes cover the last 24 hours.
- `version` of a swap book is a time in seconds and repeats. `mrid` is used as the sequence number.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- Spot uses `wss://api.huobi.pro/ws`, swaps `wss://api.hbdm.com/linear-swap-ws`. The messages arrive compressed with gzip.
- The built-in collector asks for `trade.detail` of every spot pair and swap.
- The book `depth.step0` sends all 150 levels every time. It is taken only for BTC, ETH, SOL and XRP on spot and for the swaps BTC-USDT and ETH-USDT; tickers and 1-minute candles for BTC only.
- One connection holds 100 symbols, asked for 0.05 s apart. No limit on subscriptions was found in the documentation.
- The server sends `{"ping":…}` and expects a `pong` with the same value. Connections were closed after about 100 minutes with `1003 "ping check expired"` (2026-12-24).
- A connection that brings nothing for 75 s is taken for dead and opened anew.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- After a subscription the last trades come once more. They are marked `is_snapshot: true`.
- Liquidation and funding notices need another connection; the built-in collector does not take them.

## History

- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month.
- Spot ignores the period asked for and always gives the newest 2,000 candles. Older spot candles cannot be had this way. Swaps accept a start and an end.
- The last spot candle is not finished yet, and daily candles begin at 16:00 UTC.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 36% | 10% | 100% | 9.6% | 7.6% | 4.8% | 4.8% | 7.6× smaller |
| spot, order book | 35.6 MB | 29% | 5.1% | 100% | 5.0% | 2.6% | 2.2% | 2.2% | 13× smaller |
| spot, trades | 29.1 MB | 27% | 15% | 100% | 15% | 15% | 8.4% | 8.4% | 3.2× smaller |
| spot, ticker | 2.41 MB | 13% | 6.6% | 100% | 6.2% | 2.7% | 2.2% | 2.2% | 5.7× smaller |
| **perpetual, all channels** | 67.1 MB | 21% | 3.1% | 100% | 2.9% | 1.2% | 0.93% | 0.93% | 22× smaller |
| perpetual, order book | 65.2 MB | 20% | 2.8% | 100% | 2.6% | 1.1% | 0.80% | 0.80% | 25× smaller |
| perpetual, trades | 1.58 MB | 24% | 14% | 100% | 13% | 6.1% | 5.3% | 5.3% | 4.6× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 24.4 | 0.29 | 123 | 0.08 | 390 |
| Parquet zstd | 6.97 | 0.25 | 121 | 0.08 | 345 |
| WSVault level 1 | 67.1 | 0.83 | 275 | 0.52 | 204 |
| WSVault level 2 | 6.47 | 2.5 | 209 | 0.62 | 225 |
| WSVault level 3 | 5.10 | 6.8 | 438 | 0.84 | 404 |
| WSVault level 4 | 3.20 | 130.3 | 483 | 1.3 | 375 |
| WSVault level 5 | 3.20 | 133.8 | 483 | 1.2 | 401 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 14.0 | 0.14 | 138 | 0.05 | 254 |
| Parquet zstd | 2.09 | 0.10 | 142 | 0.04 | 286 |
| WSVault level 1 | 67.1 | 0.72 | 224 | 0.50 | 204 |
| WSVault level 2 | 1.97 | 3.1 | 148 | 0.42 | 219 |
| WSVault level 3 | 0.82 | 7.2 | 434 | 0.80 | 391 |
| WSVault level 4 | 0.62 | 72.2 | 458 | 0.89 | 402 |
| WSVault level 5 | 0.62 | 71.9 | 458 | 1.1 | 402 |
<!-- /size-table -->

## Examples

```sh
wsvault pack htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o htx.wsvault
wsvault read --summary htx.wsvault
wsvault read htx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("htx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('htx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
