# Crypto.com

Exchange name in archives and options: `cryptocom` · Markets: spot, perps (`-PERP`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade` | trade |
| `ticker` | ticker (+ open interest on perps) |
| `book` | orderbook (snapshot) |
| `candlestick` | candle |
| `mark`, `index`, `funding`, `estimatedfunding` | derivative |
| heartbeats, replies without `result.channel` | not normalized (raw kept losslessly) |

## Collection and envelope

- File name: `cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"id","method":"subscribe","result":{"channel","instrument_name","data"}}`; `id` 1 is the subscription reply with recent history (`is_snapshot`), -1 a push.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` / `s` / `d` / `t` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `a`, `b` `bs`, `k` `ks`, `h`, `l`, `v`, `vv` | last_px, bid, ask, high, low, vol_24h_base, turnover_24h_quote |
| `oi` | open_interest_base |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` / `u` | levels / seq |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `v` | mark_px / index_px / funding_rate / next_funding_rate, by channel |

**candle** (`candlestick`)

| Exchange field | Canonical field |
|---|---|
| `interval` | interval / interval_sec |
| `t` | open_ts_us |
| `o` / `h` / `l` / `c` | open / high / low / close |
| `v` | vol_base |
| `ut` | event_ts_us |

## Known limits

- Tickers send no open.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o cryptocom.wsvault
wsvault read --summary cryptocom.wsvault
wsvault read cryptocom.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("cryptocom.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('cryptocom.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
