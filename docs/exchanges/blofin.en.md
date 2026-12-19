# BloFin

`blofin` · `perp` · BTC-USDT

| Channel | Record | Source fields |
|---|---|---|
| `trades` | `trade` | tradeId, price, size → raw_contracts, side, ts |
| `books5` | `orderbook` | bids/asks, depth_limit=5 |
| `tickers` | `ticker` | last, lastSize, bidPrice/bidSize, askPrice/askSize, volCurrency24h |
| `funding-rate` | `derivative` | fundingRate, fundingTime → next_funding_ts_us |
| `candle1m` | `candle` | [0] open_ts_us, [1–4] OHLC, [6] vol_base, [7] turnover_quote, [8] is_closed |

Only the BTC-USDT perpetual is mapped. Candle contract and base volumes establish 0.001 BTC per contract. Trades, books and ticker sizes use this multiplier. Trades retain the original contract count. Other instruments require separate evidence. Subscription acknowledgments and pong are skipped.

[Canonical schema](../spec/canonical.md) · Use `read --raw` to inspect skipped rows.

```sh
wsvault read --summary blofin_perp_20261218T030000Z.jsonl
wsvault read blofin_perp_20261218T030000Z.jsonl --limit 5
```
