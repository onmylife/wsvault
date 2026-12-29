# Kraken

Exchange name in archives and options: `kraken` · Markets: spot (v2), linear multi-collateral perps (`PF_`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| spot `trade` | trade |
| spot `ticker` | ticker |
| spot `book` | orderbook (snapshot / update, with checksum) |
| spot `ohlc` | candle |
| futures `trade`, `trade_snapshot` | trade |
| futures `book_snapshot` / `book` | orderbook |
| futures `ticker` | ticker + derivative + open interest |
| `heartbeat`, `status`, `event` and `method` replies | not normalized (raw kept losslessly) |
| futures other than `PF_` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 40,000 rows, 86 not normalized: `heartbeat`.

## Collection and envelope

- File name: `kraken_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Spot v2 `{"channel","type","data":[..]}`; futures `{"feed","product_id",..}`. `XBT` becomes `BTC`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `qty` / `side` | price / base_qty / side |
| `trade_id` (spot) / `uid` (futures) | trade_id |
| futures `type` = `fill` | is_liquidation false |

**ticker**

| Exchange field | Canonical field |
|---|---|
| spot `last`, `bid` `bid_qty`, `ask` `ask_qty`, `high`, `low`, `volume` | ticker fields; open_24h = last − change |
| futures `volumeQuote` | turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPrice` / `index` | mark_px / index_px |
| `relative_funding_rate` / `relative_funding_rate_prediction` | funding_rate / next_funding_rate |
| `next_funding_rate_time` | next_funding_ts_us |
| `openInterest` | open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `interval` / `interval_begin` / OHLC / `volume` / `trades` | interval_sec / open_ts_us / OHLC / vol_base / trade_count |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| spot v2 `book`: `type` `snapshot` / `update` | is_snapshot; depth_limit = levels of a snapshot |
| spot v2 `bids` / `asks` `{price, qty}`, `checksum`, `timestamp` | levels, checksum, event_ts_us |
| futures `book_snapshot` `bids` / `asks` `{price, qty}`, `seq`, `timestamp` | snapshot, seq_start = seq_end, event_ts_us |
| futures `book` `side`, `price`, `qty`, `seq` | update of one level on that side |

## Known limits

- Futures `funding_rate` (per contract, in USD) is not used; the relative rate is.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- Spot uses `wss://ws.kraken.com/v2`, futures `wss://futures.kraken.com/ws/v1`.
- The exchange has announced that this futures address closes on 2027-03-01. The built-in collector still uses it.
- The built-in collector asks for `trade` of every online spot pair and `PF_` perp, and for `ticker` of every `PF_` perp.
- Spot books have 25 levels and are taken only for BTC in USD, EUR, GBP, CAD and CHF and for ETH/USD, SOL/USD and XRP/USD. Spot tickers and 1-minute candles are taken for BTC only, the futures book for `PF_XBTUSD` only.
- A spot connection holds 200 pairs, a futures connection 100.
- Documented limits: about 150 spot connection attempts in 10 minutes per address; 100 connections and 100 requests a second for futures.
- `{"method":"ping"}` keeps a spot connection open.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- The market list writes `XBT` and `XDG`, but the v2 connection wants `BTC` and `DOGE`.
- The checksum of a spot book is the CRC32 of its ten best levels. Read on from a snapshot, every one agreed (1,544,904 rows). It cannot be checked from the middle of a stream.
- `timestamp` of a candle message is the end of the candle; its start is `interval_begin`.

## History

- Only spot candles can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week.
- Only the newest 720 candles are given, which is 12 hours of 1-minute candles. No end time can be asked for, so older candles cannot be had this way.
- The last candle is not finished yet.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 18% | 11% | 100% | 10% | 5.3% | 3.7% | 3.7% | 5.0× smaller |
| spot, order book | 66.6 MB | 18% | 11% | 100% | 10% | 5.3% | 3.8% | 3.8% | 4.9× smaller |
| **perpetual, all channels** | 67.1 MB | 17% | 9.4% | 100% | 9.5% | 4.1% | 2.2% | 2.2% | 7.4× smaller |
| perpetual, order book | 63.6 MB | 16% | 8.9% | 100% | 9.0% | 3.7% | 2.2% | 2.2% | 7.2× smaller |
| perpetual, ticker | 3.20 MB | 25% | 8.5% | 100% | 7.1% | 7.1% | 2.8% | 2.8% | 9.0× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 12.4 | 0.12 | 124 | 0.05 | 292 |
| Parquet zstd | 7.07 | 0.20 | 127 | 0.06 | 249 |
| WSVault level 1 | 67.1 | 0.61 | 226 | 0.53 | 204 |
| WSVault level 2 | 6.94 | 1.1 | 221 | 0.52 | 225 |
| WSVault level 3 | 3.58 | 1.4 | 181 | 0.41 | 98 |
| WSVault level 4 | 2.49 | 60.1 | 283 | 0.69 | 202 |
| WSVault level 5 | 2.49 | 59.5 | 286 | 0.64 | 202 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 11.2 | 0.11 | 130 | 0.05 | 328 |
| Parquet zstd | 6.33 | 0.17 | 125 | 0.08 | 284 |
| WSVault level 1 | 67.1 | 0.55 | 148 | 0.94 | 172 |
| WSVault level 2 | 6.37 | 1.0 | 119 | 1.1 | 254 |
| WSVault level 3 | 2.78 | 3.0 | 244 | 1.2 | 127 |
| WSVault level 4 | 1.50 | 19.6 | 421 | 1.0 | 216 |
| WSVault level 5 | 1.50 | 22.5 | 419 | 1.2 | 216 |
<!-- /size-table -->

## Examples

```sh
wsvault pack kraken_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o kraken.wsvault
wsvault read --summary kraken.wsvault
wsvault read kraken.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("kraken.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('kraken.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
