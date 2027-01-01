# ApeX Omni

Exchange name in archives and options: `apex` · Market: perp · Symbols: `BTCUSDT` → `BTC-USDT`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `recentlyTrade` | trade | `i` / `p` / `v` / `S` / `T` → trade_id / price / base_qty / side / event_ts_us |
| `orderBook200` | orderbook (snapshot, changes) | `b` / `a` / `u` / `ts` → bids / asks / seq_start, seq_end / event_ts_us |
| `instrumentInfo` | ticker | `lastPrice` / `highPrice24h` / `lowPrice24h` / `volume24h` / `turnover24h` → last_px / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| `instrumentInfo` | derivative (mark_funding) | `markPrice` / `indexPrice` / `fundingRate` / `predictedFundingRate` / `nextFundingTime` → mark_px / index_px / funding_rate / next_funding_rate / next_funding_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798720536786,"us":1798720536786672,"v":"apex","c":"perp2","m":{"topic":"recentlyTrade.H.PRLUSDT","type":"delta","data":[{"T":1798720537729,"s":"PRLUSDT","S":"Sell","v":"18.8","p":"1.4575","L":"PlusTick","i":"bc8a8582-cabf-5a3a-8a8e-b8c422666b75"}],"cs":71690052930,"ts":1798720537766305}}
```

```json
{"record_type":"trade","exchange":"apex","market_type":"perp","symbol":"PRL-USDT","raw_symbol":"PRLUSDT","recv_ts_ns":1798720536786672000,"event_ts_us":1798720537729000,"recv_seq":10,"sub_idx":0,"trade_id":"bc8a8582-cabf-5a3a-8a8e-b8c422666b75","price":"1.4575","base_qty":"18.8","quote_qty":"27.401","side":-1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1798720536592,"us":1798720536592575,"v":"apex","c":"perp1","m":{"topic":"orderBook200.H.ADAUSDT","type":"delta","data":{"s":"ADAUSDT","b":[["0.1298","46999"]],"a":[],"u":2059489},"cs":71690053370,"ts":1798720538759546}}
```

```json
{"record_type":"orderbook","exchange":"apex","market_type":"perp","symbol":"ADA-USDT","raw_symbol":"ADAUSDT","recv_ts_ns":1798720536592575000,"event_ts_us":1798720538759546,"recv_seq":7,"sub_idx":0,"is_snapshot":false,"seq_start":2059489,"seq_end":2059489,"bids":[["0.1298","46999"]],"asks":[]}
```

**perp · ticker**

```json
{"r":1798720536786,"us":1798720536786741,"v":"apex","c":"perp2","m":{"topic":"instrumentInfo.H.PRLUSDT","type":"delta","data":{"symbol":"PRLUSDT","lastPrice":"1.4575","price24hPcnt":"0.0225199943875403","volume24h":"248598.1","symbolStatus":"0"},"cs":71690052930,"ts":1798720537766305}}
```

```json
{"record_type":"ticker","exchange":"apex","market_type":"perp","symbol":"PRL-USDT","raw_symbol":"PRLUSDT","recv_ts_ns":1798720536786741000,"event_ts_us":1798720537766305,"recv_seq":11,"sub_idx":0,"last_px":"1.4575","vol_24h_base":"248598.1","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1798720536513,"us":1798720536513907,"v":"apex","c":"perp1","m":{"topic":"instrumentInfo.H.AVAXUSDT","type":"delta","data":{"symbol":"AVAXUSDT","indexPrice":"5.688","symbolStatus":"0"},"cs":71690050310,"ts":1798720538468799}}
```

```json
{"record_type":"derivative","exchange":"apex","market_type":"perp","symbol":"AVAX-USDT","raw_symbol":"AVAXUSDT","recv_ts_ns":1798720536513907000,"event_ts_us":1798720538468799,"recv_seq":6,"sub_idx":1,"sub_event":"mark_funding","index_px":"5.688"}
```
<!-- /samples -->

## Collecting notes

- No account: the collector connects to `wss://quote.omni.apex.exchange/realtime_public` and subscribes with `{"op":"subscribe","args":["recentlyTrade.H.BTCUSDT","orderBook200.H.BTCUSDT","instrumentInfo.H.BTCUSDT"]}`. The address carries `v=2` and a `timestamp` value. The collector sends a fixed `timestamp` and the server took it.
- The market list is read once from `GET https://omni.apex.exchange/api/v3/symbols`. On the day of the sample, 72 of 139 perpetuals were open for trading (`enableTrade`) and were subscribed.
- The documents state no limit for connections or topics a connection. REST allows 600 requests in 60 seconds an IP and answers 403 beyond that. The collector took 40 markets a socket (120 topics, 30 a request) on 2 sockets without a refusal.
- It sends `{"op":"ping","args":["<milliseconds>"]}` every 15 seconds. By the documents a connection without a ping for 150 seconds is closed. When the server pings, the collector answers `{"op":"pong","args":[...]}` with the value it received.
- After subscribing, each stream first sends a `"type":"snapshot"` row: a list of past trades, the whole book (up to 200 levels a side), the whole instrument row. After that the rows are `"type":"delta"`.
- `u` of a book change rises by one a row within a market (all 243,072 rows received). An amount of `0` means the price level is gone.
- A change of the instrument row holds only the fields that changed. Many rows hold nothing but `symbol` and `symbolStatus` (65% of the rows received); such a row gives no record.
- `ts` of a row is microseconds, `T` of a trade is milliseconds, `nextFundingTime` is an ISO 8601 text.
- About 3.4 GB a day is received (measured over 65 minutes, scaled to a day).

## Known limits

- `openInterest` is not converted: the documents do not state its unit. The value stays in the original.
- Ticker and derivative records hold only the fields that came in that row. For the full state at one moment, carry the earlier values forward by market.
- The past trades sent at subscribing are marked `is_snapshot: true`. After a reconnect the same trades come again.
- `price24hPcnt`, `tradeCount`, `symbolStatus`, `L` of a trade (tick direction) and `cs` of a row are not kept in the records.
- Only `orderBook200` (200 levels a side) is collected for the book. The 25-level stream, candles and `instrumentInfo.all` (every market in one stream) are not collected.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| perpetual · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary apex_perp_20261231T124500Z.jsonl
wsvault read apex_perp_20261231T124500Z.jsonl --limit 5
```
