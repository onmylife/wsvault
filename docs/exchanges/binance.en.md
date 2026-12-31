# Binance

Exchange name in archives and options: `binance` · Markets: spot, USDⓈ-M perp, COIN-M perp and delivery futures

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `@aggTrade`, `@trade` | trade |
| `@depthN` (partial book) | orderbook (snapshot) |
| `@depth` (diff) | orderbook (update) |
| `@bookTicker` | bbo |
| collector best-quote rows `{"c","a","as","b","bs","t",…}` (stream `top`) | bbo |
| `!miniTicker@arr` | ticker |
| `!markPrice@arr`, `@markPrice` | derivative (mark_funding) |
| `@forceOrder` | derivative (liquidation) |
| `@kline_*` | candle |
| events other than the above: full `24hrTicker` (`@ticker`), `avgPrice`, rolling-window tickers and any new `e` type; COIN-M `@kline` (volumes in contracts); elements of `!…@arr` arrays other than `24hrMiniTicker` / `markPriceUpdate`. None in the measured data. (`@forceOrder` liquidations *are* normalized, as derivative) | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `binance_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Combined streams: `{"stream":..,"data":..}` inside the collector envelope.
- File prefix `binancef_` means USDⓈ-M (`market: perp`). Symbols with `_PERP` are perp, with a six-digit date `futures`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` | price / base_qty |
| `m` (buyer is maker) | side -1 when true, 1 when false |
| `a` (aggTrade) / `t` (trade) | trade_id |
| `T`, else `E` | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids`/`asks` or `b`/`a` | levels |
| `U` / `u` / `lastUpdateId` | seq_start / seq_end |
| `pu` | seq_prev |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `p` / `i` / `r` / `T` | mark_px / index_px / funding_rate / next_funding_ts_us |
| `o.S` (SELL / BUY) | liq_side 1 (a long closed) / -1 |
| `o.ap`, else `o.p` | liq_px |
| `o.z`, else `o.q` | liq_base_qty (COIN-M counts contracts: `liq_contracts`) |

**ticker (miniTicker)**

| Exchange field | Canonical field |
|---|---|
| `c` / `o` / `h` / `l` | last_px / open_24h / high_24h / low_24h |
| `v` / `q` | vol_24h_base / turnover_24h_quote (COIN-M: `q` is base, turnover null) |

**candle**

| Exchange field | Canonical field |
|---|---|
| `k.t` | open_ts_us |
| `k.o` `h` `l` `c` | OHLC |
| `k.v` / `k.q` / `k.n` / `k.x` | vol_base / turnover_quote / trade_count / is_closed |

**bbo** (`@bookTicker`)

| Exchange field | Canonical field |
|---|---|
| `s` | symbol / raw_symbol |
| `b` / `B` | bid_px / bid_qty (0 → `null` side) |
| `a` / `A` | ask_px / ask_qty |
| `u` | update_id |
| `T`, else `E` | event_ts_us (spot sends neither: receive time) |

**bbo** (collector best-quote rows, stream `top`)

| Row field | Canonical field |
|---|---|
| `c` | symbol / raw_symbol (`SHELLUSDT` → `SHELL-USDT`) |
| `b` / `bs` | bid_px / bid_qty (that side `null` when its price or size is 0) |
| `a` / `as` | ask_px / ask_qty (likewise) |
| (computed) | mid_px / spread, with both sides |
| `t` (ms; `null` on spot) | event_ts_us; the receive time when `null` |
| `tas`, `tbs` | not used (kept in the raw row) |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · orderbook**

```json
{"r":1797303600265,"envelope_version":2,"local_ts_us":1797303600265940,"recv_seq":26261267,"collector_id":"coin-wscol-a1:binance","session_id":"1797240631399804305-424876","conn_epoch":2,"m":{"stream":"wlfiusdt@depth20@1000ms","data":{"lastUpdateId":948634116,"bids":[["0.00630000","4463500.70"],["0.00620000","7642887.10"],"… 18 more"],"asks":[["0.00640000","6877245.40"],["0.00650000","4839582.20"],"… 18 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"binance","market_type":"spot","symbol":"WLFI-USDT","raw_symbol":"WLFIUSDT","recv_ts_ns":1797303600265940000,"event_ts_us":1797303600265940,"recv_seq":9,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":948634116,"seq_end":948634116,"bids":[["0.00630000","4463500.70"],["0.00620000","7642887.10"],"… 18 more"],"asks":[["0.00640000","6877245.40"],["0.00650000","4839582.20"],"… 18 more"]}
```

**perp · trade**

```json
{"r":1797296400021,"envelope_version":2,"local_ts_us":1797296400021469,"recv_seq":66599756,"collector_id":"coin-wscol-a1:binancef","session_id":"1797240632906217315-424910","conn_epoch":1,"m":{"stream":"arusdt@aggTrade","data":{"e":"aggTrade","E":1797296400016,"a":222480437,"s":"ARUSDT","p":"1.811","q":"5.5","nq":"5.5","f":461772812,"l":461772812,"T":1797296399915,"m":true,"st":1}}}
```

```json
{"record_type":"trade","exchange":"binance","market_type":"perp","symbol":"AR-USDT","raw_symbol":"ARUSDT","recv_ts_ns":1797296400021469000,"event_ts_us":1797296399915000,"recv_seq":9,"sub_idx":0,"trade_id":"222480437","price":"1.811","base_qty":"5.5","quote_qty":"9.9605","side":-1,"is_snapshot":false}
```

**spot · ticker**

```json
{"r":1797458405005,"envelope_version":2,"local_ts_us":1797458405005322,"recv_seq":7890043,"collector_id":"coin-wscol-a1:binance","session_id":"1797440353583610813-685087","conn_epoch":1,"m":{"stream":"!miniTicker@arr","data":[{"e":"24hrMiniTicker","E":1797458404014,"s":"BTCUSDT","c":"43979.18000000","o":"45240.60000000","h":"45387.15000000","l":"42507.00000000","v":"35816.20043000","q":"1568253332.00134430"},{"e":"24hrMiniTicker","E":1797458404017,"s":"ETHUSDT","c":"1351.17000000","o":"1399.56000000","h":"1414.79000000","l":"1304.55000000","v":"367549.01560000","q":"499504729.15452400"},"… 90 more"]}}
```

```json
{"record_type":"ticker","exchange":"binance","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797458405005322000,"event_ts_us":1797458404014000,"recv_seq":3,"sub_idx":0,"last_px":"43979.18000000","open_24h":"45240.60000000","high_24h":"45387.15000000","low_24h":"42507.00000000","vol_24h_base":"35816.20043000","turnover_24h_quote":"1568253332.00134430","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797458400038,"envelope_version":2,"local_ts_us":1797458400038599,"recv_seq":7886737,"collector_id":"coin-wscol-a1:binance","session_id":"1797440353583610813-685087","conn_epoch":3,"m":{"stream":"redusdt@kline_1m","data":{"e":"kline","E":1797458400030,"s":"REDUSDT","k":{"t":1797458340000,"T":1797458399999,"s":"REDUSDT","i":"1m","f":21813677,"L":21813679,"o":"0.07550000","c":"0.07560000","h":"0.07560000","l":"0.07550000","v":"2084.00000000","n":3,"x":true,"q":"157.40897000","V":"2084.00000000","Q":"157.40897000","B":"0"}}}}
```

```json
{"record_type":"candle","exchange":"binance","market_type":"spot","symbol":"RED-USDT","raw_symbol":"REDUSDT","recv_ts_ns":1797458400038599000,"event_ts_us":1797458400030000,"recv_seq":2,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797458340000000,"open":"0.07550000","high":"0.07560000","low":"0.07550000","close":"0.07560000","vol_base":"2084.00000000","turnover_quote":"157.40897000","trade_count":3,"is_closed":true}
```

**futures · ticker**

```json
{"r":1797458419232,"envelope_version":2,"local_ts_us":1797458419232832,"recv_seq":22854151,"collector_id":"coin-wscol-a1:binancef","session_id":"1797440354334051085-685096","conn_epoch":1,"m":{"stream":"!miniTicker@arr","data":[{"e":"24hrMiniTicker","E":1797458419220,"s":"XANUSDT","ps":"XANUSDT","c":"0.0088470","o":"0.0088340","h":"0.0092240","l":"0.0078010","v":"383699794","q":"3310167.4589900","st":1},{"e":"24hrMiniTicker","E":1797458418324,"s":"ETHUSD_261225","ps":"ETHUSD","c":"1349.57","o":"1397.25","h":"1412.44","l":"1303.00","v":"333922","q":"2470.67","st":2},"… 157 more"]}}
```

```json
{"record_type":"ticker","exchange":"binance","market_type":"futures","symbol":"ETH-USD-261225","raw_symbol":"ETHUSD_261225","recv_ts_ns":1797458419232832000,"event_ts_us":1797458418324000,"recv_seq":3,"sub_idx":1,"last_px":"1349.57","open_24h":"1397.25","high_24h":"1412.44","low_24h":"1303.00","vol_24h_base":"2470.67","window_type":"rolling_24h"}
```

**perp · ticker**

```json
{"r":1797458419232,"envelope_version":2,"local_ts_us":1797458419232832,"recv_seq":22854151,"collector_id":"coin-wscol-a1:binancef","session_id":"1797440354334051085-685096","conn_epoch":1,"m":{"stream":"!miniTicker@arr","data":[{"e":"24hrMiniTicker","E":1797458419220,"s":"XANUSDT","ps":"XANUSDT","c":"0.0088470","o":"0.0088340","h":"0.0092240","l":"0.0078010","v":"383699794","q":"3310167.4589900","st":1},{"e":"24hrMiniTicker","E":1797458418324,"s":"ETHUSD_261225","ps":"ETHUSD","c":"1349.57","o":"1397.25","h":"1412.44","l":"1303.00","v":"333922","q":"2470.67","st":2},"… 157 more"]}}
```

```json
{"record_type":"ticker","exchange":"binance","market_type":"perp","symbol":"XAN-USDT","raw_symbol":"XANUSDT","recv_ts_ns":1797458419232832000,"event_ts_us":1797458419220000,"recv_seq":3,"sub_idx":0,"last_px":"0.0088470","open_24h":"0.0088340","high_24h":"0.0092240","low_24h":"0.0078010","vol_24h_base":"383699794","turnover_24h_quote":"3310167.4589900","window_type":"rolling_24h"}
```

**perp · candle**

```json
{"r":1797458400022,"envelope_version":2,"local_ts_us":1797458400022865,"recv_seq":22827939,"collector_id":"coin-wscol-a1:binancef","session_id":"1797440354334051085-685096","conn_epoch":3,"m":{"stream":"dataipusdt@kline_1m","data":{"e":"kline","E":1797458400012,"s":"DATAIPUSDT","k":{"t":1797458340000,"T":1797458399999,"s":"DATAIPUSDT","i":"1m","f":7174245,"L":7174270,"o":"0.0583600","c":"0.0583100","h":"0.0583600","l":"0.0582900","v":"6967","n":26,"x":true,"q":"406.3176300","V":"226","Q":"13.1848100","B":"0"}}}}
```

```json
{"record_type":"candle","exchange":"binance","market_type":"perp","symbol":"DATAIP-USDT","raw_symbol":"DATAIPUSDT","recv_ts_ns":1797458400022865000,"event_ts_us":1797458400012000,"recv_seq":2,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797458340000000,"open":"0.0583600","high":"0.0583600","low":"0.0582900","close":"0.0583100","vol_base":"6967","turnover_quote":"406.3176300","trade_count":26,"is_closed":true}
```

**futures · candle**

```json
{"r":1798551603018,"us":1798551603018239,"v":"binance","c":"candle1","m":{"stream":"btcusdt_270625@kline_1m","data":{"e":"kline","E":1798551603000,"s":"BTCUSDT_270625","k":{"t":1798551540000,"T":1798551599999,"s":"BTCUSDT_270625","i":"1m","f":33079,"L":33079,"o":"49222.7","c":"49222.7","h":"49222.7","l":"49222.7","v":"0.001","n":1,"x":true,"q":"49.2227","V":"0","Q":"0","B":"0"}}}}
```

```json
{"record_type":"candle","exchange":"binance","market_type":"futures","symbol":"BTC-USDT-270625","raw_symbol":"BTCUSDT_270625","recv_ts_ns":1798551603018239000,"event_ts_us":1798551603000000,"recv_seq":2,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1798551540000000,"open":"49222.7","high":"49222.7","low":"49222.7","close":"49222.7","vol_base":"0.001","turnover_quote":"49.2227","trade_count":1,"is_closed":true}
```

**perp · orderbook**

```json
{"r":1798551606771,"us":1798551606771904,"v":"binance","c":"depth1","m":{"stream":"aaveusdc@depth20@500ms","data":{"e":"depthUpdate","E":1798551606766,"T":1798551606562,"s":"AAVEUSDC","ps":"AAVEUSDC","U":12574601287193,"u":12574601330651,"pu":12574601283278,"b":[["94.810","0.2"],["94.800","0.7"],"… 18 more"],"a":[["94.830","1.0"],["94.840","0.7"],"… 18 more"],"st":1}}}
```

```json
{"record_type":"orderbook","exchange":"binance","market_type":"perp","symbol":"AAVE-USDC","raw_symbol":"AAVEUSDC","recv_ts_ns":1798551606771904000,"event_ts_us":1798551606562000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":12574601287193,"seq_end":12574601330651,"seq_prev":12574601283278,"bids":[["94.810","0.2"],["94.800","0.7"],"… 18 more"],"asks":[["94.830","1.0"],["94.840","0.7"],"… 18 more"]}
```

**perp · derivative**

```json
{"r":1798551607120,"us":1798551607120518,"v":"binance","c":"trade1","m":{"stream":"!forceOrder@arr","data":{"e":"forceOrder","E":1798551607115,"o":{"s":"BTWUSDT","S":"SELL","o":"LIMIT","f":"IOC","q":"100","p":"0.4362000","ap":"0.4580000","X":"FILLED","l":"100","z":"100","T":1798551606108,"ps":"BTWUSDT","st":1}}}}
```

```json
{"record_type":"derivative","exchange":"binance","market_type":"perp","symbol":"BTW-USDT","raw_symbol":"BTWUSDT","recv_ts_ns":1798551607120518000,"event_ts_us":1798551606108000,"recv_seq":1,"sub_idx":0,"sub_event":"liquidation","liq_side":1,"liq_px":"0.4580000","liq_base_qty":"100"}
```

**spot · trade**

```json
{"r":1798529782975,"us":1798529782975417,"v":"binance","c":"trade1","m":{"stream":"montry@aggTrade","data":{"e":"aggTrade","E":1798529782970,"s":"MONTRY","a":198260,"p":"0.47050000","q":"37672.00","f":227361,"l":227362,"T":1798529782970,"m":true,"M":true}}}
```

```json
{"record_type":"trade","exchange":"binance","market_type":"spot","symbol":"MON-TRY","raw_symbol":"MONTRY","recv_ts_ns":1798529782975417000,"event_ts_us":1798529782970000,"recv_seq":0,"sub_idx":0,"trade_id":"198260","price":"0.47050000","base_qty":"37672.00","quote_qty":"17724.676","side":-1,"is_snapshot":false}
```
<!-- /samples -->

## Known limits

- COIN-M klines (volumes in contracts) and monthly (`1M`) klines are not normalized (raw rows kept losslessly).
- Partial depth rows of spot carry no exchange time: `event_ts_us` is the receive time. Futures rows use `T`.
- COIN-M liquidation sizes are contracts (100 USD each for BTC, 10 USD for the others). They go to `liq_contracts`; `liq_base_qty` is null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- Spot uses `wss://stream.binance.com:9443/stream`. Futures are split by channel: trades, candles, mark prices and liquidations at `wss://fstream.binance.com/market/stream`, order books at `wss://fstream.binance.com/public/stream`.
- The built-in collector asks for every symbol with the status `TRADING` (2026-12-28: 1,389 spot, 838 futures).
- For each symbol it takes `@aggTrade`, `@kline_1m` and 20 book levels: `@depth20@1000ms` on spot, `@depth20@500ms` on futures.
- It also takes the streams that cover all symbols at once: `!miniTicker@arr`, and for futures `!markPrice@arr@1s` and `!forceOrder@arr`. The futures arrays also hold COIN-M symbols.
- One connection holds up to 1,000 streams, one subscribe request up to 200.
- The server often closes connections itself: one book connection was closed 99 times in 8 days. The collector waits about 30 s at most before it connects again; after a 429 or 418 it waits at least 60 s.
- Book messages may have no symbol inside. Keep the outer `stream` name with them.
- `@depth20` of futures is named `depthUpdate`, but it is a full snapshot, not a change.
- The same coin can have different names and units on spot and futures (`PEPEUSDT` and `1000PEPEUSDT`).

## History

- The public archive `data.binance.vision` holds files. Trades of spot and USDⓈ-M come one file a day, candles (1, 5 and 15 minutes, 1 and 4 hours, day, week, month) one file a month. Where a monthly file is missing, daily files are used.
- The oldest candles are from 2017. Months before a listing answer 404, so read the file listing first.
- Delisted symbols stay in the archive (`XMRUSDT`, `SRMUSDT`, `MCOBTC`).
- Some monthly files are 0 bytes long.
- Listings read too fast answer 503 `Slow Down`. wsvault waits 15 s and doubles the wait each time.
- Open interest and long/short ratios of perps are in daily files with 5-minute steps (`metrics`). REST gives only the latest 30 days.
- The archive has no past liquidations. What is not collected live is lost.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 31% | 14% | 100% | 14% | 5.2% | 3.9% | 3.9% | 7.9× smaller |
| spot, order book | 42.2 MB | 37% | 16% | 100% | 15% | 5.9% | 5.0% | 5.0% | 7.3× smaller |
| spot, trades | 31.0 MB | 22% | 11% | 100% | 11% | 3.1% | 2.5% | 2.5% | 8.7× smaller |
| spot, candles | 26.0 MB | 23% | 11% | 100% | 9.1% | 3.7% | 3.0% | 3.0% | 7.7× smaller |
| **perpetual, all channels** | 99.9 MB | 26% | 13% | 100% | 12% | 3.2% | 2.7% | 2.7% | 9.8× smaller |
| perpetual, order book | 7.21 MB | 40% | 18% | 100% | 18% | 7.5% | 6.5% | 6.5% | 6.2× smaller |
| perpetual, trades | 58.0 MB | 20% | 10% | 100% | 10% | 2.4% | 1.8% | 1.8% | 11× smaller |
| perpetual, funding, open interest | 20.4 MB | 28% | 7.0% | 100% | 7.0% | 3.6% | 3.0% | 3.0% | 9.6× smaller |
| perpetual, candles | 13.9 MB | 32% | 14% | 100% | 12% | 4.7% | 4.0% | 4.0% | 8.0× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 30.6 | 0.29 | 129 | 0.09 | 333 |
| Parquet zstd | 14.3 | 0.38 | 130 | 0.16 | 318 |
| WSVault level 1 | 100 | 1.3 | 242 | 0.61 | 137 |
| WSVault level 2 | 13.6 | 4.0 | 118 | 0.86 | 219 |
| WSVault level 3 | 5.17 | 12.7 | 308 | 0.88 | 340 |
| WSVault level 4 | 3.86 | 35.6 | 393 | 0.72 | 282 |
| WSVault level 5 | 3.86 | 43.0 | 387 | 0.82 | 282 |

Time and memory for the 99.9 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 26.4 | 0.23 | 148 | 0.08 | 268 |
| Parquet zstd | 13.5 | 0.31 | 149 | 0.10 | 279 |
| WSVault level 1 | 99.9 | 0.83 | 253 | 0.63 | 204 |
| WSVault level 2 | 11.7 | 2.5 | 153 | 0.63 | 225 |
| WSVault level 3 | 3.18 | 3.9 | 398 | 0.70 | 311 |
| WSVault level 4 | 2.70 | 20.5 | 360 | 0.92 | 270 |
| WSVault level 5 | 2.67 | 61.4 | 414 | 0.95 | 270 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack binance_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst -o binance.wsvault
wsvault read --summary binance.wsvault
wsvault read binance.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("binance.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('binance.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
