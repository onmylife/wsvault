# Lighter

`lighter` · `perp` · BTC → BTC-USD

| Channel | Record | Source fields |
|---|---|---|
| `trade` | `trade` | trade_id, price, size, usd_amount, is_maker_ask, timestamp |
| `order_book` | `orderbook` | price, size, begin_nonce, nonce, last_updated_at |
| `market_stats` | `derivative` | mark_price, index_price, open_interest_usd → open_interest_quote |

Market 1 is the BTC perpetual. subscribed gives snapshots and update gives changes. A true is_maker_ask means a taker buy. Trades in liquidation_trades carry a liquidation flag. Sizes are BTC and USD amounts come from the source. Statistics emit separate mark/index and USD open-interest records. Funding units and the next settlement time remain unconfirmed and are omitted.

[Canonical schema](../spec/canonical.md) · Use `read --raw` to inspect skipped rows.

```sh
wsvault read --summary lighter_perp_20261218T030000Z.jsonl
wsvault read lighter_perp_20261218T030000Z.jsonl --limit 5
```
