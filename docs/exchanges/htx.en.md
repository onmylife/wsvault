# HTX

Exchange name in archives and options: `htx` · Markets: spot, USDT linear swaps

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `market.*.trade.detail` | trade |
| `market.*.bbo` | bbo |
| `market.*.depth.*`, `market.*.mbp.refresh.N` | orderbook (snapshot) |
| `market.*.ticker` (spot), `market.*.detail` | ticker |
| `market.*.kline.*` | candle |
| `market.*.mark_price.*`, `market.*.index.*` | derivative (the close is the current value) |
| notify `funding_rate`, `liquidation_orders` | derivative |
| `ping`, `subbed`, `op` replies | not normalized (raw kept losslessly) |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 51,786 rows, 8 not normalized: subscription replies (`id`).

## Collection and envelope

- File name: `htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- The collector stores the gunzipped JSON. `{"ch","ts","tick"}`; swap notifications `{"op":"notify","topic","data"}`. A symbol with a hyphen (`BTC-USDT`) is a swap.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| spot `amount` / `tradeId` | base_qty / trade_id |
| swap `quantity` / `amount` / `id` | base_qty / raw_contracts / trade_id |
| `direction` | side |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `lastPrice` or `close`, `bid`, `ask`, `open`, `high`, `low` | ticker fields |
| `amount` / `vol` (swap: `trade_turnover`) | vol_24h_base / turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `funding_rate` / `estimated_rate` / `settlement_time` | funding_rate / next_funding_rate / next_funding_ts_us |
| `direction`, `price`, `amount` | liq_side (sell closes a long), liq_px, liq_base_qty |

**candle**

| Exchange field | Canonical field |
|---|---|
| `id` / OHLC / `amount` / `vol` / `count` | open_ts_us / OHLC / vol_base / turnover_quote / trade_count |

**bbo** (`market.SYM.bbo`)

| Exchange field | Canonical field |
|---|---|
| spot `bid` / `bidSize`, `ask` / `askSize` | bid / ask |
| perp `bid` / `ask` `[price, contracts]` | bid / ask; contracts × the confirmed size |
| spot `seqId`, perp `version` | update_id |
| `quoteTime`, else `ts` | event_ts_us |

**orderbook** (`depth.*`, `mbp.refresh.N`)

| Exchange field | Canonical field |
|---|---|
| `tick.bids` / `tick.asks` `[price, qty]` | snapshot levels (perp: contracts × the confirmed size) |
| `mbp.refresh.N` | depth_limit N |
| `seqNum`, else `version` | seq_start = seq_end |
| `tick.ts`, else `ts` | event_ts_us |

## Known limits

- Contract sizes used: `BTC-USDT` 0.001, `ETH-USDT` 0.01; other swaps give no record on channels that need the size (the rows count as `rows_bad`; raw rows kept losslessly).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o htx.wsvault
wsvault read --summary htx.wsvault
wsvault read htx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("htx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('htx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
