# KuCoin

Exchange name in archives and options: `kucoin` · Markets: spot, USDT-M perp

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `/market/match`, `/contractMarket/execution` | trade |
| `/market/ticker`, `/contractMarket/tickerV2` | bbo |
| `/spotMarket/level2Depth5`, `50`, `/contractMarket/level2Depth5`, `50` | orderbook (snapshot) |
| `/market/level2`, `/contractMarket/level2` | orderbook (update) |
| `/market/snapshot`, `/contractMarket/snapshot` | ticker |
| `/contract/instrument` (`mark.index.price`, `funding.rate`) | derivative |
| `/market/candles`, `/contractMarket/limitCandle` | candle |
| `welcome`, `ack`, `pong` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 80,000 rows, 169 not normalized: `pong`.

## Collection and envelope

- File name: `kucoin_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"topic","type":"message","subject","data"}`; `/contract…` topics are perp. `XBTUSDTM` becomes `BTC-USDT`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `size` / `side` / `tradeId` | price / base_qty (perp: raw_contracts, × size) / side / trade_id |

**bbo**

| Exchange field | Canonical field |
|---|---|
| `bestBid` / `bestBidPrice`, `bestBidSize`, `bestAsk…`, `sequence` | bid / ask / update_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks`, `changes`, `change` ("price,side,size") | levels (perps × contract size; contracts, `qty_contracts`, where the size is unknown) |
| `sequence`, `sequenceStart` / `sequenceEnd` | seq_start / seq_end |

**ticker**

| Exchange field | Canonical field |
|---|---|
| spot `lastTradedPrice`, `buy`, `sell`, `open`, `high`, `low`, `vol`, `volValue` | ticker fields |
| perp `lastPrice`, `price24HoursBefore`, `highPrice`, `lowPrice`, `volume`, `turnover` | ticker fields |

**candle**

| Exchange field | Canonical field |
|---|---|
| spot `[t, o, c, h, l, volume, turnover]` | OHLC, vol_base, turnover_quote |
| perp `[t, o, c, h, l, turnover, lots]` | vol_base = lots × size |

**derivative** (`/contract/instrument`)

| Exchange field | Canonical field |
|---|---|
| subject `mark.index.price`: `markPrice` / `indexPrice` | mark_px / index_px |
| subject `funding.rate`: `fundingRate` | funding_rate |
| `timestamp` | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797432410042,"local_ts_us":1797432410042660,"m":{"topic":"/contractMarket/execution:XBTUSDTM","type":"message","subject":"match","sn":1962148859064,"data":{"symbol":"XBTUSDTM","sequence":1962148859064,"side":"buy","size":4,"price":"43562.5","takerOrderId":"522690842666762240","makerOrderId":"522690156768161793","tradeId":"1962148859064","ts":1797432410036000000}}}
```

```json
{"record_type":"trade","exchange":"kucoin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"XBTUSDTM","recv_ts_ns":1797432410042660000,"event_ts_us":1797432410036000,"recv_seq":28,"sub_idx":0,"trade_id":"1962148859064","price":"43562.5","base_qty":"0.004","quote_qty":"174.25","side":1,"is_snapshot":false,"raw_contracts":"4"}
```

**perp · bbo**

```json
{"r":1797432407948,"local_ts_us":1797432407948886,"m":{"topic":"/contractMarket/tickerV2:ETHUSDTM","type":"message","subject":"tickerV2","sn":1739200568880,"data":{"symbol":"ETHUSDTM","sequence":1739200568880,"bestBidSize":243,"bestBidPrice":"1344.88","bestAskPrice":"1344.89","bestAskSize":627,"ts":1797432407943000000}}}
```

```json
{"record_type":"bbo","exchange":"kucoin","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDTM","recv_ts_ns":1797432407948886000,"event_ts_us":1797432407943000,"recv_seq":10,"sub_idx":0,"bid_px":"1344.88","bid_qty":"2.43","ask_px":"1344.89","ask_qty":"6.27","mid_px":"1344.885","spread":"0.01","update_id":1739200568880}
```

**perp · orderbook**

```json
{"r":1797432407915,"local_ts_us":1797432407915671,"m":{"topic":"/contractMarket/level2:XBTUSDTM","type":"message","subject":"level2","sn":1751789611434,"data":{"sequence":1751789611434,"change":"43543.7,buy,4","timestamp":1797432407909}}}
```

```json
{"record_type":"orderbook","exchange":"kucoin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"XBTUSDTM","recv_ts_ns":1797432407915671000,"event_ts_us":1797432407909000,"recv_seq":7,"sub_idx":0,"is_snapshot":false,"seq_start":1751789611434,"seq_end":1751789611434,"bids":[["43543.7","0.004"]],"asks":[]}
```

**perp · ticker**

```json
{"r":1797432415016,"local_ts_us":1797432415016291,"m":{"topic":"/contractMarket/snapshot:XBTUSDTM","type":"message","subject":"snapshot.24h","id":"6b22a45fe898be0001b83dfb","data":{"fundingRate":0.000029,"highPrice":45857.7,"lastPrice":43570,"lowPrice":43242.0,"price24HoursBefore":45114.3,"priceChg":-1544.3,"priceChgPct":-0.0342,"symbol":"XBTUSDTM","ts":1797432415010522431,"turnover":170381851.3147,"volume":3829.64}}}
```

```json
{"record_type":"ticker","exchange":"kucoin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"XBTUSDTM","recv_ts_ns":1797432415016291000,"event_ts_us":1797432415010522,"recv_seq":42,"sub_idx":0,"last_px":"43570","open_24h":"45114.3","high_24h":"45857.7","low_24h":"43242.0","vol_24h_base":"3829.64","turnover_24h_quote":"170381851.3147","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1797432410868,"local_ts_us":1797432410868926,"m":{"topic":"/contract/instrument:ETHUSDTM","type":"message","subject":"mark.index.price","data":{"markPrice":1345.24,"indexPrice":1345.86,"granularity":1000,"timestamp":1797432410000}}}
```

```json
{"record_type":"derivative","exchange":"kucoin","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDTM","recv_ts_ns":1797432410868926000,"event_ts_us":1797432410000000,"recv_seq":31,"sub_idx":0,"sub_event":"mark_funding","mark_px":"1345.24","index_px":"1345.86"}
```

**perp · candle**

```json
{"r":1797432412906,"local_ts_us":1797432412906280,"m":{"topic":"/contractMarket/limitCandle:ETHUSDTM_1min","type":"message","data":{"symbol":"ETHUSDTM","candles":["1797432360","1342.17","1345.27","1345.28","1342.17","15575.877","1160"],"time":1797432412893},"subject":"candle.stick"}}
```

```json
{"record_type":"candle","exchange":"kucoin","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDTM","recv_ts_ns":1797432412906280000,"event_ts_us":1797432412893000,"recv_seq":38,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1342.17","high":"1345.28","low":"1342.17","close":"1345.27","vol_base":"11.6","turnover_quote":"15575.877"}
```

**spot · trade**

```json
{"r":1797432408907,"local_ts_us":1797432408907809,"m":{"topic":"/market/match:ETH-USDT","type":"message","subject":"trade.l3match","data":{"makerOrderId":"6b22a457e182960007fc6a0a","price":"1345.54","sequence":"23972649430435840","side":"buy","size":"0.065","symbol":"ETH-USDT","takerOrderId":"522690837889466370","time":"1797432408881000000","tradeId":"23972649430435840","type":"match"}}}
```

```json
{"record_type":"trade","exchange":"kucoin","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432408907809000,"event_ts_us":1797432408881000,"recv_seq":24,"sub_idx":0,"trade_id":"23972649430435840","price":"1345.54","base_qty":"0.065","quote_qty":"87.4601","side":1,"is_snapshot":false}
```

**spot · bbo**

```json
{"r":1797432408028,"local_ts_us":1797432408028975,"m":{"topic":"/market/ticker:ETH-USDT","type":"message","subject":"trade.ticker","data":{"bestAsk":"1345.54","bestAskSize":"3.5901551","bestBid":"1345.53","bestBidSize":"2.6992162","price":"1345.15","sequence":"25114568205","size":"0.008","time":1797432407029}}}
```

```json
{"record_type":"bbo","exchange":"kucoin","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432408028975000,"event_ts_us":1797432407029000,"recv_seq":15,"sub_idx":0,"bid_px":"1345.53","bid_qty":"2.6992162","ask_px":"1345.54","ask_qty":"3.5901551","mid_px":"1345.535","spread":"0.01","update_id":25114568205}
```

**spot · orderbook**

```json
{"r":1797432407964,"local_ts_us":1797432407964881,"m":{"topic":"/market/level2:ETH-USDT","type":"message","subject":"trade.l2update","data":{"changes":{"asks":[],"bids":[["672.18","0","25114568193"]]},"sequenceEnd":25114568193,"sequenceStart":25114568193,"symbol":"ETH-USDT","time":1797432407959}}}
```

```json
{"record_type":"orderbook","exchange":"kucoin","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407964881000,"event_ts_us":1797432407959000,"recv_seq":7,"sub_idx":0,"is_snapshot":false,"seq_start":25114568193,"seq_end":25114568193,"bids":[["672.18","0"]],"asks":[]}
```

**spot · ticker**

```json
{"r":1797432410064,"local_ts_us":1797432410064815,"m":{"topic":"/market/snapshot:ETH-USDT","type":"message","subject":"trade.snapshot","data":{"sequence":"25114569423","data":{"symbol":"ETH-USDT","symbolCode":"ETH-USDT","buy":1345.69,"bidSize":1.2204565,"sell":1345.7,"askSize":0.017,"low":1330,"high":1422.37,"open":1390.07,"lastTradedPrice":1345.62,"marketChange1h":{"low":1330,"high":1372.02,"open":1368.17,"changeRate":-0.0164,"changePrice":-22.55,"vol":7281.1280072,"volValue":9821473.87962226},"marketChange4h":{"low":1330,"high":1382.25,"open":1364.67,"changeRate":-0.0139,"changePrice":-19.05,"vol":12365.13569122,"volValue":16804007.3338194628},"marketChange24h":{"low":1330,"high":1422.37,"open":1390.07,"changeRate":-0.0319,"changePrice":-44.45,"vol":52106.89147494,"volValue":72148419.8946728422},"changeRate":-0.0319,"changePrice":-44.45,"datetime":1797432410036,"vol":52106.89147494,"volValue":72148419.8946728422,"close":1345.62,"lastSize":0.7431518,"baseCurrency":"ETH","quoteCurrency":"USDT","trading":true,"sort":100,"board":1,"mark":0,"market":"USDS","markets":["USDS","Majors","Layer1"],"averagePrice":1394.689909,"takerFeeRate":0.001,"makerFeeRate":0.001,"takerCoefficient":1.0000,"makerCoefficient":1.0000,"siteTypes":["global"],"sequence":"25114569423","marginTrade":true}}}}
```

```json
{"record_type":"ticker","exchange":"kucoin","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432410064815000,"event_ts_us":1797432410036000,"recv_seq":32,"sub_idx":0,"last_px":"1345.62","last_qty":"0.7431518","bid_px":"1345.69","bid_qty":"1.2204565","ask_px":"1345.7","ask_qty":"0.017","open_24h":"1390.07","high_24h":"1422.37","low_24h":"1330","vol_24h_base":"52106.89147494","turnover_24h_quote":"72148419.8946728422","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797432412920,"local_ts_us":1797432412920008,"m":{"topic":"/market/candles:BTC-USDT_1min","type":"message","subject":"trade.candles.update","data":{"symbol":"BTC-USDT","candles":["1797432360","43522.9","43580","43580","43509.9","2.9174396","127006.59390229"],"time":1797432412909700759}}}
```

```json
{"record_type":"candle","exchange":"kucoin","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797432412920008000,"event_ts_us":1797432412909700,"recv_seq":39,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43522.9","high":"43580","low":"43509.9","close":"43580","vol_base":"2.9174396","turnover_quote":"127006.59390229"}
```
<!-- /samples -->

## Known limits

- Confirmed contract sizes: `XBTUSDTM` 0.001, `ETHUSDTM` 0.01.
- The size of other contracts is not guessed. Trades have `raw_contracts` only and `level2Depth` books are given in contracts. `tickerV2`, `limitCandle` and `/contractMarket/level2` give no record (counted as `rows_bad`). Every raw row is kept.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- There is no fixed WebSocket address. Each connection first sends a POST to `/api/v1/bullet-public` and receives an address with a temporary token.
- The built-in collector asks for `/market/match` of every spot pair and `/contractMarket/execution` of every perp.
- Books (`level2Depth50`) are taken only for BTC, ETH, SOL and XRP; tickers, candles and mark prices for BTC only.
- One connection holds 200 symbols; topics are asked for one by one, 0.12 s apart.
- Documented limits: 800 connections per address, 100 messages per 10 s, 400 topics per spot connection.
- A connection that brings nothing for 75 s is taken for dead and opened anew.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- `sn` in perp messages is a sequence number, not a time.

## History

- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week (spot and perps).
- Requests 0.35 s apart are refused with 429. wsvault sends them 0.7 s apart.
- The answer does not name the symbol.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 17% | 4.4% | 100% | 4.0% | 1.7% | 1.3% | 1.3% | 13× smaller |
| spot, order book | 84.4 MB | 14% | 2.8% | 100% | 2.5% | 1.0% | 0.77% | 0.77% | 18× smaller |
| spot, trades | 12.5 MB | 20% | 12% | 100% | 12% | 5.9% | 4.5% | 4.5% | 4.6× smaller |
| spot, best bid/ask | 2.65 MB | 12% | 5.3% | 100% | 4.9% | 2.0% | 1.7% | 1.7% | 6.7× smaller |
| **perpetual, all channels** | 100.0 MB | 16% | 7.1% | 100% | 7.0% | 2.3% | 1.7% | 1.7% | 9.7× smaller |
| perpetual, order book | 61.5 MB | 12% | 3.7% | 100% | 3.6% | 1.1% | 0.86% | 0.86% | 14× smaller |
| perpetual, trades | 30.4 MB | 22% | 13% | 100% | 13% | 4.3% | 3.4% | 3.4% | 6.5× smaller |
| perpetual, best bid/ask | 7.74 MB | 12% | 5.9% | 100% | 5.8% | 1.6% | 1.3% | 1.3% | 9.1× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 16.7 | 0.10 | 122 | 0.04 | 250 |
| Parquet zstd | 4.39 | 0.14 | 121 | 0.04 | 283 |
| WSVault level 1 | 100.0 | 0.79 | 277 | 0.45 | 204 |
| WSVault level 2 | 4.01 | 1.5 | 200 | 0.54 | 220 |
| WSVault level 3 | 1.72 | 6.0 | 510 | 0.77 | 440 |
| WSVault level 4 | 1.30 | 58.9 | 479 | 0.74 | 437 |
| WSVault level 5 | 1.30 | 56.5 | 475 | 1.00 | 437 |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 16.4 | 0.14 | 121 | 0.06 | 314 |
| Parquet zstd | 7.10 | 0.20 | 122 | 0.08 | 301 |
| WSVault level 1 | 100 | 1.1 | 266 | 0.42 | 204 |
| WSVault level 2 | 6.97 | 2.0 | 202 | 0.61 | 223 |
| WSVault level 3 | 2.27 | 7.5 | 448 | 0.88 | 354 |
| WSVault level 4 | 1.69 | 57.2 | 485 | 0.92 | 425 |
| WSVault level 5 | 1.69 | 58.2 | 484 | 0.79 | 425 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack kucoin_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o kucoin.wsvault
wsvault read --summary kucoin.wsvault
wsvault read kucoin.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("kucoin.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('kucoin.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
