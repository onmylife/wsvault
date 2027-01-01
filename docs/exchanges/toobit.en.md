# Toobit

Exchange name in archives and options: `toobit` · Market: spot · Symbols: `BTCUSDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trade` | trade | `v` / `p` / `q` / `t` → trade_id / price / base_qty / event_ts_us |
| `depth` | orderbook (snapshot) | `b` / `a` / `t` → bids / asks / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798359634491,"us":1798359634491416,"v":"toobit","c":"spot3","m":{"symbol":"O1USDT","symbolName":"O1USDT","topic":"trade","params":{"realtimeInterval":"24h","binary":"false"},"data":[{"v":"5011380485570587344","t":1798359634373,"p":"0.18362","q":"50","m":false}],"f":false,"sendTime":1798359634468}}
```

```json
{"record_type":"trade","exchange":"toobit","market_type":"spot","symbol":"O1-USDT","raw_symbol":"O1USDT","recv_ts_ns":1798359634491416000,"event_ts_us":1798359634373000,"recv_seq":4,"sub_idx":0,"trade_id":"5011380485570587344","price":"0.18362","base_qty":"50","quote_qty":"9.181","side":0,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798359637437,"us":1798359637437272,"v":"toobit","c":"spot4","m":{"symbol":"W3FUSDT","symbolName":"W3FUSDT","topic":"depth","params":{"realtimeInterval":"24h","binary":"false"},"data":[{"e":301,"s":"W3FUSDT","t":1798359514535,"v":"1798359514654_0.000000000000000001","b":[["0.48967","14.225"],["0.48512","11.364"],"… 14 more"],"a":[["0.49375","14.023"],["0.50035","15.617"],"… 13 more"],"o":0}],"f":true,"sendTime":1798359637428}}
```

```json
{"record_type":"orderbook","exchange":"toobit","market_type":"spot","symbol":"W3F-USDT","raw_symbol":"W3FUSDT","recv_ts_ns":1798359637437272000,"event_ts_us":1798359514535000,"recv_seq":7,"sub_idx":0,"is_snapshot":true,"bids":[["0.48967","14.225"],["0.48512","11.364"],"… 14 more"],"asks":[["0.49375","14.023"],["0.50035","15.617"],"… 13 more"]}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. Spot only: the perpetuals of the same list (`BTC-SWAP-USDT`) are not taken.
- A socket carries 150 symbols with two channels each; a request names one symbol, and one goes out every 0.1 seconds. The documents name no limit; the numbers are the built-in collector's own choice.
- `{"ping":milliseconds}` goes out every 20 seconds. A socket silent for 75 seconds is opened again.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Trades are never thinned.
- Unthinned, all symbols bring about 51 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- `side` is always 0 (unknown). The documents contradict each other: `m` is "true = buy" in one place and "buyer is maker" in another. Over 580,000 trades `m` had no relation to the price either (checked 2026-12-28).
- Trades of the first message, with `f` `true`, are from before the subscription. They can repeat at every reconnect; their `is_snapshot` is `true`.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-28 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary toobit_spot_20261228T030000Z.jsonl
wsvault read toobit_spot_20261228T030000Z.jsonl --limit 5
```
