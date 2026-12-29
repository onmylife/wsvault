# BloFin

`blofin` · `perp` · trades and funding of every contract, the rest BTC-USDT only

| Channel | Record | Source fields |
|---|---|---|
| `trades` | `trade` | tradeId, price, size → raw_contracts, side, ts |
| `books5` | `orderbook` | bids/asks, depth_limit=5 |
| `tickers` | `ticker` | last, lastSize, bidPrice/bidSize, askPrice/askSize, volCurrency24h |
| `funding-rate` | `derivative` | fundingRate, fundingTime → next_funding_ts_us |
| `candle1m` | `candle` | [0] open_ts_us, [1–4] OHLC, [6] vol_base, [7] turnover_quote, [8] is_closed |

`trades` and `funding-rate` are read for every contract; `books5`, `tickers` and `candle1m` for BTC-USDT only. One BTC-USDT contract is 0.001 BTC, checked by comparing contract and BTC volumes of candles. Trades, books and ticker sizes are multiplied by it. For other contracts the size of one contract is not confirmed, so `base_qty` of a trade is `null` and the number of contracts is in `raw_contracts`. Subscription acknowledgments and pong are skipped.

[Canonical schema](../spec/canonical.md) · Use `read --raw` to inspect skipped rows.

```sh
wsvault read --summary blofin_perp_20261218T030000Z.jsonl
wsvault read blofin_perp_20261218T030000Z.jsonl --limit 5
```

## Collecting notes

- The address is `wss://openapi.blofin.com/ws/public`. Send the text `ping` every 20 seconds; `pong` comes back.
- The built-in collector takes `trades` of every contract open for trading (515 on 5 connections, 2026-12-29). It asks `books5`, `tickers`, `funding-rate` and `candle1m` for BTC-USDT only.
- We found no documented limit on connections or subscriptions. The collector puts 130 symbols on a connection and 50 in a request. These values are our own choice.
- From some countries the connection is answered with HTTP 451 (not available in this region). Trying again does not help.
- `books5` is all five levels every time, not changes.
- `fundingTime` is the next settlement, not the last one.
- 1-minute candles matched the trades of their minute in 98.5% of cases (2026-12-24).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 17% | 9.2% | 100% | 8.2% | 4.0% | 3.4% | 3.4% | 5.0× smaller |
| order book | 31.8 MB | 12% | 5.7% | 100% | 5.5% | 2.2% | 1.8% | 1.8% | 6.6× smaller |
| trades | 26.6 MB | 21% | 12% | 100% | 10% | 5.2% | 4.7% | 4.7% | 4.5× smaller |
| ticker | 6.81 MB | 11% | 5.4% | 100% | 5.1% | 2.1% | 1.7% | 1.7% | 6.5× smaller |
| candles | 1.87 MB | 13% | 6.8% | 100% | 5.9% | 3.8% | 2.5% | 2.5% | 5.1× smaller |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 11.2 | 0.17 | 124 | 0.07 | 354 |
| Parquet zstd | 6.15 | 0.24 | 123 | 0.10 | 349 |
| WSVault level 1 | 67.1 | 0.94 | 271 | 0.67 | 204 |
| WSVault level 2 | 5.51 | 2.3 | 198 | 0.77 | 224 |
| WSVault level 3 | 2.68 | 9.0 | 362 | 0.89 | 330 |
| WSVault level 4 | 2.26 | 144.2 | 399 | 0.97 | 326 |
| WSVault level 5 | 2.26 | 145.0 | 402 | 1.0 | 326 |
<!-- /size-table -->
