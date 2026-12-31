# Poloniex

Exchange name in archives and options: `poloniex` · Market: spot · Symbols: `BTC_USDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trades` | trade | `id` / `price` / `quantity` / `takerSide` / `createTime` → trade_id / price / base_qty / side / event_ts_us |
| `book` | orderbook (snapshot, 5 levels) | `bids` / `asks` / `id` / `createTime` → bids / asks / seq_start, seq_end / event_ts_us |
| `ticker` | ticker | `close` / `open` / `high` / `low` / `quantity` / `amount` / `ts` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798359631444,"us":1798359631444837,"v":"poloniex","c":"spot2","m":{"channel":"trades","data":[{"symbol":"DASH_USDT","amount":"71.365045","quantity":"2.37725","takerSide":"buy","createTime":1798359631428,"price":"30.02","id":"140809609","ts":1798359631438}]}}
```

```json
{"record_type":"trade","exchange":"poloniex","market_type":"spot","symbol":"DASH-USDT","raw_symbol":"DASH_USDT","recv_ts_ns":1798359631444837000,"event_ts_us":1798359631428000,"recv_seq":3,"sub_idx":0,"trade_id":"140809609","price":"30.02","base_qty":"2.37725","quote_qty":"71.365045","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798359631581,"us":1798359631581253,"v":"poloniex","c":"spot1","m":{"channel":"book","data":[{"symbol":"ASTEROIDETH_USDT","createTime":1798359297653,"asks":[["0.00107","4627.22"],["0.003333","1088.42"],"… 3 more"],"bids":[],"id":23694924,"ts":1798359297690}]}}
```

```json
{"record_type":"orderbook","exchange":"poloniex","market_type":"spot","symbol":"ASTEROIDETH-USDT","raw_symbol":"ASTEROIDETH_USDT","recv_ts_ns":1798359631581253000,"event_ts_us":1798359297653000,"recv_seq":5,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"seq_start":23694924,"seq_end":23694924,"bids":[],"asks":[["0.00107","4627.22"],["0.003333","1088.42"],"… 3 more"]}
```

**spot · ticker**

```json
{"r":1798359632616,"us":1798359632616019,"v":"poloniex","c":"spot3","m":{"channel":"ticker","data":[{"symbol":"MANTRA_USDT","startTime":1798272060000,"open":"0.00114","high":"0.00114","low":"0.00114","close":"0.00114","quantity":"0","amount":"0","tradeCount":0,"dailyChange":"0","markPrice":"0.0012","closeTime":1798358479278,"ts":1798359632606}]}}
```

```json
{"record_type":"ticker","exchange":"poloniex","market_type":"spot","symbol":"MANTRA-USDT","raw_symbol":"MANTRA_USDT","recv_ts_ns":1798359632616019000,"event_ts_us":1798359632606000,"recv_seq":10,"sub_idx":0,"last_px":"0.00114","open_24h":"0.00114","high_24h":"0.00114","low_24h":"0.00114","vol_24h_base":"0","turnover_24h_quote":"0","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries up to 200 symbols with three channels each; a request names one channel and 100 symbols. The documented limits are 2,000 connections an address and 500 requests a second a connection. No limit of symbols is named.
- `{"event":"ping"}` goes out every 20 seconds. A socket silent for 75 seconds is opened again.
- `book` sends five levels whole each time. The channel of changes is `book_lv2`, which the built-in collector does not use.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Of the tickers one every ten seconds is kept for every symbol, BTC-USDT too. Trades are never thinned.
- Unthinned, all symbols bring about 45 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- The `ts` of a trade is the time it was sent and differs between connections for the same trade. Compare files by `id` or `createTime`; `event_ts_us` is `createTime`.
- `book_lv2` is not normalized and counts as `rows_unknown` (raw kept).

## History

- Daily candles are served over REST (`/markets/{symbol}/candles`). The built-in list of sources asks for those of LTC, XRP, DOGE, DASH, XMR, XLM, ETH, ETC and ZEC in BTC, up to 500 a request. The earliest day is not confirmed.
- The documented limits are 200 requests a second for one symbol and 30 for all symbols. None is named for candles, so one request a second is sent.
- No way to download past trades or books is confirmed.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 26% | 12% | 100% | 11% | 3.5% | 2.9% | 2.8% | 8.9× smaller |
| order book | 41.3 MB | 25% | 12% | 100% | 12% | 4.1% | 3.5% | 3.5% | 7.2× smaller |
| trades | 22.3 MB | 24% | 13% | 100% | 13% | 3.2% | 2.4% | 2.4% | 9.8× smaller |
| ticker | 35.8 MB | 22% | 6.4% | 100% | 5.1% | 1.3% | 1.0% | 1.0% | 21× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 25.8 | 0.16 | 123 | 0.06 | 334 |
| Parquet zstd | 12.2 | 0.23 | 123 | 0.08 | 331 |
| WSVault level 1 | 100 | 0.82 | 225 | 0.40 | 172 |
| WSVault level 2 | 10.9 | 1.2 | 127 | 0.54 | 220 |
| WSVault level 3 | 3.54 | 6.1 | 309 | 0.63 | 310 |
| WSVault level 4 | 2.90 | 9.3 | 244 | 0.61 | 187 |
| WSVault level 5 | 2.85 | 27.2 | 217 | 0.54 | 202 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary poloniex_spot_20261228T030000Z.jsonl
wsvault read poloniex_spot_20261228T030000Z.jsonl --limit 5
```
