# One Trading

Exchange name in archives and options: `onetrading` · Markets: spot, futures · Symbols: `BTC_USDC` → `BTC-USDC`, `BTC_USD_P` → `BTC-USD`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `PRICE_TICKS` | trade | `price` / `amount` / `taker_side` / `time` → price / base_qty / side / event_ts_us |
| `ORDER_BOOK` | orderbook (snapshot, then changes) | `bids` / `asks` or `changes` / `unum_bids` → bids / asks / seq_end |
| `BOOK_TICKER` | bbo | `best_bid` / `bid_amount` / `best_ask` / `ask_amount` → bid_px / bid_qty / ask_px / ask_qty |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**futures · trade**

```json
{"r":1798735673263,"us":1798735673263714,"v":"onetrading","c":"futures","m":{"type":"PRICE_TICK","channel_name":"PRICE_TICKS","time":1798735675392872187,"instrument_code":"SOL_USD_P","price":"59.243","amount":"0.5064","volume":"30.0006552","best_bid":"59.243","best_ask":"59.253","taker_side":"SELL"}}
```

```json
{"record_type":"trade","exchange":"onetrading","market_type":"futures","symbol":"SOL-USD","raw_symbol":"SOL_USD_P","recv_ts_ns":1798735673263714000,"event_ts_us":1798735675392872,"recv_seq":4,"sub_idx":0,"trade_id":"1798735675392872_0","price":"59.243","base_qty":"0.5064","quote_qty":"30.0006552","side":-1,"is_snapshot":false}
```

**futures · bbo**

```json
{"r":1798735681665,"us":1798735681665910,"v":"onetrading","c":"futures","m":{"type":"BOOK_TICK","time":1798735683794052243,"instrument_code":"ADA_USD_P","data":{"best_bid":"0.12477","bid_amount":"925037.2","best_ask":"0.1249","ask_amount":"60096.9"}}}
```

```json
{"record_type":"bbo","exchange":"onetrading","market_type":"futures","symbol":"ADA-USD","raw_symbol":"ADA_USD_P","recv_ts_ns":1798735681665910000,"event_ts_us":1798735683794052,"recv_seq":8,"sub_idx":0,"bid_px":"0.12477","bid_qty":"925037.2","ask_px":"0.1249","ask_qty":"60096.9","mid_px":"0.124835","spread":"0.00013"}
```

**futures · orderbook**

```json
{"r":1798735673091,"us":1798735673091508,"v":"onetrading","c":"futures","m":{"type":"ORDER_BOOK_UPDATE","channel_name":"ORDER_BOOK","time":1798735675221000000,"instrument_code":"ADA_USD_P","changes":[["BUY","0.12467","925777.6"],["BUY","0.1246","0"],"… 3 more"],"unum_bids":25307914,"unum_asks":25307914}}
```

```json
{"record_type":"orderbook","exchange":"onetrading","market_type":"futures","symbol":"ADA-USD","raw_symbol":"ADA_USD_P","recv_ts_ns":1798735673091508000,"event_ts_us":1798735675221000,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"seq_start":25307914,"seq_end":25307914,"seq_prev":25307913,"bids":[["0.12467","925777.6"],["0.1246","0"],["0.11","1642.8"]],"asks":[["0.12487","0"],["0.12495","496085"]]}
```

**spot · trade**

```json
{"r":1798735789379,"us":1798735789379481,"v":"onetrading","c":"spot","m":{"type":"PRICE_TICK","channel_name":"PRICE_TICKS","time":1798735791511707053,"instrument_code":"BTC_USDC","price":"49141.47","amount":"0.00071","volume":"34.8904437","best_bid":"49141.47","best_ask":"49161.14","taker_side":"SELL"}}
```

```json
{"record_type":"trade","exchange":"onetrading","market_type":"spot","symbol":"BTC-USDC","raw_symbol":"BTC_USDC","recv_ts_ns":1798735789379481000,"event_ts_us":1798735791511707,"recv_seq":8,"sub_idx":0,"trade_id":"1798735791511707_0","price":"49141.47","base_qty":"0.00071","quote_qty":"34.8904437","side":-1,"is_snapshot":false}
```

**spot · bbo**

```json
{"r":1798735667514,"us":1798735667514570,"v":"onetrading","c":"spot","m":{"type":"BOOK_TICK","time":1798735669650765317,"instrument_code":"ETH_USDC","data":{"best_bid":"1583.33","bid_amount":"16.6465","best_ask":"1586.95","ask_amount":"16.652"}}}
```

```json
{"record_type":"bbo","exchange":"onetrading","market_type":"spot","symbol":"ETH-USDC","raw_symbol":"ETH_USDC","recv_ts_ns":1798735667514570000,"event_ts_us":1798735669650765,"recv_seq":7,"sub_idx":0,"bid_px":"1583.33","bid_qty":"16.6465","ask_px":"1586.95","ask_qty":"16.652","mid_px":"1585.14","spread":"3.62"}
```

**spot · orderbook**

```json
{"r":1798735667513,"us":1798735667513691,"v":"onetrading","c":"spot","m":{"type":"ORDER_BOOK_UPDATE","channel_name":"ORDER_BOOK","time":1798735669650000000,"instrument_code":"ETH_USDC","changes":[["BUY","1584.77","0"],["BUY","1316","0.3845"]],"unum_bids":1450824,"unum_asks":1450824}}
```

```json
{"record_type":"orderbook","exchange":"onetrading","market_type":"spot","symbol":"ETH-USDC","raw_symbol":"ETH_USDC","recv_ts_ns":1798735667513691000,"event_ts_us":1798735669650000,"recv_seq":6,"sub_idx":0,"is_snapshot":false,"seq_start":1450824,"seq_end":1450824,"seq_prev":1450823,"bids":[["1584.77","0"],["1316","0.3845"]],"asks":[]}
```
<!-- /samples -->

## Collecting notes

- No account: the collector connects to `wss://streams.fast.onetrading.com`. Spot and futures share the address; the collector uses one connection a market.
- It subscribes with `{"type":"SUBSCRIBE","channels":[{"name":"ORDER_BOOK","instrument_codes":["BTC_USD_P"]}]}`, one channel a request.
- The instrument list is read once from `GET https://api.onetrading.com/fast/v1/instruments`. On the day of the sample the 30 instruments whose `state` is `ACTIVE` were subscribed (3 spot, 27 futures). Instruments whose name ends in `_P` are futures; coin futures and stock and index futures are listed together.
- The documents state no limit for public websocket connections or subscriptions, and say the server closes a client that reads too slowly. There was no disconnect in 95 minutes.
- After subscribing the book comes whole once, then as changes. A change is `[side, price, amount]`, and amount `0` removes that price. `unum_bids` and `unum_asks` rose by one with every change. With so few instruments every book is stored without thinning.
- A trade (`PRICE_TICK`) has no id. After subscribing, each instrument first sends up to 80 past trades as one `PRICE_TICK_HISTORY` row.
- Times (`time`) are nanoseconds. About 11 GB a day is stored, nearly all of it futures (measured over 95 minutes, scaled to a day).

## Known limits

- With no trade id, `trade_id` is made as `<trade time in µs>_<place in the row>`. The past trades sent at subscribing are marked `is_snapshot: true`; after a reconnect the same trades come again.
- `unum_bids` of a book is kept as `seq_start` and `seq_end`, and `seq_prev` of a change is one less. `unum_asks` always had the same value in the rows received and is not kept separately.
- `volume`, `best_bid` and `best_ask` of a trade row are not kept in the records.
- Futures of every kind (dated, stock and index futures) are written with `market_type` `futures`.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-31 | 4.45 MB | – | – | – | – | – | – | – | – | – | – | – | – |
| futures · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary onetrading_futures_20261231T164743Z.jsonl
wsvault read onetrading_futures_20261231T164743Z.jsonl --limit 5
```
