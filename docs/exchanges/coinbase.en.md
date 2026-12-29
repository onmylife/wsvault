# Coinbase

Exchange name in archives and options: `coinbase` · Markets: spot (Exchange feed and Advanced Trade)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| Exchange feed `match`, `last_match` | trade |
| Exchange feed `ticker` | ticker |
| Exchange feed `snapshot` / `l2update` | orderbook (snapshot / update) |
| Advanced Trade `market_trades` | trade |
| Advanced Trade `ticker`, `ticker_batch` | ticker |
| Advanced Trade `l2_data` | orderbook |
| Advanced Trade `candles` | candle (5 minutes) |
| `heartbeat(s)`, `subscriptions` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `coinbase_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Exchange feed rows `{"type",..}`; Advanced Trade rows `{"channel","timestamp","events":[..]}`. Times are ISO 8601, kept to the microsecond.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `size` / `trade_id` / `time` | price / base_qty / trade_id / event_ts_us |
| `side` (the maker order) | side is the opposite (the taker) |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `price`, `last_size`, `best_bid` `_size`, `best_ask` `_size` | ticker fields |
| `open_24h` / `high_24h` / `low_24h` / `volume_24h` | 24h fields (turnover null) |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `changes` `[side, price, size]`, `updates[]` | levels |

**candle**

| Exchange field | Canonical field |
|---|---|
| `start` / OHLC / `volume` | open_ts_us / OHLC / vol_base |

## Known limits

- Order books carry no sequence numbers in these channels.
- Advanced Trade tickers send no open.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws-feed.exchange.coinbase.com` (the Exchange feed). The built-in collector asks for `matches` and `ticker_batch` of every online product. `ticker_batch` gives the best quotes every 5 s when they changed.
- The book `level2_batch` (a snapshot and then changes) is taken only for BTC-USD, BTC-EUR, BTC-GBP, BTC-USDT, ETH-USD, SOL-USD and XRP-USD, and `ticker` only for the four BTC products of these.
- One connection holds 100 products, one subscribe request 50. About 7 connections are used in all.
- Documented limits: 8 requests a second per address, 100 messages a second, 10 subscriptions to the same product and channel.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- `side` of a trade is that of the order that was waiting in the book. The taker is on the opposite side, and the `side` of the record is turned round accordingly.
- One message of book changes mixes bids and asks.

## History

- Candles that can be downloaded: 1, 5 and 15 minutes, 1 hour, day. There are no 30-minute, 4-hour, weekly or monthly candles.
- wsvault asks for a period of 290 candles at a time.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 32% | 18% | 100% | 18% | 12% | 8.1% | 8.0% | 4.0× smaller |
| order book | 47.4 MB | 32% | 18% | 100% | 18% | 11% | 8.5% | 8.5% | 3.7× smaller |
| trades | 11.1 MB | 31% | 18% | 100% | 18% | 14% | 10% | 10% | 3.0× smaller |
| ticker | 8.58 MB | 25% | 13% | 100% | 12% | 7.3% | 3.6% | 3.6% | 6.8× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 21.6 | 0.25 | 128 | 0.08 | 276 |
| Parquet zstd | 12.2 | 0.47 | 128 | 0.15 | 307 |
| WSVault level 1 | 67.1 | 1.0 | 250 | 1.6 | 204 |
| WSVault level 2 | 12.1 | 2.5 | 182 | 1.9 | 221 |
| WSVault level 3 | 7.72 | 13.0 | 375 | 2.3 | 330 |
| WSVault level 4 | 5.46 | 36.1 | 416 | 1.8 | 285 |
| WSVault level 5 | 5.39 | 166.4 | 454 | 1.9 | 286 |
<!-- /size-table -->

## Examples

```sh
wsvault pack coinbase_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o coinbase.wsvault
wsvault read --summary coinbase.wsvault
wsvault read coinbase.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coinbase.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coinbase.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
