# Bitunix

Exchange name in archives and options: `bitunix` · Market: perp · Symbols: `BTCUSDT` → `BTC-USDT`, coin-margined `BTCUSD` → `BTC-USD`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trade` | trade | `p` / `v` / `s` / `t` → price / base_qty / side / event_ts_us |
| `depth_book15` | orderbook (snapshot, 15 levels) | `b` / `a` / `ts` → bids / asks / event_ts_us |
| `ticker` | ticker | `la` / `o` / `h` / `l` / `b` / `q` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| `trade` of coin-margined contracts (`BTCUSD`, ..) | trade | `v` → quote_qty (an amount in USD); base_qty is `null` |
| `depth_book15` of coin-margined contracts | orderbook (snapshot, 15 levels) | level quantities are amounts in USD, written as `qty_quote` |
| `ticker` of coin-margined contracts | ticker | `q` / `b` → vol_24h_base / turnover_24h_quote (the other way round) |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798427890798,"us":1798427890798403,"v":"bitunix","c":"perp2","m":{"ch":"trade","symbol":"BNBUSD","ts":1798427890792,"data":[{"t":"2026-12-28T03:18:10Z","p":"460.14","v":"16.25","s":"sell"}]}}
```

```json
{"record_type":"trade","exchange":"bitunix","market_type":"perp","symbol":"BNB-USD","raw_symbol":"BNBUSD","recv_ts_ns":1798427890798403000,"event_ts_us":1798427890000000,"recv_seq":9,"sub_idx":0,"trade_id":"1798427890000000_0","price":"460.14","quote_qty":"16.25","side":-1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1798427890495,"us":1798427890495904,"v":"bitunix","c":"perp2","m":{"ch":"depth_book15","symbol":"AVAXUSD","ts":1798427890490,"data":{"b":[["5.62","14692.59"],["5.61","19986.16"],"… 13 more"],"a":[["5.63","29697.59"],["5.64","18644.84"],"… 13 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"bitunix","market_type":"perp","symbol":"AVAX-USD","raw_symbol":"AVAXUSD","recv_ts_ns":1798427890495904000,"event_ts_us":1798427890490000,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"depth_limit":15,"bids":[["5.62",null,{"qty_quote":"14692.59"}],["5.61",null,{"qty_quote":"19986.16"}],"… 13 more"],"asks":[["5.63",null,{"qty_quote":"29697.59"}],["5.64",null,{"qty_quote":"18644.84"}],"… 13 more"]}
```

**perp · ticker**

```json
{"r":1798427890587,"us":1798427890587904,"v":"bitunix","c":"perp6","m":{"ch":"ticker","symbol":"OKBUSDT","ts":1798427890581,"data":{"s":"OKBUSDT","o":"82.81","la":"83.3","h":"84.97","l":"82.79","b":"3981.02","q":"334188.9128","r":"0.5917159763"}}}
```

```json
{"record_type":"ticker","exchange":"bitunix","market_type":"perp","symbol":"OKB-USDT","raw_symbol":"OKBUSDT","recv_ts_ns":1798427890587904000,"event_ts_us":1798427890581000,"recv_seq":6,"sub_idx":0,"last_px":"83.3","open_24h":"82.81","high_24h":"84.97","low_24h":"82.79","vol_24h_base":"3981.02","turnover_24h_quote":"334188.9128","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries 90 symbols with three channels each, 270 subscriptions. The documented limits are 300 a connection and five messages a second, pings included. A request goes out every 0.5 seconds.
- `{"op":"ping","ping":seconds}` goes out every 20 seconds. A socket silent for 75 seconds is opened again.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Of the tickers one every ten seconds is kept for every symbol, BTC-USDT too. Trades are never thinned.
- Unthinned, all symbols bring about 175 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day).

## Known limits

- On coin-margined contracts (`BTCUSD`, ..) a quantity is an amount in USD, not a quantity of the coin. Between two tickers the 24-hour `b` grows by exactly the sum of the trades' `v`, and `q` by the sum of `v` ÷ price (626 of 828 ticker pairs with trades in between, 15 contracts, 2026-12-28; in the others trades of a day before left the 24 hours). So there `b` is the turnover in USD and `q` the volume in the coin, the reverse of the USDT contracts and of what the exchange's document says of the two fields.
- A coin-margined trade therefore has `quote_qty` and a `null` `base_qty` (the quantity in the coin is `quote_qty` ÷ `price`), and a coin-margined book carries `qty_quote`. The book amounts have the same number of decimals as the trade amounts on all 15 contracts, and read as coins the 15 best `BTCUSD` bids alone would be 3,090 times the 24-hour volume.
- On coin-margined contracts the side of a trade showed no relation to the best bid and ask of the book before it (2026-12-28). The side is passed on as sent.
- Trade times have whole seconds only. The trades of a message are listed newest first.
- The feed sends no trade id, so `trade_id` is made as `{event_ts_us}_{place in the message}`.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 37% | 15% | 100% | 15% | 4.9% | 4.1% | 4.0% | 9.0× smaller |
| order book | 53.1 MB | 35% | 14% | 100% | 13% | 4.9% | 4.0% | 4.0% | 8.8× smaller |
| trades | 19.5 MB | 22% | 13% | 100% | 13% | 4.2% | 3.2% | 3.2% | 6.9× smaller |
| ticker | 9.69 MB | 40% | 20% | 100% | 19% | 6.2% | 5.1% | 5.1% | 7.8× smaller |
| messages without records | 17.7 MB | 27% | 12% | 100% | 12% | 5.0% | 4.2% | 4.2% | 6.4× smaller |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 37.4 | 0.21 | 126 | 0.07 | 366 |
| Parquet zstd | 15.3 | 0.31 | 126 | 0.10 | 326 |
| WSVault level 1 | 100 | 0.92 | 260 | 0.66 | 204 |
| WSVault level 2 | 14.9 | 2.1 | 175 | 0.66 | 220 |
| WSVault level 3 | 4.88 | 6.5 | 496 | 0.77 | 453 |
| WSVault level 4 | 4.14 | 13.4 | 378 | 0.79 | 301 |
| WSVault level 5 | 3.95 | 63.9 | 378 | 0.70 | 314 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary bitunix_perp_20261228T030000Z.jsonl
wsvault read bitunix_perp_20261228T030000Z.jsonl --limit 5
```
