# Bitkub

`bitkub` · `THB_BTC → BTC-THB`

Bitkub `depthchanged` (pairing_id 1) is a two-sided BTC-THB snapshot at receive time. Bids descend and asks ascend. Each side has 100 levels in the feed. `price` is THB per BTC, `base_volume` is BTC and `quote_volume` is the THB amount. Preserve source order. Single-sided and duplicate-price lists remain excluded.

## Channels and source fields

- `market.trade.* → trade`
- `txn / rat / amt / ts`
- `market.ticker.* → ticker`
- `last / highestBid / lowestAsk / open / high24hr / low24hr / baseVolume / quoteVolume`
- `depthchanged → orderbook (snapshot)`
- `data.bids / data.asks: price / base_volume`

bid and sid identify orders, so side is unknown (0). Tickers use receive time. Skip repeated tradeschanged history, capped lists with duplicate prices and single-sided bidschanged and askschanged.

## Collecting notes

- Trades and tickers need no subscribe message; the address names the pairs. The built-in collector takes trades of every active pair, up to 120 in one address. There were 357 pairs on 2026-12-29 and none was refused.
- Ticker and book are taken for `THB_BTC` only, each on its own connection.
- Connections drop often here. Mostly the data stops and the collector reconnects: after 10 seconds without data for the book, 12 for the ticker and 120 for trades (up to 30 minutes for trades while the exchange answers pings). The exchange also closes connections without a closing signal at times.
- Pings go out every 6 seconds.
- One frame may hold several messages separated by newlines. Store each message as its own row.
- Every `depthchanged` message is the whole book.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitkub_spot_20261218T030000Z.jsonl
wsvault read bitkub_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 18% | 5.2% | 100% | 4.8% | 3.6% | 1.5% | 1.5% | 12× smaller |
| order book | 28.8 MB | 10% | 1.0% | 100% | 1.0% | 1.0% | 0.44% | 0.44% | 23× smaller |
| trades | 23.8 MB | 17% | 9.5% | 100% | 9.5% | 4.1% | 2.7% | 2.7% | 6.3× smaller |
| ticker | 4.02 MB | 10% | 5.0% | 100% | 5.0% | 1.9% | 1.4% | 1.4% | 7.5× smaller |
| messages without records | 10.5 MB | 9.7% | 2.8% | 100% | 2.7% | 2.4% | 1.7% | 1.7% | 5.9× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 12.4 | 0.18 | 156 | 0.06 | 284 |
| Parquet zstd | 3.48 | 0.20 | 141 | 0.06 | 280 |
| WSVault level 1 | 67.1 | 0.88 | 288 | 1.3 | 204 |
| WSVault level 2 | 3.22 | 1.4 | 204 | 1.4 | 223 |
| WSVault level 3 | 2.44 | 6.2 | 411 | 1.4 | 368 |
| WSVault level 4 | 1.00 | 39.5 | 417 | 1.3 | 267 |
| WSVault level 5 | 1.00 | 36.9 | 353 | 1.6 | 264 |
<!-- /size-table -->
