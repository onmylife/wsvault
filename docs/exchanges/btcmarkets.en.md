# BTC Markets

`btcmarkets` · `BTC-AUD → BTC-AUD`

## Channels and source fields

- `trade → trade`
- `tradeId / price / volume / side / timestamp`
- `orderbookUpdate → orderbook`
- `snapshot / snapshotId / checksum`
- `tick → ticker`
- `lastPrice / bestBid / bestAsk / high24h / low24h / volume24h / volumeQte24h`

Bid means buy and Ask means sell. Only snapshot=true starts a snapshot. Other updates report price-level changes. Skip heartbeat.

Quantities are in BTC. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary btcmarkets_spot_20261218T030000Z.jsonl
wsvault read btcmarkets_spot_20261218T030000Z.jsonl --limit 5
```
