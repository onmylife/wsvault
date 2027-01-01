# Orderly

Exchange name in archives and options: `orderly` · Market: perp · Symbols: `PERP_BTC_USDC` → `BTC-USDC`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `{symbol}@trade` | trade | `price` / `size` / `side` / `ts` → price / base_qty / side / event_ts_us |
| `{symbol}@orderbook` | orderbook (snapshot) | `bids` / `asks` / `ts` → bids / asks / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798359654099,"us":1798359654099530,"v":"orderly","c":"perp1","m":{"topic":"PERP_FET_USDC@trade","ts":1798359654083,"data":{"symbol":"PERP_FET_USDC","price":0.0789,"size":284,"side":"BUY"}}}
```

```json
{"record_type":"trade","exchange":"orderly","market_type":"perp","symbol":"FET-USDC","raw_symbol":"PERP_FET_USDC","recv_ts_ns":1798359654099530000,"event_ts_us":1798359654083000,"recv_seq":4,"sub_idx":0,"trade_id":"1798359654083000_0","price":"0.0789","base_qty":"284","quote_qty":"22.4076","side":1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1798359631884,"us":1798359631884866,"v":"orderly","c":"perp4","m":{"topic":"PERP_ZHONGJI_USDC_mythos@orderbook","ts":1798359548083,"data":{"symbol":"PERP_ZHONGJI_USDC_mythos","asks":[[54.60,3.05],[54.63,35.14],"… 14 more"],"bids":[[54.45,3.05],[54.37,33.79],"… 14 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"orderly","market_type":"perp","symbol":"ZHONGJI-USDC-MYTHOS","raw_symbol":"PERP_ZHONGJI_USDC_mythos","recv_ts_ns":1798359631884866000,"event_ts_us":1798359548083000,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"bids":[["54.45","3.05"],["54.37","33.79"],"… 14 more"],"asks":[["54.60","3.05"],["54.63","35.14"],"… 14 more"]}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries 45 symbols with two channels each, 90 topics. At about the 100th topic the server answered `your subscribed topics have reached limit` (2026-12-27); the documents name no such limit.
- A request names one topic, and one goes out every 0.1 seconds.
- The server's `{"event":"ping"}` must be answered with `{"event":"pong","ts":milliseconds}`. A socket silent for 75 seconds is opened again.
- `orderbook` sends the best 100 levels whole every second.
- The book comes whole each time. Unless set otherwise every BTC-USDC book is kept, and for the other symbols one book a minute. Trades are never thinned.
- Unthinned, all symbols bring about 4 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- A trade has no time of its own; `event_ts_us` is the time of the message.
- The feed sends no trade id, so `trade_id` is made as `{event_ts_us}_{place in the message}`.
- Markets opened by other operators carry one more word (`PERP_BTC_USDC_mythos` → `BTC-USDC-MYTHOS`).

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| perpetual · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary orderly_perp_20261228T030000Z.jsonl
wsvault read orderly_perp_20261228T030000Z.jsonl --limit 5
```
