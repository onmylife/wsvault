# Bybit

Exchange name in archives and options: `bybit` · Markets: spot, linear perp (USDT), inverse perp (USD)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `publicTrade` | trade |
| `orderbook.1` | bbo |
| `orderbook.N` (N > 1) | orderbook (snapshot / update) |
| `tickers` | ticker (+ derivative on perps) |
| `kline.*` | candle |
| `allLiquidation` | derivative (liquidation) |
| `op` / `success` replies | not normalized (raw kept losslessly) |
| Inverse books | orderbook · `qty_quote` (USD) |
| inverse liquidations | not normalized |

Before inverse book support · Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 80,000 rows, 15,497 not normalized: inverse `orderbook.50` (sizes in USD) 15,432, `op: ping` replies 65.

## Collection and envelope

- File name: `bybit_deriv_20261216T230000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"topic","type","ts","data"}`. The collector envelope field `c` names the category of the row (`spot`, `linear`, `inverse`); one file may hold all three. Without it the file name gives the market.
- Linear tickers send a snapshot and then deltas of changed fields: the reader keeps the merged state per symbol, so reading must start at the snapshot of the connection.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `v` | price / base_qty (inverse: `v` is quote_qty and raw_contracts) |
| `S` | side |
| `i` / `T` | trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `b` / `a` | levels |
| `u` | seq_start / seq_end |
| `cts`, else `ts` | event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `lastPrice`, `bid1Price` `bid1Size`, `ask1Price` `ask1Size` | last, bid, ask |
| `prevPrice24h` / `highPrice24h` / `lowPrice24h` | 24h fields |
| `volume24h` / `turnover24h` | vol_24h_base / turnover_24h_quote (inverse: swapped) |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPrice` / `indexPrice` / `fundingRate` | mark_px / index_px / funding_rate |
| `nextFundingTime` / `fundingIntervalHour` | next_funding_ts_us / funding_interval_sec |
| `openInterest` / `openInterestValue` | open_interest_base / _quote (inverse: swapped) |
| `allLiquidation` `S`, `p`, `v` | liq_side, liq_px, liq_base_qty |

**candle**

| Exchange field | Canonical field |
|---|---|
| `start` / OHLC / `volume` / `turnover` / `confirm` | open_ts_us / OHLC / vol_base / turnover_quote / is_closed |

**bbo** (`orderbook.1`)

| Exchange field | Canonical field |
|---|---|
| `data.s` | symbol |
| `b[0]` / `a[0]` `[price, size]` | bid / ask; inverse: size in USD → qty `null` |
| `u` | update_id |
| `cts`, else `ts` | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · orderbook**

```json
{"topic":"orderbook.500.BTCUSDT","type":"delta","ts":1674024184777,"data":{"s":"BTCUSDT","b":[["20999.50","2.053"],["20998.50","0.333"],"… 4 more"],"a":[["21001.50","0"],["21002.00","1.200"],"… 4 more"],"u":77,"seq":576}}
```

```json
{"record_type":"orderbook","exchange":"bybit","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1674024184777000000,"event_ts_us":1674024184777000,"recv_seq":76,"sub_idx":0,"is_snapshot":false,"depth_limit":500,"seq_start":77,"seq_end":77,"bids":[["20999.50","2.053"],["20998.50","0.333"],"… 4 more"],"asks":[["21001.50","0"],["21002.00","1.200"],"… 4 more"]}
```

**perp · trade**

```json
{"r":1797462004895,"us":1797462004895842,"v":"bybit","c":"inverse","m":{"topic":"publicTrade.BTCUSD","type":"snapshot","ts":1797462004888,"data":[{"T":1797462004886,"s":"BTCUSD","S":"Buy","v":"500","p":"43813.50","L":"MinusTick","i":"4edeffa1-8d1f-564a-8b67-fc207d34e025","BT":false,"RPI":false,"seq":125131835517}]}}
```

```json
{"record_type":"trade","exchange":"bybit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD","recv_ts_ns":1797462004895842000,"event_ts_us":1797462004886000,"recv_seq":36,"sub_idx":0,"trade_id":"4edeffa1-8d1f-564a-8b67-fc207d34e025","price":"43813.50","quote_qty":"500","side":1,"is_snapshot":false,"raw_contracts":"500"}
```

**perp · ticker**

```json
{"r":1797462000320,"us":1797462000320078,"v":"bybit","c":"inverse","m":{"topic":"tickers.BTCUSD","type":"delta","data":{"symbol":"BTCUSD","ask1Price":"43823.10","ask1Size":"1500"},"cs":125131827727,"ts":1797462000285}}
```

```json
{"record_type":"ticker","exchange":"bybit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD","recv_ts_ns":1797462000320078000,"event_ts_us":1797462000285000,"recv_seq":22,"sub_idx":0,"bid_px":"43823.00","ask_px":"43823.10","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1797463386350,"us":1797463386350465,"v":"bybit","c":"linear","m":{"topic":"allLiquidation.BTCUSDT","type":"snapshot","ts":1797463386344,"data":[{"T":1797463386338,"s":"BTCUSDT","S":"Sell","v":"0.001","p":"44204.50"}]}}
```

```json
{"record_type":"derivative","exchange":"bybit","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797463386350465000,"event_ts_us":1797463386338000,"recv_seq":48,"sub_idx":0,"sub_event":"liquidation","liq_side":-1,"liq_px":"44204.50","liq_base_qty":"0.001"}
```

**perp · candle**

```json
{"r":1797462004359,"us":1797462004359793,"v":"bybit","c":"inverse","m":{"topic":"kline.1.BTCUSD","data":[{"start":1797462000000,"end":1797462059999,"interval":"1","open":"43819.7","close":"43826.5","high":"43826.5","low":"43819.7","volume":"382","turnover":"0.00871618","confirm":false,"timestamp":1797462004352}],"ts":1797462004352,"type":"snapshot"}}
```

```json
{"record_type":"candle","exchange":"bybit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD","recv_ts_ns":1797462004359793000,"event_ts_us":1797462004352000,"recv_seq":34,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797462000000000,"open":"43819.7","high":"43826.5","low":"43819.7","close":"43826.5","vol_base":"0.00871618","turnover_quote":"382","is_closed":false}
```

**spot · trade**

```json
{"r":1797462000101,"us":1797462000101154,"v":"bybit","c":"spot","m":{"topic":"publicTrade.BTCUSDT","ts":1797462000029,"type":"snapshot","data":[{"i":"2290000001308150018","T":1797462000027,"p":"43918","v":"0.000003","S":"Sell","seq":121883218467,"s":"BTCUSDT","BT":false,"RPI":false}]}}
```

```json
{"record_type":"trade","exchange":"bybit","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797462000101154000,"event_ts_us":1797462000027000,"recv_seq":11,"sub_idx":0,"trade_id":"2290000001308150018","price":"43918","base_qty":"0.000003","quote_qty":"0.131754","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797462000100,"us":1797462000100997,"v":"bybit","c":"spot","m":{"topic":"orderbook.50.BTCUSDT","ts":1797462000000,"type":"delta","data":{"s":"BTCUSDT","b":[["43901.6","0.031924"],["43901.1","0"],"… 4 more"],"a":[["43922.1","0.091218"],["43923.1","0.022803"],"… 6 more"],"u":44447728,"seq":121883218385},"cts":1797461999998}}
```

```json
{"record_type":"orderbook","exchange":"bybit","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797462000100997000,"event_ts_us":1797461999998000,"recv_seq":8,"sub_idx":0,"is_snapshot":false,"depth_limit":50,"seq_start":44447728,"seq_end":44447728,"bids":[["43901.6","0.031924"],["43901.1","0"],"… 4 more"],"asks":[["43922.1","0.091218"],["43923.1","0.022803"],"… 6 more"]}
```

**spot · ticker**

```json
{"r":1797462000211,"us":1797462000211533,"v":"bybit","c":"spot","m":{"topic":"tickers.BTCUSDT","ts":1797462000119,"type":"snapshot","cs":121883218793,"data":{"symbol":"BTCUSDT","lastPrice":"43915","highPrice24h":"45242.4","lowPrice24h":"42508.3","prevPrice24h":"45076.7","volume24h":"20287.80536","turnover24h":"890668828.3800506","price24hPcnt":"-0.0258","usdIndexPrice":""}}}
```

```json
{"record_type":"ticker","exchange":"bybit","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797462000211533000,"event_ts_us":1797462000119000,"recv_seq":17,"sub_idx":0,"last_px":"43915","open_24h":"45076.7","high_24h":"45242.4","low_24h":"42508.3","vol_24h_base":"20287.80536","turnover_24h_quote":"890668828.3800506","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797462000387,"us":1797462000387623,"v":"bybit","c":"spot","m":{"type":"snapshot","topic":"kline.1.BTCUSDT","data":[{"start":1797462000000,"end":1797462059999,"interval":"1","open":"43918","close":"43915","high":"43918","low":"43915","volume":"0.218683","turnover":"9603.8628192","confirm":false,"timestamp":1797462000381}],"ts":1797462000381}}
```

```json
{"record_type":"candle","exchange":"bybit","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797462000387623000,"event_ts_us":1797462000381000,"recv_seq":27,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797462000000000,"open":"43918","high":"43918","low":"43915","close":"43915","vol_base":"0.218683","turnover_quote":"9603.8628192","is_closed":false}
```

**perp · bbo**

```json
{"r":1797432406750,"local_ts_us":1797432406750055,"m":{"topic":"orderbook.1.ETHUSDT","ts":1797432406363,"type":"snapshot","data":{"s":"ETHUSDT","b":[["1344.59","97.02"]],"a":[["1344.6","1.25"]],"u":16333824,"seq":490383571413},"cts":1797432406360}}
```

```json
{"record_type":"bbo","exchange":"bybit","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432406750055000,"event_ts_us":1797432406360000,"recv_seq":1,"sub_idx":0,"bid_px":"1344.59","bid_qty":"97.02","ask_px":"1344.6","ask_qty":"1.25","mid_px":"1344.595","spread":"0.01","update_id":16333824}
```

**spot · bbo**

```json
{"r":1797432406895,"local_ts_us":1797432406895961,"m":{"topic":"orderbook.1.ETHUSDT","ts":1797432406846,"type":"snapshot","data":{"s":"ETHUSDT","b":[["1345.36","5.51092"]],"a":[["1345.37","4.24059"]],"u":21697236,"seq":190726525185},"cts":1797432406841}}
```

```json
{"record_type":"bbo","exchange":"bybit","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432406895961000,"event_ts_us":1797432406841000,"recv_seq":2,"sub_idx":0,"bid_px":"1345.36","bid_qty":"5.51092","ask_px":"1345.37","ask_qty":"4.24059","mid_px":"1345.365","spread":"0.01","update_id":21697236}
```
<!-- /samples -->

## Known limits

- The bid and ask quantities of inverse tickers are null. Inverse book sizes are in USD (`qty_quote`).
- Monthly klines have no fixed interval: `interval_sec` null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://stream.bybit.com/v5/public/` followed by `linear`, `spot` or `inverse`. The messages do not say which one it is, so the envelope notes it in `c`.
- The built-in collector asks for `publicTrade` of every trading linear and spot symbol.
- Only BTC, ETH, SOL and XRPUSDT get `orderbook.50` (a snapshot and then changes). The others get `orderbook.1`, the best quotes alone, and one a minute is kept for each symbol.
- `tickers` and `kline.1` are taken for BTC only. On inverse the symbol is `BTCUSD`.
- There is no topic for all liquidations. `allLiquidation.{symbol}` is asked for each linear and inverse symbol.
- One connection holds 150 symbols. Documented limits: 21,000 characters of arguments per connection, 10 arguments per spot request, 500 connections in 5 minutes.
- `{"op":"ping"}` keeps a connection open.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- At 18:00 and 21:00 UTC the connections of several exchanges were cut at the same moment two days in a row (2026-12-28 and 29). They were usually back within 1 to 2 s.
- A linear ticker is complete only in the first message; later ones hold the changed fields. Read from the first message of the connection.
- Trade ids have no order. They cannot be used for sorting or for finding gaps.
- `S` = `Buy` of a liquidation means that a long position was liquidated. Its price is the bankruptcy price, not the price of the fill.
- The open of a 1-minute spot candle is the close of the candle before, not the first trade of the minute.

## History

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month (spot and linear), 200 in one answer. The documented limit is 600 requests per 5 s.
- Trades come from `public.bybit.com`, one file a day (spot and perps).
- Order books also come one file a day, with 200 levels; for perps the 500-level file is used where the 200-level one is missing.
- The funding history gives 200 entries in one answer.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 29% | 17% | 100% | 17% | 6.3% | 5.0% | 5.0% | 5.8× smaller |
| spot, order book | 74.4 MB | 29% | 18% | 100% | 18% | 6.7% | 5.5% | 5.5% | 5.3× smaller |
| spot, trades | 20.1 MB | 20% | 12% | 100% | 12% | 3.5% | 3.0% | 3.0% | 6.9× smaller |
| spot, ticker | 1.79 MB | 17% | 9.7% | 100% | 9.1% | 3.7% | 2.9% | 2.9% | 5.7× smaller |
| spot, best bid/ask | 3.18 MB | 33% | 19% | 100% | 19% | 7.2% | 5.6% | 5.6% | 5.9× smaller |
| **perpetual, all channels** | 100.0 MB | 33% | 19% | 100% | 19% | 9.5% | 8.1% | 8.0% | 4.1× smaller |
| perpetual, order book | 41.6 MB | 32% | 18% | 100% | 18% | 6.9% | 5.8% | 5.8% | 5.5× smaller |
| perpetual, trades | 54.2 MB | 30% | 18% | 100% | 18% | 12% | 9.9% | 9.9% | 3.0× smaller |
| perpetual, ticker | 2.14 MB | 23% | 14% | 100% | 12% | 4.2% | 3.5% | 3.5% | 6.6× smaller |
| perpetual, best bid/ask | 1.76 MB | 32% | 20% | 100% | 20% | 8.8% | 6.9% | 6.9% | 4.7× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 29.0 | 0.25 | 176 | 0.08 | 338 |
| Parquet zstd | 16.9 | 0.43 | 174 | 0.17 | 338 |
| WSVault level 1 | 100 | 1.1 | 273 | 0.58 | 205 |
| WSVault level 2 | 17.0 | 2.3 | 246 | 0.79 | 221 |
| WSVault level 3 | 6.30 | 7.8 | 506 | 0.91 | 415 |
| WSVault level 4 | 5.00 | 24.1 | 409 | 1.1 | 277 |
| WSVault level 5 | 4.96 | 110.5 | 433 | 1.00 | 273 |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 32.9 | 0.27 | 141 | 0.08 | 338 |
| Parquet zstd | 19.0 | 0.45 | 127 | 0.16 | 330 |
| WSVault level 1 | 100 | 1.2 | 264 | 0.67 | 205 |
| WSVault level 2 | 19.1 | 2.4 | 238 | 0.83 | 222 |
| WSVault level 3 | 9.51 | 8.1 | 431 | 1.0 | 398 |
| WSVault level 4 | 8.08 | 32.8 | 425 | 0.92 | 254 |
| WSVault level 5 | 8.05 | 114.4 | 454 | 1.0 | 255 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack bybit_deriv_20261216T230000Z_raw_run-1-1.jsonl.zst -o bybit.wsvault
wsvault read --summary bybit.wsvault
wsvault read bybit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bybit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bybit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
