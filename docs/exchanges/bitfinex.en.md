# Bitfinex

Exchange name in archives and options: `bitfinex` · Markets: spot, perps (`F0`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades` (`te`, snapshots) | trade |
| `trades` `tu` | not normalized (raw kept losslessly) · the same trade again |
| `ticker` | ticker |
| `book` | orderbook (snapshot / update) |
| `candles` | candle |
| `status` `deriv:*` | derivative (mark price, open interest) |
| `status` `liq:global` | derivative (liquidation) |
| `hb`, `cs`, `event` rows | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 80,000 rows, 1,233 not normalized: trade updates `tu` 713, heartbeats `hb` 453, `pong` 50, `subscribed` 17.

## Collection and envelope

- File name: `bitfinex_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Data rows are `[chanId, payload]`; the channel is known only from the `{"event":"subscribed","chanId",..}` row. **The collector must write the subscription replies again at the start of every file**, or the rows of that file are `unknown`.
- `tBTCUSD` becomes `BTC-USD`; `UST` (Tether) becomes `USDT`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `[ID, MTS, AMOUNT, PRICE]` | trade_id, event_ts_us, base_qty = abs(AMOUNT), side = sign, price |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `[BID, BID_SIZE, ASK, ASK_SIZE, CHANGE, _, LAST, VOLUME, HIGH, LOW]` | ticker fields; open_24h = LAST − CHANGE |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `[PRICE, COUNT, AMOUNT]` | a level; AMOUNT > 0 bid, < 0 ask; COUNT 0 deletes |

**derivative**

| Exchange field | Canonical field |
|---|---|
| status `[14]` / `[7]` / `[17]` | mark_px / next_funding_ts_us / open_interest_base |
| liquidation `[5]` / `[11]` | liq_side and liq_base_qty / liq_px |

**candle** (`candles`, key `trade:1m:tBTCUSD`)

| Exchange field | Canonical field |
|---|---|
| key `trade:INTERVAL:SYMBOL` | interval / interval_sec, symbol |
| `[MTS, OPEN, CLOSE, HIGH, LOW, VOLUME]` | open_ts_us, open, close, high, low, vol_base |
| — | turnover_quote, trade_count, is_closed `null`; a snapshot array gives one record per candle |

## Known limits

- The funding fields of `status` (accrued or current) are not mapped: the data does not settle them.
- Tickers carry no exchange time: `event_ts_us` is the receive time.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack bitfinex_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitfinex.wsvault
wsvault read --summary bitfinex.wsvault
wsvault read bitfinex.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitfinex.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitfinex.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
