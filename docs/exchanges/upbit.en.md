# Upbit

Exchange name in archives and options: `upbit` · Markets: spot (KRW, BTC, USDT quotes)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade` (`ty`) | trade |
| `ticker` | ticker |
| `orderbook` | orderbook (snapshot) |
| `candle.1s`, `candle.1m` | candle |
| collector best-quote rows (`c`, `a`/`b`) | bbo |
| `ty` values other than the above (none in the measured data) | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Rows are the collector envelope `{"r":ms,"m":{..}}` (or `us` / `local_ts_us`), with the abbreviated (`SIMPLE`) payload format: `ty`, `cd`, `tp`, `tv`, …
- Symbols arrive as `KRW-BTC` and become `BTC-KRW`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `cd` | symbol / raw_symbol |
| `tp` | price |
| `tv` | base_qty |
| `ab` (`BID`/`ASK`) | side 1 / -1 |
| `sid` | trade_id (else `{event_ts_us}_0`) |
| `ttms` or `tms` | event_ts_us |
| `st` = `SNAPSHOT` | is_snapshot |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `tp` / `tv` | last_px / last_qty |
| `op` / `hp` / `lp` | open_24h / high_24h / low_24h (see limits) |
| `atv24h` / `atp24h` | vol_24h_base / turnover_24h_quote |
| `tms` | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `obu[].bp` / `bs` | bids |
| `obu[].ap` / `as` | asks |
| count of `obu` | depth_limit |

**candle**

| Exchange field | Canonical field |
|---|---|
| `cdttmu` | open_ts_us |
| `op` / `hp` / `lp` / `tp` | open / high / low / close |
| `catv` / `catp` | vol_base / turnover_quote |

**bbo** (collector best-quote rows)

| Exchange field | Canonical field |
|---|---|
| `c` | symbol / raw_symbol |
| `b` / `bs` | bid_px / bid_qty (that side `null` when its price or size is 0) |
| `a` / `as` | ask_px / ask_qty (likewise) |
| (computed) | mid_px / spread, with both sides |
| `t` | event_ts_us |
| — | update_id `null` |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797310801621,"envelope_version":2,"local_ts_us":1797310801621585,"recv_seq":58772850,"collector_id":"coin-wscol-a1:upbit","session_id":"1797240633456869908-424918","conn_epoch":10,"m":{"ty":"trade","cd":"KRW-LINK","tms":1797310801584,"td":"2026-12-15","ttm":"05:00:01","ttms":1797310801540,"tp":9290.00000000,"tv":33.93170660,"ab":"ASK","pcp":9300.00000000,"c":"FALL","cp":10.00000000,"sid":17973108015400000,"bap":9295,"bas":297.18149765,"bbp":9290,"bbs":6E-8,"st":"REALTIME"}}
```

```json
{"record_type":"trade","exchange":"upbit","market_type":"spot","symbol":"LINK-KRW","raw_symbol":"KRW-LINK","recv_ts_ns":1797310801621585000,"event_ts_us":1797310801540000,"recv_seq":61,"sub_idx":0,"trade_id":"17973108015400000","price":"9290.00000000","base_qty":"33.93170660","quote_qty":"315225.554314","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797303600017,"envelope_version":2,"local_ts_us":1797303600017806,"recv_seq":52418401,"collector_id":"coin-wscol-a1:upbit","session_id":"1797240633456869908-424918","conn_epoch":10,"m":{"ty":"orderbook","cd":"USDT-YB","tms":1797303599939,"tas":383.67839203,"tbs":313149142.17315245,"obu":[{"ap":0.08,"bp":0.05705,"as":48.80057563,"bs":11870.427},{"ap":0.1,"bp":0.05704,"as":20,"bs":3969.4090866},"… 28 more"],"st":"REALTIME","lv":0}}
```

```json
{"record_type":"orderbook","exchange":"upbit","market_type":"spot","symbol":"YB-USDT","raw_symbol":"USDT-YB","recv_ts_ns":1797303600017806000,"event_ts_us":1797303599939000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"depth_limit":30,"bids":[["0.05705","11870.427"],["0.05704","3969.4090866"],"… 20 more"],"asks":[["0.08","48.80057563"],["0.1","20"],"… 11 more"]}
```

**spot · ticker**

```json
{"r":1797310803031,"envelope_version":2,"local_ts_us":1797310803031671,"recv_seq":58774134,"collector_id":"coin-wscol-a1:upbit","session_id":"1797240633456869908-424918","conn_epoch":6,"m":{"ty":"ticker","cd":"BTC-EDEN","op":0.00000353,"hp":0.00000397,"lp":0.00000305,"tp":0.00000383,"pcp":0.00000347,"atp":7.4731129475537683,"c":"RISE","cp":3.6E-7,"scp":3.6E-7,"cr":0.1037463977,"scr":0.1037463977,"ab":"ASK","tv":389.02226299,"atv":2197626.51841609,"tdt":"20261215","ttm":"045749","ttms":1797310669374,"aav":1031598.17607934,"abv":1166028.34233675,"h52wp":0.00000482,"h52wdt":"2026-12-14","l52wp":5.9E-7,"l52wdt":"2026-08-25","ms":"ACTIVE","its":false,"dd":null,"mw":"NONE","tms":1797310802984,"atp24h":21.49782631,"atv24h":6428005.04351983,"st":"REALTIME"}}
```

```json
{"record_type":"ticker","exchange":"upbit","market_type":"spot","symbol":"EDEN-BTC","raw_symbol":"BTC-EDEN","recv_ts_ns":1797310803031671000,"event_ts_us":1797310802984000,"recv_seq":65,"sub_idx":0,"last_px":"0.00000383","last_qty":"389.02226299","open_24h":"0.00000353","high_24h":"0.00000397","low_24h":"0.00000305","vol_24h_base":"6428005.04351983","turnover_24h_quote":"21.49782631","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797432412089,"local_ts_us":1797432412089820,"m":{"ty":"candle.1s","cd":"KRW-ETH","cdttmu":"2026-12-16T14:46:51","cdttmk":"2026-12-16T23:46:51","op":1848000.00000000,"hp":1848000.00000000,"lp":1848000.00000000,"tp":1848000.00000000,"catv":0.02380000,"catp":43982.40000000,"tms":1797432411887,"st":"REALTIME"}}
```

```json
{"record_type":"candle","exchange":"upbit","market_type":"spot","symbol":"ETH-KRW","raw_symbol":"KRW-ETH","recv_ts_ns":1797432412089820000,"event_ts_us":1797432411887000,"recv_seq":7,"sub_idx":0,"interval":"1s","interval_sec":1,"open_ts_us":1797432411000000,"open":"1848000.00000000","high":"1848000.00000000","low":"1848000.00000000","close":"1848000.00000000","vol_base":"0.02380000","turnover_quote":"43982.40000000"}
```
<!-- /samples -->

## Known limits

- `open_24h`, `high_24h`, `low_24h` are the exchange trading day from 00:00 UTC, not a rolling 24 hours; the volumes are rolling 24 hours. `window_type` is `rolling_24h`.
- Order books are full snapshots; no sequence numbers are sent.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

What the built-in collector (`wsvault-crawler`) does, and behaviour that was seen.

- The address is `wss://api.upbit.com/websocket/v1`. Three connections each ask for every KRW, BTC and USDT market: `trade` with `orderbook`, `ticker`, and `candle.1s`.
- Several connections in a short time are refused with 429 (seen 2026-12-25 and 27).
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- No past trades are sent after a subscription. Trades missed during a drop cannot be filled from the live connection.
- The market list comes from `/v1/market/all`: 941 markets on 2026-12-26 (KRW 308, BTC 356, USDT 277).
- The trades received added up to 99.88% (12-15) and 99.93% (12-20) of the daily volume the exchange reports. The cause of the rest is not confirmed.

## History

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month, year. One answer gives 200.
- The limit is per IP. The documentation gives 10 candle requests a second; the header `Remaining-Req` tells what is left.
- A minute without trades has no candle at all. An empty stretch is not necessarily a gap.
- A delisted market answers 404. When a coin was renamed, the old name answers 404 and the old candles are under the new name (`MATIC`→`POL`, `EOS`→`A`, `TON`→`TOKAMAK`).
- Swaps that were not 1:1 change the base of prices and quantities: `NPXS`→`PUNDIX` 1000:1, `MKR`→`SKY` 1:24000, `OM`→`MANTRA` 1:4.
- Coins merged into another (`OGV`→`OGN`, `STG`→`ZRO`, `AQT`→`HPP`) may have no old candles.
- Numbers may come in exponent form, such as `1E-8` or `0E-8`.
- The `timestamp` of a candle can be slightly later than the end of the candle (5.5% of BTC candles, 66 ms at most).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 34% | 11% | 100% | 10% | 2.3% | 1.9% | 1.9% | 18× smaller |
| order book | 88.9 MB | 34% | 10% | 100% | 9.6% | 1.7% | 1.5% | 1.4% | 23× smaller |
| trades | 5.54 MB | 20% | 11% | 100% | 10% | 4.6% | 4.1% | 4.1% | 4.9× smaller |
| ticker | 3.81 MB | 39% | 13% | 100% | 12% | 9.4% | 7.4% | 7.4% | 5.3× smaller |
| candles | 1.75 MB | 24% | 13% | 100% | 12% | 6.6% | 5.8% | 5.8% | 4.2× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 34.5 | 0.19 | 122 | 0.09 | 452 |
| Parquet zstd | 11.1 | 0.22 | 122 | 0.07 | 381 |
| WSVault level 1 | 100 | 0.86 | 285 | 0.46 | 204 |
| WSVault level 2 | 10.4 | 2.3 | 209 | 0.45 | 225 |
| WSVault level 3 | 2.33 | 5.2 | 386 | 0.82 | 355 |
| WSVault level 4 | 1.94 | 11.6 | 418 | 0.79 | 377 |
| WSVault level 5 | 1.90 | 36.3 | 378 | 0.72 | 374 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o upbit.wsvault
wsvault read --summary upbit.wsvault
wsvault read upbit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("upbit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('upbit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
