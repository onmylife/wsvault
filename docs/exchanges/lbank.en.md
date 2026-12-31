# LBank

Exchange name in archives and options: `lbank` · Market: spot · Symbols: `btc_usdt` → `BTC-USDT`

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| V3 `trade` | trade | `i` / `p` / `z` / `t` → trade_id / price / base_qty / event_ts_us |
| V3 `depth` | orderbook (snapshot) | `b` / `a` / `l` / `t` → bids / asks / depth_limit / event_ts_us |
| V3 `tick` | ticker | `p` / `o` / `h` / `l` / `v` / `tv` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| `trade` | trade | `price` / `volume` / `direction` / `TS` → price / base_qty / side / event_ts_us |
| `rest_trades` | trade | `price` / `amount` / `type` / `date_ms` → price / base_qty / side / event_ts_us |
| `depth` | orderbook (snapshot) | `bids` / `asks` / `count` / `TS` → bids / asks / depth_limit / event_ts_us |
| `tick` | ticker | `latest` / `high` / `low` / `vol` / `turnover` → last_px / high_24h / low_24h / vol_24h_base / turnover_24h_quote |

The rows without V3 are those of the V2 socket, which ends in January 2027. `rest_trades` is not a channel of the exchange: the collector wrote these rows from the new trades of the V2 REST list.

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

This exchange has more than one version of its feed. The same kind of record is shown for each.

**spot · trade · V2 (ends in January 2027)**

```json
{"r":1798443162906,"us":1798443162906241,"v":"lbank","c":"spot15","m":{"trade":{"volume":0.0024,"amount":3.69,"price":1537.5,"direction":"sell","TS":"2026-12-28T15:32:42.350"},"SERVER":"V2","type":"trade","pair":"eth_usdt","TS":"2026-12-28T15:32:42.419"}}
```

```json
{"record_type":"trade","exchange":"lbank","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"eth_usdt","recv_ts_ns":1798443162906241000,"event_ts_us":1798443162350000,"recv_seq":32,"sub_idx":0,"trade_id":"1798443162350000_0","price":"1537.5","base_qty":"0.0024","quote_qty":"3.69","side":0,"is_snapshot":false}
```

**spot · orderbook · V2 (ends in January 2027)**

```json
{"r":1798428053353,"us":1798428053353925,"v":"lbank","c":"spot15","m":{"depth":{"asks":[["0.4497","214.88"]]},"s":"t-06","SERVER":"V2","count":10,"type":"depth","pair":"exbt_usdt","TS":"2026-12-28T11:20:53.280","ds":"1798103964151"}}
```

```json
{"record_type":"orderbook","exchange":"lbank","market_type":"spot","symbol":"EXBT-USDT","raw_symbol":"exbt_usdt","recv_ts_ns":1798428053353925000,"event_ts_us":1798428053280000,"recv_seq":19,"sub_idx":0,"is_snapshot":true,"depth_limit":10,"bids":[],"asks":[["0.4497","214.88"]]}
```

**spot · ticker · V2 (ends in January 2027)**

```json
{"r":1798428035952,"us":1798428035952283,"v":"lbank","c":"spot17","m":{"SERVER":"V2","tick":{"to_cny":6.6808,"high":9.648E-7,"vol":5198045.53,"low":9.619E-7,"change":-0.3,"usd":0.0,"to_usd":1.0,"dir":"sell","turnover":4.9999,"latest":9.619E-7,"cny":0.0},"type":"tick","pair":"ghd_usdt","TS":"2026-12-28T11:20:35.922"}}
```

```json
{"record_type":"ticker","exchange":"lbank","market_type":"spot","symbol":"GHD-USDT","raw_symbol":"ghd_usdt","recv_ts_ns":1798428035952283000,"event_ts_us":1798428035922000,"recv_seq":7,"sub_idx":0,"last_px":"0.0000009619","high_24h":"0.0000009648","low_24h":"0.0000009619","vol_24h_base":"5198045.53","turnover_24h_quote":"4.9999","window_type":"rolling_24h"}
```

**spot · trade · V3**

```json
{"r":1798570124892,"us":1798570124892137,"v":"lbank","c":"spot","m":{"ts":1798570124917,"tps":{"ch":"spot","t":"trade","p":{"pairs":["eth_usdt"]}},"data":{"s":"eth_usdt","t":1798570124899,"x":[{"i":"f682255e-49d0-466e-a7d8-cf7e3f3dbe9d.0","d":"b","p":"1530.7","z":"0.0078","v":"11.93946","t":"1798570124896"}]}}}
```

```json
{"record_type":"trade","exchange":"lbank","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"eth_usdt","recv_ts_ns":1798570124892137000,"event_ts_us":1798570124896000,"recv_seq":23,"sub_idx":0,"trade_id":"f682255e-49d0-466e-a7d8-cf7e3f3dbe9d.0","price":"1530.7","base_qty":"0.0078","quote_qty":"11.93946","side":0,"is_snapshot":false}
```

**spot · orderbook · V3**

```json
{"r":1798570118024,"us":1798570118024137,"v":"lbank","c":"spot","m":{"ts":1798570118106,"tps":{"ch":"spot","t":"depth","p":{"l":25,"pairs":["eth_usdt"]}},"data":{"s":"eth_usdt","l":25,"b":[["1530.79","121.9737"],["1530.78","3.3795"],"… 23 more"],"a":[["1530.8","56.5381"],["1530.81","0.0064"],"… 23 more"],"t":1798570118106,"q":8982726238}}}
```

```json
{"record_type":"orderbook","exchange":"lbank","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"eth_usdt","recv_ts_ns":1798570118024137000,"event_ts_us":1798570118106000,"recv_seq":6,"sub_idx":0,"is_snapshot":true,"depth_limit":25,"bids":[["1530.79","121.9737"],["1530.78","3.3795"],"… 23 more"],"asks":[["1530.8","56.5381"],["1530.81","0.0064"],"… 23 more"]}
```

**spot · ticker · V3**

```json
{"r":1798570118194,"us":1798570118194137,"v":"lbank","c":"spot","m":{"ts":1798570118289,"tps":{"ch":"spot","t":"tick","p":{"pairs":["eth_usdt"]}},"data":{"s":"eth_usdt","p":"1530.98","t":1798570117558,"c":"-0.008","o":"1543.28","h":"1587.15","l":"1528.12","v":"28151.2697","tv":"43806924.94"}}}
```

```json
{"record_type":"ticker","exchange":"lbank","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"eth_usdt","recv_ts_ns":1798570118194137000,"event_ts_us":1798570117558000,"recv_seq":10,"sub_idx":0,"last_px":"1530.98","open_24h":"1543.28","high_24h":"1587.15","low_24h":"1528.12","vol_24h_base":"28151.2697","turnover_24h_quote":"43806924.94","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- By default every trading symbol is asked. The symbol list is read again every six hours.
- The address is `wss://openapi.lbank.com/wss/openapi/public` (V3), channel `spot`. A pair is written `btc_usdt`; `BTCUSDT`, as the documents have it, is refused with `symbol not found`.
- A socket carries 90 symbols, each with `trade`, `depth` (25 levels) and `tick`; a request names 30 pairs at most. In a 50-second test such a socket was never quiet for more than 0.4 seconds (2026-12-30).
- Over 50 seconds the V3 socket brought all 114 BTC and ETH trades of the REST list (2026-12-30). The V2 socket brought about half, so its trades had to be filled up from REST; for V3 the collector does not ask REST. The REST list knows no more: its `tid` and `type` were the `i` and `d` of the socket in all 116 trades compared (2026-12-30).
- After subscribing, the last 50 trades of each pair come first.
- `{"op":"ping","ts":…}` goes out every 20 seconds. The server's own `{"op":"ping"}` is answered with `{"op":"pong"}`.
- A socket silent for 75 seconds is opened again. Connections open one a second.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Of the tickers one every ten seconds is kept for every symbol, BTC-USDT too. Trades are never thinned.

## Known limits

- V3 trades: `side` is always 0 (unknown). `d` (`b` / `s`) had no relation to the quote over 266 trades (2026-12-30), and the documents do not say whose side it is.
- V3 `q` of a book may repeat or skip, so it is not given as a sequence.
- The points below are about the V2 rows.
- `side` is filled only for orders with a suffix, such as `buy_market`, `sell_ioc` or `buy_fok`. A plain `buy` or `sell` has no relation to the quote, so it is 0 (unknown).
- The clock text `TS` is China time (UTC+8) without a zone; `read` turns it into UTC. The REST `date_ms` is used as it is.
- A trade told by both the socket and REST is given once. Each file is counted by itself, so a trade can appear again where two files meet.
- `trade_id` is made as `{event_ts_us}_{place among the trades of that time}`. The REST `tid` is a long random value and the collector does not store it.
- Small prices come as `9.579E-4`; `read` gives `0.0009579`.
- When one side of the book is empty its field is left out.

## History

- The REST trade list holds the last 600 trades only, some 12 minutes of BTC. It moves on faster when the price jumps, so a gap cannot be filled later.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot (V3 feed), all channels** | 65.6 MB | 39% | 24% | 100% | 24% | 11% | 8.8% | 8.8% | 4.4× smaller |
| spot (V3 feed), order book | 8.28 MB | 47% | 31% | 100% | 26% | 9.8% | 8.5% | 8.5% | 5.5× smaller |
| spot (V3 feed), trades | 47.0 MB | 38% | 23% | 100% | 23% | 12% | 10% | 10% | 3.7× smaller |
| spot (V3 feed), ticker | 10.1 MB | 32% | 16% | 100% | 14% | 4.1% | 3.4% | 3.4% | 9.5× smaller |
| **spot, all channels** | 100.0 MB | 28% | 16% | 100% | 16% | 4.8% | 3.8% | 3.7% | 7.5× smaller |
| spot, order book | 17.2 MB | 34% | 19% | 100% | 18% | 7.1% | 6.0% | 6.0% | 5.8× smaller |
| spot, trades | 65.3 MB | 24% | 15% | 100% | 15% | 4.4% | 3.2% | 3.2% | 7.6× smaller |
| spot, ticker | 14.4 MB | 30% | 14% | 100% | 13% | 4.0% | 3.4% | 3.4% | 8.8× smaller |
| spot, messages without records | 3.06 MB | 25% | 15% | 100% | 15% | 5.3% | 4.3% | 4.3% | 5.7× smaller |

Time and memory for the 65.6 MB of all spot (V3 feed) channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 25.4 | 0.14 | 142 | 0.05 | 326 |
| Parquet zstd | 15.8 | 0.30 | 124 | 0.07 | 266 |
| WSVault level 1 | 65.6 | 0.64 | 190 | 0.36 | 137 |
| WSVault level 2 | 15.6 | 1.2 | 155 | 0.36 | 189 |
| WSVault level 3 | 7.08 | 5.7 | 361 | 0.53 | 263 |
| WSVault level 4 | 5.79 | 49.5 | 560 | 0.56 | 261 |
| WSVault level 5 | 5.79 | 47.1 | 541 | 0.67 | 261 |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 28.1 | 0.18 | 144 | 0.06 | 369 |
| Parquet zstd | 16.4 | 0.29 | 125 | 0.10 | 335 |
| WSVault level 1 | 100 | 0.83 | 225 | 0.42 | 203 |
| WSVault level 2 | 16.4 | 1.5 | 176 | 0.54 | 218 |
| WSVault level 3 | 4.78 | 8.0 | 506 | 0.79 | 395 |
| WSVault level 4 | 3.76 | 6.5 | 320 | 0.70 | 253 |
| WSVault level 5 | 3.72 | 26.2 | 317 | 0.58 | 241 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Example

```sh
wsvault read --summary lbank_spot_20261228T030000Z.jsonl
wsvault read lbank_spot_20261228T030000Z.jsonl --limit 5
```
