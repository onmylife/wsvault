# Bitkub

`bitkub` · `THB_BTC → BTC-THB`

## Channels and source fields

- `market.trade.* → trade`
- `txn / rat / amt / ts`
- `market.ticker.* → ticker`
- `last / highestBid / lowestAsk / baseVolume / quoteVolume`

bid and sid identify orders, so side is unknown (0). Tickers use receive time. Skip repeated tradeschanged history, capped lists with duplicate prices and single-sided bidschanged and askschanged.

Quantities are in BTC. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitkub_spot_20261218T030000Z.jsonl
wsvault read bitkub_spot_20261218T030000Z.jsonl --limit 5
```
