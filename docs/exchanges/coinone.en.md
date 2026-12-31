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

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797300000941,"m":{"response_type":"DATA","channel":"TRADE","data":{"quote_currency":"KRW","target_currency":"BTC","id":"1797300000920002","timestamp":1797300000920,"price":"61630000","qty":"0.0145","is_seller_maker":true}}}
```

```json
{"record_type":"trade","exchange":"coinone","market_type":"spot","symbol":"BTC-KRW","raw_symbol":"BTC","recv_ts_ns":1797300000941000000,"event_ts_us":1797300000920000,"recv_seq":4,"sub_idx":0,"trade_id":"1797300000920002","price":"61630000","base_qty":"0.0145","quote_qty":"893635","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798530346379,"us":1798530346379050,"v":"coinone","c":"public2","m":{"response_type":"DATA","channel":"ORDERBOOK","data":{"quote_currency":"KRW","target_currency":"C","timestamp":1798530346351,"id":"1798530346351001","asks":[{"price":"310","qty":"485.32760072"},{"price":"300","qty":"300"},"… 14 more"],"bids":[{"price":"66","qty":"0.68796465"},{"price":"57.85","qty":"184.90693351"},"… 12 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"coinone","market_type":"spot","symbol":"C-KRW","raw_symbol":"C","recv_ts_ns":1798530346379050000,"event_ts_us":1798530346351000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"depth_limit":16,"seq_start":1798530346351001,"seq_end":1798530346351001,"bids":[["66","0.68796465"],["57.85","184.90693351"],"… 12 more"],"asks":[["90","56"],["100","50"],"… 14 more"]}
```

**spot · ticker**

```json
{"r":1798530215580,"us":1798530215580348,"v":"coinone","c":"public5","m":{"response_type":"DATA","channel":"TICKER","data":{"quote_currency":"KRW","target_currency":"RON","timestamp":1798530215553,"quote_volume":"0","target_volume":"0","high":"42","low":"42","first":"42","last":"42","volume_power":"0","ask_best_price":"37.98","ask_best_qty":"372.6406","bid_best_price":"35.13","bid_best_qty":"316.23584674","id":"1798530215553001","yesterday_high":"42","yesterday_low":"42","yesterday_first":"42","yesterday_last":"42","yesterday_quote_volume":"0","yesterday_target_volume":"0"}}}
```

```json
{"record_type":"ticker","exchange":"coinone","market_type":"spot","symbol":"RON-KRW","raw_symbol":"RON","recv_ts_ns":1798530215580348000,"event_ts_us":1798530215553000,"recv_seq":1,"sub_idx":0,"last_px":"42","bid_px":"35.13","bid_qty":"316.23584674","ask_px":"37.98","ask_qty":"372.6406","open_24h":"42","high_24h":"42","low_24h":"42","vol_24h_base":"0","turnover_24h_quote":"0","window_type":"rolling_24h"}
```
<!-- /samples -->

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

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 23% | 7.4% | 100% | 6.4% | 1.4% | 1.2% | 1.2% | 20× smaller |
| order book | 84.9 MB | 21% | 5.8% | 100% | 5.4% | 1.2% | 1.0% | 1.0% | 21× smaller |
| trades | 2.14 MB | 17% | 9.5% | 100% | 8.5% | 3.7% | 3.0% | 3.0% | 5.6× smaller |
| ticker | 12.9 MB | 29% | 7.1% | 100% | 5.0% | 1.9% | 1.3% | 1.3% | 22× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 23.0 | 0.12 | 127 | 0.04 | 323 |
| Parquet zstd | 7.45 | 0.15 | 125 | 0.06 | 318 |
| WSVault level 1 | 100 | 0.77 | 257 | 0.46 | 201 |
| WSVault level 2 | 6.36 | 2.4 | 161 | 0.61 | 219 |
| WSVault level 3 | 1.42 | 3.1 | 417 | 0.49 | 329 |
| WSVault level 4 | 1.17 | 10.1 | 379 | 0.58 | 325 |
| WSVault level 5 | 1.16 | 35.2 | 372 | 0.63 | 321 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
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
