# Bitrue

Exchange name in archives and options: `bitrue` · Market: spot · Symbols: `btcusdt` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `market_{symbol}_trade_ticker` | trade | `id` / `price` / `vol` / `ts` → trade_id / price / base_qty / event_ts_us |
| `market_{symbol}_depth_step0` | orderbook (snapshot) | `buys` / `asks` / `ts` → bids / asks / event_ts_us |
| `market_{symbol}_ticker`, and tickers mixed into the trade channel | ticker | `close` / `open` / `high` / `low` / `vol` / `amount` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798428018676,"us":1798428018676773,"v":"bitrue","c":"spot2","m":{"channel":"market_bnbusd1_trade_ticker","tick":{"data":[{"id":73161405,"price":460.81,"amount":17.510,"side":"SELL","vol":0.038,"ts":1798428017842,"ds":"2026-12-28 11:20:17"}]},"ts":1798428018576}}
```

```json
{"record_type":"trade","exchange":"bitrue","market_type":"spot","symbol":"BNB-USD1","raw_symbol":"bnbusd1","recv_ts_ns":1798428018676773000,"event_ts_us":1798428017842000,"recv_seq":1,"sub_idx":0,"trade_id":"73161405","price":"460.81","base_qty":"0.038","quote_qty":"17.51078","side":0,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798428021850,"us":1798428021850404,"v":"bitrue","c":"spot10","m":{"channel":"market_xanusdt_depth_step0","tick":{"buys":[["0.00089",1200,1200,1.068,0.00089,1.068]],"asks":[["0.01274",11035,11035,140.585,0.01274,140.585],["0.01819",220,11255,4.001,0.01285,144.586],"… 4 more"]},"ts":1798428021361}}
```

```json
{"record_type":"orderbook","exchange":"bitrue","market_type":"spot","symbol":"XAN-USDT","raw_symbol":"xanusdt","recv_ts_ns":1798428021850404000,"event_ts_us":1798428021361000,"recv_seq":4,"sub_idx":0,"is_snapshot":true,"bids":[["0.00089","1200"]],"asks":[["0.01274","11035"],["0.01819","220"],"… 4 more"]}
```

**spot · ticker**

```json
{"r":1798397787303,"us":1798397787303456,"v":"bitrue","c":"spot11","m":{"tick":{"amount":225088.895,"rose":-0.0032,"close":0.8054,"vol":279967.8,"high":0.8099,"low":0.7955,"open":0.808},"channel":"market_xrpusdc_ticker","ts":1798397787269}}
```

```json
{"record_type":"ticker","exchange":"bitrue","market_type":"spot","symbol":"XRP-USDC","raw_symbol":"xrpusdc","recv_ts_ns":1798397787303456000,"event_ts_us":1798397787269000,"recv_seq":0,"sub_idx":0,"last_px":"0.8054","open_24h":"0.808","high_24h":"0.8099","low_24h":"0.7955","vol_24h_base":"279967.8","turnover_24h_quote":"225088.895","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- A socket carries 150 symbols with two channels each (`depth_step0`, `trade_ticker`); a request goes out every 0.1 seconds. The documents name no limit for this address; these numbers are the built-in collector's own choice.
- Messages come compressed. The server's `{"ping":…}` is answered with `{"pong":…}`.
- A message holds at most 50 trades, and each connection gets different ones: of 5,355 trades one was missing on the other connection (2026-12-27).
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Trades are never thinned.
- Unthinned, all symbols bring about 333 GB of raw rows a day (2026-12-27, 90 seconds scaled up to a day). Nearly all of it is order books.

## Known limits

- `side` is always 0 (unknown). On BTC-USDT nearly all `BUY` trades lie at the bid and `SELL` trades at the ask, the reverse of a taker side; on other symbols the word has no relation to the quote. The documents do not say whose side it is.
- A level is `[price, quantity, running quantity, amount, average price, running amount]`. The last four follow from the first two, so records hold price and quantity only.
- The `amount` of a trade is rounded to three decimals and is not used.
- There are many quote currencies; `XRP`, `BTR`, `XDC`, `ADA` and `SOL` are quotes too (`solxdc` → `SOL-XDC`).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 57% | 32% | 100% | 31% | 3.5% | 3.1% | 3.0% | 19× smaller |
| order book | 71.7 MB | 68% | 37% | 100% | 37% | 3.4% | 2.9% | 2.9% | 23× smaller |
| trades | 28.2 MB | 26% | 14% | 100% | 13% | 3.9% | 3.2% | 3.2% | 8.2× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 56.9 | 0.40 | 126 | 0.11 | 344 |
| Parquet zstd | 32.0 | 0.63 | 125 | 0.17 | 323 |
| WSVault level 1 | 100 | 1.1 | 238 | 0.58 | 204 |
| WSVault level 2 | 31.4 | 2.2 | 193 | 0.70 | 225 |
| WSVault level 3 | 3.52 | 9.3 | 575 | 1.0 | 509 |
| WSVault level 4 | 3.06 | 12.4 | 433 | 1.1 | 362 |
| WSVault level 5 | 3.01 | 35.8 | 425 | 1.0 | 362 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary bitrue_spot_20261228T030000Z.jsonl
wsvault read bitrue_spot_20261228T030000Z.jsonl --limit 5
```
