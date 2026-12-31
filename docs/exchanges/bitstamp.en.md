# Bitstamp

Exchange name in archives and options: `bitstamp` · Markets: spot

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `live_trades_*` `trade` | trade |
| `order_book_*` `data` | orderbook (snapshot) |
| `diff_order_book_*` `data` | orderbook (update) |
| `bts:*` events | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `bitstamp_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"event","channel","data"}`; the symbol is the channel suffix (`btcusd`).

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price_str` / `amount_str` / `id` | price / base_qty / trade_id |
| `type` (0 buy, 1 sell) | side |
| `microtimestamp` | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` | levels |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797432422362,"local_ts_us":1797432422362986,"m":{"data":{"id":704076819,"timestamp":"1797432422","amount":0.074402,"amount_str":"0.074402","price":1344.4,"price_str":"1344.40","type":0,"microtimestamp":"1797432422214000","buy_order_id":2083215145193475,"sell_order_id":2083215143776256},"channel":"live_trades_ethusd","event":"trade"}}
```

```json
{"record_type":"trade","exchange":"bitstamp","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ethusd","recv_ts_ns":1797432422362986000,"event_ts_us":1797432422214000,"recv_seq":23,"sub_idx":0,"trade_id":"704076819","price":"1344.40","base_qty":"0.074402","quote_qty":"100.0260488","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797432408245,"local_ts_us":1797432408245337,"m":{"data":{"timestamp":"1797432408","microtimestamp":"1797432408102535","bids":[["1343.92","22.518940"],["1343.83","0.074408"],"… 7 more"],"asks":[["1344.10","0.000000"],["1344.25","44.063812"],"… 14 more"]},"channel":"diff_order_book_ethusd","event":"data"}}
```

```json
{"record_type":"orderbook","exchange":"bitstamp","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ethusd","recv_ts_ns":1797432408245337000,"event_ts_us":1797432408102535,"recv_seq":13,"sub_idx":0,"is_snapshot":false,"bids":[["1343.92","22.518940"],["1343.83","0.074408"],"… 7 more"],"asks":[["1344.10","0.000000"],["1344.25","44.063812"],"… 14 more"]}
```
<!-- /samples -->

## Known limits

- No sequence numbers.
- Pairs in pounds come out without a hyphen, as `BTCGBP`, because GBP is not in the reader's list of currencies.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws.bitstamp.net`.
- The built-in collector takes `live_trades_*` of every enabled pair (252 on 3 connections, 2026-12-28). It asks `diff_order_book_*` for btcusd, btceur and btcgbp only. `order_book_*` can be read but is not asked.
- The documents name no subscription limit. The collector puts 90 pairs on a connection and sends subscription requests 0.15 seconds apart.
- `diff_order_book_*` sends changes only. It never gives the whole book first and has no sequence, so the full book cannot be built from this channel alone and missing rows cannot be noticed.

## History

- Daily BTC/USD candles: `/api/v2/ohlc/btcusd/?step=86400&limit=1000`. One answer gives 1,000.
- The documented limits are 400 requests a second and 10,000 in 10 minutes.
- WSVault does not download candles of other pairs or intervals.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 32% | 18% | 100% | 19% | 7.7% | 6.7% | 6.7% | 4.7× smaller |
| order book | 96.2 MB | 32% | 19% | 100% | 19% | 7.8% | 6.8% | 6.8% | 4.7× smaller |
| trades | 3.84 MB | 22% | 13% | 100% | 13% | 4.6% | 3.6% | 3.6% | 6.1× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 31.8 | 0.24 | 124 | 0.10 | 336 |
| Parquet zstd | 18.4 | 0.41 | 125 | 0.14 | 335 |
| WSVault level 1 | 100 | 0.83 | 267 | 0.46 | 203 |
| WSVault level 2 | 18.6 | 1.8 | 213 | 0.57 | 221 |
| WSVault level 3 | 7.70 | 7.0 | 513 | 0.92 | 475 |
| WSVault level 4 | 6.71 | 13.3 | 370 | 0.95 | 297 |
| WSVault level 5 | 6.71 | 14.6 | 370 | 1.1 | 297 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack bitstamp_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitstamp.wsvault
wsvault read --summary bitstamp.wsvault
wsvault read bitstamp.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitstamp.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitstamp.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
