# BTC Markets

`btcmarkets` · `BTC-AUD → BTC-AUD`

## Channels and source fields

- `trade → trade`
- `tradeId / price / volume / side / timestamp`
- `orderbookUpdate → orderbook`
- `snapshot / snapshotId / checksum`
- `tick → ticker`
- `lastPrice / bestBid / bestAsk / high24h / low24h / volume24h / volumeQte24h`

Bid means buy and Ask means sell. Only snapshot=true starts a snapshot. Other updates report price-level changes. Skip heartbeat.

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798113600330,"us":1798113600330622,"v":"btcmarkets","c":"btc","m":{"marketId":"BTC-AUD","timestamp":"2026-12-24T12:00:00.265Z","tradeId":7010126692,"price":"74130.6","volume":"0.00093678","messageType":"trade","side":"Bid"}}
```

```json
{"record_type":"trade","exchange":"btcmarkets","market_type":"spot","symbol":"BTC-AUD","raw_symbol":"BTC-AUD","recv_ts_ns":1798113600330622000,"event_ts_us":1798113600265000,"recv_seq":72,"sub_idx":0,"trade_id":"7010126692","price":"74130.6","base_qty":"0.00093678","quote_qty":"69.444063468","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798113600161,"us":1798113600161810,"v":"btcmarkets","c":"btc","m":{"marketId":"BTC-AUD","timestamp":"2026-12-24T12:00:00.100Z","snapshotId":1798113600100000,"bids":[["73948","0",0]],"asks":[],"messageType":"orderbookUpdate","checksum":"100126317"}}
```

```json
{"record_type":"orderbook","exchange":"btcmarkets","market_type":"spot","symbol":"BTC-AUD","raw_symbol":"BTC-AUD","recv_ts_ns":1798113600161810000,"event_ts_us":1798113600100000,"recv_seq":31,"sub_idx":0,"is_snapshot":false,"seq_start":1798113600100000,"seq_end":1798113600100000,"checksum":100126317,"bids":[["73948","0"]],"asks":[]}
```

**spot · ticker**

```json
{"r":1798113600333,"us":1798113600333070,"v":"btcmarkets","c":"btc","m":{"marketId":"BTC-AUD","timestamp":"2026-12-24T12:00:00.266Z","bestBid":"74085","bestAsk":"74130.6","lastPrice":"74130.6","volume24h":"10.03474227","volumeQte24h":"735619.6081223","price24h":"1478.61","pricePct24h":"2.04","messageType":"tick","low24h":"71131.56","high24h":"74213","snapshotId":1798113600265000}}
```

```json
{"record_type":"ticker","exchange":"btcmarkets","market_type":"spot","symbol":"BTC-AUD","raw_symbol":"BTC-AUD","recv_ts_ns":1798113600333070000,"event_ts_us":1798113600266000,"recv_seq":74,"sub_idx":0,"last_px":"74130.6","bid_px":"74085","ask_px":"74130.6","high_24h":"74213","low_24h":"71131.56","vol_24h_base":"10.03474227","turnover_24h_quote":"735619.6081223","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- The built-in collector takes trades of every online market. Books are taken for `BTC-AUD`, `ETH-AUD`, `SOL-AUD` and `XRP-AUD`, the ticker for `BTC-AUD` only.
- We found no stated subscription limit. The collector puts up to 60 markets on one connection; 49 markets were taken this way on 2026-12-29.
- The first request is `subscribe`; `addSubscription` adds channels to the same connection. The `heartbeat` channel is subscribed as well.
- The collector reconnects after 45 seconds without data. Connections of rarely traded markets may stay quiet for up to 30 minutes while the exchange answers pings.
- The whole book comes once, then only the changed prices. A book with rows thinned out cannot be rebuilt.
- `checksum` is the CRC32 of the top 10 levels. In stretches that begin with a snapshot every computed value matched, so it can tell whether a change was lost.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary btcmarkets_spot_20261218T030000Z.jsonl
wsvault read btcmarkets_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 18% | 10% | 100% | 10% | 5.3% | 3.6% | 3.6% | 4.9× smaller |
| order book | 91.4 MB | 18% | 10% | 100% | 11% | 5.8% | 3.8% | 3.8% | 4.6× smaller |
| ticker | 8.14 MB | 12% | 6.2% | 100% | 6.0% | 2.9% | 1.8% | 1.8% | 6.9× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 17.8 | 0.23 | 164 | 0.09 | 292 |
| Parquet zstd | 10.1 | 0.36 | 163 | 0.12 | 251 |
| WSVault level 1 | 100 | 1.1 | 224 | 0.72 | 205 |
| WSVault level 2 | 10.5 | 1.7 | 170 | 0.88 | 226 |
| WSVault level 3 | 5.32 | 7.2 | 384 | 0.91 | 329 |
| WSVault level 4 | 3.62 | 111.1 | 424 | 0.83 | 215 |
| WSVault level 5 | 3.62 | 111.9 | 427 | 0.79 | 215 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->
