# Bybit

Exchange name in archives and options: `bybit` · Markets: spot, linear perp (USDT), inverse perp (USD)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `publicTrade` | trade |
| `orderbook.1` | bbo |
| `orderbook.N` (N > 1) | orderbook (snapshot / update) |
| `tickers` | ticker (+ derivative on perps) |
| `kline.*` | candle |
| `allLiquidation` | derivative (liquidation) |
| `op` / `success` replies | not normalized (raw kept losslessly) |
| inverse books and liquidations | not normalized (raw kept losslessly) · sizes in USD |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 80,000 rows, 15,497 not normalized: inverse `orderbook.50` (sizes in USD) 15,432, `op: ping` replies 65.

## Collection and envelope

- File name: `bybit_deriv_20261216T230000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"topic","type","ts","data"}`. The collector envelope field `c` names the category of the row (`spot`, `linear`, `inverse`); one file may hold all three. Without it the file name gives the market.
- Linear tickers send a snapshot and then deltas of changed fields: the reader keeps the merged state per symbol, so reading must start at the snapshot of the connection.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `v` | price / base_qty (inverse: `v` is quote_qty and raw_contracts) |
| `S` | side |
| `i` / `T` | trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `b` / `a` | levels |
| `u` | seq_start / seq_end |
| `cts`, else `ts` | event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `lastPrice`, `bid1Price` `bid1Size`, `ask1Price` `ask1Size` | last, bid, ask |
| `prevPrice24h` / `highPrice24h` / `lowPrice24h` | 24h fields |
| `volume24h` / `turnover24h` | vol_24h_base / turnover_24h_quote (inverse: swapped) |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPrice` / `indexPrice` / `fundingRate` | mark_px / index_px / funding_rate |
| `nextFundingTime` / `fundingIntervalHour` | next_funding_ts_us / funding_interval_sec |
| `openInterest` / `openInterestValue` | open_interest_base / _quote (inverse: swapped) |
| `allLiquidation` `S`, `p`, `v` | liq_side, liq_px, liq_base_qty |

**candle**

| Exchange field | Canonical field |
|---|---|
| `start` / OHLC / `volume` / `turnover` / `confirm` | open_ts_us / OHLC / vol_base / turnover_quote / is_closed |

**bbo** (`orderbook.1`)

| Exchange field | Canonical field |
|---|---|
| `data.s` | symbol |
| `b[0]` / `a[0]` `[price, size]` | bid / ask; inverse: size in USD → qty `null` |
| `u` | update_id |
| `cts`, else `ts` | event_ts_us |

## Known limits

- Inverse contracts count in USD; inverse books are not normalized (raw rows kept losslessly).
- Monthly klines have no fixed interval: `interval_sec` null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack bybit_deriv_20261216T230000Z_raw_run-1-1.jsonl.zst -o bybit.wsvault
wsvault read --summary bybit.wsvault
wsvault read bybit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bybit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bybit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
