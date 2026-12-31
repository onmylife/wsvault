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

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"t":1797476402191025,"v":"blofin","s":"swap","p":"{\"arg\":{\"channel\":\"trades\",\"instId\":\"BTC-USDT\"},\"data\":[{\"instId\":\"BTC-USDT\",\"tradeId\":\"54051558873\"… (166 characters)"}
```

```json
{"record_type":"trade","exchange":"blofin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797476402191025000,"event_ts_us":1797476402170000,"recv_seq":3,"sub_idx":0,"trade_id":"54051558873","price":"44755.1","base_qty":"0.003","quote_qty":"134.2653","side":1,"is_snapshot":false,"raw_contracts":"3"}
```

**perp · orderbook**

```json
{"t":1797476400194402,"v":"blofin","s":"swap","p":"{\"arg\":{\"channel\":\"books5\",\"instId\":\"BTC-USDT\"},\"action\":\"snapshot\",\"data\":{\"asks\":[[\"44754.8\",\"2346… (285 characters)"}
```

```json
{"record_type":"orderbook","exchange":"blofin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797476400194402000,"event_ts_us":1797476399874000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"bids":[["44754.7","3.272"],["44754.6","0.004"],"… 3 more"],"asks":[["44754.8","2.346"],["44754.9","0.262"],"… 3 more"]}
```

**perp · ticker**

```json
{"t":1797476400354946,"v":"blofin","s":"swap","p":"{\"arg\":{\"channel\":\"tickers\",\"instId\":\"BTC-USDT\"},\"data\":[{\"askPrice\":\"44754.8\",\"askSize\":\"2346\",\"bid… (322 characters)"}
```

```json
{"record_type":"ticker","exchange":"blofin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797476400354946000,"event_ts_us":1797476398529000,"recv_seq":1,"sub_idx":0,"last_px":"44754.7","last_qty":"0.0004","bid_px":"44754.7","bid_qty":"4.075","ask_px":"44754.8","ask_qty":"2.346","open_24h":"44816.3","high_24h":"45372.8","low_24h":"42487.6","vol_24h_base":"10880.6253","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"t":1797476417173267,"v":"blofin","s":"swap","p":"{\"arg\":{\"channel\":\"funding-rate\",\"instId\":\"BTC-USDT\"},\"data\":[{\"instId\":\"BTC-USDT\",\"fundingRate\":\"-0.000020511828067245386\",\"fundingTime\":\"1797494400000\"}]}"}
```

```json
{"record_type":"derivative","exchange":"blofin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797476417173267000,"event_ts_us":1797476417173267,"recv_seq":5,"sub_idx":0,"sub_event":"mark_funding","funding_rate":"-0.000020511828067245386","next_funding_ts_us":1797494400000000}
```

**perp · candle**

```json
{"t":1797476400617020,"v":"blofin","s":"swap","p":"{\"arg\":{\"channel\":\"candle1m\",\"instId\":\"BTC-USDT\"},\"data\":[[\"1797476340000\",\"44752.6\",\"44754.7\",\"44747.9\",\"44754.7\",\"205.2\",\"0.2052\",\"9182.34955\",\"0\"]]}"}
```

```json
{"record_type":"candle","exchange":"blofin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797476400617020000,"event_ts_us":1797476400617020,"recv_seq":2,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797476340000000,"open":"44752.6","high":"44754.7","low":"44747.9","close":"44754.7","vol_base":"0.2052","turnover_quote":"9182.34955","is_closed":false}
```
<!-- /samples -->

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

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 17% | 9.2% | 100% | 8.3% | 2.8% | 2.4% | 2.4% | 7.1× smaller |
| order book | 44.6 MB | 12% | 5.6% | 100% | 5.4% | 2.1% | 1.7% | 1.7% | 6.8× smaller |
| trades | 43.0 MB | 21% | 12% | 100% | 10% | 3.3% | 2.9% | 2.9% | 7.2× smaller |
| ticker | 9.65 MB | 11% | 5.3% | 100% | 5.0% | 2.0% | 1.7% | 1.7% | 6.8× smaller |
| candles | 2.65 MB | 13% | 6.9% | 100% | 6.0% | 2.5% | 2.0% | 2.0% | 6.5× smaller |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 16.8 | 0.12 | 128 | 0.05 | 354 |
| Parquet zstd | 9.24 | 0.19 | 130 | 0.08 | 348 |
| WSVault level 1 | 100 | 0.72 | 271 | 0.45 | 204 |
| WSVault level 2 | 8.30 | 1.5 | 210 | 0.46 | 224 |
| WSVault level 3 | 2.82 | 6.9 | 380 | 0.86 | 360 |
| WSVault level 4 | 2.37 | 44.8 | 404 | 0.70 | 359 |
| WSVault level 5 | 2.37 | 51.2 | 384 | 0.72 | 360 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->
