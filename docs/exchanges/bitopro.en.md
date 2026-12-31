# BitoPro

`bitopro` · `BTC_TWD → BTC-TWD, BTC_USDT → BTC-USDT`

## Channels and source fields

- `ORDER_BOOK → orderbook (snapshot)`
- `pair / limit / timestamp / bids / asks`
- `price / amount → price / qty_base`
- `TRADE → trade`
- `data[]: timestamp / price / amount / isBuyer`
- `TICKER → ticker`
- `lastPrice / volume24hr / timestamp`

`limit` tells the number of book levels. Use individual amount values because cumulative total can differ by rounding. `isBuyer` true means buy and false means sell. The ticker's high and low fields repeat the last price, so they are left `null`.

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · orderbook**

```json
{"r":1797476400329,"us":1797476400329650,"v":"bitopro","c":"btc","m":{"event":"ORDER_BOOK","timestamp":1797476400322,"datetime":"2026-12-17T11:00:00.322Z","eventID":"c0d6a8a7-3744-4a6e-8076-1ce336b2c946","pair":"BTC_TWD","limit":20,"scale":0,"bids":[{"price":"1482069","amount":"0.3546","count":1,"total":"0.3546"},{"price":"1481325","amount":"0.0045","count":1,"total":"0.3591"}],"asks":[{"price":"1483616","amount":"0.0825","count":1,"total":"0.0825"},{"price":"1488197","amount":"0.0194","count":1,"total":"0.1019"}]}}
```

```json
{"record_type":"orderbook","exchange":"bitopro","market_type":"spot","symbol":"BTC-TWD","raw_symbol":"BTC_TWD","recv_ts_ns":1797476400329650000,"event_ts_us":1797476400322000,"recv_seq":1,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[["1482069","0.3546"],["1481325","0.0045"]],"asks":[["1483616","0.0825"],["1488197","0.0194"]]}
```

**spot · trade**

```json
{"r":1798506670332,"us":1798506670332446,"v":"bitopro","c":"trades","m":{"event":"TRADE","timestamp":1798506670315,"datetime":"2026-12-29T09:11:10.315Z","eventID":"26357e06-cc85-43fa-8cf9-2a439b40f5bf","pair":"APE_TWD","data":[{"timestamp":1798506670,"price":"1.59","amount":"3.3297","isBuyer":true},{"timestamp":1798506670,"price":"1.59","amount":"2.8526","isBuyer":true},"… 98 more"]}}
```

```json
{"record_type":"trade","exchange":"bitopro","market_type":"spot","symbol":"APE-TWD","raw_symbol":"APE_TWD","recv_ts_ns":1798506670332446000,"event_ts_us":1798506670000000,"recv_seq":0,"sub_idx":0,"trade_id":"1798506670_5","price":"1.59","base_qty":"3.3297","quote_qty":"5.294223","side":1,"is_snapshot":false}
```

**spot · ticker**

```json
{"r":1798506051913,"us":1798506051913229,"v":"bitopro","c":"tickers","m":{"event":"TICKER","timestamp":1798506051906,"datetime":"2026-12-29T09:00:51.906Z","eventID":"206b685d-690d-4081-9725-d73e7b4c6ba1","pair":"TON_USDT","lastPrice":"0.7231","lastPriceUSD":"0.7245","lastPriceTWD":"23","isBuyer":false,"priceChange24hr":"0","volume24hr":"0.0000","volume24hrUSD":"0.0000","volume24hrTWD":"0","high24hr":"0.7231","low24hr":"0.7231"}}
```

```json
{"record_type":"ticker","exchange":"bitopro","market_type":"spot","symbol":"TON-USDT","raw_symbol":"TON_USDT","recv_ts_ns":1798506051913229000,"event_ts_us":1798506051906000,"recv_seq":1,"sub_idx":0,"last_px":"0.7231","vol_24h_base":"0.0000","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- There is no subscribe message. The address names the pairs.
- **Put one kind in one address.** With books, trades and tickers in the same address only the books come, without an error (seen 2026-12-29). The built-in collector opens `order-books`, `trades` and `tickers` separately. Files it collected before that date hold no trades and no tickers.
- The built-in collector takes trades and tickers of every pair that is not under maintenance. Books are taken for `btc_twd` and `btc_usdt` only, 20 levels.
- On 2026-12-29 all 35 pairs were asked in one address and none was refused.
- The collector reconnects after 75 seconds without data. Trade and ticker connections may stay quiet for up to 30 minutes while the exchange answers pings.
- Every book message is the whole book.

## Reading notes

- A `TRADE` message is not one new trade but **the whole list of recent trades**, newest first. Counting the raw entries counts the same trade many times. `read` gives each trade once.
- Older trades in the first list of a file are marked `is_snapshot`.
- Trades carry no id and only whole seconds. `trade_id` is built as `{second}_{count in that second}`.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitopro_spot_20261218T030000Z.jsonl
wsvault read bitopro_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 16% | 5.2% | 100% | 4.9% | 2.1% | 1.5% | 1.4% | 11× smaller |
| order book | 86.4 MB | 15% | 5.0% | 100% | 4.8% | 1.8% | 1.3% | 1.3% | 12× smaller |
| trades | 10.9 MB | 14% | 1.7% | 100% | 1.7% | 0.97% | 0.78% | 0.78% | 18× smaller |
| ticker | 2.48 MB | 28% | 13% | 100% | 13% | 8.2% | 6.9% | 6.9% | 4.1× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 16.5 | 0.10 | 120 | 0.04 | 377 |
| Parquet zstd | 5.24 | 0.12 | 116 | 0.06 | 374 |
| WSVault level 1 | 100.0 | 0.82 | 278 | 0.45 | 204 |
| WSVault level 2 | 4.91 | 1.1 | 223 | 0.49 | 223 |
| WSVault level 3 | 2.08 | 3.8 | 387 | 0.67 | 344 |
| WSVault level 4 | 1.48 | 17.1 | 382 | 0.70 | 361 |
| WSVault level 5 | 1.45 | 75.8 | 409 | 0.83 | 361 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->
