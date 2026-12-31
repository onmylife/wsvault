# MEXC

Exchange name in archives and options: `mexc` · Markets: spot

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `spot@public.aggre.deals.v3.api.pb` (protobuf 314) | trade |
| `spot@public.limit.depth.v3.api.pb@SYM@N` (303) | orderbook (snapshot) |
| `spot@public.miniTicker(s)` (309 / 310) | ticker |
| REST backfill rows (`"source":"rest-agg"`) | trade with `is_backfill: true` (left out unless `--include-backfill`) |
| collector best-quote rows | bbo |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `mexc_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- The binary frame is kept as `{"protobufBase64":".."}` in the envelope and decoded on read.
- Backfill rows: `{"r","event_ms","symbol","source":"rest-agg","m":{"p","q","T","m",..}}`.

## Field mapping

**trade (deals)**

| Exchange field | Canonical field |
|---|---|
| field 1 / 2 | price / base_qty |
| field 3 (1 buy, 2 sell) | side |
| field 4 | event_ts_us |
| field 5 | trade_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| field 1 / 2 levels | asks / bids |
| field 4 (version) | seq_start / seq_end |

**ticker**

| Exchange field | Canonical field |
|---|---|
| fields 2 / 5 / 6 | last_px / high_24h / low_24h |
| fields 8 / 7 | vol_24h_base / turnover_24h_quote |

**backfill trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` | price / base_qty |
| `m` (buyer is maker) | side |
| `T` (cut to the second) | event_ts_us |
| — | trade_id `bf_{event_ts_us}_{recv_seq}_{sub_idx}` |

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
{"r":1798258959907,"us":1798258959907425,"v":"mexc","c":"public38","m":{"channel":"spot@public.aggre.deals.v3.api.pb@100ms@KTAUSDT","protobufBase64":"Ci9zcG90QHB1YmxpYy5hZ2dyZS5kZWFscy52My5hcGkucGJAMTAwbXNAS1RBVVNEVBoHS1RBVVNEVDCUzNiEqzTSE28KRAoHMC4w… (240 characters)","publicAggreDeals":{"deals":[{"price":"0.03217","quantity":"82.65","time":1798258959879,"tradeId":"765362853451386880X0_765362853451386881X0","tradeType":2}],"eventType":"spot@public.aggre.deals.v3.api.pb@100ms"},"sendTime":1798258959892,"symbol":"KTAUSDT"}}
```

```json
{"record_type":"trade","exchange":"mexc","market_type":"spot","symbol":"KTA-USDT","raw_symbol":"KTAUSDT","recv_ts_ns":1798258959907425000,"event_ts_us":1798258959879000,"recv_seq":7,"sub_idx":0,"trade_id":"765362853451386880X0_765362853451386881X0","price":"0.03217","base_qty":"82.65","quote_qty":"2.6588505","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798258959761,"us":1798258959761286,"v":"mexc","c":"public51","m":{"channel":"spot@public.limit.depth.v3.api.pb@PEARLUSDT@20","protobufBase64":"Ci5zcG90QHB1YmxpYy5saW1pdC5kZXB0aC52My5hcGkucGJAUEVBUkxVU0RUQDIwGglQRUFSTFVTRFQwgcvYhKs0+hKgBQoNCgUx… (992 characters)","publicLimitDepths":{"asks":[{"price":"1.460","quantity":"0.92"},{"price":"1.463","quantity":"1.16"},"… 18 more"],"bids":[{"price":"1.448","quantity":"13.84"},{"price":"1.447","quantity":"1.48"},"… 18 more"],"eventType":"spot@public.limit.depth.v3.api.pb","lastOrderCreateTime":1798258959607,"version":"6233632"},"sendTime":1798258959745,"symbol":"PEARLUSDT"}}
```

```json
{"record_type":"orderbook","exchange":"mexc","market_type":"spot","symbol":"PEARL-USDT","raw_symbol":"PEARLUSDT","recv_ts_ns":1798258959761286000,"event_ts_us":1798258959745000,"recv_seq":42,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":6233632,"seq_end":6233632,"bids":[["1.448","13.84"],["1.447","1.48"],"… 18 more"],"asks":[["1.460","0.92"],["1.463","1.16"],"… 18 more"]}
```

**spot · ticker**

```json
{"r":1798258964098,"us":1798258964098664,"v":"mexc","c":"tickers","m":{"channel":"spot@public.miniTickers.v3.api.pb@UTC+0","protobufBase64":"CidzcG90QHB1YmxpYy5taW5pVGlja2Vycy52My5hcGkucGJAVVRDKzAw3uzYhKs0shP9DgpcCgdVTlBVU0RUEgcwLjEzMDAxGgct… (2628 characters)","publicMiniTickers":{"items":[{"high":"0.131","lastCloseHigh":"0.131","lastCloseLow":"0.13","lastCloseRate":"-0.0001","lastCloseZonedRate":"0","low":"0.13","price":"0.13001","quantity":"758906.87","rate":"-0.0001","symbol":"UNPUSDT","volume":"98669.38531","zonedRate":"0"},{"high":"0.1367","lastCloseHigh":"0.1367","lastCloseLow":"0.1317","lastCloseRate":"0.0022","lastCloseZonedRate":"-0.0081","low":"0.1317","price":"0.1332","quantity":"460015.87","rate":"0.0015","symbol":"SUSHIUSDT","volume":"61441.3912","zonedRate":"-0.0089"},"… 15 more"]},"sendTime":1798258964062}}
```

```json
{"record_type":"ticker","exchange":"mexc","market_type":"spot","symbol":"UNP-USDT","raw_symbol":"UNPUSDT","recv_ts_ns":1798258964098664000,"event_ts_us":1798258964062000,"recv_seq":65,"sub_idx":0,"last_px":"0.13001","high_24h":"0.131","low_24h":"0.13","vol_24h_base":"758906.87","turnover_24h_quote":"98669.38531","window_type":"rolling_24h"}
```

**perp · push.deal**

```json
{"r":1798538347071,"us":1798538347071810,"v":"mexcperp","c":"perp4","m":{"symbol":"BR_USDT","data":[{"p":0.314,"v":3,"T":2,"O":3,"M":1,"t":1798538347061,"i":"17575002727","cts":"1798538347061"}],"channel":"push.deal","ts":1798538347061}}
```

Not turned into records yet; `read --raw` gives the message back.

**perp · push.depth**

```json
{"r":1798538350051,"us":1798538350051085,"v":"mexcperp","c":"perp19","m":{"symbol":"XRP_USDT","data":{"cts":1798538350036,"asks":[],"bids":[[0.68480,2,1]],"end":8411762201,"begin":8411762201,"version":8411762201},"channel":"push.depth","ts":1798538350038}}
```

Not turned into records yet; `read --raw` gives the message back.

**perp · push.depth.full**

```json
{"r":1798538356511,"us":1798538356511715,"v":"mexcperp","c":"perp1","m":{"symbol":"ALKSSTOCK_USDT","data":{"cts":1798538356501,"asks":[[66.60,23,1],[67.08,23,1],"… 18 more"],"bids":[[65.64,23,1],[65.16,23,1],"… 18 more"],"version":28244510},"channel":"push.depth.full","ts":1798538356504}}
```

Not turned into records yet; `read --raw` gives the message back.

**perp · push.ticker**

```json
{"r":1798538354606,"us":1798538354606455,"v":"mexcperp","c":"perp7","m":{"symbol":"EWZ_USDT","data":{"symbol":"EWZ_USDT","lastPrice":30.4,"riseFallRate":0.0113,"fairPrice":30.4,"indexPrice":30.42,"volume24":36467,"amount24":109841.846,"maxBidPrice":36.5,"minAskPrice":24.33,"lower24Price":29.83,"high24Price":30.41,"timestamp":1798538351612,"bid1":30.39,"ask1":30.41,"holdVol":320320,"riseFallValue":0.34,"fundingRate":0,"zone":"UTC+8","riseFallRates":[0.0113,0.0163,-0.0930,-0.1581,-0.1142,null],"riseFallRatesOfTimezone":[0.0150,0.0089,0.0113]},"channel":"push.ticker","ts":1798538351612}}
```

Not turned into records yet; `read --raw` gives the message back.
<!-- /samples -->

## Known limits

- Backfill trades may repeat WebSocket trades of the same hour; they are left out by default (`backfill_excluded` in the summary).
- Mini tickers send no open: `open_24h` is null.
- Futures messages are stored as received by the collector, but not yet turned into records.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- Spot uses `wss://wbs-api.mexc.com/ws`; the messages are binary (protobuf).
- The built-in collector asks for the trades (`aggre.deals`, 100 ms) and the 20-level book (`limit.depth`) of every tradable USDT pair. One connection takes `miniTickers` of all symbols.
- Pairs without USDT are not taken: 299 of 1,503, about 3% of the turnover (2026-12-28).
- One connection holds 15 symbols (30 subscriptions), which makes a little over 80 connections. The edge for one IP was 95 to 117 connections (2026-12-27).
- A refusal is the message `{"id":0,"code":0,"msg":"IP cannot access."}` or a close with `Bye`. The collector opens one connection a second and waits at least 60 s after a refusal.
- The exchange sometimes drops dozens of connections at once.
- At 18:00 and 21:00 UTC the connections of several exchanges were cut at the same moment two days in a row (2026-12-28 and 29). Most exchanges were back within 1 to 2 s; MEXC may refuse new connections for 60 to 70 s.
- `{"method":"PING"}` keeps a connection open.
- REST `aggTrades` merges trades of the same price, so its number of trades cannot be compared with the live rows. Compare the summed quantity by second, price and side.
- Trade ids can be meaningless, such as `X0_X0`. Do not remove duplicates by id.
- Some symbols contain Chinese characters or brackets (`GOLD(PAXG)USDT`).
- Futures are stored apart under the name `mexcperp`. The address is `wss://contract.mexc.com/edge`; `sub.deal`, `sub.ticker` and books are taken. Only `BTC_USDT` gets the book changes; for the others a 20-level book is kept once a minute. One connection holds 60 contracts.

## History

- Spot candles: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month, 1,000 in one answer. Futures have the same kinds; a period of 1,900 candles is asked for at a time.
- Gaps in the live spot trades can be filled from REST `aggTrades`. For BTC all 250 minutes compared agreed with the 1-minute candles (2026-12-28). These rows have no trade id and their time is cut to the second. This does not work for futures.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 30% | 13% | 100% | 11% | 2.0% | 1.7% | 1.7% | 18× smaller |
| spot, order book | 79.6 MB | 29% | 11% | 100% | 9.8% | 1.5% | 1.3% | 1.3% | 22× smaller |
| spot, trades | 19.9 MB | 26% | 15% | 100% | 14% | 4.2% | 3.1% | 3.1% | 8.5× smaller |
| **perpetual, all channels** | 67.0 MB | 36% | 22% | 100% | 21% | 6.7% | 5.4% | 5.3% | 6.8× smaller |
| perpetual, messages without records | 67.0 MB | 36% | 22% | 100% | 21% | 6.7% | 5.4% | 5.3% | 6.8× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 29.7 | 0.23 | 122 | 0.07 | 345 |
| Parquet zstd | 13.3 | 0.29 | 123 | 0.10 | 343 |
| WSVault level 1 | 100.0 | 1.0 | 267 | 0.57 | 204 |
| WSVault level 2 | 11.3 | 1.7 | 196 | 0.72 | 226 |
| WSVault level 3 | 2.05 | 3.2 | 380 | 0.58 | 340 |
| WSVault level 4 | 1.69 | 10.8 | 365 | 1.00 | 339 |
| WSVault level 5 | 1.68 | 33.0 | 364 | 0.82 | 336 |

Time and memory for the 67.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 24.4 | 0.19 | 143 | 0.05 | 368 |
| Parquet zstd | 14.9 | 0.32 | 144 | 0.09 | 338 |
| WSVault level 1 | 67.0 | 0.70 | 291 | 0.28 | 205 |
| WSVault level 2 | 13.8 | 1.6 | 210 | 0.41 | 223 |
| WSVault level 3 | 4.47 | 10.8 | 608 | 0.91 | 557 |
| WSVault level 4 | 3.60 | 16.7 | 464 | 1.1 | 400 |
| WSVault level 5 | 3.58 | 26.3 | 490 | 0.98 | 401 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack mexc_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o mexc.wsvault
wsvault read --summary mexc.wsvault
wsvault read mexc.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("mexc.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('mexc.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
