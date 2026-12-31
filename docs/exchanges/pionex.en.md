# Pionex

Exchange name in archives and options: `pionex` · Market: spot · Symbols: `BTC_USDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `TRADE` | trade | `tradeId` / `price` / `size` / `side` / `timestamp` → trade_id / price / base_qty / side / event_ts_us |
| `DEPTH` | orderbook (snapshot, 20 levels) | `bids` / `asks` / `timestamp` → bids / asks / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798359722292,"us":1798359722292948,"v":"pionex","c":"spot1","m":{"topic":"TRADE","symbol":"1INCH_USDT","data":[{"symbol":"1INCH_USDT","tradeId":"200000000012508323","price":"0.0509","size":"0.1874","side":"SELL","timestamp":1798359722226}],"timestamp":1798359722237}}
```

```json
{"record_type":"trade","exchange":"pionex","market_type":"spot","symbol":"1INCH-USDT","raw_symbol":"1INCH_USDT","recv_ts_ns":1798359722292948000,"event_ts_us":1798359722226000,"recv_seq":2,"sub_idx":0,"trade_id":"200000000012508323","price":"0.0509","base_qty":"0.1874","quote_qty":"0.00953866","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798359729618,"us":1798359729618287,"v":"pionex","c":"spot7","m":{"topic":"DEPTH","symbol":"WIF_USDT","data":{"bids":[["0.1128","30333.08"],["0.1127","27887.07"],"… 18 more"],"asks":[["0.1129","10.88"],["0.1130","10338.24"],"… 18 more"]},"timestamp":1798359729540}}
```

```json
{"record_type":"orderbook","exchange":"pionex","market_type":"spot","symbol":"WIF-USDT","raw_symbol":"WIF_USDT","recv_ts_ns":1798359729618287000,"event_ts_us":1798359729540000,"recv_seq":6,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[["0.1128","30333.08"],["0.1127","27887.07"],"… 18 more"],"asks":[["0.1129","10.88"],["0.1130","10338.24"],"… 18 more"]}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. At most 450 symbols fit on the nine sockets.
- A socket carries 50 symbols with two channels each. The documents allow 10 connections an address. There is also a limit of topics a connection (`SUBSCRIBED_TOPICS_EXCEED_LIMIT`), but its number is not published.
- The server's `{"op":"PING"}` is answered with `{"op":"PONG","timestamp":milliseconds}`. A socket silent for 75 seconds is opened again.
- Depending on where you connect from, the answer may be 451 (seen from one place, 2026-12-27).
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Trades are never thinned.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 38% | 14% | 100% | 14% | 4.7% | 4.1% | 4.0% | 9.3× smaller |
| order book | 74.9 MB | 40% | 14% | 100% | 14% | 5.2% | 4.5% | 4.5% | 9.0× smaller |
| trades | 25.1 MB | 22% | 12% | 100% | 12% | 2.9% | 2.2% | 2.2% | 9.8× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 38.4 | 0.28 | 124 | 0.10 | 373 |
| Parquet zstd | 14.0 | 0.33 | 125 | 0.10 | 348 |
| WSVault level 1 | 100 | 1.1 | 290 | 0.49 | 204 |
| WSVault level 2 | 14.0 | 2.4 | 210 | 0.75 | 227 |
| WSVault level 3 | 4.67 | 6.1 | 530 | 0.83 | 420 |
| WSVault level 4 | 4.11 | 12.2 | 422 | 0.77 | 307 |
| WSVault level 5 | 4.01 | 42.8 | 399 | 0.66 | 309 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary pionex_spot_20261228T030000Z.jsonl
wsvault read pionex_spot_20261228T030000Z.jsonl --limit 5
```
