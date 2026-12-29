# Phemex

Exchange name in archives and options: `phemex` · Markets: spot (scaled integers), USDT perps (real values, `_p` channels), coin-margined perps (24-hour figures only)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| spot `trades`, perp `trades_p` | trade |
| spot `book`, perp `orderbook_p` | orderbook |
| spot `kline`, perp `kline_p` | candle |
| `spot_market24h` (USDT symbols) | ticker |
| `perp_market24h_pack_p` | ticker + derivative |
| `market24h` (coin-margined perps) | ticker + derivative |
| `trades`, `book` of coin-margined perps | not normalized (raw kept losslessly) · no scale in the row |
| `tick_p` (`.M<SYM>`) | derivative (mark price) |
| `result` / `error` replies | not normalized (raw kept losslessly) |

## Collection and envelope

- File name: `phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Spot values are scaled integers (`Ep`, `Ev`); the scale comes from the row (`priceScale`, `qtyScale`, `valueScale`) or a known symbol.
- The 24-hour pack sends its 14 field names only once after connecting. A file begun in the middle of a connection does not have them; its rows are then read in the known order if they have 14 values.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `[ts_ns, side, price, qty]` | event_ts_us, side, price, base_qty; trade_id `{ts_ns}_{i}` (none is sent) |

**ticker and derivative (pack)**

| Exchange field | Canonical field |
|---|---|
| `lastRp`, `bidRp`, `askRp`, `openRp`, `highRp`, `lowRp`, `volumeRq`, `turnoverRv` | ticker fields |
| `markRp`, `indexRp`, `fundingRateRr`, `predFundingRateRr` | derivative fields |

**ticker and derivative (`market24h`)**

| Exchange field | Canonical field |
|---|---|
| `close`, `open`, `high`, `low` | ticker prices (divided by 10,000) |
| `volume` / `turnover` | turnover_24h_quote (USD) / vol_24h_base (divided by 100,000,000) |
| `markPrice` / `indexPrice` | mark_px / index_px (divided by 10,000) |
| `fundingRate` / `predFundingRate` | funding_rate / next_funding_rate (divided by 100,000,000) |
| `openInterest` | open_interest_quote (USD) |

**candle**

| Exchange field | Canonical field |
|---|---|
| `[ts, interval, lastClose, open, high, low, close, volume, turnover]` | candle fields |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| spot `book` `bids` / `asks` `[priceEp, qtyEv]` | levels divided by `priceScale` / `qtyScale` |
| perp `orderbook_p` `bids` / `asks` `[price, qty]` | levels (real values) |
| `type` `snapshot` / `incremental`, `depth` | is_snapshot, depth_limit (snapshots) |
| `sequence` | seq_start = seq_end |
| `timestamp` | event_ts_us |

## Known limits

- Spot trades, books and candles are converted only when the row has a scale or the symbol is known (`sBTCUSDT`). Of the others only the raw rows are kept.
- `spot_market24h` gives prices and turnover of USDT symbols (prices have 8 decimals, checked on 1,019 markets, 2026-12-28). The decimals of the volume differ by coin, so it is `null` except for `sBTCUSDT`. Symbols in other currencies are not converted.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws.phemex.com`. The old one, `wss://phemex.com/ws`, answers HTTP 410 (gone; seen 2026-12-27).
- Send `server.ping` every 15 seconds.
- The documented limits are 5 connections, 20 subscriptions on each and one symbol per subscription. The trades of all 311 perps can therefore not be taken.

| Connection | What the built-in collector asks |
|---|---|
| spot | trades, book and 1-minute candles of sBTCUSDT; `spot_market24h` of every spot market |
| perps | trades, book, 1-minute candles and mark price of BTCUSDT; trades and book of BTCUSD; the 24-hour pack of every USDT perp; `market24h` of eight coin-margined contracts |

- `spot_market24h` of every market brings about 84 rows a second (2026-12-28). Every row is kept unless a [`ticker_s`](../integration/hub.md#thinning) is set; with 10 it keeps one row per symbol every 10 seconds.
- The book is whole only once, then comes as changes.

Traps in the data:

- There are no trade ids. `trade_id` is made from the time and the place in the message. Two equal trades in one message are both real.
- Times of trades and books are in nanoseconds.
- On coin-margined contracts `volume` is an amount in USD and `turnover` a quantity of coins, which is easily taken the other way round.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 26% | 12% | 100% | 12% | 7.5% | 5.2% | 5.1% | 4.9× smaller |
| spot, order book | 16.3 MB | 23% | 15% | 100% | 14% | 12% | 6.4% | 6.4% | 3.6× smaller |
| spot, ticker | 42.8 MB | 24% | 10% | 100% | 11% | 4.9% | 4.1% | 4.1% | 6.0× smaller |
| spot, messages without records | 6.43 MB | 19% | 10% | 100% | 10% | 10% | 6.0% | 6.0% | 3.1× smaller |
| **perpetual, all channels** | 67.1 MB | 34% | 15% | 100% | 15% | 10% | 7.2% | 7.0% | 4.7× smaller |
| perpetual, order book | 26.3 MB | 27% | 17% | 100% | 17% | 7.0% | 6.2% | 6.2% | 4.3× smaller |
| perpetual, ticker | 29.2 MB | 33% | 12% | 100% | 12% | 12% | 6.6% | 6.6% | 5.0× smaller |
| perpetual, messages without records | 10.8 MB | 25% | 16% | 100% | 16% | 13% | 6.5% | 6.5% | 3.8× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 17.2 | 0.24 | 137 | 0.09 | 376 |
| Parquet zstd | 8.00 | 0.30 | 138 | 0.11 | 328 |
| WSVault level 1 | 67.1 | 1.1 | 310 | 0.70 | 204 |
| WSVault level 2 | 8.12 | 2.5 | 220 | 0.81 | 225 |
| WSVault level 3 | 5.07 | 7.6 | 442 | 0.95 | 351 |
| WSVault level 4 | 3.52 | 42.8 | 479 | 1.1 | 252 |
| WSVault level 5 | 3.45 | 124.9 | 494 | 1.1 | 252 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 22.9 | 0.23 | 126 | 0.07 | 332 |
| Parquet zstd | 10.3 | 0.32 | 128 | 0.11 | 311 |
| WSVault level 1 | 67.1 | 1.2 | 233 | 1.2 | 203 |
| WSVault level 2 | 10.3 | 2.2 | 169 | 1.3 | 218 |
| WSVault level 3 | 7.00 | 11.9 | 458 | 1.7 | 333 |
| WSVault level 4 | 4.83 | 58.9 | 505 | 2.0 | 305 |
| WSVault level 5 | 4.72 | 168.2 | 537 | 1.9 | 308 |
<!-- /size-table -->

## Examples

```sh
wsvault pack phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o phemex.wsvault
wsvault read --summary phemex.wsvault
wsvault read phemex.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("phemex.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('phemex.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
