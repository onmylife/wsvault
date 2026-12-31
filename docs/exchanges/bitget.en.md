# Bitget

Exchange name in archives and options: `bitget` · Markets: spot, USDT-M perp

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade` | trade |
| `books1` | bbo |
| `books5`, `books15` | orderbook (snapshot) |
| `books` | orderbook (snapshot / update) |
| `ticker` | ticker (+ derivative and open interest on perps) |
| `candle*` | candle |
| subscription replies, `pong` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `bitget_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"action","arg":{"instType","channel","instId"},"data":[..],"ts"}`; `instType` `SPOT` is spot, anything else perp.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `size` / `side` / `tradeId` / `ts` | price / base_qty / side / trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` | levels |
| `seq` / `pseq` | seq_start, seq_end / seq_prev |
| `checksum` (`books` only) | checksum |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `lastPr`, `bidPr` `bidSz`, `askPr` `askSz`, `open24h`, `high24h`, `low24h` | ticker fields |
| `baseVolume` / `quoteVolume` | vol_24h_base / turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPrice` / `indexPrice` / `fundingRate` / `nextFundingTime` | mark_funding fields |
| `holdingAmount` | open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `[ts, o, h, l, c, baseVol, quoteVol]` | open_ts_us, OHLC, vol_base, turnover_quote |

**bbo** (`books1`)

| Exchange field | Canonical field |
|---|---|
| `bids[0]` / `asks[0]` `[price, size]` | bid / ask (0 → `null` side) |
| `seq` | update_id |
| `ts` | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797432407944,"local_ts_us":1797432407944529,"m":{"action":"update","arg":{"instType":"USDT-FUTURES","channel":"trade","instId":"ETHUSDT"},"data":[{"ts":"1797432407924","price":"1344.66","size":"1.6","side":"buy","tradeId":"1517106966288908288"}],"ts":1797432407925}}
```

```json
{"record_type":"trade","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407944529000,"event_ts_us":1797432407924000,"recv_seq":42,"sub_idx":0,"trade_id":"1517106966288908288","price":"1344.66","base_qty":"1.6","quote_qty":"2151.456","side":1,"is_snapshot":false}
```

**perp · bbo**

```json
{"r":1797432407239,"local_ts_us":1797432407239712,"m":{"action":"snapshot","arg":{"instType":"USDT-FUTURES","channel":"books1","instId":"ETHUSDT"},"data":[{"asks":[["1344.77","50.8"]],"bids":[["1344.76","0.2"]],"ts":"1797432407190","seq":1145275636768,"pseq":0}],"ts":1797432407191}}
```

```json
{"record_type":"bbo","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407239712000,"event_ts_us":1797432407190000,"recv_seq":15,"sub_idx":0,"bid_px":"1344.76","bid_qty":"0.2","ask_px":"1344.77","ask_qty":"50.8","mid_px":"1344.765","spread":"0.01","update_id":1145275636768}
```

**perp · orderbook**

```json
{"r":1797432407416,"local_ts_us":1797432407416395,"m":{"action":"snapshot","arg":{"instType":"USDT-FUTURES","channel":"books5","instId":"ETHUSDT"},"data":[{"asks":[["1344.66","67.29"],["1344.67","0.15"],"… 3 more"],"bids":[["1344.65","6.5"],["1344.61","0.02"],"… 3 more"],"ts":"1797432407400","seq":1145275648147,"pseq":0}],"ts":1797432407401}}
```

```json
{"record_type":"orderbook","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407416395000,"event_ts_us":1797432407400000,"recv_seq":37,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"seq_start":1145275648147,"seq_end":1145275648147,"bids":[["1344.65","6.5"],["1344.61","0.02"],"… 3 more"],"asks":[["1344.66","67.29"],["1344.67","0.15"],"… 3 more"]}
```

**perp · ticker**

```json
{"r":1797432407273,"local_ts_us":1797432407273605,"m":{"action":"snapshot","arg":{"instType":"USDT-FUTURES","channel":"ticker","instId":"ETHUSDT"},"data":[{"instId":"ETHUSDT","lastPr":"1344.74","bidPr":"1344.59","askPr":"1344.6","bidSz":"92.44","askSz":"0.02","open24h":"1390.70","high24h":"1422.37","low24h":"1332.49","change24h":"-0.03305","fundingRate":"0.000057","nextFundingTime":"1797436800000","markPrice":"1344.51","indexPrice":"1345.4741304347826087","holdingAmount":"761337.70000000415","baseVolume":"774621.72","quoteVolume":"1070291676.9217","openUtc":"1380.40","symbolType":"1","symbol":"ETHUSDT","ts":"1797432407231"}],"ts":1797432407232}}
```

```json
{"record_type":"ticker","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407273605000,"event_ts_us":1797432407231000,"recv_seq":25,"sub_idx":0,"last_px":"1344.74","bid_px":"1344.59","bid_qty":"92.44","ask_px":"1344.6","ask_qty":"0.02","open_24h":"1390.70","high_24h":"1422.37","low_24h":"1332.49","vol_24h_base":"774621.72","turnover_24h_quote":"1070291676.9217","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1797432407273,"local_ts_us":1797432407273605,"m":{"action":"snapshot","arg":{"instType":"USDT-FUTURES","channel":"ticker","instId":"ETHUSDT"},"data":[{"instId":"ETHUSDT","lastPr":"1344.74","bidPr":"1344.59","askPr":"1344.6","bidSz":"92.44","askSz":"0.02","open24h":"1390.70","high24h":"1422.37","low24h":"1332.49","change24h":"-0.03305","fundingRate":"0.000057","nextFundingTime":"1797436800000","markPrice":"1344.51","indexPrice":"1345.4741304347826087","holdingAmount":"761337.70000000415","baseVolume":"774621.72","quoteVolume":"1070291676.9217","openUtc":"1380.40","symbolType":"1","symbol":"ETHUSDT","ts":"1797432407231"}],"ts":1797432407232}}
```

```json
{"record_type":"derivative","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407273605000,"event_ts_us":1797432407231000,"recv_seq":25,"sub_idx":0,"sub_event":"mark_funding","mark_px":"1344.51","index_px":"1345.4741304347826087","funding_rate":"0.000057","next_funding_ts_us":1797436800000000}
```

**perp · candle**

```json
{"r":1797432411049,"local_ts_us":1797432411049623,"m":{"action":"update","arg":{"instType":"USDT-FUTURES","channel":"candle1m","instId":"ETHUSDT"},"data":[["1797432360000","1342.29","1345.13","1341.91","1344.97","235.7","316743.4385","316743.4385"]],"ts":1797432411014}}
```

```json
{"record_type":"candle","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432411049623000,"event_ts_us":1797432411049623,"recv_seq":49,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1342.29","high":"1345.13","low":"1341.91","close":"1344.97","vol_base":"235.7","turnover_quote":"316743.4385"}
```

**spot · trade**

```json
{"r":1797432407759,"local_ts_us":1797432407759042,"m":{"action":"update","arg":{"instType":"SPOT","channel":"trade","instId":"ETHUSDT"},"data":[{"ts":"1797432407743","price":"1345.6","size":"0.0089","side":"buy","tradeId":"1517106965529772032"}],"ts":1797432407743}}
```

```json
{"record_type":"trade","exchange":"bitget","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407759042000,"event_ts_us":1797432407743000,"recv_seq":42,"sub_idx":0,"trade_id":"1517106965529772032","price":"1345.6","base_qty":"0.0089","quote_qty":"11.97584","side":1,"is_snapshot":false}
```

**spot · bbo**

```json
{"r":1797432407025,"local_ts_us":1797432407025106,"m":{"action":"snapshot","arg":{"instType":"SPOT","channel":"books1","instId":"ETHUSDT"},"data":[{"asks":[["1345.73","4.8236"]],"bids":[["1345.72","1.0857"]],"ts":"1797432407010","seq":1425171838984,"pseq":0}],"ts":1797432407010}}
```

```json
{"record_type":"bbo","exchange":"bitget","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407025106000,"event_ts_us":1797432407010000,"recv_seq":26,"sub_idx":0,"bid_px":"1345.72","bid_qty":"1.0857","ask_px":"1345.73","ask_qty":"4.8236","mid_px":"1345.725","spread":"0.01","update_id":1425171838984}
```

**spot · orderbook**

```json
{"r":1797432407012,"local_ts_us":1797432407012427,"m":{"action":"snapshot","arg":{"instType":"SPOT","channel":"books5","instId":"ETHUSDT"},"data":[{"asks":[["1345.62","0.8191"],["1345.63","90.7137"],"… 3 more"],"bids":[["1345.61","15.1462"],["1345.6","0.3229"],"… 3 more"],"ts":"1797432407000","seq":1425171837015,"pseq":0}],"ts":1797432407000}}
```

```json
{"record_type":"orderbook","exchange":"bitget","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407012427000,"event_ts_us":1797432407000000,"recv_seq":25,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"seq_start":1425171837015,"seq_end":1425171837015,"bids":[["1345.61","15.1462"],["1345.6","0.3229"],"… 3 more"],"asks":[["1345.62","0.8191"],["1345.63","90.7137"],"… 3 more"]}
```

**spot · ticker**

```json
{"r":1797432407769,"local_ts_us":1797432407769014,"m":{"action":"snapshot","arg":{"instType":"SPOT","channel":"ticker","instId":"ETHUSDT"},"data":[{"instId":"ETHUSDT","lastPr":"1345.6","open24h":"1385.22","high24h":"1423","low24h":"1333.73","change24h":"-0.03295","bidPr":"1345.59","askPr":"1345.6","bidSz":"1.0857","askSz":"80.329","baseVolume":"140160.9006","quoteVolume":"194108398.3974","openUtc":"1381.19","changeUtc24h":"-0.02627","ts":"1797432407748"}],"ts":1797432407753}}
```

```json
{"record_type":"ticker","exchange":"bitget","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407769014000,"event_ts_us":1797432407748000,"recv_seq":44,"sub_idx":0,"last_px":"1345.6","bid_px":"1345.59","bid_qty":"1.0857","ask_px":"1345.6","ask_qty":"80.329","open_24h":"1385.22","high_24h":"1423","low_24h":"1333.73","vol_24h_base":"140160.9006","turnover_24h_quote":"194108398.3974","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797432409512,"local_ts_us":1797432409512902,"m":{"action":"update","arg":{"instType":"SPOT","channel":"candle1m","instId":"ETHUSDT"},"data":[["1797432360000","1343.31","1345.75","1342.97","1345.72","130.8775","175999.08885","175999.08885"]],"ts":1797432409492}}
```

```json
{"record_type":"candle","exchange":"bitget","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432409512902000,"event_ts_us":1797432409512902,"recv_seq":48,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1343.31","high":"1345.75","low":"1342.97","close":"1345.72","vol_base":"130.8775","turnover_quote":"175999.08885"}
```
<!-- /samples -->

## Known limits

- Coin-margined (`BTCUSD`) contracts are not covered.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws.bitget.com/v2/ws/public`. The built-in collector asks for `trade` of every trading spot pair and USDT perp.
- `books15` and `ticker` are taken only for BTC, ETH, SOL and XRPUSDT, `candle1m` only for the BTCUSDT perp. For every symbol, `books15` would bring about 12,000 rows a second and `ticker` about 17,000 (2026-12-28).
- One connection holds 100 symbols, one subscribe request 40. Connections are opened 1 s apart.
- Documented limits: 1,000 channels per connection (fewer than 50 recommended), 240 subscribe requests an hour, 4,096 bytes per request, 100 connections per address.
- The plain text `ping` keeps a connection open. A connection with only rarely traded symbols can be silent for long; it is alive as long as `pong` comes back.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- At 18:00 and 21:00 UTC the connections of several exchanges were cut at the same moment two days in a row (2026-12-28 and 29). They were usually back within 1 to 2 s.
- Some symbols contain Chinese characters (`哈基米USDT`). A candle request for this one was answered with `invalid symbol`.

## History

- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month (spot and perps). One answer gives 200.
- Requests 0.35 s apart get the connection cut without any refusal message. wsvault sends them 0.5 s apart.
- Daily spot candles begin at 16:00 UTC; daily perp candles are taken with days from 00:00 UTC. Do not compare the two by date.
- The exchange has a page for downloading past trades. Whether it can be used automatically is not confirmed.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 18% | 8.2% | 100% | 8.5% | 3.5% | 2.6% | 2.6% | 7.0× smaller |
| spot, order book | 63.1 MB | 16% | 7.1% | 100% | 7.0% | 2.7% | 2.1% | 2.1% | 7.4× smaller |
| spot, trades | 23.2 MB | 20% | 11% | 100% | 11% | 4.3% | 3.7% | 3.7% | 5.3× smaller |
| spot, ticker | 13.2 MB | 13% | 6.6% | 100% | 6.0% | 2.1% | 1.7% | 1.7% | 7.8× smaller |
| **perpetual, all channels** | 100.0 MB | 18% | 8.3% | 100% | 8.5% | 3.1% | 2.5% | 2.5% | 7.1× smaller |
| perpetual, order book | 38.6 MB | 18% | 8.8% | 100% | 8.8% | 3.4% | 2.6% | 2.6% | 7.0× smaller |
| perpetual, trades | 30.8 MB | 17% | 9.9% | 100% | 9.8% | 3.8% | 3.3% | 3.3% | 5.2× smaller |
| perpetual, ticker | 30.3 MB | 11% | 4.4% | 100% | 3.9% | 1.2% | 0.93% | 0.93% | 12× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 18.1 | 0.12 | 123 | 0.04 | 281 |
| Parquet zstd | 8.24 | 0.18 | 128 | 0.06 | 274 |
| WSVault level 1 | 100 | 0.67 | 227 | 0.46 | 203 |
| WSVault level 2 | 8.47 | 1.3 | 241 | 0.45 | 224 |
| WSVault level 3 | 3.48 | 5.8 | 533 | 0.77 | 448 |
| WSVault level 4 | 2.60 | 13.8 | 388 | 0.77 | 275 |
| WSVault level 5 | 2.55 | 64.4 | 387 | 0.54 | 274 |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 17.7 | 0.11 | 125 | 0.05 | 269 |
| Parquet zstd | 8.27 | 0.18 | 126 | 0.07 | 299 |
| WSVault level 1 | 100 | 0.79 | 264 | 0.45 | 203 |
| WSVault level 2 | 8.50 | 1.4 | 233 | 0.57 | 223 |
| WSVault level 3 | 3.15 | 5.5 | 304 | 0.72 | 262 |
| WSVault level 4 | 2.49 | 18.4 | 325 | 0.70 | 260 |
| WSVault level 5 | 2.54 | 78.8 | 372 | 0.70 | 263 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack bitget_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitget.wsvault
wsvault read --summary bitget.wsvault
wsvault read bitget.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitget.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitget.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
