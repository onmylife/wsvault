# Lighter

`lighter` · `perp` · trades of every perp, books of BTC · `BTC` → `BTC-USD`

| Channel | Record | Source fields |
|---|---|---|
| `trade` | `trade` | trade_id, price, size, usd_amount, is_maker_ask, timestamp |
| `order_book` | `orderbook` | price, size, begin_nonce, nonce, last_updated_at |
| `market_stats` | `derivative` | mark_price, index_price, open_interest_usd → open_interest_quote |

Trades are read for every perp, because the row names the symbol (`market_symbol`). A book row has only a market number, so only number 1 (BTC) is read. subscribed gives snapshots and update gives changes. A true is_maker_ask means a taker buy. Trades in liquidation_trades carry a liquidation flag. A liquidation that also stands in `trades` is given only once. Sizes are in the coin and USD amounts come from the source. Statistics emit separate mark/index and USD open-interest records. Funding units and the next settlement time remain unconfirmed and are omitted.

[Canonical schema](../spec/canonical.md) · Use `read --raw` to inspect skipped rows.

```sh
wsvault read --summary lighter_perp_20261218T030000Z.jsonl
wsvault read lighter_perp_20261218T030000Z.jsonl --limit 5
```

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · orderbook**

```json
{"p":"{\"channel\":\"order_book:1\",\"last_updated_at\":1798027312215734,\"offset\":1660422,\"order_book\":{\"code\":0… (346 characters)","s":"perp","t":1798027312236009,"v":"lighter"}
```

```json
{"record_type":"orderbook","exchange":"lighter","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC","recv_ts_ns":1798027312236009000,"event_ts_us":1798027312215734,"recv_seq":11,"sub_idx":0,"is_snapshot":false,"seq_start":32558159202,"seq_end":32558159272,"bids":[],"asks":[["47200.0","0.00000"],["47200.1","0.00000"]]}
```

**perp · trade**

```json
{"t":1797476400336986,"v":"lighter","s":"perp","p":"{\"channel\":\"trade:1\",\"liquidation_trades\":[],\"nonce\":31685697115,\"trades\":[{\"trade_id\":43058176123,\"… (302 characters)"}
```

```json
{"record_type":"trade","exchange":"lighter","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC","recv_ts_ns":1797476400336986000,"event_ts_us":1797476400132000,"recv_seq":5,"sub_idx":0,"trade_id":"43058176123","price":"44756.7","base_qty":"0.00100","quote_qty":"44.756700","side":1,"is_snapshot":false,"is_liquidation":false}
```

**perp · derivative**

```json
{"t":1797476400321830,"v":"lighter","s":"perp","p":"{\"channel\":\"market_stats:1\",\"market_stats\":{\"symbol\":\"BTC\",\"market_id\":1,\"index_price\":\"44770.0\",\"ma… (787 characters)"}
```

```json
{"record_type":"derivative","exchange":"lighter","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC","recv_ts_ns":1797476400321830000,"event_ts_us":1797476400090000,"recv_seq":4,"sub_idx":0,"sub_event":"mark_funding","mark_px":"44754.9","index_px":"44770.0"}
```
<!-- /samples -->

## Collecting notes

- The address is `wss://mainnet.zklighter.elliot.ai/stream`. Answer the exchange's ping with `{"type":"pong"}`. The collector also sends a ping every 25 seconds.
- The limits for one address (IP) are 50 connections, 1,000 subscriptions and 200 sent messages a minute. The collector therefore sends subscription requests 0.35 seconds apart.
- The built-in collector takes `trade` of every active perp (215 on 2 connections, 2026-12-29). It asks `order_book` and `market_stats` for BTC only.
- Requests go out one by one, so the book may arrive only about 76 seconds after connecting.
- The book is whole only once, then comes as changes. Check that `begin_nonce` follows on from the `nonce` of the row before to notice missing rows.

Traps in the data:

- The first answer after subscribing holds past trades. They have `is_snapshot` true.
- `open_interest_usd` was exactly twice `open_interest` in every row checked. The reason is not confirmed.
- Funding values look like percentages, but this is not settled, so they are not converted. `read --raw` shows the original.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 26% | 13% | 100% | 13% | 8.1% | 6.4% | 6.1% | 4.0× smaller |
| order book | 41.6 MB | 22% | 12% | 100% | 12% | 5.5% | 4.9% | 4.9% | 4.4× smaller |
| trades | 22.8 MB | 27% | 13% | 100% | 13% | 13% | 8.4% | 8.4% | 3.2× smaller |
| funding, open interest | 2.54 MB | 12% | 5.1% | 100% | 4.8% | 2.0% | 1.4% | 1.4% | 8.8× smaller |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 17.3 | 0.19 | 130 | 0.06 | 288 |
| Parquet zstd | 8.80 | 0.29 | 131 | 0.10 | 294 |
| WSVault level 1 | 67.1 | 0.94 | 273 | 0.56 | 204 |
| WSVault level 2 | 8.66 | 1.8 | 165 | 0.62 | 227 |
| WSVault level 3 | 5.42 | 4.0 | 378 | 0.70 | 330 |
| WSVault level 4 | 4.32 | 20.2 | 438 | 0.94 | 327 |
| WSVault level 5 | 4.08 | 64.6 | 438 | 1.0 | 325 |
<!-- /size-table -->
