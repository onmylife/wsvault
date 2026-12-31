# Coinbase

Exchange name in archives and options: `coinbase` · Markets: spot (Exchange feed and Advanced Trade)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| Exchange feed `match`, `last_match` | trade |
| Exchange feed `ticker` | ticker |
| Exchange feed `snapshot` / `l2update` | orderbook (snapshot / update) |
| Advanced Trade `market_trades` | trade |
| Advanced Trade `ticker`, `ticker_batch` | ticker |
| Advanced Trade `l2_data` | orderbook |
| Advanced Trade `candles` | candle (5 minutes) |
| `heartbeat(s)`, `subscriptions` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `coinbase_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Exchange feed rows `{"type",..}`; Advanced Trade rows `{"channel","timestamp","events":[..]}`. Times are ISO 8601, kept to the microsecond.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `size` / `trade_id` / `time` | price / base_qty / trade_id / event_ts_us |
| `side` (the maker order) | side is the opposite (the taker) |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `price`, `last_size`, `best_bid` `_size`, `best_ask` `_size` | ticker fields |
| `open_24h` / `high_24h` / `low_24h` / `volume_24h` | 24h fields (turnover null) |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `changes` `[side, price, size]`, `updates[]` | levels |

**candle**

| Exchange field | Canonical field |
|---|---|
| `start` / OHLC / `volume` | open_ts_us / OHLC / vol_base |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

This exchange has more than one version of its feed. The same kind of record is shown for each.

**spot · trade · Advanced Trade feed**

```json
{"r":1797432408264,"local_ts_us":1797432408264082,"m":{"channel":"market_trades","timestamp":"2026-12-16T14:46:47.408498973Z","sequence_num":21,"events":[{"type":"update","trades":[{"product_id":"BTC-USD","trade_id":"1189173380","price":"43523.53","size":"0.00059226","time":"2026-12-16T14:46:47.222703Z","side":"BUY"}]}]}}
```

```json
{"record_type":"trade","exchange":"coinbase","market_type":"spot","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1797432408264082000,"event_ts_us":1797432407222703,"recv_seq":11,"sub_idx":0,"trade_id":"1189173380","price":"43523.53","base_qty":"0.00059226","quote_qty":"25.7772458778","side":-1,"is_snapshot":false}
```

**spot · orderbook · Advanced Trade feed**

```json
{"r":1797432408263,"local_ts_us":1797432408263963,"m":{"channel":"l2_data","timestamp":"2026-12-16T14:46:47.348437566Z","sequence_num":16,"events":[{"type":"update","product_id":"BTC-USD","updates":[{"side":"bid","event_time":"2026-12-16T14:46:47.333453Z","price_level":"43522.75","new_quantity":"0.00023136"},{"side":"bid","event_time":"2026-12-16T14:46:47.333453Z","price_level":"43507.52","new_quantity":"0"},"… 2 more"]}]}}
```

```json
{"record_type":"orderbook","exchange":"coinbase","market_type":"spot","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1797432408263963000,"event_ts_us":1797432407348437,"recv_seq":10,"sub_idx":0,"is_snapshot":false,"bids":[["43522.75","0.00023136"],["43507.52","0"],["43493.16","0.00114845"]],"asks":[["43549.46","0.00919215"]]}
```

**spot · ticker · Advanced Trade feed**

```json
{"r":1797432407361,"local_ts_us":1797432407361571,"m":{"channel":"ticker","timestamp":"2026-12-16T14:46:47.211355372Z","sequence_num":4,"events":[{"type":"snapshot","tickers":[{"type":"ticker","product_id":"ETH-USD","price":"1343.92","volume_24_h":"176041.69385084","low_24_h":"1332.14","high_24_h":"1421.82","low_52_w":"1240.75","high_52_w":"3405.03","price_percent_chg_24_h":"-3.30258594638155","best_bid":"1343.86","best_ask":"1343.87","best_bid_quantity":"2.18467752","best_ask_quantity":"0.0000008"}]}]}}
```

```json
{"record_type":"ticker","exchange":"coinbase","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH-USD","recv_ts_ns":1797432407361571000,"event_ts_us":1797432407211355,"recv_seq":4,"sub_idx":0,"last_px":"1343.92","bid_px":"1343.86","bid_qty":"2.18467752","ask_px":"1343.87","ask_qty":"0.0000008","high_24h":"1421.82","low_24h":"1332.14","vol_24h_base":"176041.69385084","window_type":"rolling_24h"}
```

**spot · candle · Advanced Trade feed**

```json
{"r":1797432409832,"local_ts_us":1797432409832536,"m":{"channel":"candles","timestamp":"2026-12-16T14:46:49.738043371Z","sequence_num":166,"events":[{"type":"update","candles":[{"start":"1797432300","high":"43535.99","low":"43403.54","open":"43403.54","close":"43534.76","volume":"18.54387576","product_id":"BTC-USD"}]}]}}
```

```json
{"record_type":"candle","exchange":"coinbase","market_type":"spot","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1797432409832536000,"event_ts_us":1797432409738043,"recv_seq":14,"sub_idx":0,"interval":"5m","interval_sec":300,"open_ts_us":1797432300000000,"open":"43403.54","high":"43535.99","low":"43403.54","close":"43534.76","vol_base":"18.54387576"}
```

**spot · trade · Exchange feed**

```json
{"r":1797432408560,"local_ts_us":1797432408560922,"m":{"type":"match","trade_id":863895610,"maker_order_id":"eb6cd3b7-954d-48fe-966c-205442491c9a","taker_order_id":"89ff93ed-8bb8-4bac-ba02-4c5857d93908","side":"sell","size":"0.004488","price":"1344.05","product_id":"ETH-USD","sequence":107138403736,"time":"2026-12-16T14:46:48.463235Z"}}
```

```json
{"record_type":"trade","exchange":"coinbase","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH-USD","recv_ts_ns":1797432408560922000,"event_ts_us":1797432408463235,"recv_seq":22,"sub_idx":0,"trade_id":"863895610","price":"1344.05","base_qty":"0.004488","quote_qty":"6.0320964","side":1,"is_snapshot":false}
```

**spot · orderbook · Exchange feed**

```json
{"r":1797432408452,"local_ts_us":1797432408452784,"m":{"type":"l2update","product_id":"ETH-USD","changes":[["buy","1342.29","13.37525535"],["buy","1342.25","0.81862777"],"… 10 more"],"time":"2026-12-16T14:46:47.813381Z"}}
```

```json
{"record_type":"orderbook","exchange":"coinbase","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH-USD","recv_ts_ns":1797432408452784000,"event_ts_us":1797432407813381,"recv_seq":10,"sub_idx":0,"is_snapshot":false,"bids":[["1343.94","0.25731245"],["1343.83","0.88886904"],"… 5 more"],"asks":[["1344.05","0.70831512"],["1344.30","10.00100000"],"… 3 more"]}
```

**spot · ticker · Exchange feed**

```json
{"r":1797432408452,"local_ts_us":1797432408452775,"m":{"type":"ticker","sequence":107138402993,"product_id":"ETH-USD","price":"1344.05","open_24h":"1388.68","volume_24h":"173953.73721571","low_24h":"1332.14","high_24h":"1421.82","volume_30d":"5559876.68140073","best_bid":"1343.94","best_bid_size":"0.21000000","best_ask":"1344.05","best_ask_size":"0.70831512","side":"buy","time":"2026-12-16T14:46:47.781632Z","trade_id":863895608,"last_size":"0.02268488"}}
```

```json
{"record_type":"ticker","exchange":"coinbase","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH-USD","recv_ts_ns":1797432408452775000,"event_ts_us":1797432407781632,"recv_seq":9,"sub_idx":0,"last_px":"1344.05","last_qty":"0.02268488","bid_px":"1343.94","bid_qty":"0.21000000","ask_px":"1344.05","ask_qty":"0.70831512","open_24h":"1388.68","high_24h":"1421.82","low_24h":"1332.14","vol_24h_base":"173953.73721571","window_type":"rolling_24h"}
```
<!-- /samples -->

## Known limits

- Order books carry no sequence numbers in these channels.
- Advanced Trade tickers send no open.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws-feed.exchange.coinbase.com` (the Exchange feed). The built-in collector asks for `matches` and `ticker_batch` of every online product. `ticker_batch` gives the best quotes every 5 s when they changed.
- The book `level2_batch` (a snapshot and then changes) is taken only for BTC-USD, BTC-EUR, BTC-GBP, BTC-USDT, ETH-USD, SOL-USD and XRP-USD, and `ticker` only for the four BTC products of these.
- One connection holds 100 products, one subscribe request 50. About 7 connections are used in all.
- Documented limits: 8 requests a second per address, 100 messages a second, 10 subscriptions to the same product and channel.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- `side` of a trade is that of the order that was waiting in the book. The taker is on the opposite side, and the `side` of the record is turned round accordingly.
- One message of book changes mixes bids and asks.

## History

- Candles that can be downloaded: 1, 5 and 15 minutes, 1 hour, day. There are no 30-minute, 4-hour, weekly or monthly candles.
- wsvault asks for a period of 290 candles at a time.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 32% | 18% | 100% | 18% | 9.6% | 8.0% | 7.9% | 4.0× smaller |
| order book | 68.0 MB | 32% | 18% | 100% | 18% | 10% | 8.5% | 8.5% | 3.7× smaller |
| trades | 18.0 MB | 30% | 18% | 100% | 17% | 12% | 10% | 10% | 3.0× smaller |
| ticker | 13.9 MB | 23% | 12% | 100% | 12% | 4.3% | 3.3% | 3.3% | 7.1× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 31.8 | 0.31 | 136 | 0.11 | 307 |
| Parquet zstd | 18.0 | 0.51 | 127 | 0.16 | 270 |
| WSVault level 1 | 100 | 1.3 | 290 | 0.86 | 205 |
| WSVault level 2 | 17.9 | 2.7 | 195 | 1.1 | 222 |
| WSVault level 3 | 9.62 | 7.0 | 476 | 0.79 | 458 |
| WSVault level 4 | 8.03 | 30.8 | 403 | 1.1 | 288 |
| WSVault level 5 | 7.93 | 129.6 | 439 | 0.86 | 287 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack coinbase_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o coinbase.wsvault
wsvault read --summary coinbase.wsvault
wsvault read coinbase.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coinbase.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coinbase.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
