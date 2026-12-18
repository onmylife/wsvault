# Coinone

Exchange name in archives and options: `coinone` · Markets: spot (KRW)

## Support matrix

| Channel | Canonical record |
|---|---|
| `TRADE` | trade |
| `TICKER` | ticker |
| `ORDERBOOK` | orderbook (snapshot) |
| collector best-quote rows | bbo |
| subscription replies, pongs | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

## Collection and envelope

- File name: `coinone_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Payload `{"channel":..,"data":{..}}` in the collector envelope; the symbol is `target_currency`-`quote_currency`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `qty` | price / base_qty |
| `is_seller_maker` | side 1 when true, -1 when false |
| `id` | trade_id |
| `timestamp` | event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `last` / `first` / `high` / `low` | last_px / open_24h / high_24h / low_24h |
| `bid_best_price` `_qty`, `ask_best_price` `_qty` | bid / ask |
| `target_volume` / `quote_volume` | vol_24h_base / turnover_24h_quote |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids[]` / `asks[]` `price`, `qty` | levels |
| `id` | seq_start / seq_end |

## Known limits

- The collector's best-quote rows carry the target currency only (`BTC`): the quote is taken as KRW.
- Order books carry no sequence numbers beyond the message `id`.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack coinone_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o coinone.wsvault
wsvault read --summary coinone.wsvault
wsvault read coinone.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coinone.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coinone.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
