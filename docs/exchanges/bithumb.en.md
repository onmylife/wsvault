# Bithumb

Exchange name in archives and options: `bithumb` · Markets: spot (KRW and BTC quotes)

!!! info "Same protocol and schema as Upbit"
    Bithumb's public WebSocket uses the same SIMPLE format as Upbit (`ty`, `cd`, `tp`, `tv`, …) and wsvault
    reads it with the same parser. This page still states every channel, field, unit and exception for
    Bithumb on its own; where Bithumb differs from Upbit (trading-day start, book time unit, …) is under
    [Known limits](#known-limits).

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel (`ty`) / collector stream | Canonical record (`read`) |
|---|---|
| `trade` (stream `trade`) | trade |
| `ticker` (stream `ticker`) | ticker |
| `orderbook` (stream `orderbook`) | orderbook (snapshot) |
| collector best-quote rows `{"c","a","as","b","bs","t",…}` (stream `top`) | bbo |
| `ty` values other than the above | not normalized (raw kept losslessly); none in the measured data |
| `candle.*` | not collected live (no measured data, not confirmed) |

Measurement (2026-12-18, the 03:00 UTC hour, whole files): `trade` 34,292 rows → 34,292 trade,
`ticker` 9,358 → 9,358 ticker, `orderbook` 237,475 → 237,475 orderbook, `top` 790,572 → 790,572
bbo. Not normalized, unknown and bad rows: 0.

## Collection and envelope

- File names: one file per stream and hour:
  `bithumb_spot_20261218T030000Z_trade_run-1-1.jsonl.zst`, `…_ticker_…`, `…_orderbook_…`, `…_top_…`
  (see [Collector spec](../guide/collector-spec.md)). The prefix `bithumb_spot` sets exchange `bithumb`
  and market `spot`.
- Rows: the collector envelope `{"r":receive_ms,"m":{…}}`, `m` being Bithumb's message as sent
  (`us` / `local_ts_us`, when present, are used as the receive time instead).
- Message format: abbreviated SIMPLE keys, for example
  `{"ty":"trade","cd":"KRW-BTC","tp":…,"tv":…,"ab":"BID","sid":…,"ttms":…,"tms":…,"st":"REALTIME"}`.
- The `top` stream is not a Bithumb message but the collector's best-quote row:
  `{"c":"KRW-PUNDIX","b":85.74,"bs":5832.5169,"a":86,"as":161.1286,"t":1797562799955318,"tas":…,"tbs":…}`.
- Symbols: `cd` (or `c`) arrives as `QUOTE-BASE` and becomes `BASE-QUOTE`: `KRW-BTC` → `BTC-KRW`,
  `BTC-ETH` → `ETH-BTC`. `raw_symbol` keeps it as sent.

## Field mapping

Every number is a decimal string with Bithumb's own digits. Prices are in the quote currency (KRW on
KRW markets, BTC on BTC markets), quantities in the base currency.

**trade**

| Exchange field | Canonical field | Unit / rule |
|---|---|---|
| `cd` | symbol / raw_symbol | `KRW-BTC` → `BTC-KRW` |
| `tp` | price | quote currency |
| `tv` | base_qty | base currency |
| (computed) | quote_qty | `tp × tv`, exact fixed point |
| `ab` (`BID` / `ASK`) | side `1` / `-1` | taker side (`BID` = buying taker) |
| `sid` | trade_id | `{event_ts_us}_0` when missing |
| `ttms` (ms), else `tms` | event_ts_us | converted to µs |
| `st` = `SNAPSHOT` | is_snapshot | every measured trade is `REALTIME` |
| — | is_liquidation, raw_contracts | `null` (spot) |
| `pcp`, `c`, `cp`, `td`, `ttm` | (not used) | previous close and change, kept in the raw row only |

**ticker**

| Exchange field | Canonical field | Unit / rule |
|---|---|---|
| `tp` / `tv` | last_px / last_qty | a price of 0 becomes `null` |
| `op` / `hp` / `lp` | open_24h / high_24h / low_24h | Bithumb's trading day (from 00:00 KST = 15:00 UTC); 0 → `null` |
| `atv24h` | vol_24h_base | rolling 24 hours, base currency |
| `atp24h` | turnover_24h_quote | rolling 24 hours, quote currency |
| `tms` (ms), else `ttms` | event_ts_us | |
| — | bid_px, bid_qty, ask_px, ask_qty | `null`: the ticker carries no best quotes |
| — | window_type | `rolling_24h` |
| `atv`, `atp`, `pcp`, `c`, `cp`, `scp`, `cr`, `scr`, `aav`, `abv`, `h52wp`, `h52wdt`, `l52wp`, `l52wdt`, `ms`, `its`, `dd`, `mw`, `tdt`, `ttm`, `ttms`, `ab` | (not used) | kept in the raw row only |

**orderbook**

| Exchange field | Canonical field | Unit / rule |
|---|---|---|
| `obu[].bp` / `obu[].bs` | bids `[price, qty]` | price descending |
| `obu[].ap` / `obu[].as` | asks `[price, qty]` | price ascending |
| number of `obu` units | depth_limit | 15 in the measured data |
| `tms` (**µs**) | event_ts_us | Bithumb sends book times in µs (trades and tickers in ms) |
| — | is_snapshot | always `true` (every message is a full snapshot) |
| — | seq_start, seq_end, seq_prev, checksum | `null`: not sent |
| levels with price or quantity 0 | (dropped) | padding, e.g. a first level with `as: 0.0000` |
| `tas`, `tbs`, `lv`, `st` | (not used) | totals and grouping level, kept in the raw row only |

**bbo** (collector best-quote rows, stream `top`)

| Row field | Canonical field | Unit / rule |
|---|---|---|
| `c` | symbol / raw_symbol | `KRW-PUNDIX` → `PUNDIX-KRW` |
| `b` / `bs` | bid_px / bid_qty | that side is `null` when its price or size is 0 |
| `a` / `as` | ask_px / ask_qty | likewise |
| (computed) | mid_px / spread | only with both sides |
| `t` (µs) | event_ts_us | |
| — | update_id | `null` |
| `tas`, `tbs` | (not used) | kept in the raw row only |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · orderbook**

```json
{"r":1797300000138,"m":{"ty":"orderbook","cd":"KRW-GRAM","tas":9865.7758,"tbs":14387.9561,"obu":[{"ap":976,"bp":973,"as":229.2849,"bs":2804.2821},{"ap":978,"bp":972,"as":147.4447,"bs":5565.8598},"… 13 more"],"lv":1,"tms":1797300000093409,"st":"REALTIME"}}
```

```json
{"record_type":"orderbook","exchange":"bithumb","market_type":"spot","symbol":"GRAM-KRW","raw_symbol":"KRW-GRAM","recv_ts_ns":1797300000138000000,"event_ts_us":1797300000093409,"recv_seq":8,"sub_idx":0,"is_snapshot":true,"depth_limit":15,"bids":[["973","2804.2821"],["972","5565.8598"],"… 13 more"],"asks":[["976","229.2849"],["978","147.4447"],"… 13 more"]}
```

**spot · trade**

```json
{"r":1798530221256,"us":1798530221256439,"v":"bithumb","c":"trade+orderbook3","m":{"ty":"trade","cd":"KRW-CC","tp":116,"tv":636,"ab":"ASK","pcp":116,"c":"EVEN","cp":0,"td":"2026-12-29","ttm":"16:43:41","ttms":1798530221193,"sid":1798530221193602,"tms":1798530221237,"st":"REALTIME"}}
```

```json
{"record_type":"trade","exchange":"bithumb","market_type":"spot","symbol":"CC-KRW","raw_symbol":"KRW-CC","recv_ts_ns":1798530221256439000,"event_ts_us":1798530221193000,"recv_seq":0,"sub_idx":0,"trade_id":"1798530221193602","price":"116","base_qty":"636","quote_qty":"73776","side":-1,"is_snapshot":false}
```

**spot · ticker**

```json
{"r":1798530233405,"us":1798530233405222,"v":"bithumb","c":"ticker1","m":{"ty":"ticker","cd":"KRW-MTL","op":235,"hp":240,"lp":231,"tp":234,"pcp":234,"c":"EVEN","cp":0,"scp":0,"cr":0E-8,"scr":0E-8,"tv":22,"atv":17815.44438267,"atv24h":185161.85731608,"atp":4173356.60508377,"atp24h":42245034.13755464,"tdt":"20261229","ttm":"164353","ttms":1798530233344,"ab":"BID","aav":12750.87763766,"abv":5064.56674501,"h52wp":677,"h52wdt":"2026-01-13","l52wp":199,"l52wdt":"2026-12-28","ms":"ACTIVE","its":false,"dd":"","mw":"NONE","tms":1798530233386,"st":"REALTIME"}}
```

```json
{"record_type":"ticker","exchange":"bithumb","market_type":"spot","symbol":"MTL-KRW","raw_symbol":"KRW-MTL","recv_ts_ns":1798530233405222000,"event_ts_us":1798530233386000,"recv_seq":1,"sub_idx":0,"last_px":"234","last_qty":"22","open_24h":"235","high_24h":"240","low_24h":"231","vol_24h_base":"185161.85731608","turnover_24h_quote":"42245034.13755464","window_type":"rolling_24h"}
```
<!-- /samples -->

## Known limits {#known-limits}

- **Ticker open / high / low follow Bithumb's trading day**, which starts at 00:00 KST (15:00 UTC;
  Upbit's at 00:00 UTC). Its first tick of the day sends `op` = `lp` = 0; prices of 0 are written as
  `null`. The volumes (`atv24h`, `atp24h`) are rolling 24 hours, so `window_type` is `rolling_24h`.
- **Time units differ by channel:** book `tms` is µs, trade and ticker `tms` / `ttms` ms. Both are told
  apart by size and written as µs.
- **Books are full snapshots** without sequence numbers or checksums: continuity cannot be checked.
- **Tickers carry no best quotes;** use the bbo records of the `top` stream.
- Rows that are not normalized are still in the archive, byte for byte (`read --raw`).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws-api.bithumb.com/websocket/v1`. The built-in collector asks for `trade` and `orderbook` on one connection and `ticker` on others.
- From 2026-12-29 17:00 KST one connection may hold at most 250 `codes`, counted over `ticker`, `trade` and `orderbook` together. The collector plans for 200 and never goes above 220, so a connection for trades and books holds about 100 markets.
- More than 10 connection requests a second bring a 429 and block the IP for 10 minutes. After a refusal the collector stays away for 600 s.
- Some books have a best level with a price and the quantity `0.0000` (202 of 5,412). Such levels are left out of the record.
- The trading day of the ticker follows KST. See [Known limits](#known-limits).

## History

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month. One answer gives 200. There is no yearly candle.
- The `to` time of a request is read as KST. A UTC time is off by nine hours.
- Daily candles begin at 15:00 UTC (00:00 KST). Daily candles back to 2019 were received; anything earlier is not confirmed.
- The documented limit for public requests is 150 a second.
- A delisted market answers 404. The list held 504 markets (2026-12-26).
- Daily volumes do not add up exactly to the weekly or monthly volume.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 27% | 9.8% | 100% | 9.5% | 2.3% | 2.0% | 1.9% | 14× smaller |
| order book | 91.5 MB | 26% | 8.9% | 100% | 8.7% | 1.9% | 1.6% | 1.6% | 16× smaller |
| trades | 5.99 MB | 22% | 13% | 100% | 12% | 4.7% | 4.1% | 4.1% | 5.3× smaller |
| ticker | 2.50 MB | 41% | 20% | 100% | 19% | 11% | 10% | 10% | 4.1× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 27.0 | 0.15 | 123 | 0.05 | 288 |
| Parquet zstd | 9.78 | 0.19 | 123 | 0.07 | 285 |
| WSVault level 1 | 100 | 0.74 | 213 | 0.49 | 201 |
| WSVault level 2 | 9.48 | 2.2 | 206 | 0.51 | 223 |
| WSVault level 3 | 2.33 | 5.2 | 401 | 0.91 | 378 |
| WSVault level 4 | 1.97 | 17.0 | 409 | 1.4 | 380 |
| WSVault level 5 | 1.93 | 40.7 | 415 | 1.00 | 386 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
# compress (100% lossless) and verify
wsvault pack bithumb_spot_20261218T030000Z_trade_run-1-1.jsonl.zst -o bithumb_trade.wsvault
wsvault verify bithumb_trade.wsvault

# rows and records per type
wsvault read --summary bithumb_trade.wsvault

# canonical records: five trades; one symbol (canonical or Bithumb spelling)
wsvault read bithumb_trade.wsvault -t trade --limit 5
wsvault read bithumb_trade.wsvault -s KRW-BTC --limit 5

# original rows, the original row of a record, the original file
wsvault read --raw bithumb_trade.wsvault --limit 3
wsvault read bithumb_trade.wsvault --source-row 0
wsvault unpack bithumb_trade.wsvault -o restored.jsonl
```

```python
import wsvault
for rec in wsvault.read("bithumb_trade.wsvault", types="trade", symbols="BTC-KRW", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["quote_qty"], rec["side"])

for rec in wsvault.read("bithumb_top.wsvault", types="bbo", limit=3):
    print(rec["symbol"], rec["bid_px"], rec["ask_px"], rec["spread"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bithumb_trade.wsvault', { types: 'trade', symbols: 'BTC-KRW', limit: 5 }))
  console.log(rec.symbol, rec.price, rec.base_qty, rec.side);
for await (const rec of w.read('bithumb_orderbook.wsvault', { types: 'orderbook', limit: 1 }))
  console.log(rec.symbol, rec.depth_limit, rec.bids[0], rec.asks[0]);
```
