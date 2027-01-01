# Coinstore

Exchange name in archives and options: `coinstore` · Market: spot · Symbols: `BTCUSDT` → `BTC-USDT`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `<market>@trade` | trade | `tradeId` / `price` / `volume` / `takerSide` / `ts` → trade_id / price / base_qty / side / event_ts_us |
| `<market>@depth@50` | orderbook (snapshot) | `b` / `a` / `level` → bids / asks / depth_limit |
| `<market>@ticker` | ticker | `close` / `open` / `high` / `low` / `volume` / `amount` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798721112325,"us":1798721112325115,"v":"coinstore","c":"spot2","m":{"S":195,"T":"trade","channel":"btcusdt@trade","time":1798721113,"tradeId":288026664,"price":"51002.95","volume":"0.000033","takerSide":"SELL","seq":288026664,"ts":1798721113000,"symbol":"BTCUSDT","instrumentId":4}}
```

```json
{"record_type":"trade","exchange":"coinstore","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1798721112325115000,"event_ts_us":1798721113000000,"recv_seq":6,"sub_idx":0,"trade_id":"288026664","price":"51002.95","base_qty":"0.000033","quote_qty":"1.68309735","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798721111644,"us":1798721111644967,"v":"coinstore","c":"spot1","m":{"S":104,"T":"depth","channel":"ahf2usdt@depth@50","a":[["0.0944","109.55",-1],["0.097","200",-1],"… 48 more"],"b":[["0.07","309.22",1],["0.0314","290.11",1],"… 3 more"],"level":50,"lastPrice":"0.07","symbol":"AHF2USDT","instrumentId":1650}}
```

```json
{"record_type":"orderbook","exchange":"coinstore","market_type":"spot","symbol":"AHF2-USDT","raw_symbol":"AHF2USDT","recv_ts_ns":1798721111644967000,"event_ts_us":1798721111644967,"recv_seq":4,"sub_idx":0,"is_snapshot":true,"depth_limit":50,"bids":[["0.07","309.22"],["0.0314","290.11"],"… 3 more"],"asks":[["0.0944","109.55"],["0.097","200"],"… 48 more"]}
```

**spot · ticker**

```json
{"r":1798721111262,"us":1798721111262655,"v":"coinstore","c":"spot1","m":{"S":6,"T":"ticker","instrumentId":1742,"symbol":"0GUSDT","count":32950,"amount":"205663.975172","volume":"2877858.82","open":"0.0717","close":"0.0711","high":"0.0747","low":"0.068","channel":"1742@ticker"}}
```

```json
{"record_type":"ticker","exchange":"coinstore","market_type":"spot","symbol":"0G-USDT","raw_symbol":"0GUSDT","recv_ts_ns":1798721111262655000,"event_ts_us":1798721111262655,"recv_seq":1,"sub_idx":0,"last_px":"0.0711","open_24h":"0.0717","high_24h":"0.0747","low_24h":"0.068","vol_24h_base":"2877858.82","turnover_24h_quote":"205663.975172","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- No account: the collector connects to `wss://ws.coinstore.com/s/ws` and subscribes with `{"op":"SUB","channel":["btcusdt@trade","btcusdt@depth@50","btcusdt@ticker"],"id":1}`. The documents write the market of a channel both as text and as a number; subscriptions sent with the lower-case text were taken. `channel` of a ticker row comes with the number (`3@ticker`).
- The market list is read once from `POST https://api.coinstore.com/api/v2/public/config/spot/symbols` (body `{}`). On the day of the sample the 331 pairs open for trading were subscribed.
- The documents state no limit for connections or channels, and say a connection lives 24 hours at most. The collector took 50 markets a socket (150 channels, 30 a request) on 7 sockets without a refusal.
- After subscribing, each market first sends its past trades as one row with a `data` list. For a rarely traded market these can be days old. After that one trade is one row.
- `depth@50` sends up to 50 best levels a side, whole, each time. There is no stream of changes. A level is `[price, amount, direction]`; the direction was `-1` on the ask side and `1` on the bid side.
- Book and ticker rows of the markets outside the two default ones (`BTCUSDT`, `ETHUSDT`) are thinned when stored. About 13 GB a day is received and about 2.8 GB a day is stored (measured over 65 minutes, scaled to a day).
- `ts` of a trade is written in milliseconds but holds whole seconds only (the last three digits are `000`). `seq` equalled `tradeId`.
- By the documents the ticker covers the last 24 hours.

## Known limits

- Book and ticker rows carry neither a time nor a number. `event_ts_us` of these records is the time of receiving.
- `volume` is taken as the amount of the coin and `amount` as the turnover: in the rows received `amount ÷ volume` matched the price. The REST part of the documents says the reverse.
- The past trades sent at subscribing are marked `is_snapshot: true`. After a reconnect the same trades come again.
- The third value of a book level, `count` of a ticker and `lastPrice` of a book row are not kept in the records.
- The futures market is not collected. Candle streams are not collected either and have no parser.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary coinstore_spot_20261231T124500Z.jsonl
wsvault read coinstore_spot_20261231T124500Z.jsonl --limit 5
```
