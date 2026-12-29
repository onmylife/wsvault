# Coinone

Exchange name in archives and options: `coinone` · Markets: spot (KRW)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `TRADE` | trade |
| `TICKER` | ticker |
| `ORDERBOOK` | orderbook (snapshot) |
| collector best-quote rows | bbo |
| subscription replies, pongs | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `coinone_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Payload `{"channel":..,"data":{..}}` in the collector envelope; the symbol is `target_currency`-`quote_currency`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `qty` | price / base_qty |
| `is_seller_maker` | side 1 when true, -1 when false |
| `id` | trade_id |
| `timestamp` | event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `last` / `first` / `high` / `low` | last_px / open_24h / high_24h / low_24h |
| `bid_best_price` `_qty`, `ask_best_price` `_qty` | bid / ask |
| `target_volume` / `quote_volume` | vol_24h_base / turnover_24h_quote |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids[]` / `asks[]` `price`, `qty` | levels |
| `id` | seq_start / seq_end |

**bbo** (collector best-quote rows)

| Exchange field | Canonical field |
|---|---|
| `c` | symbol / raw_symbol |
| `b` / `bs` | bid_px / bid_qty (that side `null` when its price or size is 0) |
| `a` / `as` | ask_px / ask_qty (likewise) |
| (computed) | mid_px / spread, with both sides |
| `t` | event_ts_us |
| — | update_id `null` |

## Known limits

- The collector's best-quote rows carry the target currency only (`BTC`): the quote is taken as KRW.
- Order books carry no sequence numbers beyond the message `id`.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://stream.coinone.co.kr`. The built-in collector asks for `TRADE`, `ORDERBOOK` and `TICKER` of every KRW coin.
- One connection holds 50 coins (150 subscriptions). An IP may hold 20 connections; the collector stays below that.
- Too many connections are refused with `4290`.
- `{"request_type":"PING"}` keeps a connection open. The collector sends it every 20 s.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- Once, a new subscription was answered with `Invalid Topic` (error code 160012) for about 15 minutes and then worked again (2026-12-24). The cause is not confirmed.
- `is_seller_maker` = `true` means that the buyer took the offer: a buy.
- The market list comes from `/public/v2/markets/KRW`.

## History

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month. One answer gives 200.
- The documented limit is 1,200 requests a minute.
- The answer does not name the coin. Keep a note of which request it belongs to.
- The last candle is not finished yet.
- A coin that was listed again returns the candles from before the delisting and from after it as one series, with nothing in between (PayCoin: none from 2023-04-24 to 2024-04-18).
- Some old weekly candles begin on a Thursday (996 of them).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 23% | 7.7% | 100% | 6.4% | 1.4% | 1.2% | 1.2% | 19× smaller |
| order book | 56.4 MB | 21% | 6.1% | 100% | 5.6% | 1.3% | 1.0% | 1.0% | 21× smaller |
| trades | 1.21 MB | 18% | 10% | 100% | 9.0% | 3.9% | 3.2% | 3.2% | 5.4× smaller |
| ticker | 9.49 MB | 29% | 7.2% | 100% | 5.0% | 1.9% | 1.3% | 1.3% | 22× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 15.6 | 0.11 | 126 | 0.05 | 341 |
| Parquet zstd | 5.18 | 0.14 | 124 | 0.06 | 329 |
| WSVault level 1 | 67.1 | 0.91 | 273 | 0.70 | 205 |
| WSVault level 2 | 4.30 | 2.6 | 150 | 0.72 | 223 |
| WSVault level 3 | 0.97 | 4.1 | 379 | 0.67 | 334 |
| WSVault level 4 | 0.80 | 12.3 | 356 | 0.97 | 329 |
| WSVault level 5 | 0.79 | 39.4 | 368 | 0.83 | 226 |
<!-- /size-table -->

## Examples

```sh
wsvault pack coinone_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o coinone.wsvault
wsvault read --summary coinone.wsvault
wsvault read coinone.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coinone.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coinone.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
