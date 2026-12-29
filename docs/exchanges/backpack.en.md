# Backpack

Exchange name in archives and options: `backpack` · Markets: spot (`BTC_USDC`), perps (`BTC_USDC_PERP`, settled in USDC). One connection carries both; the market comes from `_PERP` in the symbol.

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade.<symbol>` | trade |
| `bookTicker.<symbol>` | bbo |
| `depth.200ms.<symbol>` | orderbook (updates) |
| `markPrice.<symbol>` | derivative (`mark_funding`) |
| `openInterest.<symbol>` | derivative (`open_interest`) |
| `kline.1m.<symbol>` | candle |

Sample (2026-12-18, 10:00 UTC hour): perp file 142,959 rows, spot file 70,978 rows, 0 rows not normalized.

## Collection and envelope

- File name: `backpack_perp_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"stream":"<channel>.<symbol>","data":{"e",..}}`. Times are in µs.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` / `t` | price / base_qty / trade_id |
| `m` (the buyer is the maker): true → sell, false → buy | side |
| `T` | event_ts_us |

**bbo**

| Exchange field | Canonical field |
|---|---|
| `b`, `B`, `a`, `A` / `u` | bid_px, bid_qty, ask_px, ask_qty / update_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `U` / `u` | seq_start / seq_end |
| `b` / `a` (quantity 0 deletes the price) | levels |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPrice`: `p` / `i` / `f` / `n` | mark_px / index_px / funding_rate / next_funding_ts_us |
| `openInterest`: `o` | open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `1m` in the stream | interval |
| `t` (ISO, UTC) | open_ts_us |
| `o`, `h`, `l`, `c` / `v` / `n` / `X` | open, high, low, close / vol_base / trade_count / is_closed |

## Known limits

- That `m` sets the side was checked against the best quote just before each trade (spot and perps, two hours: 9 of 2,265 on the other side). A closed 1-minute candle's `v` and `n` equal the minute's trades summed and counted (715 of 717 minutes).
- Open interest `o` is in the base currency (about 197 for the BTC perp: not a USD amount).
- The funding interval and candle turnover are not in the rows: `null`. A minute without trades gives a candle with `null` prices and `trade_count` 0.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws.backpack.exchange`.
- What the built-in collector asks:

| Channel | Symbols |
|---|---|
| `trade` | every market that takes orders (88 perps and 51 spot on 4 connections, 2026-12-29) |
| `depth.200ms` | spot and perp of BTC, ETH, SOL |
| `bookTicker`, `kline.1m` | spot and perp of BTC |
| `markPrice`, `openInterest` | the BTC perp |

- We found no documented limit on connections or subscriptions. The collector puts 110 symbols on a connection and 50 in a request. These values are our own choice.
- `depth` sends changes only. It never gives the whole book first, so the full book cannot be built from this channel alone.
- 1-minute candles all matched the trades of their minute (sample of 2026-12-24).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 29% | 16% | 100% | 16% | 6.7% | 4.8% | 4.7% | 6.0× smaller |
| spot, order book | 45.4 MB | 31% | 18% | 100% | 18% | 7.9% | 5.4% | 5.4% | 5.7× smaller |
| spot, trades | 1.93 MB | 29% | 17% | 100% | 15% | 5.4% | 4.6% | 4.6% | 6.3× smaller |
| spot, best bid/ask | 18.7 MB | 18% | 10% | 100% | 11% | 3.2% | 2.7% | 2.7% | 6.6× smaller |
| spot, candles | 1.05 MB | 13% | 7.5% | 100% | 6.5% | 1.9% | 1.6% | 1.6% | 8.4× smaller |
| **perpetual, all channels** | 67.1 MB | 28% | 16% | 100% | 15% | 6.6% | 4.8% | 4.6% | 5.8× smaller |
| perpetual, order book | 33.2 MB | 33% | 19% | 100% | 19% | 9.0% | 6.4% | 6.4% | 5.2× smaller |
| perpetual, trades | 5.05 MB | 23% | 13% | 100% | 12% | 4.0% | 3.4% | 3.4% | 6.7× smaller |
| perpetual, best bid/ask | 27.1 MB | 17% | 9.8% | 100% | 10.0% | 3.0% | 2.6% | 2.6% | 6.6× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 19.4 | 0.23 | 125 | 0.07 | 307 |
| Parquet zstd | 11.0 | 0.36 | 124 | 0.12 | 276 |
| WSVault level 1 | 67.1 | 0.80 | 252 | 0.56 | 203 |
| WSVault level 2 | 10.8 | 1.9 | 153 | 0.67 | 218 |
| WSVault level 3 | 4.51 | 6.9 | 331 | 1.4 | 246 |
| WSVault level 4 | 3.23 | 16.7 | 401 | 1.1 | 288 |
| WSVault level 5 | 3.12 | 45.7 | 391 | 0.88 | 307 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 18.7 | 0.18 | 144 | 0.06 | 317 |
| Parquet zstd | 10.5 | 0.30 | 128 | 0.09 | 306 |
| WSVault level 1 | 67.1 | 0.73 | 215 | 0.48 | 202 |
| WSVault level 2 | 10.3 | 1.6 | 153 | 0.56 | 218 |
| WSVault level 3 | 4.43 | 5.5 | 319 | 1.1 | 307 |
| WSVault level 4 | 3.19 | 19.2 | 357 | 0.95 | 279 |
| WSVault level 5 | 3.11 | 96.8 | 329 | 0.77 | 294 |
<!-- /size-table -->

## Examples

```sh
wsvault pack backpack_perp_20261218T100000Z_raw_run-1-1.jsonl.zst -o backpack.wsvault
wsvault read --summary backpack.wsvault
wsvault read backpack.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("backpack.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('backpack.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
