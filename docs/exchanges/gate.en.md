# Gate

Exchange name in archives and options: `gate` · Markets: spot, USDT perp

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `spot.trades`, `futures.trades` | trade |
| `*.book_ticker` | bbo |
| `spot.order_book`, `futures.order_book` | orderbook (snapshot) |
| `*.order_book_update` | orderbook (update; `full` = snapshot) |
| `spot.tickers` | ticker |
| `futures.tickers` | ticker + derivative + open interest |
| `*.candlesticks` | candle |
| `futures.public_liquidates` | derivative (liquidation) |
| `subscribe` replies, `*.pong` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `gate_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"time","time_ms","channel","event","result"}`; only `event` `update` / `all` carry data.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| spot `amount` | base_qty |
| futures `size` (signed contracts) | side from the sign; raw_contracts; base_qty = abs(size) × contract size |
| `id` / `create_time_ms` | trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` or `b` / `a` | levels (futures × contract size; contracts, `qty_contracts`, where the size is unknown) |
| `U` / `u` / `lastUpdateId` / `id` | seq_start / seq_end |

**ticker**

| Exchange field | Canonical field |
|---|---|
| spot `last`, `highest_bid`, `lowest_ask`, `high_24h`, `low_24h`, `base_volume`, `quote_volume` | ticker fields |
| futures `volume_24h_base` / `volume_24h_quote` | vol_24h_base / turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `mark_price` / `index_price` / `funding_rate` / `funding_rate_indicative` | mark_funding fields |
| `funding_interval` / `funding_next_apply` | funding_interval_sec / next_funding_ts_us |
| `total_size` | open_interest_base (× contract size) |

**candle**

| Exchange field | Canonical field |
|---|---|
| spot `a` / `v` | vol_base / turnover_quote |
| futures `v` / `a` | vol_base (× size) / turnover_quote |
| `w` | is_closed |

**bbo** (`*.book_ticker`)

| Exchange field | Canonical field |
|---|---|
| `s` | symbol |
| `b` / `B`, `a` / `A` | bid / ask; futures sizes are contracts × the confirmed size |
| `u` | update_id |
| `t` (ms) | event_ts_us |

## Known limits

- Confirmed contract sizes: `BTC_USDT` 0.0001, `ETH_USDT` 0.01.
- The size of other contracts is not guessed. Trades have `raw_contracts` only, books are given in contracts, open interest and liquidation quantities are null. `futures.book_ticker` and `futures.candlesticks` give no record (counted as `rows_bad`). Every raw row is kept.
- Futures fills below one contract arrive as size 0: their quantity is null.
- Spot tickers send no open.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- Spot uses `wss://api.gateio.ws/ws/v4/`, futures `wss://fx-ws.gateio.ws/v4/ws/usdt`. The built-in collector asks for the trades of every spot pair and USDT perp.
- Book changes (`order_book_update`) are taken only for BTC, ETH, SOL and XRP_USDT. For the other spot pairs the 20-level snapshot `spot.order_book` is taken, and one a minute is kept for each symbol. The books of the other futures are not taken.
- The futures server closes the connection when the whole books of every contract are asked for (2026-12-28).
- Tickers and candles are taken for BTC only. `futures.public_liquidates` with `!all` brings the liquidations of all contracts.
- A futures connection holds 100 contracts, asked for 0.15 s apart; a spot connection holds 200 pairs, 0.05 s apart. No limit on subscriptions was found in the documentation.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- A level of a futures book is an object `{"p","s"}`, not an array.

## History

- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week. wsvault asks for a period of 900 candles at a time. With less than 0.5 s between requests the connection is cut.
- `download.gatedata.org` also holds files: spot 1-minute candles, spot trades and futures funding rates by month, spot and futures order books by hour.
- The side of downloaded spot trades is 1 = buy, 2 = sell: 19 trades of 2026-11-30 matched `side` of `/api/v4/spot/trades` by trade id. The spot order book files are the reverse: 1 = ask, 2 = bid.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 35% | 22% | 100% | 22% | 5.2% | 3.7% | 3.7% | 9.4× smaller |
| spot, order book | 45.7 MB | 41% | 26% | 100% | 26% | 5.7% | 4.1% | 4.1% | 9.9× smaller |
| spot, trades | 20.9 MB | 19% | 11% | 100% | 10% | 4.0% | 2.8% | 2.8% | 6.9× smaller |
| **perpetual, all channels** | 67.1 MB | 20% | 11% | 100% | 11% | 3.9% | 2.3% | 2.3% | 8.5× smaller |
| perpetual, order book | 26.2 MB | 23% | 14% | 100% | 14% | 5.2% | 3.5% | 3.5% | 6.8× smaller |
| perpetual, trades | 39.7 MB | 15% | 8.2% | 100% | 7.9% | 3.1% | 1.4% | 1.4% | 10× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 23.5 | 0.19 | 124 | 0.06 | 339 |
| Parquet zstd | 14.7 | 0.27 | 126 | 0.08 | 308 |
| WSVault level 1 | 67.1 | 0.97 | 236 | 0.45 | 204 |
| WSVault level 2 | 14.6 | 2.0 | 172 | 0.56 | 223 |
| WSVault level 3 | 3.49 | 5.7 | 341 | 0.97 | 330 |
| WSVault level 4 | 2.50 | 23.3 | 362 | 1.2 | 281 |
| WSVault level 5 | 2.47 | 79.1 | 392 | 1.1 | 281 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 13.2 | 0.17 | 164 | 0.06 | 307 |
| Parquet zstd | 7.39 | 0.27 | 162 | 0.08 | 288 |
| WSVault level 1 | 67.1 | 0.72 | 274 | 0.83 | 204 |
| WSVault level 2 | 7.15 | 1.3 | 209 | 0.88 | 225 |
| WSVault level 3 | 2.64 | 4.9 | 402 | 1.1 | 336 |
| WSVault level 4 | 1.56 | 11.9 | 364 | 1.3 | 251 |
| WSVault level 5 | 1.54 | 21.8 | 362 | 1.1 | 235 |
<!-- /size-table -->

## Examples

```sh
wsvault pack gate_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o gate.wsvault
wsvault read --summary gate.wsvault
wsvault read gate.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("gate.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('gate.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
