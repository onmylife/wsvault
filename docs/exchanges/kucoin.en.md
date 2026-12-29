# KuCoin

Exchange name in archives and options: `kucoin` · Markets: spot, USDT-M perp

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `/market/match`, `/contractMarket/execution` | trade |
| `/market/ticker`, `/contractMarket/tickerV2` | bbo |
| `/spotMarket/level2Depth5`, `50`, `/contractMarket/level2Depth5`, `50` | orderbook (snapshot) |
| `/market/level2`, `/contractMarket/level2` | orderbook (update) |
| `/market/snapshot`, `/contractMarket/snapshot` | ticker |
| `/contract/instrument` (`mark.index.price`, `funding.rate`) | derivative |
| `/market/candles`, `/contractMarket/limitCandle` | candle |
| `welcome`, `ack`, `pong` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 80,000 rows, 169 not normalized: `pong`.

## Collection and envelope

- File name: `kucoin_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"topic","type":"message","subject","data"}`; `/contract…` topics are perp. `XBTUSDTM` becomes `BTC-USDT`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `size` / `side` / `tradeId` | price / base_qty (perp: raw_contracts, × size) / side / trade_id |

**bbo**

| Exchange field | Canonical field |
|---|---|
| `bestBid` / `bestBidPrice`, `bestBidSize`, `bestAsk…`, `sequence` | bid / ask / update_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks`, `changes`, `change` ("price,side,size") | levels (perps × contract size; contracts, `qty_contracts`, where the size is unknown) |
| `sequence`, `sequenceStart` / `sequenceEnd` | seq_start / seq_end |

**ticker**

| Exchange field | Canonical field |
|---|---|
| spot `lastTradedPrice`, `buy`, `sell`, `open`, `high`, `low`, `vol`, `volValue` | ticker fields |
| perp `lastPrice`, `price24HoursBefore`, `highPrice`, `lowPrice`, `volume`, `turnover` | ticker fields |

**candle**

| Exchange field | Canonical field |
|---|---|
| spot `[t, o, c, h, l, volume, turnover]` | OHLC, vol_base, turnover_quote |
| perp `[t, o, c, h, l, turnover, lots]` | vol_base = lots × size |

**derivative** (`/contract/instrument`)

| Exchange field | Canonical field |
|---|---|
| subject `mark.index.price`: `markPrice` / `indexPrice` | mark_px / index_px |
| subject `funding.rate`: `fundingRate` | funding_rate |
| `timestamp` | event_ts_us |

## Known limits

- Confirmed contract sizes: `XBTUSDTM` 0.001, `ETHUSDTM` 0.01.
- The size of other contracts is not guessed. Trades have `raw_contracts` only and `level2Depth` books are given in contracts. `tickerV2`, `limitCandle` and `/contractMarket/level2` give no record (counted as `rows_bad`). Every raw row is kept.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- There is no fixed WebSocket address. Each connection first sends a POST to `/api/v1/bullet-public` and receives an address with a temporary token.
- The built-in collector asks for `/market/match` of every spot pair and `/contractMarket/execution` of every perp.
- Books (`level2Depth50`) are taken only for BTC, ETH, SOL and XRP; tickers, candles and mark prices for BTC only.
- One connection holds 200 symbols; topics are asked for one by one, 0.12 s apart.
- Documented limits: 800 connections per address, 100 messages per 10 s, 400 topics per spot connection.
- A connection that brings nothing for 75 s is taken for dead and opened anew.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- `sn` in perp messages is a sequence number, not a time.

## History

- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week (spot and perps).
- Requests 0.35 s apart are refused with 429. wsvault sends them 0.7 s apart.
- The answer does not name the symbol.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 16% | 3.7% | 100% | 3.4% | 1.4% | 1.1% | 1.1% | 14× smaller |
| spot, order book | 58.2 MB | 14% | 2.3% | 100% | 2.0% | 0.80% | 0.64% | 0.64% | 21× smaller |
| spot, trades | 6.95 MB | 21% | 12% | 100% | 12% | 6.2% | 4.8% | 4.8% | 4.4× smaller |
| spot, best bid/ask | 1.85 MB | 9.9% | 4.2% | 100% | 3.8% | 1.5% | 1.3% | 1.3% | 7.6× smaller |
| **perpetual, all channels** | 67.1 MB | 12% | 5.9% | 100% | 5.9% | 1.9% | 1.5% | 1.5% | 8.2× smaller |
| perpetual, order book | 25.8 MB | 12% | 5.8% | 100% | 5.7% | 2.2% | 1.8% | 1.8% | 6.7× smaller |
| perpetual, trades | 2.36 MB | 15% | 8.1% | 100% | 7.8% | 2.6% | 2.1% | 2.1% | 7.1× smaller |
| perpetual, best bid/ask | 38.4 MB | 11% | 5.5% | 100% | 5.6% | 1.4% | 1.2% | 1.1% | 9.5× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 10.7 | 0.08 | 118 | 0.03 | 348 |
| Parquet zstd | 2.51 | 0.08 | 116 | 0.03 | 302 |
| WSVault level 1 | 67.1 | 0.70 | 269 | 0.58 | 204 |
| WSVault level 2 | 2.26 | 1.7 | 168 | 0.56 | 221 |
| WSVault level 3 | 0.96 | 7.7 | 378 | 0.75 | 356 |
| WSVault level 4 | 0.75 | 71.6 | 387 | 0.95 | 364 |
| WSVault level 5 | 0.75 | 72.8 | 387 | 0.97 | 364 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 8.36 | 0.12 | 130 | 0.06 | 258 |
| Parquet zstd | 3.98 | 0.21 | 130 | 0.08 | 254 |
| WSVault level 1 | 67.1 | 0.89 | 257 | 0.62 | 202 |
| WSVault level 2 | 3.94 | 2.1 | 155 | 0.67 | 223 |
| WSVault level 3 | 1.27 | 8.3 | 331 | 1.2 | 307 |
| WSVault level 4 | 1.02 | 117.0 | 396 | 1.1 | 340 |
| WSVault level 5 | 1.02 | 113.2 | 392 | 1.1 | 340 |
<!-- /size-table -->

## Examples

```sh
wsvault pack kucoin_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o kucoin.wsvault
wsvault read --summary kucoin.wsvault
wsvault read kucoin.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("kucoin.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('kucoin.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
