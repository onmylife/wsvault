# dYdX v4

Exchange name in archives and options: `dydx` · Markets: perp

## Support matrix

| Channel | Canonical record |
|---|---|
| `v4_trades` | trade |
| `v4_orderbook` | orderbook (snapshot / update) |
| `v4_candles` | candle |
| `v4_markets` | derivative (oracle price as index, next funding, open interest) |
| `connected`, other types | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

## Collection and envelope

- File name: `dydx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Indexer rows `{"type":"subscribed"|"channel_data","channel","id","contents"}`; `subscribed` rows are snapshots.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `size` / `side` / `id` / `createdAt` | price / base_qty / side / trade_id / event_ts_us |
| `type` (`LIQUIDATED`) | is_liquidation |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `oraclePrice` / `nextFundingRate` / `openInterest` | index_px / next_funding_rate / open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `startedAt` / `resolution` / OHLC / `baseTokenVolume` / `usdVolume` / `trades` | candle fields |

## Known limits

- Order book rows carry no exchange time or sequence.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack dydx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o dydx.wsvault
wsvault read --summary dydx.wsvault
wsvault read dydx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("dydx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('dydx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
