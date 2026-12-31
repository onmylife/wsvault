# bitFlyer

`bitflyer` · `BTC_JPY, FX_BTC_JPY → BTC-JPY`

## Channels and source fields

- `lightning_executions_* → trade`
- `id / price / size / side / exec_date`
- `lightning_board_snapshot_* → orderbook (snapshot)`
- `lightning_board_* → orderbook (delta)`
- `lightning_ticker_* → ticker`
- `ltp / best_bid / best_ask / volume_by_product`

Read JSON-RPC `params.message`. The `FX_` product uses the `perp` bucket for leveraged markets. Executions retain array order and BUY/SELL denote the taker. Books use receive time.

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797476403953,"us":1797476403953606,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_executions_FX_BTC_JPY","message":[{"id":2660288257,"side":"SELL","price":7244217.0,"size":0.01,"exec_date":"2026-12-17T03:00:03.9106285Z"}]}}}
```

```json
{"record_type":"trade","exchange":"bitflyer","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"FX_BTC_JPY","recv_ts_ns":1797476403953606000,"event_ts_us":1797476403910628,"recv_seq":5,"sub_idx":0,"trade_id":"2660288257","price":"7244217.0","base_qty":"0.01","quote_qty":"72442.17","side":-1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1797476400223,"us":1797476400223407,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_board_FX_BTC_JPY","message":{"mid_price":7244602.0,"bids":[],"asks":[{"price":7429403.0,"size":0.0}]}}}}
```

```json
{"record_type":"orderbook","exchange":"bitflyer","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"FX_BTC_JPY","recv_ts_ns":1797476400223407000,"event_ts_us":1797476400223407,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"bids":[],"asks":[["7429403.0","0.0"]]}
```

**perp · ticker**

```json
{"r":1797476400223,"us":1797476400223382,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_ticker_FX_BTC_JPY","message":{"product_code":"FX_BTC_JPY","state":"RUNNING","timestamp":"2026-12-17T03:00:00.002075Z","tick_id":1893198,"best_bid":7243880.0,"best_ask":7245325.0,"best_bid_size":0.01,"best_ask_size":0.01,"total_bid_depth":96.53526771,"total_ask_depth":42.85590587,"market_bid_size":0.0,"market_ask_size":0.0,"ltp":7244918.0,"volume":2541.07115585,"volume_by_product":2541.07115585,"preopen_end":null,"circuit_break_end":null}}}}
```

```json
{"record_type":"ticker","exchange":"bitflyer","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"FX_BTC_JPY","recv_ts_ns":1797476400223382000,"event_ts_us":1797476400002075,"recv_seq":2,"sub_idx":0,"last_px":"7244918.0","bid_px":"7243880.0","bid_qty":"0.01","ask_px":"7245325.0","ask_qty":"0.01","vol_24h_base":"2541.07115585","window_type":"rolling_24h"}
```

**spot · trade**

```json
{"r":1797476408755,"us":1797476408755412,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_executions_BTC_JPY","message":[{"id":2660283242,"side":"BUY","price":7250515.0,"size":0.00138182,"exec_date":"2026-12-17T03:00:08.621087Z"}]}}}
```

```json
{"record_type":"trade","exchange":"bitflyer","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476408755412000,"event_ts_us":1797476408621087,"recv_seq":7,"sub_idx":0,"trade_id":"2660283242","price":"7250515.0","base_qty":"0.00138182","quote_qty":"10018.9066373","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797476400223,"us":1797476400223328,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_board_BTC_JPY","message":{"mid_price":7249253.0,"bids":[{"price":7245717.0,"size":0.0}],"asks":[]}}}}
```

```json
{"record_type":"orderbook","exchange":"bitflyer","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476400223328000,"event_ts_us":1797476400223328,"recv_seq":1,"sub_idx":0,"is_snapshot":false,"bids":[["7245717.0","0.0"]],"asks":[]}
```

**spot · ticker**

```json
{"r":1797476400179,"us":1797476400179734,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_ticker_BTC_JPY","message":{"product_code":"BTC_JPY","state":"RUNNING","timestamp":"2026-12-17T02:59:59.979341Z","tick_id":9199476,"best_bid":7247913.0,"best_ask":7250593.0,"best_bid_size":0.07200949,"best_ask_size":0.002069,"total_bid_depth":167.45251293,"total_ask_depth":124.42691705,"market_bid_size":0.0,"market_ask_size":0.0,"ltp":7250249.0,"volume":528.9505256,"volume_by_product":528.9505256,"preopen_end":null,"circuit_break_end":null}}}}
```

```json
{"record_type":"ticker","exchange":"bitflyer","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476400179734000,"event_ts_us":1797476399979341,"recv_seq":0,"sub_idx":0,"last_px":"7250249.0","bid_px":"7247913.0","bid_qty":"0.07200949","ask_px":"7250593.0","ask_qty":"0.002069","vol_24h_base":"528.9505256","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- The built-in collector takes trades of every listed product. Books and tickers are taken for `BTC_JPY` and `FX_BTC_JPY` only.
- We found no subscription limit in the exchange's documents. On 2026-12-29 all nine products were asked on one connection and none was refused. Requests go out 0.15 seconds apart.
- The collector reconnects after 60 seconds without data.
- `board_snapshot` is the whole book; in a sample of 2026-12-25 it came about every 0.3 seconds with 300 levels. `board` holds only the changed prices, and size 0 deletes a level.
- Book messages carry no exchange time and no sequence number. A lost change cannot be found by number, so start again from the next snapshot.
- `BTC_JPY` and `FX_BTC_JPY` both have the `symbol` `BTC-JPY`. Use `market_type` or `raw_symbol` to tell them apart.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitflyer_spot_20261218T030000Z.jsonl
wsvault read bitflyer_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 24% | 6.5% | 100% | 6.3% | 3.1% | 2.6% | 2.5% | 9.2× smaller |
| order book | 84.4 MB | 23% | 5.8% | 100% | 5.6% | 2.7% | 2.3% | 2.3% | 10× smaller |
| trades | 2.97 MB | 17% | 10% | 100% | 9.8% | 6.5% | 4.4% | 4.4% | 3.8× smaller |
| ticker | 12.7 MB | 17% | 9.1% | 100% | 9.1% | 4.9% | 3.8% | 3.8% | 4.5× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 23.7 | 0.19 | 122 | 0.06 | 312 |
| Parquet zstd | 6.55 | 0.19 | 122 | 0.07 | 248 |
| WSVault level 1 | 100 | 0.92 | 255 | 0.58 | 204 |
| WSVault level 2 | 6.33 | 1.7 | 172 | 0.63 | 222 |
| WSVault level 3 | 3.05 | 6.6 | 413 | 0.79 | 387 |
| WSVault level 4 | 2.57 | 15.3 | 389 | 0.98 | 250 |
| WSVault level 5 | 2.50 | 77.0 | 401 | 0.79 | 242 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->
