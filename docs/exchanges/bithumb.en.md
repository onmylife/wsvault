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
| `ty` values other than the above | not normalized (raw kept losslessly); none in the A1 data |
| `candle.*` | not collected (no A1 data, not verified) |

A1 measurement (2026-12-18, the 03:00 UTC hour, whole files): `trade` 34,292 rows → 34,292 trade,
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
| `st` = `SNAPSHOT` | is_snapshot | every A1 trade is `REALTIME` |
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
| number of `obu` units | depth_limit | 15 in the A1 data |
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
