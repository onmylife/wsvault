# MEXC

Exchange name in archives and options: `mexc` · Markets: spot (`BTCUSDT` → `BTC-USDT`), perpetual futures (`BTC_USDT` → `BTC-USDT`, `BTC_USD` settled in the coin → `BTC-USD`)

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
| futures `push.deal` | trade · the quantity in contracts (`raw_contracts`), no base quantity |
| futures `push.depth` | orderbook (update) · `qty_contracts` |
| futures `push.depth.full` | orderbook (snapshot, 20 levels) · `qty_contracts` |
| futures `push.ticker` | ticker + derivative (mark, index, funding rate) |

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

**futures trade** (`push.deal`)

| Exchange field | Canonical field |
|---|---|
| `p` | price |
| `v` (contracts) | raw_contracts; base_qty and quote_qty are `null` |
| `T` (1 buy, 2 sell) | side |
| `t` (ms) | event_ts_us |
| `i` | trade_id |

**futures orderbook** (`push.depth`, `push.depth.full`)

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks`: `[price, contracts, orders]` | levels, the quantity as `qty_contracts`; in an update 0 contracts removes the price |
| `begin` / `end` (`push.depth`) | seq_start / seq_end |
| `version` (`push.depth.full`) | seq_start, seq_end |
| `cts` (ms) | event_ts_us |

**futures ticker and derivative** (`push.ticker`)

| Exchange field | Canonical field |
|---|---|
| `lastPrice` / `bid1` / `ask1` | last_px / bid_px / ask_px |
| `high24Price` / `lower24Price` | high_24h / low_24h |
| `amount24` | turnover_24h_quote; for contracts settled in the coin (`BTC_USD`) vol_24h_base |
| `fairPrice` / `indexPrice` / `fundingRate` | mark_px / index_px / funding_rate |
| `timestamp` (ms) | event_ts_us |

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

**perp · trade**

```json
{"r":1798538347311,"us":1798538347311979,"v":"mexcperp","c":"perp4","m":{"symbol":"BTC_USD","data":[{"p":48586.7,"v":20,"T":2,"O":2,"M":2,"t":1798538347303,"i":"17575002743","cts":"1798538347303"}],"channel":"push.deal","ts":1798538347303}}
```

```json
{"record_type":"trade","exchange":"mexc","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC_USD","recv_ts_ns":1798538347311979000,"event_ts_us":1798538347303000,"recv_seq":10,"sub_idx":0,"trade_id":"17575002743","price":"48586.7","side":-1,"is_snapshot":false,"raw_contracts":"20"}
```

**perp · orderbook**

```json
{"r":1798538347011,"us":1798538347011787,"v":"mexcperp","c":"perp7","m":{"symbol":"ETH_USD1","data":{"cts":1798538346997,"asks":[[1576.99,12777,1]],"bids":[],"end":7299747195,"begin":7299747195,"version":7299747195},"channel":"push.depth","ts":1798538347000}}
```

```json
{"record_type":"orderbook","exchange":"mexc","market_type":"perp","symbol":"ETH-USD1","raw_symbol":"ETH_USD1","recv_ts_ns":1798538347011787000,"event_ts_us":1798538346997000,"recv_seq":5,"sub_idx":0,"is_snapshot":false,"seq_start":7299747195,"seq_end":7299747195,"bids":[],"asks":[["1576.99",null,{"qty_contracts":"12777"}]]}
```

**perp · ticker**

```json
{"r":1798538346757,"us":1798538346757693,"v":"mexcperp","c":"perp3","m":{"symbol":"BBSTOCK_USDT","data":{"symbol":"BBSTOCK_USDT","lastPrice":13.1,"riseFallRate":0.0046,"fairPrice":13.1,"indexPrice":13.11,"volume24":93193,"amount24":120835.779,"maxBidPrice":15.73,"minAskPrice":10.48,"lower24Price":12.52,"high24Price":13.24,"timestamp":1798538343302,"bid1":13.1,"ask1":13.11,"holdVol":60110,"riseFallValue":0.06,"fundingRate":0,"zone":"UTC+8","riseFallRates":[0.0046,0.0084,0.4620,0.5197,-0.0157,null],"riseFallRatesOfTimezone":[0.0363,0.0046,0.0046]},"channel":"push.ticker","ts":1798538343302}}
```

```json
{"record_type":"ticker","exchange":"mexc","market_type":"perp","symbol":"BBSTOCK-USDT","raw_symbol":"BBSTOCK_USDT","recv_ts_ns":1798538346757693000,"event_ts_us":1798538343302000,"recv_seq":0,"sub_idx":0,"last_px":"13.1","bid_px":"13.1","ask_px":"13.11","high_24h":"13.24","low_24h":"12.52","turnover_24h_quote":"120835.779","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1798538346757,"us":1798538346757693,"v":"mexcperp","c":"perp3","m":{"symbol":"BBSTOCK_USDT","data":{"symbol":"BBSTOCK_USDT","lastPrice":13.1,"riseFallRate":0.0046,"fairPrice":13.1,"indexPrice":13.11,"volume24":93193,"amount24":120835.779,"maxBidPrice":15.73,"minAskPrice":10.48,"lower24Price":12.52,"high24Price":13.24,"timestamp":1798538343302,"bid1":13.1,"ask1":13.11,"holdVol":60110,"riseFallValue":0.06,"fundingRate":0,"zone":"UTC+8","riseFallRates":[0.0046,0.0084,0.4620,0.5197,-0.0157,null],"riseFallRatesOfTimezone":[0.0363,0.0046,0.0046]},"channel":"push.ticker","ts":1798538343302}}
```

```json
{"record_type":"derivative","exchange":"mexc","market_type":"perp","symbol":"BBSTOCK-USDT","raw_symbol":"BBSTOCK_USDT","recv_ts_ns":1798538346757693000,"event_ts_us":1798538343302000,"recv_seq":0,"sub_idx":1,"sub_event":"mark_funding","mark_px":"13.1","index_px":"13.11","funding_rate":"0"}
```
<!-- /samples -->

## Known limits

- Backfill trades may repeat WebSocket trades of the same hour; they are left out by default (`backfill_excluded` in the summary).
- Mini tickers send no open: `open_24h` is null.
- Futures quantities are numbers of contracts. How much one contract holds differs by contract (0.0001 BTC for `BTC_USDT`, 100 USD for `BTC_USD`) and is in the exchange's contract list, not in the message. So a futures trade has `raw_contracts` and no `base_qty`, books carry `qty_contracts`, and the 24-hour count of contracts (`volume24`) and the open interest (`holdVol`) are not converted.
- A futures book level is `[price, contracts, orders]`. The exchange's document words the last two the other way round; in the data the second value is never below the third and `[price, 0, 0]` removes a price (997,539 levels, 2026-12-29).
- `push.depth` carries the changes from version `begin` to `end`; the next message begins at `end` + 1. `push.depth.full` is the best 20 levels of each side, not the whole book.
- Futures `amount24` is in the quote coin; for the contracts settled in the coin (`BTC_USD`, `ETH_USD`) it is a quantity of that coin (`amount24` × price ÷ `volume24` is the 100 USD or 10 USD of one contract).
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
- Futures are stored apart under the name `mexcperp`. `read` does not know that name: give `--exchange mexc --market perp` for such a file. The address is `wss://contract.mexc.com/edge`; `sub.deal`, `sub.ticker` and books are taken. Only `BTC_USDT` gets the book changes; for the others a 20-level book is kept once a minute. One connection holds 60 contracts.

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
