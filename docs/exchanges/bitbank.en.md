# bitbank

`bitbank` · `btc_jpy → BTC-JPY`

## Channels and source fields

- `transactions_* → trade`
- `transaction_id / price / amount / side / executed_at`
- `depth_whole_* → orderbook (snapshot, sequenceId)`
- `depth_diff_* → orderbook (delta, b / a / s / t)`
- `ticker_* → ticker`
- `last / buy / sell / open / high / low / vol`

Read room_name and message.data from Socket.IO `42`. Buy and sell describe the taker. Zero size deletes a level in a delta.

Quantities are in BTC. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitbank_spot_20261218T030000Z.jsonl
wsvault read bitbank_spot_20261218T030000Z.jsonl --limit 5
```
