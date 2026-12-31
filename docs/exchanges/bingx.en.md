# BingX

Exchange name in archives and options: `bingx` · Markets: spot, USDT-M perp

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `SYM@trade` | trade |
| `SYM@bookTicker` | bbo |
| `SYM@depthN` | orderbook (snapshot) |
| `SYM@ticker` | ticker |
| `SYM@markPrice` | derivative |
| `SYM@kline_*` | candle |
| `SYM@lastPrice`, `ping`, replies | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `bingx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- The collector stores the gunzipped JSON `{"code","dataType":"SYM@kind","data"}`. The market comes from the file name.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` / `t` / `T` | price / base_qty / trade_id / event_ts_us |
| `m` (buyer is maker) | side on perps; 0 on spot |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `c`, `L`, `B` `b`, `A` `a`, `h`, `l`, `v`, `q` | ticker fields |
| `o` | open_24h, only when `O` is one day before `E`; otherwise `null` |

**candle**

| Exchange field | Canonical field |
|---|---|
| perp `[{o,h,l,c,v,T}]`, spot `K{t,o,h,l,c,v,q,n}` | candle fields |

**bbo** (`SYM@bookTicker`)

| Exchange field | Canonical field |
|---|---|
| `b` / `B`, `a` / `A` | bid / ask |
| `u` | update_id |
| `T`, else `E` | event_ts_us |

**orderbook** (`SYM@depthN`)

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` `[price, qty]` | snapshot, depth_limit N |
| `ts`, else `timestamp` | event_ts_us |

**derivative** (`SYM@markPrice`)

| Exchange field | Canonical field |
|---|---|
| `p` | mark_px |
| `E` | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797432407603,"local_ts_us":1797432407603763,"m":{"code":0,"dataType":"ETH-USDT@trade","data":[{"t":"595044688","q":"0.02","p":"1344.92","T":1797432407415,"m":true,"s":"ETH-USDT"}]}}
```

```json
{"record_type":"trade","exchange":"bingx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407603763000,"event_ts_us":1797432407415000,"recv_seq":20,"sub_idx":0,"trade_id":"595044688","price":"1344.92","base_qty":"0.02","quote_qty":"26.8984","side":-1,"is_snapshot":false}
```

**perp · bbo**

```json
{"r":1797432407467,"local_ts_us":1797432407467962,"m":{"code":0,"dataType":"ETH-USDT@bookTicker","data":{"e":"bookTicker","u":370280499,"E":1797432407420,"T":1797432407311,"s":"ETH-USDT","b":"1344.92","B":"48.50","a":"1344.93","A":"375.13"}}}
```

```json
{"record_type":"bbo","exchange":"bingx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407467962000,"event_ts_us":1797432407311000,"recv_seq":9,"sub_idx":0,"bid_px":"1344.92","bid_qty":"48.50","ask_px":"1344.93","ask_qty":"375.13","mid_px":"1344.925","spread":"0.01","update_id":370280499}
```

**perp · orderbook**

```json
{"r":1797432407511,"local_ts_us":1797432407511071,"m":{"code":0,"dataType":"ETH-USDT@depth20@100ms","ts":1797432407465,"data":{"bids":[["1344.92","48.50"],["1344.90","0.20"],"… 18 more"],"asks":[["1344.93","375.13"],["1344.94","74.98"],"… 18 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"bingx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407511071000,"event_ts_us":1797432407465000,"recv_seq":11,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[["1344.92","48.50"],["1344.90","0.20"],"… 18 more"],"asks":[["1344.93","375.13"],["1344.94","74.98"],"… 18 more"]}
```

**perp · ticker**

```json
{"r":1797432407511,"local_ts_us":1797432407511222,"m":{"code":0,"dataType":"ETH-USDT@ticker","data":{"e":"24hTicker","E":1797432407465,"s":"ETH-USDT","p":"1.98","P":"0.15","c":"1344.92","L":"0.02","h":"1421.89","l":"1332.99","v":"287877.83","q":"397996853.28","o":"1342.94","O":1797432228790,"C":1797432407389,"A":"1345.40","a":"291.41","B":"1344.92","b":"48.50"}}}
```

```json
{"record_type":"ticker","exchange":"bingx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407511222000,"event_ts_us":1797432407465000,"recv_seq":12,"sub_idx":0,"last_px":"1344.92","last_qty":"0.02","bid_px":"1344.92","bid_qty":"48.50","ask_px":"1345.40","ask_qty":"291.41","high_24h":"1421.89","low_24h":"1332.99","vol_24h_base":"287877.83","turnover_24h_quote":"397996853.28","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1797432407589,"local_ts_us":1797432407589779,"m":{"code":0,"dataType":"BTC-USDT@markPrice","data":{"e":"markPriceUpdate","E":1797432407296,"s":"BTC-USDT","p":"43547.2"}}}
```

```json
{"record_type":"derivative","exchange":"bingx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797432407589779000,"event_ts_us":1797432407296000,"recv_seq":15,"sub_idx":0,"sub_event":"mark_funding","mark_px":"43547.2"}
```

**perp · candle**

```json
{"r":1797432407279,"local_ts_us":1797432407279106,"m":{"code":0,"dataType":"ETH-USDT@kline_1m","s":"ETH-USDT","data":[{"c":"1344.95","o":"1342.65","h":"1344.95","l":"1342.11","v":"122.47","T":1797432360000}]}}
```

```json
{"record_type":"candle","exchange":"bingx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407279106000,"event_ts_us":1797432407279106,"recv_seq":6,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1342.65","high":"1344.95","low":"1342.11","close":"1344.95","vol_base":"122.47"}
```

**spot · trade**

```json
{"r":1797432408230,"local_ts_us":1797432408230115,"m":{"code":0,"data":{"E":1797432408189,"T":1797432408135,"e":"trade","m":true,"p":"1345.60","q":"0.25","s":"ETH-USDT","t":"241261002"},"dataType":"ETH-USDT@trade","success":true,"timestamp":1797432408189}}
```

```json
{"record_type":"trade","exchange":"bingx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432408230115000,"event_ts_us":1797432408135000,"recv_seq":18,"sub_idx":0,"trade_id":"241261002","price":"1345.60","base_qty":"0.25","quote_qty":"336.4","side":0,"is_snapshot":false}
```

**spot · bbo**

```json
{"r":1797432407257,"local_ts_us":1797432407257248,"m":{"code":0,"data":{"A":"0.1278","B":"0.1989","E":1797432407216,"a":"1345.62","b":"1345.60","e":"bookTicker","s":"ETH-USDT"},"dataType":"ETH-USDT@bookTicker","success":true,"timestamp":1797432407216}}
```

```json
{"record_type":"bbo","exchange":"bingx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407257248000,"event_ts_us":1797432407216000,"recv_seq":4,"sub_idx":0,"bid_px":"1345.60","bid_qty":"0.1989","ask_px":"1345.62","ask_qty":"0.1278","mid_px":"1345.61","spread":"0.02"}
```

**spot · orderbook**

```json
{"r":1797432407863,"local_ts_us":1797432407863664,"m":{"code":0,"data":{"asks":[["1346.23","7.2168"],["1346.22","12.3821"],"… 18 more"],"bids":[["1345.60","0.0007"],["1345.24","0.0071"],"… 18 more"],"lastUpdateId":22434002430},"dataType":"ETH-USDT@depth20","success":true,"timestamp":1797432407822}}
```

```json
{"record_type":"orderbook","exchange":"bingx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407863664000,"event_ts_us":1797432407822000,"recv_seq":11,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[["1345.60","0.0007"],["1345.24","0.0071"],"… 18 more"],"asks":[["1345.61","0.2961"],["1345.97","20.5465"],"… 18 more"]}
```

**spot · ticker**

```json
{"r":1797432410092,"local_ts_us":1797432410092324,"m":{"code":0,"timestamp":1797432410050,"dataType":"ETH-USDT@ticker","data":{"e":"24hTicker","E":1797432410049,"s":"ETH-USDT","p":-44.19,"P":"-3.18%","o":1390.17,"h":1422.60,"l":1333.95,"c":1345.98,"v":18238.76,"q":25335188.35,"O":1797346010049,"C":1797432410049,"A":1345.63,"a":0.0003,"B":1345.62,"b":0.346}}}
```

```json
{"record_type":"ticker","exchange":"bingx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432410092324000,"event_ts_us":1797432410049000,"recv_seq":38,"sub_idx":0,"last_px":"1345.98","bid_px":"1345.62","bid_qty":"0.346","ask_px":"1345.63","ask_qty":"0.0003","open_24h":"1390.17","high_24h":"1422.60","low_24h":"1333.95","vol_24h_base":"18238.76","turnover_24h_quote":"25335188.35","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797432408199,"local_ts_us":1797432408199891,"m":{"code":0,"data":{"E":1797432408158,"K":{"T":1797432419999,"c":"1345.607","h":"1345.607","i":"1min","l":"1342.922","n":64,"o":"1343.3","q":"14197.906317","s":"ETH-USDT","t":1797432360000,"v":"10.564500000000000000"},"e":"kline","s":"ETH-USDT"},"dataType":"ETH-USDT@kline_1min","success":true,"timestamp":1797432408158}}
```

```json
{"record_type":"candle","exchange":"bingx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432408199891000,"event_ts_us":1797432408158000,"recv_seq":17,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1343.3","high":"1345.607","low":"1342.922","close":"1345.607","vol_base":"10.564500000000000000","turnover_quote":"14197.906317","trade_count":64}
```
<!-- /samples -->

## Known limits

- Spot trade sides: the data does not settle what `m` means on spot, so `side` is 0.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The built-in collector takes perps only. The address is `wss://open-api-swap.bingx.com/swap-market`. Messages arrive compressed with gzip.
- The exchange sends a ping that must be answered. The collector sends none of its own.

| Channel | Symbols |
|---|---|
| `@trade` | every contract open for trading (1,310 on 15 connections, 2026-12-29) |
| `@depth20@500ms` | the USDT contracts of BTC, ETH, SOL, XRP |
| `@ticker`, `@kline_1m` | BTC-USDT |

- We found no documented limit on connections or subscriptions. The collector puts 100 symbols on a connection, sends subscriptions 0.05 seconds apart and opens connections 1 second apart. These values are our own choice.
- `depth20` is the whole top 20 every time, not changes.

Traps in the data:

- On perps `o` of `ticker` is the price of 1–3 minutes ago, not of 24 hours ago. `open_24h` is therefore left empty.
- 1-minute candles matched the trades of their minute in only 38.17% of cases (2026-12-24). Do not use them to judge whether trades are missing.

## History

- Perp candles: 1m, 3m, 5m, 15m, 30m, 1h, 4h, 1d, 1w and 1M. One answer gives 1,000, read backwards from the end. WSVault asks from 2020-01-01 on.
- The answer does not name the symbol. Only the file name does.
- WSVault does not download spot candles.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 26% | 13% | 100% | 12% | 3.4% | 2.9% | 2.9% | 8.9× smaller |
| order book | 19.6 MB | 22% | 10% | 100% | 9.9% | 4.4% | 3.7% | 3.7% | 5.9× smaller |
| trades | 79.1 MB | 24% | 14% | 100% | 12% | 3.2% | 2.8% | 2.7% | 8.6× smaller |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 26.2 | 0.20 | 123 | 0.10 | 325 |
| Parquet zstd | 13.3 | 0.36 | 121 | 0.19 | 306 |
| WSVault level 1 | 100 | 1.3 | 222 | 0.63 | 203 |
| WSVault level 2 | 12.3 | 2.2 | 168 | 0.70 | 226 |
| WSVault level 3 | 3.42 | 6.5 | 429 | 0.77 | 379 |
| WSVault level 4 | 2.94 | 41.2 | 417 | 0.98 | 378 |
| WSVault level 5 | 2.94 | 33.3 | 437 | 0.86 | 378 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack bingx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o bingx.wsvault
wsvault read --summary bingx.wsvault
wsvault read bingx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bingx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bingx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
