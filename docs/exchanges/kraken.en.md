# Kraken

Exchange name in archives and options: `kraken` · Markets: spot (v2), linear multi-collateral perps (`PF_`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| spot `trade` | trade |
| spot `ticker` | ticker |
| spot `book` | orderbook (snapshot / update, with checksum) |
| spot `ohlc` | candle |
| futures `trade`, `trade_snapshot` | trade |
| futures `book_snapshot` / `book` | orderbook |
| futures `ticker` | ticker + derivative + open interest |
| `heartbeat`, `status`, `event` and `method` replies | not normalized (raw kept losslessly) |
| futures other than `PF_` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 40,000 rows, 86 not normalized: `heartbeat`.

## Collection and envelope

- File name: `kraken_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Spot v2 `{"channel","type","data":[..]}`; futures `{"feed","product_id",..}`. `XBT` becomes `BTC`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `qty` / `side` | price / base_qty / side |
| `trade_id` (spot) / `uid` (futures) | trade_id |
| futures `type` = `fill` | is_liquidation false |

**ticker**

| Exchange field | Canonical field |
|---|---|
| spot `last`, `bid` `bid_qty`, `ask` `ask_qty`, `high`, `low`, `volume` | ticker fields; open_24h = last − change |
| futures `volumeQuote` | turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPrice` / `index` | mark_px / index_px |
| `relative_funding_rate` / `relative_funding_rate_prediction` | funding_rate / next_funding_rate |
| `next_funding_rate_time` | next_funding_ts_us |
| `openInterest` | open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `interval` / `interval_begin` / OHLC / `volume` / `trades` | interval_sec / open_ts_us / OHLC / vol_base / trade_count |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| spot v2 `book`: `type` `snapshot` / `update` | is_snapshot; depth_limit = levels of a snapshot |
| spot v2 `bids` / `asks` `{price, qty}`, `checksum`, `timestamp` | levels, checksum, event_ts_us |
| futures `book_snapshot` `bids` / `asks` `{price, qty}`, `seq`, `timestamp` | snapshot, seq_start = seq_end, event_ts_us |
| futures `book` `side`, `price`, `qty`, `seq` | update of one level on that side |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

This exchange has more than one version of its feed. The same kind of record is shown for each.

**spot · orderbook**

```json
{"r":1798027313190,"us":1798027313190150,"v":"kraken","c":"btc","m":{"channel":"book","type":"update","data":[{"symbol":"BTC/USD","bids":[],"asks":[{"price":47170.1,"qty":0.00214815}],"checksum":64177323,"timestamp":"2026-12-23T12:01:53.045877Z"}]}}
```

```json
{"record_type":"orderbook","exchange":"kraken","market_type":"spot","symbol":"BTC-USD","raw_symbol":"BTC/USD","recv_ts_ns":1798027313190150000,"event_ts_us":1798027313045877,"recv_seq":31,"sub_idx":0,"is_snapshot":false,"checksum":64177323,"bids":[],"asks":[["47170.1","0.00214815"]]}
```

**spot · ticker**

```json
{"r":1798027313240,"us":1798027313240908,"v":"kraken","c":"btc","m":{"channel":"ticker","type":"snapshot","data":[{"symbol":"BTC/CAD","bid":67796.2,"bid_qty":0.00042397,"ask":67811.6,"ask_qty":0.01047190,"last":67796.7,"volume":27.45714863,"vwap":66861.8,"low":64500.0,"high":71067.3,"change":2819.3,"change_pct":4.34,"trades":1995,"timestamp":"2026-12-23T12:01:49.780269Z"}]}}
```

```json
{"record_type":"ticker","exchange":"kraken","market_type":"spot","symbol":"BTC-CAD","raw_symbol":"BTC/CAD","recv_ts_ns":1798027313240908000,"event_ts_us":1798027309780269,"recv_seq":77,"sub_idx":0,"last_px":"67796.7","bid_px":"67796.2","bid_qty":"0.00042397","ask_px":"67811.6","ask_qty":"0.01047190","open_24h":"64977.4","high_24h":"71067.3","low_24h":"64500.0","vol_24h_base":"27.45714863","window_type":"rolling_24h"}
```

**perp · trade · futures v1 (ends 2027-03-01)**

```json
{"r":1797432409226,"local_ts_us":1797432409226535,"m":{"product_id":"PF_ETHUSD","feed":"trade","uid":"72d32f80-5b5e-49d7-a34c-33bd91b362d0","side":"buy","type":"fill","time":1797432409064,"qty":0.053,"price":1344.4,"seq":451426}}
```

```json
{"record_type":"trade","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1797432409226535000,"event_ts_us":1797432409064000,"recv_seq":27,"sub_idx":0,"trade_id":"72d32f80-5b5e-49d7-a34c-33bd91b362d0","price":"1344.4","base_qty":"0.053","quote_qty":"71.2532","side":1,"is_snapshot":false,"is_liquidation":false}
```

**perp · orderbook · futures v1 (ends 2027-03-01)**

```json
{"r":1797432408435,"local_ts_us":1797432408435231,"m":{"feed":"book","product_id":"PF_ETHUSD","side":"buy","seq":315891905,"price":1343.7,"qty":17.481,"timestamp":1797432407537}}
```

```json
{"record_type":"orderbook","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1797432408435231000,"event_ts_us":1797432407537000,"recv_seq":16,"sub_idx":0,"is_snapshot":false,"seq_start":315891905,"seq_end":315891905,"bids":[["1343.7","17.481"]],"asks":[]}
```

**perp · ticker · futures v1 (ends 2027-03-01)**

```json
{"r":1797432408174,"local_ts_us":1797432408174796,"m":{"time":1797432407364,"product_id":"PF_ETHUSD","funding_rate":-0.011236377075,"funding_rate_prediction":0.000349459506000447,"relative_funding_rate":-8.210125e-6,"relative_funding_rate_prediction":2.60316666667e-7,"next_funding_rate_time":1797433200000,"leverage":"100x","premium":0.033492,"feed":"ticker","bid":1344.0,"ask":1344.1,"bid_size":0.074,"ask_size":28.356,"volume":115206.815,"dtm":0,"index":1343.6,"last":1344.4,"change":-3.2,"suspended":false,"tag":"perpetual","pair":"ETH:USD","openInterest":25126.542,"markPrice":1343.56703029349,"maturityTime":0,"post_only":false,"volumeQuote":159524565.6003,"open":1388.9,"high":1422.2,"low":1331.6}}
```

```json
{"record_type":"ticker","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1797432408174796000,"event_ts_us":1797432407364000,"recv_seq":10,"sub_idx":0,"last_px":"1344.4","bid_px":"1344.0","bid_qty":"0.074","ask_px":"1344.1","ask_qty":"28.356","open_24h":"1388.9","high_24h":"1422.2","low_24h":"1331.6","vol_24h_base":"115206.815","turnover_24h_quote":"159524565.6003","window_type":"rolling_24h"}
```

**perp · derivative · futures v1 (ends 2027-03-01)**

```json
{"r":1797432408174,"local_ts_us":1797432408174796,"m":{"time":1797432407364,"product_id":"PF_ETHUSD","funding_rate":-0.011236377075,"funding_rate_prediction":0.000349459506000447,"relative_funding_rate":-8.210125e-6,"relative_funding_rate_prediction":2.60316666667e-7,"next_funding_rate_time":1797433200000,"leverage":"100x","premium":0.033492,"feed":"ticker","bid":1344.0,"ask":1344.1,"bid_size":0.074,"ask_size":28.356,"volume":115206.815,"dtm":0,"index":1343.6,"last":1344.4,"change":-3.2,"suspended":false,"tag":"perpetual","pair":"ETH:USD","openInterest":25126.542,"markPrice":1343.56703029349,"maturityTime":0,"post_only":false,"volumeQuote":159524565.6003,"open":1388.9,"high":1422.2,"low":1331.6}}
```

```json
{"record_type":"derivative","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1797432408174796000,"event_ts_us":1797432407364000,"recv_seq":10,"sub_idx":0,"sub_event":"mark_funding","mark_px":"1343.56703029349","index_px":"1343.6","funding_rate":"-0.000008210125","next_funding_rate":"0.000000260316666667","next_funding_ts_us":1797433200000000}
```

**perp · trade · futures, unified socket**

```json
{"r":1798569692524,"us":1798569692524137,"v":"kraken","c":"futures","m":{"channel":"trade","type":"update","data":[{"symbol":"PF_ETHUSD","side":"buy","price":1529.9,"qty":0.884,"ord_type":"limit","trade_id":79806141,"timestamp":"2026-12-29T18:41:32.492402997Z"}]}}
```

```json
{"record_type":"trade","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1798569692524137000,"event_ts_us":1798569692492402,"recv_seq":27,"sub_idx":0,"trade_id":"79806141","price":"1529.9","base_qty":"0.884","quote_qty":"1352.4316","side":1,"is_snapshot":false}
```

**perp · orderbook · futures, unified socket**

```json
{"r":1798569674227,"us":1798569674227137,"v":"kraken","c":"futures","m":{"channel":"book","type":"update","data":[{"symbol":"PF_ETHUSD","checksum":707667748,"timestamp":"2026-12-29T18:41:14.192960977Z","bids":[],"asks":[{"price":1530.0,"qty":6.574}]}]}}
```

```json
{"record_type":"orderbook","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1798569674227137000,"event_ts_us":1798569674192960,"recv_seq":13,"sub_idx":0,"is_snapshot":false,"checksum":707667748,"bids":[],"asks":[["1530.0","6.574"]]}
```

**perp · ticker · futures, unified socket**

```json
{"r":1798569677057,"us":1798569677057137,"v":"kraken","c":"futures","m":{"channel":"ticker","type":"update","data":[{"symbol":"PF_XBTUSD","timestamp":"2026-12-29T18:41:17.000087184Z","volume":6214.6705,"volume_quote":301336788.009500026702880859,"suspended":false,"bid":47783,"ask":47784,"last":47778,"low":47735,"high":49253,"open":48470,"mark":47779.54948374539,"premium":0.007576,"bid_qty":0.0893,"ask_qty":0.0841,"vwap":48487.9750277186859706,"change":-692,"change_pct":-1.4300,"open_interest":2789.45670000000,"funding_rate":0.178808618509432667,"funding_rate_prediction":-0.323852684633484056,"relative_funding_rate":0.000003725004166667,"relative_funding_rate_prediction":-0.000006770683333333,"trades":174819,"next_funding_rate_time":"2026-12-29T19:00:00.000000000Z"}]}}
```

```json
{"record_type":"ticker","exchange":"kraken","market_type":"perp","symbol":"BTC-USD","raw_symbol":"PF_XBTUSD","recv_ts_ns":1798569677057137000,"event_ts_us":1798569677000087,"recv_seq":24,"sub_idx":0,"last_px":"47778","bid_px":"47783","bid_qty":"0.0893","ask_px":"47784","ask_qty":"0.0841","open_24h":"48470","high_24h":"49253","low_24h":"47735","vol_24h_base":"6214.6705","turnover_24h_quote":"301336788.009500026702880859","window_type":"rolling_24h"}
```

**perp · derivative · futures, unified socket**

```json
{"r":1798569677057,"us":1798569677057137,"v":"kraken","c":"futures","m":{"channel":"ticker","type":"update","data":[{"symbol":"PF_XBTUSD","timestamp":"2026-12-29T18:41:17.000087184Z","volume":6214.6705,"volume_quote":301336788.009500026702880859,"suspended":false,"bid":47783,"ask":47784,"last":47778,"low":47735,"high":49253,"open":48470,"mark":47779.54948374539,"premium":0.007576,"bid_qty":0.0893,"ask_qty":0.0841,"vwap":48487.9750277186859706,"change":-692,"change_pct":-1.4300,"open_interest":2789.45670000000,"funding_rate":0.178808618509432667,"funding_rate_prediction":-0.323852684633484056,"relative_funding_rate":0.000003725004166667,"relative_funding_rate_prediction":-0.000006770683333333,"trades":174819,"next_funding_rate_time":"2026-12-29T19:00:00.000000000Z"}]}}
```

```json
{"record_type":"derivative","exchange":"kraken","market_type":"perp","symbol":"BTC-USD","raw_symbol":"PF_XBTUSD","recv_ts_ns":1798569677057137000,"event_ts_us":1798569677000087,"recv_seq":24,"sub_idx":0,"sub_event":"mark_funding","mark_px":"47779.54948374539","funding_rate":"0.000003725004166667","next_funding_rate":"-0.000006770683333333","next_funding_ts_us":1798570800000000}
```

**spot · trade**

```json
{"r":1797432407697,"local_ts_us":1797432407697645,"m":{"channel":"trade","type":"update","data":[{"symbol":"ETH/USD","side":"sell","price":1343.78,"qty":0.04660589,"ord_type":"limit","trade_id":71037301,"timestamp":"2026-12-16T14:46:47.429999Z"}]}}
```

```json
{"record_type":"trade","exchange":"kraken","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH/USD","recv_ts_ns":1797432407697645000,"event_ts_us":1797432407429999,"recv_seq":13,"sub_idx":0,"trade_id":"71037301","price":"1343.78","base_qty":"0.04660589","quote_qty":"62.6280628642","side":-1,"is_snapshot":false}
```

**spot · candle**

```json
{"r":1797432407697,"local_ts_us":1797432407697701,"m":{"channel":"ohlc","type":"update","timestamp":"2026-12-16T14:46:47.429999556Z","data":[{"symbol":"ETH/USD","open":1341.86,"high":1343.78,"low":1341.86,"close":1343.78,"trades":12,"volume":24.18006705,"vwap":1343.43,"interval_begin":"2026-12-16T14:46:00.000000000Z","interval":1,"timestamp":"2026-12-16T14:47:00.000000Z"}]}}
```

```json
{"record_type":"candle","exchange":"kraken","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH/USD","recv_ts_ns":1797432407697701000,"event_ts_us":1797432407429999,"recv_seq":15,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1341.86","high":"1343.78","low":"1341.86","close":"1343.78","vol_base":"24.18006705","trade_count":12}
```
<!-- /samples -->

## Known limits

- Futures `funding_rate` (per contract, in USD) is not used; the relative rate is.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- Spot uses `wss://ws.kraken.com/v2`, futures `wss://futures.kraken.com/ws/v1`.
- The exchange has announced that this futures address closes on 2027-03-01. The built-in collector still uses it.
- The built-in collector asks for `trade` of every online spot pair and `PF_` perp, and for `ticker` of every `PF_` perp.
- Spot books have 25 levels and are taken only for BTC in USD, EUR, GBP, CAD and CHF and for ETH/USD, SOL/USD and XRP/USD. Spot tickers and 1-minute candles are taken for BTC only, the futures book for `PF_XBTUSD` only.
- A spot connection holds 200 pairs, a futures connection 100.
- Documented limits: about 150 spot connection attempts in 10 minutes per address; 100 connections and 100 requests a second for futures.
- `{"method":"ping"}` keeps a spot connection open.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- The market list writes `XBT` and `XDG`, but the v2 connection wants `BTC` and `DOGE`.
- The checksum of a spot book is the CRC32 of its ten best levels. Read on from a snapshot, every one agreed (1,544,904 rows). It cannot be checked from the middle of a stream.
- `timestamp` of a candle message is the end of the candle; its start is `interval_begin`.

## History

- Only spot candles can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week.
- Only the newest 720 candles are given, which is 12 hours of 1-minute candles. No end time can be asked for, so older candles cannot be had this way.
- The last candle is not finished yet.
- Candles name pairs otherwise than the live feed: old pairs have a letter before the coin and the money (`XXBTZUSD`, `XETHXXBT`), the others are written in one word (`XBTUSDT`, `ADAUSD`); bitcoin is `XBT` and dogecoin `XDG`. Since the 0.8.0 development version all are read and found as `BTC-USD`, `BTC-USDT` and so on.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 19% | 11% | 100% | 10% | 5.4% | 3.7% | 3.7% | 5.0× smaller |
| spot, order book | 99.2 MB | 18% | 10% | 100% | 10% | 5.3% | 3.8% | 3.8% | 4.9× smaller |
| **perpetual (unified API), all channels** | 67.1 MB | 17% | 9.7% | 100% | 9.4% | 5.6% | 3.7% | 3.6% | 4.5× smaller |
| perpetual (unified API), order book | 60.2 MB | 15% | 8.7% | 100% | 8.9% | 5.6% | 3.5% | 3.5% | 4.4× smaller |
| perpetual (unified API), ticker | 5.21 MB | 33% | 8.4% | 100% | 7.0% | 3.0% | 2.7% | 2.7% | 12× smaller |
| **perpetual, all channels** | 100.0 MB | 18% | 9.8% | 100% | 9.8% | 2.9% | 2.3% | 2.3% | 7.8× smaller |
| perpetual, order book | 90.5 MB | 16% | 9.2% | 100% | 9.3% | 2.9% | 2.2% | 2.2% | 7.2× smaller |
| perpetual, ticker | 9.19 MB | 23% | 7.3% | 100% | 5.9% | 2.5% | 2.1% | 2.1% | 11× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 18.6 | 0.15 | 140 | 0.06 | 293 |
| Parquet zstd | 10.5 | 0.25 | 126 | 0.10 | 259 |
| WSVault level 1 | 100 | 0.83 | 222 | 0.54 | 202 |
| WSVault level 2 | 10.3 | 1.5 | 170 | 0.61 | 223 |
| WSVault level 3 | 5.35 | 1.6 | 233 | 0.37 | 99 |
| WSVault level 4 | 3.73 | 55.6 | 278 | 0.61 | 200 |
| WSVault level 5 | 3.73 | 63.5 | 283 | 0.61 | 199 |

Time and memory for the 67.1 MB of all perpetual (unified API) channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 11.3 | 0.09 | 148 | 0.04 | 254 |
| Parquet zstd | 6.49 | 0.17 | 131 | 0.05 | 261 |
| WSVault level 1 | 67.1 | 0.81 | 285 | 0.33 | 171 |
| WSVault level 2 | 6.32 | 1.1 | 194 | 0.39 | 256 |
| WSVault level 3 | 3.73 | 1.8 | 287 | 0.31 | 158 |
| WSVault level 4 | 2.49 | 11.8 | 280 | 0.47 | 190 |
| WSVault level 5 | 2.45 | 54.2 | 337 | 0.42 | 182 |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 17.8 | 0.21 | 153 | 0.08 | 310 |
| Parquet zstd | 9.79 | 0.34 | 147 | 0.12 | 304 |
| WSVault level 1 | 100 | 0.88 | 224 | 0.67 | 172 |
| WSVault level 2 | 9.79 | 1.9 | 116 | 1.00 | 254 |
| WSVault level 3 | 2.93 | 3.4 | 271 | 0.70 | 257 |
| WSVault level 4 | 2.27 | 18.3 | 330 | 0.67 | 220 |
| WSVault level 5 | 2.27 | 16.2 | 333 | 0.40 | 220 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack kraken_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o kraken.wsvault
wsvault read --summary kraken.wsvault
wsvault read kraken.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("kraken.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('kraken.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
