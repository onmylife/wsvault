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

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797442231699,"us":1797442231699232,"v":"backpack","c":"btc","m":{"data":{"E":1797442231694058,"T":1797442231693000,"a":"88015480654","b":"88015480182","e":"trade","m":true,"p":"42866.3","q":"0.00002","s":"BTC_USDC_PERP","t":101539015},"stream":"trade.BTC_USDC_PERP"}}
```

```json
{"record_type":"trade","exchange":"backpack","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC_USDC_PERP","recv_ts_ns":1797442231699232000,"event_ts_us":1797442231693000,"recv_seq":15,"sub_idx":0,"trade_id":"101539015","price":"42866.3","base_qty":"0.00002","quote_qty":"0.857326","side":-1,"is_snapshot":false}
```

**perp · bbo**

```json
{"r":1797442219124,"us":1797442219124659,"v":"backpack","c":"btc","m":{"data":{"A":"0.21770","B":"0.15747","E":1797442219044375,"T":1797442219044151,"a":"42844.2","b":"42844.1","e":"bookTicker","s":"BTC_USDC_PERP","u":8974232096},"stream":"bookTicker.BTC_USDC_PERP"}}
```

```json
{"record_type":"bbo","exchange":"backpack","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC_USDC_PERP","recv_ts_ns":1797442219124659000,"event_ts_us":1797442219044151,"recv_seq":0,"sub_idx":0,"bid_px":"42844.1","bid_qty":"0.15747","ask_px":"42844.2","ask_qty":"0.21770","mid_px":"42844.15","spread":"0.1","update_id":8974232096}
```

**perp · orderbook**

```json
{"r":1797442219125,"us":1797442219125388,"v":"backpack","c":"btc","m":{"data":{"E":1797442219073634,"T":1797442219061359,"U":8974232073,"a":[["42844.2","0.21770"],["42845.8","0.02661"],"… 2 more"],"b":[["41558.8","0.00490"],["42839.5","0.00000"],"… 5 more"],"e":"depth","s":"BTC_USDC_PERP","u":8974232100},"stream":"depth.200ms.BTC_USDC_PERP"}}
```

```json
{"record_type":"orderbook","exchange":"backpack","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC_USDC_PERP","recv_ts_ns":1797442219125388000,"event_ts_us":1797442219061359,"recv_seq":2,"sub_idx":0,"is_snapshot":false,"seq_start":8974232073,"seq_end":8974232100,"bids":[["42840.5","0.04933"],["42840.4","0.01750"],"… 5 more"],"asks":[["42844.2","0.21770"],["42845.8","0.02661"],"… 2 more"]}
```

**perp · derivative**

```json
{"r":1797442277067,"us":1797442277067441,"v":"backpack","c":"btc","m":{"data":{"E":1797442277062503,"e":"openInterest","o":"187.99058000000000000000000000","s":"BTC_USDC_PERP"},"stream":"openInterest.BTC_USDC_PERP"}}
```

```json
{"record_type":"derivative","exchange":"backpack","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC_USDC_PERP","recv_ts_ns":1797442277067441000,"event_ts_us":1797442277062503,"recv_seq":28,"sub_idx":0,"sub_event":"open_interest","open_interest_base":"187.99058000000000000000000000"}
```

**perp · candle**

```json
{"r":1797442260364,"us":1797442260364458,"v":"backpack","c":"btc","m":{"data":{"E":1797442260358779,"e":"kline","s":"BTC_USDC_PERP","T":"2026-12-16T17:31:00","X":true,"c":"42838.3","h":"42875.0","l":"42838.3","n":3,"o":"42866.3","t":"2026-12-16T17:30:00","v":"0.00524"},"stream":"kline.1m.BTC_USDC_PERP"}}
```

```json
{"record_type":"candle","exchange":"backpack","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC_USDC_PERP","recv_ts_ns":1797442260364458000,"event_ts_us":1797442260358779,"recv_seq":27,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797442200000000,"open":"42866.3","high":"42875.0","low":"42838.3","close":"42838.3","vol_base":"0.00524","trade_count":3,"is_closed":true}
```

**spot · trade**

```json
{"r":1797442246599,"us":1797442246599711,"v":"backpack","c":"btc","m":{"data":{"E":1797442246595040,"T":1797442246593000,"a":"88015521773","b":"88015518515","e":"trade","m":true,"p":"42868.6","q":"0.00311","s":"BTC_USDC","t":14500922},"stream":"trade.BTC_USDC"}}
```

```json
{"record_type":"trade","exchange":"backpack","market_type":"spot","symbol":"BTC-USDC","raw_symbol":"BTC_USDC","recv_ts_ns":1797442246599711000,"event_ts_us":1797442246593000,"recv_seq":24,"sub_idx":0,"trade_id":"14500922","price":"42868.6","base_qty":"0.00311","quote_qty":"133.321346","side":-1,"is_snapshot":false}
```

**spot · bbo**

```json
{"r":1797442219125,"us":1797442219125349,"v":"backpack","c":"btc","m":{"data":{"A":"0.37535","B":"0.01772","E":1797442219054705,"T":1797442219054467,"a":"42854.8","b":"42854.7","e":"bookTicker","s":"BTC_USDC","u":4909456629},"stream":"bookTicker.BTC_USDC"}}
```

```json
{"record_type":"bbo","exchange":"backpack","market_type":"spot","symbol":"BTC-USDC","raw_symbol":"BTC_USDC","recv_ts_ns":1797442219125349000,"event_ts_us":1797442219054467,"recv_seq":1,"sub_idx":0,"bid_px":"42854.7","bid_qty":"0.01772","ask_px":"42854.8","ask_qty":"0.37535","mid_px":"42854.75","spread":"0.1","update_id":4909456629}
```

**spot · orderbook**

```json
{"r":1797442219125,"us":1797442219125413,"v":"backpack","c":"btc","m":{"data":{"E":1797442219073742,"T":1797442219065446,"U":4909456619,"a":[["42856.5","0.00000"],["42857.9","0.00341"],"… 9 more"],"b":[["42842.7","0.00000"],["42854.7","0.01772"]],"e":"depth","s":"BTC_USDC","u":4909456633},"stream":"depth.200ms.BTC_USDC"}}
```

```json
{"record_type":"orderbook","exchange":"backpack","market_type":"spot","symbol":"BTC-USDC","raw_symbol":"BTC_USDC","recv_ts_ns":1797442219125413000,"event_ts_us":1797442219065446,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"seq_start":4909456619,"seq_end":4909456633,"bids":[["42854.7","0.01772"],["42842.7","0.00000"]],"asks":[["42856.5","0.00000"],["42857.9","0.00341"],"… 9 more"]}
```

**spot · candle**

```json
{"r":1797590520973,"us":1797590520973224,"v":"backpack","c":"spot","m":{"data":{"E":1797590520968227,"e":"kline","s":"BTC_USDC","T":"2026-12-18T10:42:00","X":true,"c":null,"h":null,"l":null,"n":0,"o":null,"t":"2026-12-18T10:41:00","v":null},"stream":"kline.1m.BTC_USDC"}}
```

```json
{"record_type":"candle","exchange":"backpack","market_type":"spot","symbol":"BTC-USDC","raw_symbol":"BTC_USDC","recv_ts_ns":1797590520973224000,"event_ts_us":1797590520968227,"recv_seq":36,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797590460000000,"trade_count":0,"is_closed":true}
```
<!-- /samples -->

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

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 28% | 16% | 100% | 16% | 5.5% | 4.7% | 4.5% | 6.0× smaller |
| spot, order book | 68.8 MB | 30% | 18% | 100% | 17% | 6.3% | 5.3% | 5.3% | 5.7× smaller |
| spot, trades | 3.27 MB | 29% | 17% | 100% | 15% | 5.3% | 4.4% | 4.4% | 6.6× smaller |
| spot, best bid/ask | 25.8 MB | 18% | 10% | 100% | 11% | 3.1% | 2.7% | 2.7% | 6.8× smaller |
| spot, candles | 2.17 MB | 13% | 7.2% | 100% | 6.2% | 1.7% | 1.4% | 1.4% | 9.4× smaller |
| **perpetual, all channels** | 100.0 MB | 27% | 15% | 100% | 15% | 5.6% | 4.8% | 4.7% | 5.7× smaller |
| perpetual, order book | 49.2 MB | 32% | 19% | 100% | 19% | 7.4% | 6.2% | 6.2% | 5.2× smaller |
| perpetual, trades | 4.66 MB | 26% | 15% | 100% | 14% | 5.1% | 4.1% | 4.1% | 6.3× smaller |
| perpetual, best bid/ask | 43.3 MB | 17% | 9.6% | 100% | 9.8% | 3.0% | 2.6% | 2.6% | 6.6× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 28.1 | 0.21 | 163 | 0.06 | 314 |
| Parquet zstd | 16.1 | 0.31 | 164 | 0.12 | 270 |
| WSVault level 1 | 100 | 0.75 | 261 | 0.42 | 202 |
| WSVault level 2 | 15.8 | 1.6 | 206 | 0.57 | 218 |
| WSVault level 3 | 5.54 | 6.1 | 510 | 0.72 | 428 |
| WSVault level 4 | 4.66 | 16.2 | 396 | 0.67 | 282 |
| WSVault level 5 | 4.48 | 67.4 | 402 | 0.61 | 281 |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 27.2 | 0.21 | 125 | 0.07 | 315 |
| Parquet zstd | 15.4 | 0.33 | 139 | 0.11 | 309 |
| WSVault level 1 | 100 | 0.83 | 250 | 0.57 | 202 |
| WSVault level 2 | 15.2 | 1.4 | 186 | 0.58 | 218 |
| WSVault level 3 | 5.60 | 7.2 | 425 | 0.79 | 391 |
| WSVault level 4 | 4.80 | 25.2 | 354 | 1.1 | 276 |
| WSVault level 5 | 4.68 | 100.0 | 358 | 0.75 | 288 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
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
