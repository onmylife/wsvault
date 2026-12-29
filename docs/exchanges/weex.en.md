# WEEX

Exchange name in archives and options: `weex` · Market: perp · Symbols: `cmt_btcusdt` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trades.{symbol}` | trade | `price` / `size` / `buyerMaker` / `time` → price / base_qty / side / event_ts_us |
| `depth.{symbol}.15` | orderbook (snapshot, update) | `depthType` / `level` / `startVersion` / `endVersion` → is_snapshot / depth_limit / seq_start / seq_end |
| `ticker.{symbol}` | ticker and derivative (mark_funding) | `lastPrice` / `high` / `low` / `size` / `value` → last_px / high_24h / low_24h / vol_24h_base / turnover_24h_quote; `markPrice` / `indexPrice` → mark_px / index_px |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. Only crypto perpetuals are taken, not the stock, currency and metal contracts (`TRADIFI_PERPETUAL`). On 2026-12-27 these were 552 and 448 contracts.
- A socket carries 33 symbols with three channels each, 99 subscriptions. The documented limit is 100 a connection.
- The 21st connection from one address was refused with 403 (2026-12-27), so at most 18 sockets are opened. The V2 documents say 100, the V3 documents 20.
- Connections open one every 1.2 seconds; the documented limit is 300 in five minutes. After a 403 the collector stays away for at least a minute.
- Two sets of connections do not fit side by side, so replacing the collector leaves a gap of 20 to 22 seconds.
- The server's `{"event":"ping","time":…}` is answered with `{"event":"pong","time":…}`. A socket silent for 75 seconds is opened again.
- The book comes whole once (`SNAPSHOT`), then only as changes (`CHANGED`). It cannot be rebuilt if rows are left out. So unless set otherwise only BTC-USDT has its book subscribed; the others give trades and a ticker every ten seconds.
- The V2 socket used now is due to end according to the documents; the date is not confirmed. The V2 symbol list already answers 503, so the list is read from the V3 address.

## Known limits

- Each connection may be sent a little less than all trades. Of two connections over the same time, 40 of the 18,618 trades of one were missing in the other, which had 53 of its own.
- Trades marked `snapshot` right after subscribing are past ones; their `is_snapshot` is `true`.
- The feed sends no trade id, so `trade_id` is made as `{event_ts_us}_{place in the message}`.
- Books and tickers carry no exchange time, so `event_ts_us` is the receive time.
- Quantities are in the coin. The `value` of a trade equals price × size.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 27% | 14% | 100% | 13% | 8.6% | 2.9% | 2.9% | 9.2× smaller |
| order book | 6.73 MB | 22% | 12% | 100% | 11% | 3.4% | 2.5% | 2.5% | 8.8× smaller |
| trades | 44.9 MB | 24% | 12% | 100% | 12% | 6.1% | 2.1% | 2.1% | 11× smaller |
| ticker | 15.5 MB | 29% | 13% | 100% | 12% | 3.7% | 2.6% | 2.6% | 11× smaller |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 18.0 | 0.22 | 167 | 0.08 | 376 |
| Parquet zstd | 9.23 | 0.35 | 167 | 0.12 | 329 |
| WSVault level 1 | 67.1 | 0.97 | 277 | 1.2 | 204 |
| WSVault level 2 | 8.88 | 1.6 | 200 | 1.3 | 227 |
| WSVault level 3 | 5.77 | 6.0 | 513 | 1.4 | 480 |
| WSVault level 4 | 1.95 | 33.2 | 332 | 1.1 | 225 |
| WSVault level 5 | 1.95 | 30.2 | 333 | 1.5 | 225 |
<!-- /size-table -->

## Example

```sh
wsvault read --summary weex_perp_20261228T030000Z.jsonl
wsvault read weex_perp_20261228T030000Z.jsonl --limit 5
```
