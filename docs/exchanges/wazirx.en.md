# WazirX

Exchange name in archives and options: `wazirx` · Markets: spot · Symbols: `btcinr` → `BTC-INR`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `<symbol>@trades` | trade | `p` / `q` / `m` / `t` / `E` → price / base_qty / side / trade_id / event_ts_us |
| `<symbol>@depth` | orderbook (snapshot) | `b` / `a` / `E` → bids / asks / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798733048178,"us":1798733048178536,"v":"wazirx","c":"spot2","m":{"data":{"trades":[{"E":1798733048000,"S":"buy","a":5163210947,"b":5163209724,"m":false,"p":"0.000301","q":"455421.0","s":"shibinr","t":422562600}]},"stream":"shibinr@trades"}}
```

```json
{"record_type":"trade","exchange":"wazirx","market_type":"spot","symbol":"SHIB-INR","raw_symbol":"shibinr","recv_ts_ns":1798733048178536000,"event_ts_us":1798733048000000,"recv_seq":3,"sub_idx":0,"trade_id":"422562600","price":"0.000301","base_qty":"455421.0","quote_qty":"137.081721","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798733021968,"us":1798733021968993,"v":"wazirx","c":"spot1","m":{"data":{"E":1798733021000,"a":[["12.4433","783.7"],["12.4434","787.4"],"… 15 more"],"b":[["12.2987","500.0"],["12.1407","783.7"],"… 15 more"],"s":"adainr"},"stream":"adainr@depth"}}
```

```json
{"record_type":"orderbook","exchange":"wazirx","market_type":"spot","symbol":"ADA-INR","raw_symbol":"adainr","recv_ts_ns":1798733021968993000,"event_ts_us":1798733021000000,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"bids":[["12.2987","500.0"],["12.1407","783.7"],"… 15 more"],"asks":[["12.4433","783.7"],["12.4434","787.4"],"… 15 more"]}
```
<!-- /samples -->

## Collecting notes

- No account: the collector connects to `wss://stream.wazirx.com/stream` and subscribes with `{"event":"subscribe","streams":["btcinr@trades","btcinr@depth"]}`.
- The market list is read once from `GET https://api.wazirx.com/sapi/v1/exchangeInfo`. On the day of the sample the 318 symbols whose `status` is `trading` (219 USDT markets, 99 INR markets) were subscribed over 2 connections.
- The documented limits are 1024 streams a connection and 5 sent messages a second. The collector uses 200 symbols a connection (400 streams), 20 symbols a request and 0.5 seconds between requests.
- It sends `{"event":"ping"}` every 60 seconds. The documents say a connection is valid for 30 minutes only, but on the day of the sample there was no disconnect in 5 hours 10 minutes.
- The book (`@depth`) is whole, not changes. Busy symbols sent one about every 2 seconds and unchanged ones about every 10, with at most 50 levels a side. There is no sequence number.
- Every symbol is subscribed, and book rows of markets outside the three defaults (`btcinr`, `ethinr`, `btcusdt`) are thinned when stored. About 1.9 GB a day is received and about 0.34 GB a day is stored (measured over 310 minutes, scaled to a day).
- Trades are rare: 617 in 7 hours.
- Rows of streams that were not subscribed, such as `@depth5@100ms` and `@depth10@100ms`, arrive now and then (20 rows in 7 hours). They are stored as received; their `E` is in seconds.

## Known limits

- The side of a trade comes from `m`: true is a taker sell, false a taker buy. This was checked against the books at the same time. The `S` field is not the taker side and is not used.
- A book is always marked as a snapshot. With no sequence number the `seq_*` fields are empty.
- The order ids of a trade row (`a`, `b`) are not kept in the records.
- Futures have another address and are not collected.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-31 | 98.1 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

The sample joins the rows of two collections in the order they were received, so nineteen minutes between them (17:38:36 to 17:57:40 UTC) are missing and the rows that list the instruments are there twice. Nearly all of it is full order books, which pack very small.

## Example

```sh
wsvault read --summary wazirx_spot_20261231T160339Z.jsonl
wsvault read wazirx_spot_20261231T160339Z.jsonl --limit 5
```
