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

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->
