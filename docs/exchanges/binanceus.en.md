# Binance.US

Exchange name in archives and options: `binanceus` · Market: spot · Symbols: `BTCUSDT` → `BTC-USDT`, `BTCUSD` → `BTC-USD`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `<market>@trade` | trade | `t` / `p` / `q` / `m` / `T` → trade_id / price / base_qty / side / event_ts_us |
| `<market>@depth20` | orderbook (snapshot) | `bids` / `asks` / `lastUpdateId` → bids / asks / seq_end (`depth_limit` 20) |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798728958098,"us":1798728958098498,"v":"binanceus","c":"spot2","m":{"stream":"ltcusdt@trade","data":{"e":"trade","E":1798728958180,"s":"LTCUSDT","t":4556031,"p":"40.95000000","q":"0.33500000","T":1798728958180,"m":true,"M":true}}}
```

```json
{"record_type":"trade","exchange":"binanceus","market_type":"spot","symbol":"LTC-USDT","raw_symbol":"LTCUSDT","recv_ts_ns":1798728958098498000,"event_ts_us":1798728958180000,"recv_seq":4,"sub_idx":0,"trade_id":"4556031","price":"40.95000000","base_qty":"0.33500000","quote_qty":"13.71825","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798728957189,"us":1798728957189734,"v":"binanceus","c":"spot1","m":{"stream":"achusdt@depth20","data":{"lastUpdateId":103431396,"bids":[["0.00213000","1975.00000000"],["0.00210000","190968.00000000"],"… 2 more"],"asks":[["0.00218000","94872.00000000"],["0.00220000","4361.00000000"],"… 18 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"binanceus","market_type":"spot","symbol":"ACH-USDT","raw_symbol":"ACHUSDT","recv_ts_ns":1798728957189734000,"event_ts_us":1798728957189734,"recv_seq":1,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":103431396,"seq_end":103431396,"bids":[["0.00213000","1975.00000000"],["0.00210000","190968.00000000"],"… 2 more"],"asks":[["0.00218000","94872.00000000"],["0.00220000","4361.00000000"],"… 18 more"]}
```
<!-- /samples -->

## Collecting notes

- A different exchange from [Binance](binance.md), with its own addresses. No account: the collector connects to `wss://stream.binance.us:9443/stream` and subscribes with `{"method":"SUBSCRIBE","params":["btcusdt@trade","btcusdt@depth20"],"id":1}`.
- It uses the combined-stream address (`/stream`), so every row is `{"stream":"<name>","data":{...}}`. The market of a book row is only in the name of the `stream`.
- The market list is read once from `GET https://api.binance.us/api/v3/exchangeInfo`. On the day of the sample the 262 pairs whose `status` is `TRADING` were subscribed.
- The stream limits could not be read from this exchange's documents. The collector used 100 markets a socket (200 streams), 25 markets a request and 0.5 seconds between requests on 3 sockets, without a refusal.
- `depth20` sends up to 20 best levels a side, whole, every second. The stream of changes (`@depth`) is not used.
- Book rows of the markets outside the three default ones (`BTCUSDT`, `ETHUSDT`, `BTCUSD`) are thinned when stored. About 10 GB a day is received and about 1.0 GB a day is stored (measured over 95 minutes, scaled to a day).
- `m` of a trade is true when the buyer was the maker, so the taker sold (`side` −1).

## Known limits

- Book rows carry no time. `event_ts_us` of these records is the time of receiving. `lastUpdateId` is kept as both `seq_start` and `seq_end`.
- `E` (the time of sending) and `M` of a trade are not kept in the records.
- The best-quote (`@bookTicker`), ticker and candle streams are not collected and have no parser under this exchange name.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

The sample joins the rows of two collections in the order they were received, so seven minutes between them (16:30:54 to 16:38:06 UTC) are missing and the rows that list the instruments are there twice. This data is unusually large at level 3; with trades and book rows packed apart, level 3 gets much smaller too.

## Example

```sh
wsvault read --summary binanceus_spot_20261231T145653Z.jsonl
wsvault read binanceus_spot_20261231T145653Z.jsonl --limit 5
```
