# Coinbase

Exchange name in archives and options: `coinbase` · Markets: spot (Exchange feed and Advanced Trade)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| Exchange feed `match`, `last_match` | trade |
| Exchange feed `ticker` | ticker |
| Exchange feed `snapshot` / `l2update` | orderbook (snapshot / update) |
| Advanced Trade `market_trades` | trade |
| Advanced Trade `ticker`, `ticker_batch` | ticker |
| Advanced Trade `l2_data` | orderbook |
| Advanced Trade `candles` | candle (5 minutes) |
| `heartbeat(s)`, `subscriptions` | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `coinbase_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Exchange feed rows `{"type",..}`; Advanced Trade rows `{"channel","timestamp","events":[..]}`. Times are ISO 8601, kept to the microsecond.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `size` / `trade_id` / `time` | price / base_qty / trade_id / event_ts_us |
| `side` (the maker order) | side is the opposite (the taker) |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `price`, `last_size`, `best_bid` `_size`, `best_ask` `_size` | ticker fields |
| `open_24h` / `high_24h` / `low_24h` / `volume_24h` | 24h fields (turnover null) |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `changes` `[side, price, size]`, `updates[]` | levels |

**candle**

| Exchange field | Canonical field |
|---|---|
| `start` / OHLC / `volume` | open_ts_us / OHLC / vol_base |

## Known limits

- Order books carry no sequence numbers in these channels.
- Advanced Trade tickers send no open.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack coinbase_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o coinbase.wsvault
wsvault read --summary coinbase.wsvault
wsvault read coinbase.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coinbase.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coinbase.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
