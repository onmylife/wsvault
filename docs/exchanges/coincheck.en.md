# Coincheck

Exchange name in archives and options: `coincheck` · Markets: spot (`btc_jpy` → `BTC-JPY` and others)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `["btc_jpy",{"bids","asks","last_update_at"}]` | orderbook (updates) |
| trade arrays `[[..], ..]` | trade |

Sample (2026-12-18, 10:00 UTC hour): 11,170 rows, 0 rows not normalized.

## Collection and envelope

- File name: `coincheck_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Books are `[pair, {..}]`; trades are an array of arrays (newest first within a message).

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `[time (s), id, pair, rate, amount, taker side, taker order id, maker order id, ..]` | event_ts_us, trade_id, raw_symbol, price, base_qty, side |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` (quantity `"0"` deletes the price) | levels |
| `last_update_at` (s) | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797440289894,"us":1797440289894945,"v":"coincheck","c":"btc","m":[["1797440289","314139956","btc_jpy","6946862.0","0.01","buy","9534598007","9534597976",null]]}
```

```json
{"record_type":"trade","exchange":"coincheck","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"btc_jpy","recv_ts_ns":1797440289894945000,"event_ts_us":1797440289000000,"recv_seq":5,"sub_idx":0,"trade_id":"314139956","price":"6946862.0","base_qty":"0.01","quote_qty":"69468.62","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797440286167,"us":1797440286167375,"v":"coincheck","c":"btc","m":["btc_jpy",{"bids":[["6943353.0","0"],["6941802.0","0"],"… 2 more"],"asks":[["6945766.0","0"],["6947522.0","0"],["6973878.0","0"]],"last_update_at":"1797440286"}]}
```

```json
{"record_type":"orderbook","exchange":"coincheck","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"btc_jpy","recv_ts_ns":1797440286167375000,"event_ts_us":1797440286000000,"recv_seq":1,"sub_idx":0,"is_snapshot":false,"bids":[["6943353.0","0"],["6942670.0","0.001"],"… 2 more"],"asks":[["6945766.0","0"],["6947522.0","0"],["6973878.0","0"]]}
```
<!-- /samples -->

## Known limits

- The side was checked by the book side that shrank in the update right after each trade (buy: ask shrank 5,121 times, bid 112).
- Times are whole seconds. There is no book snapshot and no sequence number.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The built-in collector takes trades of every available pair. The book is taken for `btc_jpy` only.
- We found no subscription limit in the exchange's documents. On 2026-12-29 all 20 pairs were asked on one connection and none was refused. Requests go out 0.2 seconds apart.
- The collector reconnects after 60 seconds without data.
- The book channel sends only the changed prices. It gives no whole book at the start, so right after connecting the prices that have not changed yet are unknown. A book with rows thinned out cannot be rebuilt.
- Trades within one message are newest first. Sort them again if you need time order.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 29% | 19% | 100% | 19% | 9.0% | 7.9% | 7.6% | 3.7× smaller |
| order book | 95.5 MB | 29% | 19% | 100% | 18% | 9.1% | 7.7% | 7.7% | 3.8× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 29.2 | 0.25 | 86 | 0.09 | 186 |
| Parquet zstd | 18.8 | 0.46 | 86 | 0.17 | 177 |
| WSVault level 1 | 100 | 1.7 | 91 | 0.74 | 79 |
| WSVault level 2 | 18.5 | 3.2 | 80 | 0.70 | 73 |
| WSVault level 3 | 8.98 | 10.0 | 203 | 1.5 | 178 |
| WSVault level 4 | 7.88 | 33.4 | 209 | 1.3 | 118 |
| WSVault level 5 | 7.60 | 159.7 | 191 | 1.0 | 118 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack coincheck_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o coincheck.wsvault
wsvault read --summary coincheck.wsvault
wsvault read coincheck.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coincheck.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coincheck.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
