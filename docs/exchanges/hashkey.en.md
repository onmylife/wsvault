# HashKey Global

Exchange name in archives and options: `hashkey` · Market: spot · Symbols: `BTCUSDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trade` | trade | `v` / `p` / `q` / `m` / `t` → trade_id / price / base_qty / side / event_ts_us |
| `depth` | orderbook (snapshot) | `b` / `a` / `t` → bids / asks / event_ts_us |

`m` true means that the buyer was the maker and gives side -1; this was checked against the quotes.

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798359647293,"us":1798359647293292,"v":"hashkey","c":"spot","m":{"symbol":"GRAMUSD","symbolName":"GRAMUSD","topic":"trade","params":{"realtimeInterval":"24h","binary":"false"},"data":[{"v":"4679240134597831985","t":1798359647027,"p":"0.722","q":"13.87","m":true}],"f":false,"sendTime":1798359647271,"channelId":"0e282afffedcc9ed-00000001-0004cebc-0b9511446226dc41-026fb788","site":"hk","shared":false}}
```

```json
{"record_type":"trade","exchange":"hashkey","market_type":"spot","symbol":"GRAM-USD","raw_symbol":"GRAMUSD","recv_ts_ns":1798359647293292000,"event_ts_us":1798359647027000,"recv_seq":6,"sub_idx":0,"trade_id":"4679240134597831985","price":"0.722","base_qty":"13.87","quote_qty":"10.01414","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798359642062,"us":1798359642062123,"v":"hashkey","c":"spot","m":{"symbol":"APTHKD","symbolName":"APTHKD","topic":"depth","params":{"realtimeInterval":"24h","binary":"false"},"data":[{"e":301,"s":"APTHKD","t":1798359630197,"v":"0_18","b":[["2.69","143"],["2.67","214"],"… 21 more"],"a":[["2.7","143"],["2.72","214"],"… 21 more"],"o":0}],"f":true,"sendTime":1798359642040,"channelId":"0e282afffedcc9ed-00000001-0004cebc-0b9511446226dc41-026fb788","site":"hk","shared":false}}
```

```json
{"record_type":"orderbook","exchange":"hashkey","market_type":"spot","symbol":"APT-HKD","raw_symbol":"APTHKD","recv_ts_ns":1798359642062123000,"event_ts_us":1798359630197000,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"bids":[["2.69","143"],["2.67","214"],"… 21 more"],"asks":[["2.7","143"],["2.72","214"],"… 21 more"]}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. Spot only: the perpetuals of the same list (`BTCUSDT-PERPETUAL`) are not taken.
- A socket carries up to 150 symbols with two channels each, one symbol a request. The documents name no limit; the number is the built-in collector's own choice.
- `{"ping":milliseconds}` goes out every 20 seconds. A socket silent for 75 seconds is opened again.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Trades are never thinned.
- Unthinned, all symbols bring about 3 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- Trades of the first message, with `f` `true`, are from before the subscription. They can repeat at every reconnect; their `is_snapshot` is `true`.
- The quotes `FDUSD`, `USDT`, `USDC`, `HKD` and `USD` are recognised (`BTCHKD` → `BTC-HKD`).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 26% | 4.8% | 100% | 4.5% | 1.9% | 1.4% | 1.4% | 18× smaller |
| order book | 99.7 MB | 26% | 4.8% | 100% | 4.5% | 1.9% | 1.4% | 1.4% | 18× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 26.3 | 0.14 | 125 | 0.05 | 261 |
| Parquet zstd | 4.77 | 0.11 | 124 | 0.04 | 238 |
| WSVault level 1 | 100 | 0.58 | 215 | 0.45 | 201 |
| WSVault level 2 | 4.52 | 1.3 | 167 | 0.40 | 218 |
| WSVault level 3 | 1.91 | 6.2 | 686 | 0.79 | 492 |
| WSVault level 4 | 1.43 | 91.2 | 430 | 0.82 | 351 |
| WSVault level 5 | 1.43 | 89.1 | 426 | 0.79 | 351 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary hashkey_spot_20261228T030000Z.jsonl
wsvault read hashkey_spot_20261228T030000Z.jsonl --limit 5
```
