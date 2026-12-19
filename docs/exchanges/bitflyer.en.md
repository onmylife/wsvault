# bitFlyer

`bitflyer` · `BTC_JPY, FX_BTC_JPY → BTC-JPY`

## Channels and source fields

- `lightning_executions_* → trade`
- `id / price / size / side / exec_date`
- `lightning_board_snapshot_* → orderbook (snapshot)`
- `lightning_board_* → orderbook (delta)`
- `lightning_ticker_* → ticker`
- `ltp / best_bid / best_ask / volume_by_product`

Read JSON-RPC `params.message`. The `FX_` product uses the `perp` bucket for leveraged markets. Executions retain array order and BUY/SELL denote the taker. Books use receive time.

Quantities are in BTC. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitflyer_spot_20261218T030000Z.jsonl
wsvault read bitflyer_spot_20261218T030000Z.jsonl --limit 5
```
