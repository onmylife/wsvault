# BitMart

Exchange name in archives and options: `bitmart` · Market: spot · Symbols: `BTC_USDT` → `BTC-USDT`

!!! warning "This exchange has closed"
    BitMart ended trading on 2026-08-26 according to its own notice. Its socket still sent prices that follow the market (seen 2026-12-27 and 28), but they are not trades of customers. Use this page to read files you already have.

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `spot/trade` | trade | `price` / `size` / `side` / `ms_t` → price / base_qty / side / event_ts_us |
| `spot/depth5` | orderbook (snapshot, 5 levels) | `bids` / `asks` / `ms_t` → bids / asks / event_ts_us |
| `spot/ticker` | ticker | `last_price` / `bid_px` / `bid_sz` / `ask_px` / `ask_sz` / `open_24h` / `high_24h` / `low_24h` / `base_volume_24h` / `quote_volume_24h` |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798359766993,"us":1798359766993294,"v":"bitmart","c":"spot","m":{"data":[{"ms_t":1798359766979,"price":"49675.32","s_t":1798359766,"side":"buy","size":"0.02651","symbol":"BTC_USDT"}],"table":"spot/trade"}}
```

```json
{"record_type":"trade","exchange":"bitmart","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1798359766993294000,"event_ts_us":1798359766979000,"recv_seq":5,"sub_idx":0,"trade_id":"1798359766979000_0","price":"49675.32","base_qty":"0.02651","quote_qty":"1316.8927332","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798359766859,"us":1798359766859387,"v":"bitmart","c":"spot","m":{"data":[{"asks":[["49675.34","2.97759"],["49675.35","0.37292"],"… 3 more"],"bids":[["49675.31","2.66070"],["49675.30","0.20091"],"… 3 more"],"ms_t":1798359766852,"symbol":"BTC_USDT"}],"table":"spot/depth5"}}
```

```json
{"record_type":"orderbook","exchange":"bitmart","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1798359766859387000,"event_ts_us":1798359766852000,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"bids":[["49675.31","2.66070"],["49675.30","0.20091"],"… 3 more"],"asks":[["49675.34","2.97759"],["49675.35","0.37292"],"… 3 more"]}
```

**spot · ticker**

```json
{"r":1798359766859,"us":1798359766859394,"v":"bitmart","c":"spot","m":{"data":[{"ask_px":"49675.34","ask_sz":"3.23497","base_volume_24h":"3959.41308","bid_px":"49675.31","bid_sz":"3.27762","fluctuation":"+0.0097","high_24h":"49733.95","last_price":"49675.33","low_24h":"48688.02","ms_t":1798359765691,"open_24h":"49198.48","quote_volume_24h":"195289968.00","s_t":1798359765,"symbol":"BTC_USDT"}],"table":"spot/ticker"}}
```

```json
{"record_type":"ticker","exchange":"bitmart","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1798359766859394000,"event_ts_us":1798359765691000,"recv_seq":4,"sub_idx":0,"last_px":"49675.33","bid_px":"49675.31","bid_qty":"3.27762","ask_px":"49675.34","ask_qty":"3.23497","open_24h":"49198.48","high_24h":"49733.95","low_24h":"48688.02","vol_24h_base":"3959.41308","turnover_24h_quote":"195289968.00","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- The host of the symbol list (`api-cloud.bitmart.com`) has no address in public DNS (2026-12-27), so the built-in collector subscribes BTC-USDT only.
- Documented limits: 115 channels a connection, 20 in one request, 20 connections an address, 30 connection requests a minute.
- Messages come compressed. The text `ping` goes out every 15 seconds.

## Known limits

- The feed sends no trade id, so `trade_id` is made as `{event_ts_us}_{place in the message}`.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-27 | 13.5 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary bitmart_spot_20261228T030000Z.jsonl
wsvault read bitmart_spot_20261228T030000Z.jsonl --limit 5
```
