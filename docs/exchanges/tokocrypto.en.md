# Tokocrypto

Exchange name in archives and options: `tokocrypto` · Markets: spot (`btcidr`, `btcusdt` → `BTC-IDR`, `BTC-USDT` and others)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `<symbol>@aggTrade` | trade |
| `<symbol>@depth20@1000ms` | orderbook (snapshot, 20 levels) |
| `<symbol>@miniTicker` | ticker |

Sample (2026-12-18, 10:00 UTC hour): 68,208 rows, 0 rows not normalized.

## Collection and envelope

- File name: `tokocrypto_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Binance-style combined streams `{"stream","data"}`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `a` / `p` / `q` / `T` | trade_id / price / base_qty / event_ts_us |
| `m` (the buyer is the maker): true → sell, false → buy | side |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `lastUpdateId` | seq_start, seq_end |
| `bids` / `asks` | levels |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `c`, `o`, `h`, `l` / `v` / `q` | last_px, open_24h, high_24h, low_24h / vol_24h_base / turnover_24h_quote |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797638400000,"us":1797638400000000,"v":"tokocrypto","c":"btc","m":{"stream":"btcidr@aggTrade","data":{"s":"BTCIDR","a":8,"p":"10","q":"2","m":false,"T":1797638400000}}}
```

```json
{"record_type":"trade","exchange":"tokocrypto","market_type":"spot","symbol":"BTC-IDR","raw_symbol":"BTCIDR","recv_ts_ns":1797638400000000000,"event_ts_us":1797638400000000,"recv_seq":19,"sub_idx":0,"trade_id":"8","price":"10","base_qty":"2","quote_qty":"20","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797638400000,"us":1797638400000000,"v":"tokocrypto","c":"btc","m":{"stream":"btcidr@depth20@1000ms","data":{"lastUpdateId":7,"bids":[["10","2"]],"asks":[]}}}
```

```json
{"record_type":"orderbook","exchange":"tokocrypto","market_type":"spot","symbol":"BTC-IDR","raw_symbol":"BTCIDR","recv_ts_ns":1797638400000000000,"event_ts_us":1797638400000000,"recv_seq":18,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":7,"seq_end":7,"bids":[["10","2"]],"asks":[]}
```

**spot · ticker**

```json
{"r":1797443029465,"us":1797443029465543,"v":"tokocrypto","c":"btc","m":{"stream":"btcidr@miniTicker","data":{"e":"24hrMiniTicker","E":1797443029460,"s":"BTCIDR","c":"793649713.00","o":"830806237.00","h":"843871726.00","l":"786931533.00","v":"13.54048000","q":"10905119432.44"}}}
```

```json
{"record_type":"ticker","exchange":"tokocrypto","market_type":"spot","symbol":"BTC-IDR","raw_symbol":"BTCIDR","recv_ts_ns":1797443029465543000,"event_ts_us":1797443029460000,"recv_seq":12,"sub_idx":0,"last_px":"793649713.00","open_24h":"830806237.00","high_24h":"843871726.00","low_24h":"786931533.00","vol_24h_base":"13.54048000","turnover_24h_quote":"10905119432.44","window_type":"rolling_24h"}
```
<!-- /samples -->

## Known limits

- That `m` sets the side was checked against the 1-second book just before each trade (about 91% on the expected side; the rest is the book moving within the second). The ticker's `q` / `v` is near the price, so `v` is the base volume.
- Book rows carry no exchange time (the receive time is used).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- There is no subscribe message; the address names the streams.
- The built-in collector takes trades of every rupiah (IDR) pair and of Tokocrypto's own pairs. The other pairs in the exchange's list are Binance's markets and are left out, except `btcusdt`. Books and tickers are taken for `btcidr` and `btcusdt` only.
- We found no stream limit in the exchange's documents. On 2026-12-29 all 46 pairs were asked in one address and none was refused.
- The collector reconnects after 75 seconds without data.
- The book comes once a second as the whole top 20 levels, so each message can be read without the one before. The pair is named only in `stream`.
- The list writes pairs as `BTC_IDR`, the streams as `btcidr`.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 17% | 8.2% | 100% | 8.6% | 2.8% | 2.3% | 2.3% | 7.3× smaller |
| order book | 40.7 MB | 16% | 7.2% | 100% | 7.1% | 3.8% | 3.1% | 3.1% | 5.2× smaller |
| trades | 54.1 MB | 16% | 8.4% | 100% | 8.7% | 1.8% | 1.5% | 1.4% | 11× smaller |
| ticker | 5.22 MB | 21% | 12% | 100% | 12% | 5.1% | 4.1% | 4.1% | 5.2× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 16.9 | 0.12 | 123 | 0.06 | 336 |
| Parquet zstd | 8.24 | 0.20 | 126 | 0.08 | 334 |
| WSVault level 1 | 100 | 0.72 | 280 | 0.49 | 203 |
| WSVault level 2 | 8.57 | 1.5 | 215 | 0.54 | 223 |
| WSVault level 3 | 2.78 | 4.5 | 322 | 0.95 | 290 |
| WSVault level 4 | 2.32 | 16.0 | 347 | 0.92 | 299 |
| WSVault level 5 | 2.28 | 67.7 | 324 | 0.86 | 259 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack tokocrypto_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o tokocrypto.wsvault
wsvault read --summary tokocrypto.wsvault
wsvault read tokocrypto.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("tokocrypto.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('tokocrypto.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```

Depth and trade records use uppercase `raw_symbol` (BTCIDR) and canonical `symbol` (BTC-IDR).
