# DigiFinex

Exchange name in archives and options: `digifinex` · Market: spot · Symbols: `BTC_USDT` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trades.update` | trade | `id` / `price` / `amount` / `type` / `time` → trade_id / price / base_qty / side / event_ts_us |
| `depth.update` | orderbook (snapshot, update) | `params[0]` / `bids` / `asks` → is_snapshot / bids / asks |
| `ticker.update` | ticker | `last` / `last_qty` / `best_bid` / `best_bid_size` / `best_ask` / `best_ask_size` / `open_24h` / `high_24h` / `low_24h` / `base_volume_24h` / `quote_volume_24h` |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798462800121,"us":1798462800121708,"v":"digifinex","c":"spot31","m":{"method":"trades.update","params":[false,[{"id":38915097147,"time":1798462799,"amount":"1.5","price":"0.28348","type":"buy"}],"TRX_USDT"],"id":null}}
```

```json
{"record_type":"trade","exchange":"digifinex","market_type":"spot","symbol":"TRX-USDT","raw_symbol":"TRX_USDT","recv_ts_ns":1798462800121708000,"event_ts_us":1798462799000000,"recv_seq":0,"sub_idx":0,"trade_id":"38915097147","price":"0.28348","base_qty":"1.5","quote_qty":"0.42522","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798462800135,"us":1798462800135227,"v":"digifinex","c":"spot17","m":{"method":"depth.update","params":[false,{"asks":[["7.6276","29.56"],["7.6245","0.86"],"… 10 more"],"bids":[["7.2843","0.18"],["7.2817","18.35"],"… 2 more"]},"LINK_USDT"],"id":null}}
```

```json
{"record_type":"orderbook","exchange":"digifinex","market_type":"spot","symbol":"LINK-USDT","raw_symbol":"LINK_USDT","recv_ts_ns":1798462800135227000,"event_ts_us":1798462800135227,"recv_seq":2,"sub_idx":0,"is_snapshot":false,"bids":[["7.4094","0"],["7.3917","0"],"… 2 more"],"asks":[["7.4577","0"],["7.4587","0"],"… 10 more"]}
```

**spot · ticker**

```json
{"r":1798462800554,"us":1798462800554572,"v":"digifinex","c":"spot25","m":{"method":"ticker.update","params":[{"symbol":"QTUM_USDT","open_24h":"0.5592","low_24h":"0.5439","high_24h":"0.563","base_volume_24h":"21535.3","quote_volume_24h":"11958.0356","last":"0.5462","last_qty":"50","best_bid":"0.5459","best_bid_size":"915.8","best_ask":"0.5467","best_ask_size":"43.7","timestamp":1798462799727}],"id":null}}
```

```json
{"record_type":"ticker","exchange":"digifinex","market_type":"spot","symbol":"QTUM-USDT","raw_symbol":"QTUM_USDT","recv_ts_ns":1798462800554572000,"event_ts_us":1798462799727000,"recv_seq":6,"sub_idx":0,"last_px":"0.5462","last_qty":"50","bid_px":"0.5459","bid_qty":"915.8","ask_px":"0.5467","ask_qty":"43.7","open_24h":"0.5592","high_24h":"0.563","low_24h":"0.5439","vol_24h_base":"21535.3","turnover_24h_quote":"11958.0356","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours. The list writes `btc_usdt`, subscriptions `BTC_USDT`.
- **The server closes a connection whose requests add up to more than 512 bytes.** The documents do not name this limit: 512 bytes were served, 514 were cut (2026-12-27). So a socket carries 8 symbols with three channels, about 400 bytes. On 2026-12-28 all symbols came over 37 sockets.
- **Every connection is cut on the hour.** More than some ten new ones in ten seconds are refused with 401. Opened one every 1.2 seconds, all are back within about a minute.
- Depending on where you connect from, the answer may be 451 (seen from one place, 2026-12-27).
- Messages come compressed. `server.ping` goes out every 20 seconds.
- The book comes whole once, then only as changes. It cannot be rebuilt if rows are left out, so unless set otherwise only BTC-USDT has its book subscribed. The others give trades and tickers, which hold the best bid and ask. Of the tickers one every ten seconds is kept for every symbol.

## Known limits

- Trades with `params[0]` `true` are past ones sent right after subscribing. They can repeat at every reconnect; their `is_snapshot` is `true`.
- Trade times have whole seconds only.
- Books carry no exchange time, so `event_ts_us` is the receive time.
- In a book update a quantity of 0 means the price is gone.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 36% | 19% | 100% | 18% | 9.9% | 8.1% | 8.0% | 4.5× smaller |
| order book | 44.5 MB | 44% | 25% | 100% | 25% | 18% | 15% | 15% | 3.0× smaller |
| trades | 21.5 MB | 19% | 12% | 100% | 11% | 3.2% | 2.5% | 2.5% | 7.8× smaller |
| ticker | 33.0 MB | 32% | 10% | 100% | 9.2% | 3.2% | 2.6% | 2.6% | 12× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 36.5 | 0.34 | 126 | 0.11 | 310 |
| Parquet zstd | 18.8 | 0.49 | 128 | 0.14 | 277 |
| WSVault level 1 | 100 | 1.3 | 221 | 0.72 | 205 |
| WSVault level 2 | 18.0 | 2.5 | 159 | 0.82 | 222 |
| WSVault level 3 | 9.86 | 9.5 | 438 | 0.75 | 427 |
| WSVault level 4 | 8.11 | 33.5 | 396 | 1.4 | 283 |
| WSVault level 5 | 7.99 | 120.8 | 415 | 0.82 | 284 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary digifinex_spot_20261228T030000Z.jsonl
wsvault read digifinex_spot_20261228T030000Z.jsonl --limit 5
```
