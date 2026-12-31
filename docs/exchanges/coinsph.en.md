# Coins.ph

Exchange name in archives and options: `coinsph` · Market: spot · Symbols: `BTCPHP` → `BTC-PHP`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `@trade` | trade | `t` / `p` / `q` / `m` / `T` → trade_id / price / base_qty / side / event_ts_us |
| `@depth20@100ms` | orderbook (snapshot, 20 levels) | `bids` / `asks` / `lastUpdateId` / `E` → bids / asks / seq_start, seq_end / event_ts_us |

Messages resemble those of [Binance](binance.md) spot. `m` true gives side -1.

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798359631089,"us":1798359631089085,"v":"coinsph","c":"spot","m":{"e":"trade","E":1798359627143,"s":"ADAPHP","t":2379207426681038337,"p":"8.14","q":"11.7","b":2379207426681038336,"a":2379207426664261120,"T":1798359627028,"m":false,"M":false}}
```

```json
{"record_type":"trade","exchange":"coinsph","market_type":"spot","symbol":"ADA-PHP","raw_symbol":"ADAPHP","recv_ts_ns":1798359631089085000,"event_ts_us":1798359627028000,"recv_seq":5,"sub_idx":0,"trade_id":"2379207426681038337","price":"8.14","base_qty":"11.7","quote_qty":"95.238","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798359631089,"us":1798359631089081,"v":"coinsph","c":"spot","m":{"s":"AAVEUSDT","e":"depth","E":1798359629183,"lastUpdateId":232068756717,"bids":[["95.34","1.3242"],["95.31","1.4992"],"… 18 more"],"asks":[["95.52","1.2673"],["95.55","1.3610"],"… 18 more"]}}
```

```json
{"record_type":"orderbook","exchange":"coinsph","market_type":"spot","symbol":"AAVE-USDT","raw_symbol":"AAVEUSDT","recv_ts_ns":1798359631089081000,"event_ts_us":1798359629183000,"recv_seq":4,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":232068756717,"seq_end":232068756717,"bids":[["95.34","1.3242"],["95.31","1.4992"],"… 18 more"],"asks":[["95.52","1.2673"],["95.55","1.3610"],"… 18 more"]}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries up to 400 symbols with two channels each. The documented limit is 1,024 streams a connection.
- The symbol list writes the trading status in small letters (`trading`), while the documents show capitals.
- A ping goes out every 25 seconds; a socket silent for 75 seconds is opened again.
- The book comes whole each time. Unless set otherwise every BTC-USDT and BTC-PHP book is kept, and for the other symbols one book a minute. Trades are never thinned.
- Unthinned, all symbols bring about 3 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 35% | 13% | 100% | 12% | 5.5% | 4.6% | 4.6% | 7.5× smaller |
| order book | 94.4 MB | 34% | 12% | 100% | 12% | 5.4% | 4.4% | 4.4% | 7.8× smaller |
| trades | 5.62 MB | 31% | 19% | 100% | 18% | 6.1% | 4.9% | 4.9% | 6.3× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 34.7 | 0.24 | 119 | 0.08 | 343 |
| Parquet zstd | 12.9 | 0.35 | 119 | 0.11 | 324 |
| WSVault level 1 | 100 | 1.2 | 248 | 0.58 | 205 |
| WSVault level 2 | 12.5 | 2.4 | 153 | 0.72 | 227 |
| WSVault level 3 | 5.49 | 5.1 | 354 | 0.92 | 329 |
| WSVault level 4 | 4.63 | 15.9 | 487 | 0.67 | 334 |
| WSVault level 5 | 4.57 | 53.3 | 491 | 0.91 | 334 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary coinsph_spot_20261228T030000Z.jsonl
wsvault read coinsph_spot_20261228T030000Z.jsonl --limit 5
```
