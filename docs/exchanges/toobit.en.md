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

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 48% | 10.0% | 100% | 9.4% | 2.5% | 2.1% | 2.0% | 23× smaller |
| order book | 94.4 MB | 49% | 9.2% | 100% | 8.9% | 2.4% | 1.9% | 1.9% | 25× smaller |
| trades | 5.59 MB | 23% | 13% | 100% | 13% | 4.8% | 3.8% | 3.8% | 6.0× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 48.2 | 0.23 | 131 | 0.08 | 317 |
| Parquet zstd | 9.99 | 0.16 | 130 | 0.07 | 341 |
| WSVault level 1 | 100 | 1.8 | 270 | 0.49 | 204 |
| WSVault level 2 | 9.39 | 2.5 | 165 | 0.46 | 224 |
| WSVault level 3 | 2.52 | 6.4 | 669 | 0.72 | 510 |
| WSVault level 4 | 2.14 | 13.9 | 471 | 0.79 | 358 |
| WSVault level 5 | 2.02 | 63.0 | 476 | 0.92 | 345 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary toobit_spot_20261228T030000Z.jsonl
wsvault read toobit_spot_20261228T030000Z.jsonl --limit 5
```
