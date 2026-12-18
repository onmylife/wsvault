# Kraken

Exchange name in archives and options: `kraken` · Markets: spot (v2), linear multi-collateral perps (`PF_`)

## Support matrix

| Channel | Canonical record |
|---|---|
| spot `trade` | trade |
| spot `ticker` | ticker |
| spot `book` | orderbook (snapshot / update, with checksum) |
| spot `ohlc` | candle |
| futures `trade`, `trade_snapshot` | trade |
| futures `book_snapshot` / `book` | orderbook |
| futures `ticker` | ticker + derivative + open interest |
| `heartbeat`, `status`, `event` and `method` replies | unsupported |
| futures other than `PF_` | unsupported |

Rows the parser knows but that have no canonical record count as `rows_unsupported` in `read --summary`; rows it does not recognise count as `rows_unknown`.

## Collection and envelope

- File name: `kraken_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Spot v2 `{"channel","type","data":[..]}`; futures `{"feed","product_id",..}`. `XBT` becomes `BTC`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `qty` / `side` | price / base_qty / side |
| `trade_id` (spot) / `uid` (futures) | trade_id |
| futures `type` = `fill` | is_liquidation false |

**ticker**

| Exchange field | Canonical field |
|---|---|
| spot `last`, `bid` `bid_qty`, `ask` `ask_qty`, `high`, `low`, `volume` | ticker fields; open_24h = last − change |
| futures `volumeQuote` | turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPrice` / `index` | mark_px / index_px |
| `relative_funding_rate` / `relative_funding_rate_prediction` | funding_rate / next_funding_rate |
| `next_funding_rate_time` | next_funding_ts_us |
| `openInterest` | open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `interval` / `interval_begin` / OHLC / `volume` / `trades` | interval_sec / open_ts_us / OHLC / vol_base / trade_count |

## Known limits

- Futures `funding_rate` (per contract, in USD) is not used; the relative rate is.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack kraken_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o kraken.wsvault
wsvault read --summary kraken.wsvault
wsvault read kraken.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("kraken.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('kraken.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
