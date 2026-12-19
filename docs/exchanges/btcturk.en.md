# BtcTurk

`btcturk` · `spot` · BTCTRY → BTC-TRY · BTCUSDT → BTC-USDT

| Channel | Record | Source fields |
|---|---|---|
| `421 / 422` | `trade` | I → trade_id, P → price, A → base_qty, D → event_ts_us, S → side |
| `402` | `ticker` | LA, B/BA, A/AA, O/H/L, V |
| `431` | `orderbook` | BO/AO → bids/asks, P/A → price/qty_base |

The numeric code must match the object type. 421 carries historical trades and 422 live trades. S=0 means buy and 1 means sell. 431 is a price-level snapshot in BTC. Ticker D describes a price change. Tickers and books use receive time. Codes 100 and 991 are controls.

[Canonical schema](../spec/canonical.md) · Use `read --raw` to inspect skipped rows.

```sh
wsvault read --summary btcturk_spot_20261218T030000Z.jsonl
wsvault read btcturk_spot_20261218T030000Z.jsonl --limit 5
```
