# Gate

Exchange name in archives and options: `gate` · Markets: spot, USDT perp

## Support matrix

| Channel | Canonical record |
|---|---|
| `spot.trades`, `futures.trades` | trade |
| `*.book_ticker` | bbo |
| `spot.order_book`, `futures.order_book` | orderbook (snapshot) |
| `*.order_book_update` | orderbook (update; `full` = snapshot) |
| `spot.tickers` | ticker |
| `futures.tickers` | ticker + derivative + open interest |
| `*.candlesticks` | candle |
| `futures.public_liquidates` | derivative (liquidation) |
| `subscribe` replies, `*.pong` | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

## Collection and envelope

- File name: `gate_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"time","time_ms","channel","event","result"}`; only `event` `update` / `all` carry data.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| spot `amount` | base_qty |
| futures `size` (signed contracts) | side from the sign; raw_contracts; base_qty = abs(size) × contract size |
| `id` / `create_time_ms` | trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` or `b` / `a` | levels (futures × contract size) |
| `U` / `u` / `lastUpdateId` / `id` | seq_start / seq_end |

**ticker**

| Exchange field | Canonical field |
|---|---|
| spot `last`, `highest_bid`, `lowest_ask`, `high_24h`, `low_24h`, `base_volume`, `quote_volume` | ticker fields |
| futures `volume_24h_base` / `volume_24h_quote` | vol_24h_base / turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `mark_price` / `index_price` / `funding_rate` / `funding_rate_indicative` | mark_funding fields |
| `funding_interval` / `funding_next_apply` | funding_interval_sec / next_funding_ts_us |
| `total_size` | open_interest_base (× contract size) |

**candle**

| Exchange field | Canonical field |
|---|---|
| spot `a` / `v` | vol_base / turnover_quote |
| futures `v` / `a` | vol_base (× size) / turnover_quote |
| `w` | is_closed |

## Known limits

- Contract sizes used: `BTC_USDT` 0.0001, `ETH_USDT` 0.01. Futures fills below one contract arrive as size 0: their quantity is null.
- Spot tickers send no open.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack gate_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o gate.wsvault
wsvault read --summary gate.wsvault
wsvault read gate.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("gate.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('gate.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
