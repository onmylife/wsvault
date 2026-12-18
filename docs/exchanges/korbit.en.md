# Korbit

Exchange name in archives and options: `korbit` · Markets: spot (KRW)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade` | trade |
| `ticker` | ticker |
| `orderbook` | orderbook (snapshot) |
| collector best-quote rows | bbo |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `korbit_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Payload `{"type":..,"symbol":"btc_krw","data":..}`; `btc_krw` becomes `BTC-KRW`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `qty` | price / base_qty |
| `isBuyerTaker` | side 1 / -1 |
| `tradeId` | trade_id |
| `snapshot` | is_snapshot |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `close` / `open` / `high` / `low` | last_px / open_24h / high_24h / low_24h |
| `bestBidPrice` / `bestAskPrice` | bid_px / ask_px |
| `volume` / `quoteVolume` | vol_24h_base / turnover_24h_quote |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids[]` / `asks[]` `price`, `qty` | levels |

**bbo** (collector best-quote rows)

| Exchange field | Canonical field |
|---|---|
| `c` | symbol / raw_symbol |
| `b` / `bs` | bid_px / bid_qty (that side `null` when its price or size is 0) |
| `a` / `as` | ask_px / ask_qty (likewise) |
| (computed) | mid_px / spread, with both sides |
| `t` | event_ts_us |
| — | update_id `null` |

## Known limits

- No sequence numbers in order books.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack korbit_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst -o korbit.wsvault
wsvault read --summary korbit.wsvault
wsvault read korbit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("korbit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('korbit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
