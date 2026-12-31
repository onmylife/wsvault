# CoinDCX

`coindcx` · `I-BTC_INR, BTCINR → BTC-INR · B-BTC_USDT, BTCUSDT → BTC-USDT`

## Channels and source fields

- `new-trade → trade`
- `p / q / m / T`
- `depth-snapshot → orderbook (snapshot)`
- `depth-update → orderbook (delta)`
- `bids / asks / vs / ts`

Decode the data string inside Socket.IO `42`. m=0 means buy and 1 means sell. Books map prices to sizes and vs supplies the sequence. Only messages whose `pr` is `spot` are converted.

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"t":1797476400228358,"v":"coindcx","s":"sio","p":"42[\"new-trade\",{\"event\":\"new-trade\",\"data\":\"{\\\"T\\\":1797476400072,\\\"p\\\":\\\"44770.43000000\\\",\\\"q\\\":\\\"0.00463000\\\",\\\"m\\\":0,\\\"s\\\":\\\"B-BTC_USDT\\\",\\\"pr\\\":\\\"spot\\\"}\"}]"}
```

```json
{"record_type":"trade","exchange":"coindcx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"B-BTC_USDT","recv_ts_ns":1797476400228358000,"event_ts_us":1797476400072000,"recv_seq":1,"sub_idx":0,"trade_id":"1797476400072000_0","price":"44770.43000000","base_qty":"0.00463000","quote_qty":"207.2870909","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"t":1797476400182509,"v":"coindcx","s":"sio","p":"42[\"depth-update\",{\"event\":\"depth-update\",\"data\":\"{\\\"vs\\\":78046,\\\"ts\\\":1797476400014,\\\"asks\\\":{\\\"447… (311 characters)"}
```

```json
{"record_type":"orderbook","exchange":"coindcx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797476400182509000,"event_ts_us":1797476400014000,"recv_seq":0,"sub_idx":0,"is_snapshot":false,"seq_start":78046,"seq_end":78046,"bids":[["44770.42","3.61656"],["44770.41","0.00012"]],"asks":[["44770.43","0.05137"],["44771.06","0.0067"]]}
```
<!-- /samples -->

## Collecting notes

- The prefix of a pair tells the market. `I-` is CoinDCX's own rupee market; `B-`, `KC-` and `G-` are markets of Binance, KuCoin and Gate.
- The built-in collector takes trades of every active `I-` pair and of `B-BTC_USDT`. Books are taken for `I-BTC_INR` and `B-BTC_USDT` only, 20 levels (`@orderbook@20`). No ticker channel is taken.
- We found no subscription limit in the exchange's documents. On 2026-12-29 all 331 pairs were asked on one connection and none was refused.
- The feed is Socket.IO. Answer the server's `0` with `40`, and send `join` after its `40` arrives. Answer its `2` with `3`.
- The collector reconnects after 90 seconds without data.
- Trades carry no id. `trade_id` is built as `{trade time in µs}_{count at that time}`. Many trades share one time: removing duplicates by time alone lost about 69% of the trades in a sample (2026-12-25).

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary coindcx_spot_20261218T030000Z.jsonl
wsvault read coindcx_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 16% | 7.8% | 100% | 7.6% | 6.3% | 4.4% | 3.9% | 3.7× smaller |
| order book | 46.5 MB | 19% | 9.5% | 100% | 9.3% | 8.5% | 5.2% | 5.2% | 3.6× smaller |
| trades | 53.5 MB | 12% | 5.5% | 100% | 5.4% | 3.8% | 2.7% | 2.3% | 4.3× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 16.2 | 0.15 | 130 | 0.07 | 348 |
| Parquet zstd | 7.81 | 0.24 | 126 | 0.10 | 283 |
| WSVault level 1 | 100 | 1.2 | 149 | 0.66 | 141 |
| WSVault level 2 | 7.64 | 2.5 | 167 | 0.77 | 173 |
| WSVault level 3 | 6.34 | 2.7 | 266 | 0.54 | 218 |
| WSVault level 4 | 4.38 | 63.3 | 305 | 0.66 | 221 |
| WSVault level 5 | 3.86 | 166.5 | 342 | 0.72 | 222 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->
