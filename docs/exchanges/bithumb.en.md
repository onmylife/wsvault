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
- **Missing trades are filled in.** Every ten minutes, and whenever a trade socket is opened, the collector compares the list of `GET /v1/trades/ticks` with the trades the socket brought. Trades only the list has are written as rows of the socket's shape.
    - Filled rows carry no mark. Their fields stand in the order of the socket's rows, under the channel name of the market's socket, and their receive time is that of the REST answer. `pcp`, `c`, `cp`, `tms` and `st` are left out. `td` and `ttm` are the list's `timestamp` in Korean time. The list's previous close differs from the socket's (116 on the socket and 136 in the list for one trade of `KRW-CC`).
    - The list reaches back 7 days, so trades of the time a collector was off are filled too. Older stretches are noted in the log and in `lists/bithumb.holes.jsonl`.
    - Markets without trades are asked less and less often, but at least once an hour. At most 2 requests a second are sent.
    - After a power cut a filled trade can stand twice. The same trade has the same `trade_id`.
- The list's `daysAgo` counts from today in Korean time. One answer runs on over midnight into the day before (seen on 2027-01-01).
- The terms of use have not been read yet.
- Some books have a best level with a price and the quantity `0.0000` (202 of 5,412). Such levels are left out of the record.
- The trading day of the ticker follows KST. See [Known limits](#known-limits).

## History

Candles and past files that can be downloaded have a page of their own: [Bithumb charts and history](../history/bithumb.md).

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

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
