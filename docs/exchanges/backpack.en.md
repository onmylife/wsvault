# Backpack

Exchange name in archives and options: `backpack` · Markets: spot (`BTC_USDC`), perps (`BTC_USDC_PERP`, settled in USDC). One connection carries both; the market comes from `_PERP` in the symbol.

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade.<symbol>` | trade |
| `bookTicker.<symbol>` | bbo |
| `depth.200ms.<symbol>` | orderbook (updates) |
| `markPrice.<symbol>` | derivative (`mark_funding`) |
| `openInterest.<symbol>` | derivative (`open_interest`) |
| `kline.1m.<symbol>` | candle |

A1 sample (2026-12-18, 10:00 UTC hour): perp file 142,959 rows, spot file 70,978 rows, 0 rows not normalized.

## Collection and envelope

- File name: `backpack_perp_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"stream":"<channel>.<symbol>","data":{"e",..}}`. Times are in µs.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` / `t` | price / base_qty / trade_id |
| `m` (the buyer is the maker): true → sell, false → buy | side |
| `T` | event_ts_us |

**bbo**

| Exchange field | Canonical field |
|---|---|
| `b`, `B`, `a`, `A` / `u` | bid_px, bid_qty, ask_px, ask_qty / update_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `U` / `u` | seq_start / seq_end |
| `b` / `a` (quantity 0 deletes the price) | levels |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPrice`: `p` / `i` / `f` / `n` | mark_px / index_px / funding_rate / next_funding_ts_us |
| `openInterest`: `o` | open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `1m` in the stream | interval |
| `t` (ISO, UTC) | open_ts_us |
| `o`, `h`, `l`, `c` / `v` / `n` / `X` | open, high, low, close / vol_base / trade_count / is_closed |

## Known limits

- That `m` sets the side was checked against the best quote just before each trade (spot and perps, two hours: 9 of 2,265 on the other side). A closed 1-minute candle's `v` and `n` equal the minute's trades summed and counted (715 of 717 minutes).
- Open interest `o` is in the base currency (about 197 for the BTC perp: not a USD amount).
- The funding interval and candle turnover are not in the rows: `null`. A minute without trades gives a candle with `null` prices and `trade_count` 0.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack backpack_perp_20261218T100000Z_raw_run-1-1.jsonl.zst -o backpack.wsvault
wsvault read --summary backpack.wsvault
wsvault read backpack.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("backpack.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('backpack.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
