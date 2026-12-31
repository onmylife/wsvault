# Aster

Exchange name in archives and options: `aster` · Market: perp · Symbols: `BTCUSDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `@aggTrade` | trade | `a` / `p` / `q` / `m` / `T` → trade_id / price / base_qty / side / event_ts_us |
| `@depth20@500ms` | orderbook (snapshot, 20 levels) | `b` / `a` / `U` / `u` / `pu` → bids / asks / seq_start / seq_end / seq_prev |
| `@markPrice@1s` | derivative (mark_funding) | `p` / `i` / `r` / `T` → mark_px / index_px / funding_rate / next_funding_ts_us |
| `!forceOrder@arr` | derivative (liquidation) | `o.S` / `o.ap` (`o.p`) / `o.z` (`o.q`) → liq_side / liq_px / liq_base_qty |

Messages have the shape of [Binance](binance.md) futures. `m` true gives side -1. A `SELL` liquidation order closes a long (`liq_side` 1), `BUY` a short (-1).

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798428017335,"us":1798428017335288,"v":"aster","c":"perp7","m":{"e":"aggTrade","E":1798428017285,"a":38412,"s":"REDUSDT","p":"0.0778500","q":"65","f":44713,"l":44713,"T":1798428017100,"m":true}}
```

```json
{"record_type":"trade","exchange":"aster","market_type":"perp","symbol":"RED-USDT","raw_symbol":"REDUSDT","recv_ts_ns":1798428017335288000,"event_ts_us":1798428017100000,"recv_seq":4,"sub_idx":0,"trade_id":"38412","price":"0.0778500","base_qty":"65","quote_qty":"5.06025","side":-1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1798428017094,"us":1798428017094721,"v":"aster","c":"perp2","m":{"e":"depthUpdate","E":1798428017084,"T":1798428017000,"s":"BCHUSDT","U":731333275141,"u":731333282200,"pu":731333273109,"b":[["183.36","0.030"],["183.31","5.455"],"… 18 more"],"a":[["183.41","5.452"],["183.42","8.033"],"… 18 more"]}}
```

```json
{"record_type":"orderbook","exchange":"aster","market_type":"perp","symbol":"BCH-USDT","raw_symbol":"BCHUSDT","recv_ts_ns":1798428017094721000,"event_ts_us":1798428017000000,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":731333275141,"seq_end":731333282200,"seq_prev":731333273109,"bids":[["183.36","0.030"],["183.31","5.455"],"… 18 more"],"asks":[["183.41","5.452"],["183.42","8.033"],"… 18 more"]}
```

**perp · derivative**

```json
{"r":1798428017025,"us":1798428017025998,"v":"aster","c":"perp4","m":{"e":"markPriceUpdate","E":1798428017001,"s":"GENIUSUSDT","p":"0.19541906","P":"0.19640518","i":"0.19544250","r":"0.00005000","T":1798430400000}}
```

```json
{"record_type":"derivative","exchange":"aster","market_type":"perp","symbol":"GENIUS-USDT","raw_symbol":"GENIUSUSDT","recv_ts_ns":1798428017025998000,"event_ts_us":1798428017001000,"recv_seq":0,"sub_idx":0,"sub_event":"mark_funding","mark_px":"0.19541906","index_px":"0.19544250","funding_rate":"0.00005000","next_funding_ts_us":1798430400000000}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries 60 symbols with three channels each and the liquidation channel of all symbols, 181 streams. The documented limits are 200 streams a connection and 10 requests a second. Requests go out every 0.25 seconds.
- A ping goes out every 25 seconds; a socket silent for 75 seconds is opened again.
- On two days in a row connections were cut at 18 and 21 h UTC in the same second as those of other exchanges (noted 2026-12-29). They were mostly back within one or two seconds.
- A few trades can be missed at the moment of a reconnect: 6 of 1,330 in one hour compared.
- Liquidations are rare: none came in a 90-second test (2026-12-27).
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Trades are never thinned. Mark prices are not thinned either.
- Unthinned, all symbols bring about 82 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- A `depthUpdate` is read as a whole book of 20 levels. A row with a zero quantity or more than 20 levels belongs to the channel of changes and counts as `rows_unknown`.
- The quotes `USDT`, `USDC`, `USD1` and `U` are recognised (`BTCU` → `BTC-U`).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 29% | 10% | 100% | 9.7% | 2.9% | 2.1% | 2.1% | 14× smaller |
| order book | 24.4 MB | 32% | 12% | 100% | 12% | 3.8% | 3.0% | 3.0% | 11× smaller |
| funding, open interest | 74.2 MB | 25% | 8.4% | 100% | 8.2% | 2.1% | 1.6% | 1.6% | 15× smaller |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 28.9 | 0.20 | 139 | 0.07 | 285 |
| Parquet zstd | 10.0 | 0.23 | 138 | 0.10 | 280 |
| WSVault level 1 | 100 | 0.92 | 151 | 0.58 | 138 |
| WSVault level 2 | 9.67 | 1.6 | 125 | 0.58 | 172 |
| WSVault level 3 | 2.87 | 5.6 | 317 | 0.61 | 281 |
| WSVault level 4 | 2.05 | 24.2 | 375 | 0.57 | 283 |
| WSVault level 5 | 2.05 | 24.3 | 375 | 0.54 | 283 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary aster_perp_20261228T030000Z.jsonl
wsvault read aster_perp_20261228T030000Z.jsonl --limit 5
```
