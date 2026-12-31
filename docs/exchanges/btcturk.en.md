# BtcTurk

`btcturk` · `spot` · BTCTRY → BTC-TRY · BTCUSDT → BTC-USDT

| Channel | Record | Source fields |
|---|---|---|
| `421 / 422` | `trade` | I → trade_id, P → price, A → base_qty, D → event_ts_us, S → side |
| `402` | `ticker` | LA, B/BA, A/AA, O/H/L, V |
| `431` | `orderbook` | BO/AO → bids/asks, P/A → price/qty_base |

The numeric code must match the object type. 421 carries historical trades and 422 live trades. S=0 means buy and 1 means sell. 431 is a price-level snapshot in BTC. Ticker D describes a price change. Tickers and books use receive time. Codes 100 and 991 are controls.

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797476496662,"us":1797476496662035,"v":"btcturk","c":"btc","m":[422,{"D":"1797476496480","I":"100163842129585570","A":"0.0750567300","P":"2292998.0000000000","PS":"BTCTRY","S":0,"channel":"trade","event":"BTCTRY","type":422}]}
```

```json
{"record_type":"trade","exchange":"btcturk","market_type":"spot","symbol":"BTC-TRY","raw_symbol":"BTCTRY","recv_ts_ns":1797476496662035000,"event_ts_us":1797476496480000,"recv_seq":4,"sub_idx":0,"trade_id":"100163842129585570","price":"2292998.0000000000","base_qty":"0.0750567300","quote_qty":"172104.93177654","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797476400525,"us":1797476400525623,"v":"btcturk","c":"btc","m":[431,{"CS":3737429,"PS":"BTCUSDT","AO":[{"A":"0.00279202","P":"44776"},{"A":"0.02995696","P":"44777"}],"BO":[{"A":"2.42463697","P":"44758"},{"A":"0.11592983","P":"44757"}],"channel":"orderbook","event":"BTCUSDT","type":431}]}
```

```json
{"record_type":"orderbook","exchange":"btcturk","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797476400525623000,"event_ts_us":1797476400525623,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"bids":[["44758","2.42463697"],["44757","0.11592983"]],"asks":[["44776","0.00279202"],["44777","0.02995696"]]}
```

**spot · ticker**

```json
{"r":1797476400144,"us":1797476400144031,"v":"btcturk","c":"btc","m":[402,{"B":"44757","A":"44776","BA":"0.11592983","AA":"0.00279202","PS":"BTCUSDT","H":"45332","L":"42542","LA":"44825","O":"44839","V":"30.40822514","AV":"43483.441258780000","D":"-63","DP":"-0.03","DS":"USDT","NS":"BTC","PId":19,"channel":"ticker","event":"BTCUSDT","type":402}]}
```

```json
{"record_type":"ticker","exchange":"btcturk","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797476400144031000,"event_ts_us":1797476400144031,"recv_seq":1,"sub_idx":0,"last_px":"44825","bid_px":"44757","bid_qty":"0.11592983","ask_px":"44776","ask_qty":"0.00279202","open_24h":"44839","high_24h":"45332","low_24h":"42542","vol_24h_base":"30.40822514","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- The built-in collector takes trades of every trading pair. Books and tickers are taken for `BTCTRY` and `BTCUSDT` only.
- We could not confirm a subscription limit. The collector puts trades of up to 200 pairs on one connection; 393 pairs were taken this way on 2026-12-29. Requests go out 0.05 seconds apart for trades and books, 0.15 for tickers.
- The collector reconnects after 60 seconds without data. Connections of rarely traded pairs may stay quiet for up to 30 minutes while the exchange answers pings.
- Every `431` message is the whole book. The book number `CS` is not carried into records; use `read --raw` if you need it.
- `421` is a list of past trades. After subscribing again, trades you already have may come once more; records mark them `is_snapshot`.

[Canonical schema](../spec/canonical.md) · Use `read --raw` to inspect skipped rows.

```sh
wsvault read --summary btcturk_spot_20261218T030000Z.jsonl
wsvault read btcturk_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 15% | 2.5% | 100% | 2.4% | 1.1% | 0.94% | 0.91% | 16× smaller |
| order book | 91.9 MB | 13% | 1.7% | 100% | 1.7% | 0.75% | 0.63% | 0.63% | 21× smaller |
| trades | 2.44 MB | 24% | 13% | 100% | 12% | 5.8% | 4.9% | 4.9% | 4.9× smaller |
| ticker | 5.64 MB | 13% | 6.4% | 100% | 6.4% | 1.9% | 1.5% | 1.5% | 8.1× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 14.6 | 0.09 | 121 | 0.04 | 341 |
| Parquet zstd | 2.51 | 0.08 | 126 | 0.04 | 290 |
| WSVault level 1 | 100.0 | 0.70 | 280 | 0.49 | 205 |
| WSVault level 2 | 2.42 | 1.3 | 190 | 0.70 | 220 |
| WSVault level 3 | 1.14 | 3.5 | 348 | 0.66 | 339 |
| WSVault level 4 | 0.94 | 9.8 | 404 | 0.66 | 328 |
| WSVault level 5 | 0.91 | 34.3 | 424 | 0.72 | 331 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->
