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

- By default every trading symbol is asked. The symbol list is read from V3 REST again every six hours. On 2027-01-01 it had 1,537 symbols.
- The address is `wss://openapi.lbank.com/wss/openapi/public` (V3), channel `spot`. A pair is written `btc_usdt`; `BTCUSDT`, as the documents have it, is refused with `symbol not found`.
- A socket carries 90 symbols, each with `trade`, `depth` (25 levels) and `tick`; a request names 30 pairs at most. In a 50-second test such a socket was never quiet for more than 0.4 seconds (2026-12-30).
- **The V3 socket brings nearly all trades, but not every one.** For 2 hours 18 minutes two sockets were compared with the exchange's V2 list, trade by trade (2027-01-01). Id, time, price, amount and direction of every trade received were those of the list. None came twice and none was missing from the list. Neither connection was ever cut.

    | Socket | Symbols | Trades in the list | Sent by the socket | Missing |
    |---|---:|---:|---:|---|
    | trades only | 10 | 44,076 | 44,071 | 5, one or two in each of four symbols |
    | trades, book, ticker | 90 | 469,777 | 467,886 | 610 of SOL, 1,281 of four symbols whose subscription was refused |

    - **A single symbol can fall silent.** For 22 minutes no trade of SOL came, while the 85 other symbols of that socket came complete. Watching whether the connection is alive does not show it.
    - **Some symbols are refused.** `unifi_usdt`, `ocn2_usdt`, `aimeme_usdt` and `poodl_usdt` were answered with code 1703407 (address not allowed). The REST lists do give them.
    - **Each socket misses other trades.** All 5 missing from the first socket came on the second. Two sockets with the same symbols fill each other's gaps.
    - **The REST lists:** the V2 list gives past trades by time, but is to end in January 2027. The V3 list holds the latest 100 only, and at the busiest moment 100 trades passed in 17 seconds. Its id `execId` lacks the `.0` at the end of the socket's `i`.
- **The collector checks the socket all the time.** The V3 socket is the main line; beside it the V3 REST list is asked up to 8 times a second, and trades the socket left out are filled in.
    - **Filled rows** have the shape and the channel (`c`) of the socket's rows and carry no mark. What the list does not give (the outer `ts`, `data.t` and the turnover `v`) is left out, never made up. Each trade is written once.
    - **A symbol that fell silent.** When the list has trades and the socket does not, they are filled in and that one symbol is subscribed anew.
    - **How late it is noticed.** A silence shows only after the time 60 trades take at that symbol's usual pace: 15 minutes at most, plus a few seconds of waiting for its turn. The filled trades are written that much later.
    - **Symbols that come by the list alone.** Those whose subscription is refused, or that stay silent when subscribed anew, are taken from the list: after the time 40 trades take, and at least every 90 seconds.
    - **What cannot be filled.** The V3 list holds the latest 100 trades and nothing before them. On a symbol that comes by the list alone, a burst of more than 100 trades within 90 seconds loses the earlier ones. The collector writes this to its log and counts it (`holes`); the stored rows carry no mark of it.
    - **Lists that differ.** Most trades of `nvex_usdt` are in the V2 list only (350 of 354 in 67 minutes). Their ids have no `-`, and they come as pairs, a buy and a sell of the same price and size at almost the same moment. Neither the V3 socket nor the V3 list gives them. Of the 1,326 symbols compared with the V2 list, this was the only one.
- After subscribing, the last 50 trades of each pair come first.
- `{"op":"ping","ts":…}` goes out every 20 seconds. The server's own `{"op":"ping"}` is answered with `{"op":"pong"}`.
- A socket silent for 75 seconds is opened again. Connections open one a second.
- The book comes whole each time. Unless set otherwise every BTC-USDT book is kept, and for the other symbols one book a minute. Of the tickers one every ten seconds is kept for every symbol, BTC-USDT too. Trades are never thinned.

## Known limits

- V3 trades: `side` is always 0 (unknown). The documents call `d` the side of the aggressor (`b` buy, `s` sell), but the values received do not fit that. Of 4,077 trades of 12 symbols set against the quote just before them, those at or above the ask were `b` 555 times and `s` 509 times, close to half and half (2027-01-01). If it were the side that took the price, one would prevail. `isBuyerMaker` of the V3 REST list always goes with its `side`, but may be the same value written twice, so it is no evidence.
- V3 `q` of a book may repeat or skip, so it is not given as a sequence.
- A V3 trade told by both the socket and REST is given once. The `.0` at the end of an id is cut off for the comparison.
- The points below are about the V2 rows.
- `side` is filled only for orders with a suffix, such as `buy_market`, `sell_ioc` or `buy_fok`. A plain `buy` or `sell` has no relation to the quote, so it is 0 (unknown).
- The clock text `TS` is China time (UTC+8) without a zone; `read` turns it into UTC. The REST `date_ms` is used as it is.
- A trade told by both the socket and REST is given once. Each file is counted by itself, so a trade can appear again where two files meet.
- `trade_id` is made as `{event_ts_us}_{place among the trades of that time}`. The REST `tid` is a long random value and the collector does not store it.
- Small prices come as `9.579E-4`; `read` gives `0.0009579`.
- When one side of the book is empty its field is left out.

## History

- Given a time, the V2 REST trade list answers with the next 600 trades, back to March 2018. How to download them with wsvault is on [LBank history](../history/lbank.md). V2 is to end in January 2027.
- The V3 REST list gives the latest 100 trades only (about two minutes of BTC), and no older ones when given a time (seen 2027-01-01).

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · v3 · 2026-12-30 | 65.6 MB | – | – | 100% | 24% | 11% | 8.9% | – | – | 0.65 | 62 | 0.8.0 (2026-12-31) | 2027-01-01 |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary lbank_spot_20261228T030000Z.jsonl
wsvault read lbank_spot_20261228T030000Z.jsonl --limit 5
```
