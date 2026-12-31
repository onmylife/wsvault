# NDAX

Exchange name in archives and options: `ndax` · Market: spot · Symbols: `1` → `BTC-CAD`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `SubscribeTrades`, `TradeDataUpdateEvent` | trade | `[0]` / `[1]` / `[2]` / `[3]` / `[6]` / `[8]` → trade_id / symbol / base_qty / price / event_ts_us / side |
| `SubscribeLevel2`, `Level2UpdateEvent` | orderbook (snapshot, update) | `[0]` / `[2]` / `[3]` / `[6]` / `[7]` / `[8]` / `[9]` → seq / event_ts_us / action / price / symbol / qty / side |

NDAX runs on the same system (AlphaPoint) as [Foxbit](foxbit.md). `n` names the channel and the text in `o` is read as JSON. Places count from 0. Trade `[8]`: 0 buy, 1 sell. Book `[9]`: 0 bid, 1 ask.

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798455609175,"us":1798455609175883,"v":"ndax","c":"spot","m":{"m":3,"i":1018748,"n":"TradeDataUpdateEvent","o":"[[1434227,77,103.28,0.06734,26665385028,26665391532,1798455608937,0,1,0,0]]"}}
```

```json
{"record_type":"trade","exchange":"ndax","market_type":"spot","symbol":"DOGE-CAD","raw_symbol":"DOGECAD","recv_ts_ns":1798455609175883000,"event_ts_us":1798455608937000,"recv_seq":14,"sub_idx":0,"trade_id":"1434227","price":"0.06734","base_qty":"103.28","quote_qty":"6.9548752","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798455602554,"us":1798455602554565,"v":"ndax","c":"spot","m":{"m":3,"i":1017960,"n":"Level2UpdateEvent","o":"[[1742,0,1798455591377,2,1.4252,0,1.4516,80,0,1]]"}}
```

```json
{"record_type":"orderbook","exchange":"ndax","market_type":"spot","symbol":"USDT-CAD","raw_symbol":"USDTCAD","recv_ts_ns":1798455602554565000,"event_ts_us":1798455591377000,"recv_seq":11,"sub_idx":0,"is_snapshot":false,"seq_start":1742,"seq_end":1742,"bids":[],"asks":[["1.4516","0"]]}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. There were 90 on 2026-12-27.
- All symbols come over one socket. A request names one symbol, and one goes out every 0.1 seconds. The documents name no limit.
- A `Ping` request goes out every 25 seconds. A socket silent for 75 seconds is opened again.
- The book (10 levels) comes whole once, then only as changes. There is little of it, so every row of every symbol is kept: about 2.4 GB of raw rows a day (2026-12-27).

## Known limits

- Rows name a symbol by number only. The names are from the public list (`GetInstruments`) of 2026-12-28; a symbol listed later keeps its number as `symbol`.
- The answer to a subscription brings the last 10 trades. They can repeat at every reconnect; their `is_snapshot` is `true`.
- A book deletion (action 2) is accepted only with a quantity of 0. Other shapes count as `rows_unknown`.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 33% | 18% | 100% | 18% | 16% | 9.7% | 9.7% | 3.4× smaller |
| order book | 100.0 MB | 33% | 18% | 100% | 18% | 16% | 9.7% | 9.7% | 3.4× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 32.7 | 0.25 | 126 | 0.09 | 361 |
| Parquet zstd | 17.8 | 0.43 | 127 | 0.16 | 336 |
| WSVault level 1 | 100 | 1.0 | 148 | 0.58 | 140 |
| WSVault level 2 | 17.8 | 2.5 | 141 | 0.63 | 176 |
| WSVault level 3 | 16.3 | 4.6 | 360 | 0.67 | 283 |
| WSVault level 4 | 9.75 | 143.8 | 379 | 1.00 | 339 |
| WSVault level 5 | 9.73 | 214.3 | 385 | 1.1 | 339 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary ndax_spot_20261228T030000Z.jsonl
wsvault read ndax_spot_20261228T030000Z.jsonl --limit 5
```
