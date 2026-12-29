# WhiteBIT

Exchange name in archives and options: `whitebit` · Markets: spot, perps (`_PERP`, settled in USDT)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades_update` | trade |
| `market_update` (period 86400) | ticker |
| `bookTicker_update` | bbo |
| `depth_update` | orderbook (snapshot on a full reload) |
| `candles_update` | not normalized (raw kept losslessly) · no interval in the row |
| replies | not normalized (raw kept losslessly) |

## Collection and envelope

- File name: `whitebit_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- JSON-RPC `{"method":"…_update","params":[..]}`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `amount` / `type` / `id` / `time` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `last`, `open`, `high`, `low`, `volume`, `deal` | ticker fields |

**bbo**

| Exchange field | Canonical field |
|---|---|
| `[time, msg time, market, update id, bid, bid qty, ask, ask qty]` | bbo fields |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `update_id` / `past_update_id` | seq_start, seq_end / seq_prev |

## Known limits

- Candles are not normalized (no interval in the row; raw rows kept losslessly).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://wss.whitebit.com/ws`.

| Channel | Symbols |
|---|---|
| `trades`, `market` | every spot market and perp open for trading. Some perps are not on coins, such as `XAU_PERP` |
| `bookTicker` | every market. Subscribing with an empty list brings them all on one connection |
| `depth` (50 levels) | BTC_USDT, BTC_PERP |

- `trades_subscribe` takes up to 100 markets in one request. Sent again on the same connection it **replaces** the earlier subscription instead of adding to it. Send it once per connection and open more connections beyond 100 markets.
- `depth_subscribe` takes one market a request. Its last value must be `true` to add to the earlier ones.
- The collector keeps every `bookTicker` of BTC_USDT and BTC_PERP and one a minute of other markets. Of `market` it keeps one every 10 seconds for every market.
- Candles are not asked, because the row does not give the interval.
- The book is whole only once, then comes as changes. `past_update_id` equalled the `update_id` of the row before in every row checked (2026-12-28). If it differs, a row is missing.
- Spot and perps come mixed on the one `bookTicker` connection. A name ending in `_PERP` is a perp.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 32% | 18% | 100% | 18% | 14% | 4.8% | 4.8% | 6.6× smaller |
| spot, order book | 38.5 MB | 35% | 20% | 100% | 19% | 19% | 5.4% | 5.4% | 6.5× smaller |
| spot, trades | 4.27 MB | 22% | 13% | 100% | 12% | 5.9% | 3.7% | 3.7% | 5.9× smaller |
| spot, ticker | 2.74 MB | 29% | 13% | 100% | 12% | 8.3% | 4.2% | 4.2% | 6.9× smaller |
| spot, best bid/ask | 21.6 MB | 22% | 13% | 100% | 12% | 8.6% | 3.7% | 3.7% | 6.1× smaller |
| **perpetual, all channels** | 67.1 MB | 25% | 15% | 100% | 14% | 9.6% | 3.7% | 3.7% | 6.8× smaller |
| perpetual, order book | 19.3 MB | 28% | 16% | 100% | 15% | 12% | 4.0% | 4.0% | 6.9× smaller |
| perpetual, trades | 30.4 MB | 20% | 12% | 100% | 12% | 5.7% | 3.3% | 3.3% | 6.2× smaller |
| perpetual, ticker | 5.85 MB | 28% | 12% | 100% | 11% | 7.4% | 3.3% | 3.3% | 8.7× smaller |
| perpetual, best bid/ask | 11.5 MB | 22% | 13% | 100% | 13% | 7.8% | 3.7% | 3.7% | 5.8× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 21.2 | 0.28 | 126 | 0.08 | 329 |
| Parquet zstd | 12.4 | 0.42 | 122 | 0.12 | 265 |
| WSVault level 1 | 67.1 | 1.4 | 158 | 1.6 | 140 |
| WSVault level 2 | 11.8 | 2.8 | 115 | 1.7 | 159 |
| WSVault level 3 | 9.08 | 13.9 | 299 | 1.7 | 142 |
| WSVault level 4 | 3.21 | 89.2 | 544 | 1.7 | 270 |
| WSVault level 5 | 3.21 | 92.2 | 552 | 1.6 | 270 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 16.8 | 0.19 | 173 | 0.06 | 340 |
| Parquet zstd | 10.0 | 0.28 | 173 | 0.09 | 299 |
| WSVault level 1 | 67.1 | 1.1 | 147 | 1.2 | 172 |
| WSVault level 2 | 9.60 | 1.4 | 123 | 1.2 | 254 |
| WSVault level 3 | 6.41 | 9.8 | 266 | 1.4 | 134 |
| WSVault level 4 | 2.46 | 51.3 | 429 | 1.4 | 239 |
| WSVault level 5 | 2.46 | 50.3 | 431 | 1.4 | 240 |
<!-- /size-table -->

## Examples

```sh
wsvault pack whitebit_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o whitebit.wsvault
wsvault read --summary whitebit.wsvault
wsvault read whitebit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("whitebit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('whitebit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
