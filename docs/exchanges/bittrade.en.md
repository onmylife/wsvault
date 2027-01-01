# BitTrade

Exchange name in archives and options: `bittrade` · Market: spot (yen) · Symbols: `btcjpy` → `BTC-JPY`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `market.<market>.trade.detail` | trade | `tradeId` / `price` / `amount` / `direction` / `ts` → trade_id / price / base_qty / side / event_ts_us |
| `market.<market>.depth.step0` | orderbook (snapshot) | `bids` / `asks` / `version` / `ts` → bids / asks / seq_end / event_ts_us |
| `market.<market>.bbo` | bbo | `bid` / `bidSize` / `ask` / `askSize` / `seqId` / `quoteTime` → bid_px / bid_qty / ask_px / ask_qty / update_id / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798728956689,"us":1798728956689589,"v":"bittrade","c":"spot","m":{"ch":"market.ajpy.trade.detail","ts":1797243584792,"tick":{"id":200026184350,"ts":1797243584787,"data":[{"id":2000261843501679683751511482,"ts":1797243584787,"tradeId":200000000096,"amount":1.0,"price":9.0,"direction":"buy"}]}}}
```

```json
{"record_type":"trade","exchange":"bittrade","market_type":"spot","symbol":"A-JPY","raw_symbol":"ajpy","recv_ts_ns":1798728956689589000,"event_ts_us":1797243584787000,"recv_seq":1,"sub_idx":0,"trade_id":"200000000096","price":"9.0","base_qty":"1.0","quote_qty":"9","side":1,"is_snapshot":false}
```

**spot · bbo**

```json
{"r":1798728965874,"us":1798728965874570,"v":"bittrade","c":"spot","m":{"ch":"market.ajpy.bbo","ts":1798728949068,"tick":{"seqId":200027645559,"ask":8.63,"askSize":15.2,"bid":8.6,"bidSize":15.2,"quoteTime":1798728949063,"symbol":"ajpy"}}}
```

```json
{"record_type":"bbo","exchange":"bittrade","market_type":"spot","symbol":"A-JPY","raw_symbol":"ajpy","recv_ts_ns":1798728965874570000,"event_ts_us":1798728949063000,"recv_seq":7,"sub_idx":0,"bid_px":"8.6","bid_qty":"15.2","ask_px":"8.63","ask_qty":"15.2","mid_px":"8.615","spread":"0.03","update_id":200027645559}
```

**spot · orderbook**

```json
{"r":1798728961384,"us":1798728961384691,"v":"bittrade","c":"spot","m":{"ch":"market.aptjpy.depth.step0","ts":1798728959760,"tick":{"bids":[[51.57,0.53],[51.47,0.66],"… 41 more"],"asks":[[52.51,0.41],[52.61,0.53],"… 38 more"],"version":200080451504,"ts":1798728958947}}}
```

```json
{"record_type":"orderbook","exchange":"bittrade","market_type":"spot","symbol":"APT-JPY","raw_symbol":"aptjpy","recv_ts_ns":1798728961384691000,"event_ts_us":1798728958947000,"recv_seq":5,"sub_idx":0,"is_snapshot":true,"seq_start":200080451504,"seq_end":200080451504,"bids":[["51.57","0.53"],["51.47","0.66"],"… 41 more"],"asks":[["52.51","0.41"],["52.61","0.53"],"… 38 more"]}
```
<!-- /samples -->

## Collecting notes

- No account: the collector connects to `wss://api-cloud.bittrade.co.jp/ws` and subscribes with `{"sub":"market.btcjpy.trade.detail","id":"st"}`. Topic names and rows have the same shape as [HTX](htx.md) spot.
- Every row arrives packed with gzip. The collector unpacks it and stores the JSON text, so archives hold the unpacked rows.
- When the server sends `{"ping":<number>}` the collector answers `{"pong":<the same number>}`. Answers to subscriptions (`subbed`) are connection messages and are not stored.
- The market list is read once from `GET https://api-cloud.bittrade.co.jp/v1/common/symbols`. On the day of the sample the 45 pairs whose `state` is `online` were subscribed. All are yen markets.
- The documents state no limit for websocket connections or subscriptions. With the 45 pairs on one socket (135 topics) the server reset the connection about every seven minutes. With 15 pairs a socket (45 topics) on 3 sockets the first socket was still reset three times in 48 minutes (after 28, 17 and 2 minutes); the other two were not. After a reset the collector reconnects and goes on.
- `depth.step0` sends the book whole (up to 150 levels a side). For the three default markets a row came about every second. The topic of changes is not used.
- Book rows of the markets outside the three default ones (`btcjpy`, `ethjpy`, `xrpjpy`) are thinned when stored. About 1.6 GB a day is stored (measured over 48 minutes, scaled to a day).
- Prices and amounts come as numbers, not text (`122.783`, `30.0`). The records carry them as written in the row.

## Known limits

- After subscribing, each market sends its latest trade once. For a rarely traded market it can be days old, and after a reconnect the same trade comes again. The row has no mark for it, so `is_snapshot` is `false`.
- `version` of a book is kept as both `seq_start` and `seq_end`. The numbers are not consecutive, so they do not show a missing row.
- The long `id` and `tick.id` of a trade row and `symbol` of a best quote are not kept in the records.
- The 24-hour summary (`market.<market>.detail`) and the candle topics are not collected.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-31 | 52.2 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary bittrade_spot_20261231T152929Z.jsonl
wsvault read bittrade_spot_20261231T152929Z.jsonl --limit 5
```
