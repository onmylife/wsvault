# Hotcoin

Exchange name in archives and options: `hotcoin` · Market: spot · Symbols: `btc_usdt` → `BTC-USDT`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `market.<market>.trade.detail` | trade | `price` / `amount` / `direction` / `ts` → price / base_qty / side / event_ts_us |
| `market.<market>.trade.depth` | orderbook (snapshot) | `bids` / `asks` / outer `ts` → bids / asks / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798728663533,"us":1798728663533079,"v":"hotcoin","c":"spot2","m":{"ch":"market.bsb_usdt.trade.detail","code":200,"data":[{"amount":"488.30","direction":"buy","price":"0.05701","tradeId":1901496,"ts":"1798728663569"}],"msg":"SUCCESS","status":"ok","ts":1798728663600}}
```

```json
{"record_type":"trade","exchange":"hotcoin","market_type":"spot","symbol":"BSB-USDT","raw_symbol":"bsb_usdt","recv_ts_ns":1798728663533079000,"event_ts_us":1798728663569000,"recv_seq":1,"sub_idx":0,"trade_id":"1798728663569000_0","price":"0.05701","base_qty":"488.30","quote_qty":"27.837983","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798728667451,"us":1798728667451464,"v":"hotcoin","c":"spot2","m":{"ch":"market.bnb_usdt.trade.depth","code":200,"data":{"asks":[["471.6","910.994"],["472.3","512.984"],"… 98 more"],"bids":[["471.3","1076.179"],["471.1","1122.261"],"… 98 more"],"buyOrSellCnyPrice":"6.7059510000","cny":"3160.51","isFiatConvert":true,"isRiskTip":false,"last":"471.30000000000000000000","open":"460.80000000000000000000","tradeId":900165},"msg":"SUCCESS","status":"ok","ts":1798728667515}}
```

```json
{"record_type":"orderbook","exchange":"hotcoin","market_type":"spot","symbol":"BNB-USDT","raw_symbol":"bnb_usdt","recv_ts_ns":1798728667451464000,"event_ts_us":1798728667515000,"recv_seq":4,"sub_idx":0,"is_snapshot":true,"bids":[["471.3","1076.179"],["471.1","1122.261"],"… 98 more"],"asks":[["471.6","910.994"],["472.3","512.984"],"… 98 more"]}
```
<!-- /samples -->

## Collecting notes

- No account: the collector connects to `wss://wss.hotcoinfin.com/trade/multiple` and subscribes with `{"sub":"market.btc_usdt.trade.detail"}` and `{"sub":"market.btc_usdt.trade.depth"}`, one topic a request.
- Every row arrives packed with gzip. The collector unpacks it and stores the JSON text, so archives hold the unpacked rows.
- When the server sends `{"ping":"ping"}` the collector answers `{"pong":"pong"}`. The greeting and the answers to subscriptions (`SUCCESS` rows without `data`) are connection messages and are not stored.
- The market list is read once from `GET https://api.hotcoinfin.com/v1/common/symbols`. On the day of the sample the 349 pairs whose `state` is `enable` were subscribed.
- The documents state no limit for websocket connections or subscriptions. The collector took 50 markets a socket (100 topics) on 7 sockets without a refusal.
- `trade.depth` sends the book whole each time (up to 100 levels a side). No stream of changes is used. For the two default markets (`btc_usdt`, `eth_usdt`) a row came about every 0.8 seconds.
- Book rows of the markets outside the two default ones are thinned when stored. About 53 GB a day is received and about 3.8 GB a day is stored (measured over 45 minutes, scaled to a day).
- Most rows carry one trade; some carry two or three. `ts` of a trade is a number of milliseconds written as text.

## Known limits

- `tradeId` of a trade does not tell trades apart: in the rows received every trade of a market had the same value. `trade_id` is therefore made as `<trade time in µs>_<place in the row>`.
- Book rows carry no number, so a missing row cannot be seen from the rows. `event_ts_us` is the outer `ts` of the row.
- `last`, `open`, `cny`, `buyOrSellCnyPrice`, `isFiatConvert`, `isRiskTip` and `tradeId` of a book row are not kept in the records.
- The ticker (`24h.tickers`) and best-quote (`trade.bbo`) topics are not collected and have no parser.
- The perpetual futures market is not collected.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary hotcoin_spot_20261231T145101Z.jsonl
wsvault read hotcoin_spot_20261231T145101Z.jsonl --limit 5
```
