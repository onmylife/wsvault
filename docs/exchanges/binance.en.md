# Binance

Exchange name in archives and options: `binance` · Markets: spot, USDⓈ-M perp, COIN-M perp and delivery futures

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `@aggTrade`, `@trade` | trade |
| `@depthN` (partial book) | orderbook (snapshot) |
| `@depth` (diff) | orderbook (update) |
| `@bookTicker` | bbo |
| collector best-quote rows `{"c","a","as","b","bs","t",…}` (stream `top`, the A1 source of bbo) | bbo |
| `!miniTicker@arr` | ticker |
| `!markPrice@arr`, `@markPrice` | derivative (mark_funding) |
| `@forceOrder` | derivative (liquidation) |
| `@kline_*` | candle |
| events other than the above: full `24hrTicker` (`@ticker`), `avgPrice`, rolling-window tickers and any new `e` type; COIN-M `@kline` (volumes in contracts); elements of `!…@arr` arrays other than `24hrMiniTicker` / `markPriceUpdate`. None in the A1 data. (`@forceOrder` liquidations *are* normalized, as derivative) | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `binance_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Combined streams: `{"stream":..,"data":..}` inside the collector envelope.
- File prefix `binancef_` means USDⓈ-M (`market: perp`). Symbols with `_PERP` are perp, with a six-digit date `futures`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` | price / base_qty |
| `m` (buyer is maker) | side -1 when true, 1 when false |
| `a` (aggTrade) / `t` (trade) | trade_id |
| `T`, else `E` | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids`/`asks` or `b`/`a` | levels |
| `U` / `u` / `lastUpdateId` | seq_start / seq_end |
| `pu` | seq_prev |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `p` / `i` / `r` / `T` | mark_px / index_px / funding_rate / next_funding_ts_us |
| `o.S` (SELL / BUY) | liq_side 1 (a long closed) / -1 |
| `o.ap`, else `o.p` | liq_px |
| `o.z`, else `o.q` | liq_base_qty |

**ticker (miniTicker)**

| Exchange field | Canonical field |
|---|---|
| `c` / `o` / `h` / `l` | last_px / open_24h / high_24h / low_24h |
| `v` / `q` | vol_24h_base / turnover_24h_quote (COIN-M: `q` is base, turnover null) |

**candle**

| Exchange field | Canonical field |
|---|---|
| `k.t` | open_ts_us |
| `k.o` `h` `l` `c` | OHLC |
| `k.v` / `k.q` / `k.n` / `k.x` | vol_base / turnover_quote / trade_count / is_closed |

**bbo** (`@bookTicker`)

| Exchange field | Canonical field |
|---|---|
| `s` | symbol / raw_symbol |
| `b` / `B` | bid_px / bid_qty (0 → `null` side) |
| `a` / `A` | ask_px / ask_qty |
| `u` | update_id |
| `T`, else `E` | event_ts_us (spot sends neither: receive time) |

**bbo** (collector best-quote rows, stream `top`)

| Row field | Canonical field |
|---|---|
| `c` | symbol / raw_symbol (`SHELLUSDT` → `SHELL-USDT`) |
| `b` / `bs` | bid_px / bid_qty (that side `null` when its price or size is 0) |
| `a` / `as` | ask_px / ask_qty (likewise) |
| (computed) | mid_px / spread, with both sides |
| `t` (ms; `null` on spot) | event_ts_us; the receive time when `null` |
| `tas`, `tbs` | not used (kept in the raw row) |

## Known limits

- COIN-M klines (volumes in contracts) and monthly (`1M`) klines are not normalized (raw rows kept losslessly).
- Partial depth rows carry no exchange time: `event_ts_us` is the receive time.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack binance_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst -o binance.wsvault
wsvault read --summary binance.wsvault
wsvault read binance.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("binance.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('binance.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
