# GMO Coin

`gmocoin` · `BTC, BTC_JPY → BTC-JPY`

## Channels and source fields

- `trades → trade`
- `price / size / side / timestamp`
- `orderbooks → orderbook (snapshot)`
- `ticker → ticker`
- `last / bid / ask / high / low / volume`

BTC is spot. BTC_JPY uses the leveraged market bucket `perp`. For consecutive trades per product with identical timestamp, price and size and opposite sides, keep the first leg once. A missing leg at a file boundary cannot be identified.

Quantities are in BTC. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary gmocoin_spot_20261218T030000Z.jsonl
wsvault read gmocoin_spot_20261218T030000Z.jsonl --limit 5
```
