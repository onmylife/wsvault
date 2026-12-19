# Foxbit

`foxbit` · `spot` · btcbrl → BTC-BRL

| Channel | Record | Source fields |
|---|---|---|
| `SubscribeTrades / TradeDataUpdateEvent` | `trade` | [0] trade_id, [2] base_qty, [3] price, [6] event_ts_us, [8] side |
| `SubscribeLevel1 / Level1UpdateEvent` | `ticker` | LastTradedPx, LastTradedQty, BestBid, BestOffer, Rolling24HrVolume |
| `SubscribeLevel2 / Level2UpdateEvent` | `orderbook` | [0] seq, [2] event_ts_us, [3] action, [6] price, [8] qty_base, [9] side |

The channel is n and o contains JSON text. Only instrument 1 is mapped. Indices start at zero. Trade [8] is 0 for buy and 1 for sell. Book [9] is 0 for bid and 1 for ask. Subscription rows form snapshots. Deltas retain event order and deletions require action=2 with zero size. Session highs and lows do not populate rolling fields.

[Canonical schema](../spec/canonical.md) · Use `read --raw` to inspect skipped rows.

```sh
wsvault read --summary foxbit_spot_20261218T030000Z.jsonl
wsvault read foxbit_spot_20261218T030000Z.jsonl --limit 5
```
