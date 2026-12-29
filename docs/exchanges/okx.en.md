# OKX

Exchange name in archives and options: `okx` · Markets: spot, USDT-margined swaps, coin-margined swaps (`-USD-SWAP`), futures

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades` | trade |
| `bbo-tbt` | bbo |
| `books5` | orderbook (snapshot, depth 5) |
| `books`, `books-l2-tbt`, `books50-l2-tbt` | orderbook (snapshot / update) |
| `tickers` | ticker |
| `mark-price`, `index-tickers`, `funding-rate`, `open-interest` | derivative |
| `liquidation-orders` | derivative (liquidation) |
| `candle*` | candle |
| `event` replies | not normalized (raw kept losslessly) |
| Inverse books | orderbook · `qty_contracts` |

Before inverse book support · Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 80,000 rows, 4,854 not normalized: `books5` of coin-margined swaps (`-USD-SWAP`, sizes in USD contracts).

## Collection and envelope

- File name: `okx_deriv_20261216T220000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"arg":{"channel","instId"},"action"?,"data":[..]}` in the collector envelope. The market of each record comes from `instId` (`-SWAP` perp, two hyphens futures), so one file may mix markets.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `px` | price |
| `sz` (spot) | base_qty |
| `sz` (linear swap) | raw_contracts; base_qty = sz × contract size |
| `sz` (`BTC-USD-SWAP`) | raw_contracts; quote_qty = sz × 100 USD |
| `side` | side |
| `tradeId` / `ts` | trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` | levels (× contract size on swaps; contracts, `qty_contracts`, where the size is unknown) |
| `seqId` / `prevSeqId` | seq_start, seq_end / seq_prev |
| `checksum` (full books only) | checksum |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `last`, `lastSz`, `bidPx` `bidSz`, `askPx` `askSz` | last_px, last_qty, bid, ask |
| `open24h` / `high24h` / `low24h` | 24h fields |
| spot `vol24h` / `volCcy24h` | vol_24h_base / turnover_24h_quote |
| swap `volCcy24h` | vol_24h_base |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPx` / `idxPx` | mark_px / index_px |
| `fundingRate` / `nextFundingRate` | funding_rate / next_funding_rate |
| `fundingTime`, `nextFundingTime` | next_funding_ts_us, funding_interval_sec |
| `oiCcy` | open_interest_base |
| `details[].side`, `bkPx`, `sz` | liq_side (sell closes a long), liq_px, liq_base_qty |

**bbo** (`bbo-tbt`)

| Exchange field | Canonical field |
|---|---|
| `bids[0]` / `asks[0]` `[px, sz, …]` | bid / ask; swap sizes are contracts × the confirmed size |
| `seqId` | update_id |
| `ts` | event_ts_us |

**candle** (`candle1m`, `candle1H`, …)

| Exchange field | Canonical field |
|---|---|
| channel name | interval / interval_sec |
| `[ts, o, h, l, c, vol, volCcy, volCcyQuote, confirm]` | open_ts_us, open, high, low, close |
| `vol` (spot) / `volCcy` (swaps) | vol_base |
| `volCcyQuote` | turnover_quote |
| `confirm` = `1` | is_closed |

## Known limits

- Confirmed contract sizes: `BTC-USDT-SWAP` 0.01, `ETH-USDT-SWAP` 0.1 base; `BTC-USD-SWAP` 100 USD.
- The size of other swaps is not guessed. Trades have `raw_contracts` with `base_qty` null, books are given in contracts (`["price", null, {"qty_contracts":"..."}]`), the last, bid and ask quantities of tickers and the liquidation quantity are null. `bbo-tbt` gives no record (counted as `rows_bad`). Every raw row is kept.
- `bbo-tbt` of inverse swaps is not normalized.
- `books5` sends checksum 0: written as null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws.okx.com/ws/v5/public`; candles alone are at `wss://ws.okx.com/ws/v5/business`.
- The built-in collector asks for `trades` of every live spot pair and swap, and for `funding-rate` and `open-interest` of every swap.
- The full book (`books`, a snapshot and then changes) is taken only for the USDT spot pairs and swaps of BTC, ETH, SOL and XRP and for `BTC-USD-SWAP`. For the others the 5-level snapshot `books5` is taken, and one a minute is kept for each symbol.
- `tickers`, `mark-price` and `candle1m` are taken for BTC only. `liquidation-orders` covers swaps, dated futures, margin and options.
- One connection holds 100 symbols, one subscribe request 50. Connections are opened 0.5 s apart.
- Documented limits: 3 connections a second per address, 480 subscribe requests an hour per connection, 64 KB per request.
- The plain text `ping` keeps a connection open.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- The checksum is always 0 and cannot be used to check a book. To find a missing message, check that `prevSeqId` follows `seqId`.

## History

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month (spot and perps). One answer gives 100. Days, weeks and months are taken by UTC date.
- The answer does not name the symbol.
- Order books come as one file a day (400 levels, tar.gz) for spot and perps. From the file of 2026-08-05 on the format is a CSV with many columns.
- Funding rates reach back only about 3 months. The documented limit is 10 requests per 2 s.
- The BTC long/short ratio covers the latest 180 days.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 32% | 19% | 100% | 18% | 8.1% | 5.5% | 5.4% | 5.8× smaller |
| spot, order book | 47.6 MB | 35% | 21% | 100% | 20% | 9.0% | 6.7% | 6.7% | 5.3× smaller |
| spot, trades | 14.5 MB | 20% | 11% | 100% | 10% | 5.4% | 2.5% | 2.5% | 8.2× smaller |
| spot, ticker | 4.76 MB | 12% | 5.9% | 100% | 5.7% | 2.3% | 1.7% | 1.7% | 7.1× smaller |
| **perpetual, all channels** | 67.1 MB | 26% | 15% | 100% | 14% | 6.9% | 4.0% | 4.0% | 6.6× smaller |
| perpetual, order book | 24.6 MB | 34% | 20% | 100% | 20% | 9.9% | 7.4% | 7.4% | 4.7× smaller |
| perpetual, trades | 29.0 MB | 18% | 8.9% | 100% | 8.6% | 4.2% | 1.7% | 1.7% | 10× smaller |
| perpetual, ticker | 1.35 MB | 14% | 7.3% | 100% | 6.7% | 2.5% | 1.9% | 1.9% | 7.4× smaller |
| perpetual, funding, open interest | 12.0 MB | 22% | 10% | 100% | 10% | 4.5% | 2.2% | 2.2% | 10× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 21.4 | 0.22 | 126 | 0.08 | 379 |
| Parquet zstd | 12.5 | 0.36 | 123 | 0.12 | 340 |
| WSVault level 1 | 67.1 | 1.1 | 279 | 1.7 | 205 |
| WSVault level 2 | 12.3 | 2.1 | 189 | 2.0 | 222 |
| WSVault level 3 | 5.42 | 10.9 | 368 | 2.4 | 322 |
| WSVault level 4 | 3.69 | 24.3 | 398 | 2.2 | 339 |
| WSVault level 5 | 3.66 | 53.8 | 397 | 2.2 | 338 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 17.6 | 0.23 | 125 | 0.08 | 317 |
| Parquet zstd | 9.86 | 0.36 | 128 | 0.12 | 305 |
| WSVault level 1 | 67.1 | 1.2 | 261 | 1.9 | 205 |
| WSVault level 2 | 9.50 | 2.1 | 164 | 2.0 | 220 |
| WSVault level 3 | 4.62 | 13.2 | 350 | 2.2 | 308 |
| WSVault level 4 | 2.67 | 30.6 | 363 | 2.3 | 302 |
| WSVault level 5 | 2.65 | 53.8 | 359 | 2.3 | 302 |
<!-- /size-table -->

## Examples

```sh
wsvault pack okx_deriv_20261216T220000Z_raw_run-1-1.jsonl.zst -o okx.wsvault
wsvault read --summary okx.wsvault
wsvault read okx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("okx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('okx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
