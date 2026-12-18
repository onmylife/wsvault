# Kraken

Exchange name in archives and options: `kraken` · Markets: spot (v2), linear multi-collateral perps (`PF_`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| spot `trade` | trade |
| spot `ticker` | ticker |
| spot `book` | orderbook (snapshot / update, with checksum) |
| spot `ohlc` | candle |
| futures `trade`, `trade_snapshot` | trade |
| futures `book_snapshot` / `book` | orderbook |
| futures `ticker` | ticker + derivative + open interest |
| `heartbeat`, `status`, `event` and `method` replies | not normalized (raw kept losslessly) |
| futures other than `PF_` | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 40,000 rows, 86 not normalized: `heartbeat`.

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

**orderbook**

| Exchange field | Canonical field |
|---|---|
| spot v2 `book`: `type` `snapshot` / `update` | is_snapshot; depth_limit = levels of a snapshot |
| spot v2 `bids` / `asks` `{price, qty}`, `checksum`, `timestamp` | levels, checksum, event_ts_us |
| futures `book_snapshot` `bids` / `asks` `{price, qty}`, `seq`, `timestamp` | snapshot, seq_start = seq_end, event_ts_us |
| futures `book` `side`, `price`, `qty`, `seq` | update of one level on that side |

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
