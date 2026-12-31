# WEEX

Exchange name in archives and options: `weex` · Market: perp · Symbols: `cmt_btcusdt` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trades.{symbol}` | trade | `price` / `size` / `buyerMaker` / `time` → price / base_qty / side / event_ts_us |
| `depth.{symbol}.15` | orderbook (snapshot, update) | `depthType` / `level` / `startVersion` / `endVersion` → is_snapshot / depth_limit / seq_start / seq_end |
| `ticker.{symbol}` | ticker and derivative (mark_funding) | `lastPrice` / `high` / `low` / `size` / `value` → last_px / high_24h / low_24h / vol_24h_base / turnover_24h_quote; `markPrice` / `indexPrice` → mark_px / index_px |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798428055187,"us":1798428055187475,"v":"weex","c":"perp10","m":{"event":"payload","channel":"trades.cmt_mmtusdt","data":[{"time":"1798428055176","price":"0.1340","size":"5","value":"0.6700","buyerMaker":true}]}}
```

```json
{"record_type":"trade","exchange":"weex","market_type":"perp","symbol":"MMT-USDT","raw_symbol":"cmt_mmtusdt","recv_ts_ns":1798428055187475000,"event_ts_us":1798428055176000,"recv_seq":1,"sub_idx":0,"trade_id":"1798428055176000_0","price":"0.1340","base_qty":"5","quote_qty":"0.67","side":-1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1798428055342,"us":1798428055342728,"v":"weex","c":"perp12","m":{"event":"payload","channel":"depth.cmt_qtumusdt.15","data":[{"startVersion":"2524936348","endVersion":"2524936354","level":15,"depthType":"CHANGED","symbol":"cmt_qtumusdt","asks":[{"price":"0.5517","size":"1336"}],"bids":[{"price":"0.5515","size":"1610"}]}]}}
```

```json
{"record_type":"orderbook","exchange":"weex","market_type":"perp","symbol":"QTUM-USDT","raw_symbol":"cmt_qtumusdt","recv_ts_ns":1798428055342728000,"event_ts_us":1798428055342728,"recv_seq":7,"sub_idx":0,"is_snapshot":false,"depth_limit":15,"seq_start":2524936348,"seq_end":2524936354,"bids":[["0.5515","1610"]],"asks":[["0.5517","1336"]]}
```

**perp · ticker**

```json
{"r":1798428055221,"us":1798428055221961,"v":"weex","c":"perp6","m":{"event":"payload","channel":"ticker.cmt_elsausdt","data":[{"symbol":"cmt_elsausdt","priceChange":"-0.00263","priceChangePercent":"-0.031054","trades":"59466","size":"3240790.0","value":"275763.12330","high":"0.08877","low":"0.08171","lastPrice":"0.08206","markPrice":"0.08206","indexPrice":"0.082"}]}}
```

```json
{"record_type":"ticker","exchange":"weex","market_type":"perp","symbol":"ELSA-USDT","raw_symbol":"cmt_elsausdt","recv_ts_ns":1798428055221961000,"event_ts_us":1798428055221961,"recv_seq":5,"sub_idx":0,"last_px":"0.08206","high_24h":"0.08877","low_24h":"0.08171","vol_24h_base":"3240790.0","turnover_24h_quote":"275763.12330","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1798428055221,"us":1798428055221961,"v":"weex","c":"perp6","m":{"event":"payload","channel":"ticker.cmt_elsausdt","data":[{"symbol":"cmt_elsausdt","priceChange":"-0.00263","priceChangePercent":"-0.031054","trades":"59466","size":"3240790.0","value":"275763.12330","high":"0.08877","low":"0.08171","lastPrice":"0.08206","markPrice":"0.08206","indexPrice":"0.082"}]}}
```

```json
{"record_type":"derivative","exchange":"weex","market_type":"perp","symbol":"ELSA-USDT","raw_symbol":"cmt_elsausdt","recv_ts_ns":1798428055221961000,"event_ts_us":1798428055221961,"recv_seq":5,"sub_idx":1,"sub_event":"mark_funding","mark_px":"0.08206","index_px":"0.082"}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. Only crypto perpetuals are taken, not the stock, currency and metal contracts (`TRADIFI_PERPETUAL`). On 2026-12-27 these were 552 and 448 contracts.
- A socket carries 33 symbols with three channels each, 99 subscriptions. The documented limit is 100 a connection.
- The 21st connection from one address was refused with 403 (2026-12-27), so at most 18 sockets are opened. The V2 documents say 100, the V3 documents 20.
- Connections open one every 1.2 seconds; the documented limit is 300 in five minutes. After a 403 the collector stays away for at least a minute.
- Two sets of connections do not fit side by side, so replacing the collector leaves a gap of 20 to 22 seconds.
- The server's `{"event":"ping","time":…}` is answered with `{"event":"pong","time":…}`. A socket silent for 75 seconds is opened again.
- The book comes whole once (`SNAPSHOT`), then only as changes (`CHANGED`). It cannot be rebuilt if rows are left out. So unless set otherwise only BTC-USDT has its book subscribed; the others give trades and a ticker every ten seconds.
- The V2 socket used now is due to end according to the documents; the date is not confirmed. The V2 symbol list already answers 503, so the list is read from the V3 address.

## Known limits

- Each connection may be sent a little less than all trades. Of two connections over the same time, 40 of the 18,618 trades of one were missing in the other, which had 53 of its own.
- Trades marked `snapshot` right after subscribing are past ones; their `is_snapshot` is `true`.
- The feed sends no trade id, so `trade_id` is made as `{event_ts_us}_{place in the message}`.
- Books and tickers carry no exchange time, so `event_ts_us` is the receive time.
- Quantities are in the coin. The `value` of a trade equals price × size.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 27% | 14% | 100% | 13% | 4.0% | 2.9% | 2.9% | 9.2× smaller |
| order book | 10.0 MB | 22% | 12% | 100% | 11% | 3.4% | 2.5% | 2.5% | 8.8× smaller |
| trades | 66.9 MB | 24% | 12% | 100% | 12% | 3.1% | 2.1% | 2.1% | 11× smaller |
| ticker | 23.1 MB | 29% | 13% | 100% | 12% | 3.3% | 2.6% | 2.6% | 11× smaller |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 26.8 | 0.20 | 167 | 0.07 | 376 |
| Parquet zstd | 13.7 | 0.30 | 167 | 0.10 | 329 |
| WSVault level 1 | 100 | 0.86 | 277 | 0.51 | 204 |
| WSVault level 2 | 13.2 | 1.5 | 207 | 0.75 | 227 |
| WSVault level 3 | 4.03 | 5.8 | 445 | 0.91 | 362 |
| WSVault level 4 | 2.91 | 36.2 | 398 | 0.70 | 226 |
| WSVault level 5 | 2.91 | 39.6 | 466 | 0.98 | 226 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary weex_perp_20261228T030000Z.jsonl
wsvault read weex_perp_20261228T030000Z.jsonl --limit 5
```
