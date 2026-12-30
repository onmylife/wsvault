# bitbank

`bitbank` · `btc_jpy → BTC-JPY`

## Channels and source fields

- `transactions_* → trade`
- `transaction_id / price / amount / side / executed_at`
- `depth_whole_* → orderbook (snapshot, sequenceId)`
- `depth_diff_* → orderbook (delta, b / a / s / t)`
- `ticker_* → ticker`
- `last / buy / sell / open / high / low / vol`
- `candlestick_*` → not converted (raw kept)

Read room_name and message.data from Socket.IO `42`. Buy and sell describe the taker. Zero size deletes a level in a delta.

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"t":1797476451089090,"v":"bitbank","s":"sio","p":"42[\"message\",{\"room_name\":\"transactions_btc_jpy\",\"message\":{\"data\":{\"transactions\":[{\"transaction_id… (196 characters)"}
```

```json
{"record_type":"trade","exchange":"bitbank","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"btc_jpy","recv_ts_ns":1797476451089090000,"event_ts_us":1797476450578000,"recv_seq":3,"sub_idx":0,"trade_id":"1242515353","price":"7250568","base_qty":"0.0017","quote_qty":"12325.9656","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"t":1797476400137154,"v":"bitbank","s":"sio","p":"42[\"message\",{\"room_name\":\"depth_diff_btc_jpy\",\"message\":{\"data\":{\"a\":[],\"b\":[[\"7248606\",\"0\"],[\"7246… (184 characters)"}
```

```json
{"record_type":"orderbook","exchange":"bitbank","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"btc_jpy","recv_ts_ns":1797476400137154000,"event_ts_us":1797476400128000,"recv_seq":0,"sub_idx":0,"is_snapshot":false,"seq_start":35990063645,"seq_end":35990063645,"bids":[["7248606","0"],["7246825","0"]],"asks":[]}
```

**spot · ticker**

```json
{"t":1797476400393699,"v":"bitbank","s":"sio","p":"42[\"message\",{\"room_name\":\"ticker_btc_jpy\",\"message\":{\"data\":{\"sell\":\"7250569\",\"buy\":\"7250568\",\"open… (208 characters)"}
```

```json
{"record_type":"ticker","exchange":"bitbank","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"btc_jpy","recv_ts_ns":1797476400393699000,"event_ts_us":1797476398756000,"recv_seq":1,"sub_idx":0,"last_px":"7250568","bid_px":"7250568","ask_px":"7250569","open_24h":"7257462","high_24h":"7349896","low_24h":"6900000","vol_24h_base":"260.6949","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- The built-in collector takes trades of every trading pair. Books (`depth_whole`, `depth_diff`), ticker and candles are taken for `btc_jpy` only.
- We found no subscription limit in the exchange's documents. On 2026-12-29 all 62 pairs were asked on one connection and none was refused.
- The feed is Socket.IO. Answer the server's `0` with `40`, and send `join-room` after its `40` arrives. Answer its `2` with `3`.
- The collector reconnects after 90 seconds without data.
- `depth_whole` is the whole book and `depth_diff` only the changed prices. `sequenceId` and `s` link the two; records carry both as `seq_start` and `seq_end`.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitbank_spot_20261218T030000Z.jsonl
wsvault read bitbank_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-30. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 61.2 MB | 24% | 12% | 100% | 12% | 4.9% | 4.2% | 4.2% | 5.8× smaller |
| order book | 51.3 MB | 25% | 12% | 100% | 12% | 5.4% | 4.6% | 4.6% | 5.4× smaller |
| trades | 2.62 MB | 17% | 9.9% | 100% | 9.3% | 3.4% | 2.9% | 2.9% | 5.8× smaller |
| ticker | 7.31 MB | 11% | 5.6% | 100% | 5.7% | 1.9% | 1.6% | 1.6% | 7.0× smaller |

Time and memory for the 61.2 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 14.9 | 0.11 | 111 | 0.04 | 323 |
| Parquet zstd | 7.30 | 0.14 | 112 | 0.05 | 301 |
| WSVault level 1 | 61.2 | 0.47 | 202 | 0.28 | 184 |
| WSVault level 2 | 7.08 | 1.3 | 163 | 0.33 | 184 |
| WSVault level 3 | 3.02 | 5.4 | 451 | 0.47 | 379 |
| WSVault level 4 | 2.58 | 27.7 | 501 | 0.67 | 380 |
| WSVault level 5 | 2.58 | 24.2 | 502 | 0.53 | 380 |
<!-- /size-table -->
