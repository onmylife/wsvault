# BitoPro

`bitopro` · `BTC_TWD → BTC-TWD, BTC_USDT → BTC-USDT`

## Channels and source fields

- `ORDER_BOOK → orderbook (snapshot)`
- `pair / limit / timestamp / bids / asks`
- `price / amount → price / qty_base`

Observed 20 TWD levels and five USDT levels per side. Use individual amount values because cumulative total can differ by rounding. No trades or tickers appeared in the sample.

Quantities are in BTC. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitopro_spot_20261218T030000Z.jsonl
wsvault read bitopro_spot_20261218T030000Z.jsonl --limit 5
```
