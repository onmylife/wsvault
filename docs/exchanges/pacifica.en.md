# Pacifica

Exchange name in archives and options: `pacifica` · Market: perp · Symbols: `BTC` → `BTC-USD`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trades` | trade | `h` / `p` / `a` / `d` / `tc` / `t` → trade_id / price / base_qty / side / is_liquidation / event_ts_us |
| `book` | orderbook (snapshot) | `l[0]` · `l[1]` (`p`, `a`) / `li` / `t` → bids · asks / seq_start, seq_end / event_ts_us |
| `prices` | derivative (mark_funding) | `mark` / `oracle` / `funding` / `next_funding` / `timestamp` → mark_px / index_px / funding_rate / next_funding_rate / event_ts_us |
| `prices` | derivative (open_interest) | `open_interest` → open_interest_base |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798719717156,"us":1798719717156847,"v":"pacifica","c":"perp","m":{"channel":"trades","data":[{"h":355612820,"s":"SOL","a":"3.05","p":"61.32","d":"open_short","tc":"normal","t":1798719719297,"li":19768633814,"it":0}]}}
```

```json
{"record_type":"trade","exchange":"pacifica","market_type":"perp","symbol":"SOL-USD","raw_symbol":"SOL","recv_ts_ns":1798719717156847000,"event_ts_us":1798719719297000,"recv_seq":10,"sub_idx":0,"trade_id":"355612820","price":"61.32","base_qty":"3.05","quote_qty":"187.026","side":-1,"is_snapshot":false,"is_liquidation":false}
```

**perp · orderbook**

```json
{"r":1798719703384,"us":1798719703384398,"v":"pacifica","c":"perp","m":{"channel":"book","data":{"s":"AAVE","l":[[{"p":"96.28","a":"20.77","n":1},{"p":"96.25","a":"6.22","n":1},"… 8 more"],[{"p":"96.31","a":"2.83","n":1},{"p":"96.32","a":"20.05","n":1},"… 8 more"]],"t":1798719705296,"li":19768624303}}}
```

```json
{"record_type":"orderbook","exchange":"pacifica","market_type":"perp","symbol":"AAVE-USD","raw_symbol":"AAVE","recv_ts_ns":1798719703384398000,"event_ts_us":1798719705296000,"recv_seq":8,"sub_idx":0,"is_snapshot":true,"seq_start":19768624303,"seq_end":19768624303,"bids":[["96.28","20.77"],["96.25","6.22"],"… 8 more"],"asks":[["96.31","2.83"],["96.32","20.05"],"… 8 more"]}
```

**perp · derivative**

```json
{"r":1798719670450,"us":1798719670450408,"v":"pacifica","c":"perp","m":{"channel":"prices","data":[{"symbol":"kBONK","funding":"0.0000125","next_funding":"0.0000125","oracle":"0.001967","mark":"0.001962","mid":"0.001962","yesterday_price":"0.002","open_interest":"19521590","volume_24h":"2818.520686","timestamp":1798719672192},{"symbol":"BTC","funding":"0.0000125","next_funding":"0.0000125","oracle":"50890.001565","mark":"50875","mid":"50874.5","yesterday_price":"48677","open_interest":"386.78339","volume_24h":"285701150.93292","timestamp":1798719672192},"… 3 more"]}}
```

```json
{"record_type":"derivative","exchange":"pacifica","market_type":"perp","symbol":"KBONK-USD","raw_symbol":"kBONK","recv_ts_ns":1798719670450408000,"event_ts_us":1798719672192000,"recv_seq":0,"sub_idx":0,"sub_event":"mark_funding","mark_px":"0.001962","index_px":"0.001967","funding_rate":"0.0000125","next_funding_rate":"0.0000125"}
```
<!-- /samples -->

## Collecting notes

- No account: the collector connects to `wss://ws.pacifica.fi/ws` and subscribes with `{"method":"subscribe","params":{"source":"trades","symbol":"BTC"}}`. `prices` takes no symbol and one row holds every market.
- The market list is read once from `GET https://api.pacifica.fi/api/v1/info`. On the day of the sample it held 80 perpetuals and one spot market (`SOL-USDC`); only perpetuals are subscribed.
- Documented limits: 500 subscriptions a connection, 200 subscribe requests a minute, 255 connections. A connection that sends nothing for 60 seconds is closed, and a connection lives 24 hours at most. The collector uses one socket, sends 161 requests 0.4 seconds apart and `{"method":"ping"}` every 30 seconds.
- `book` is not the whole book: it sends the ten best levels a side, whole, every 250 ms (`agg_level` 1). There is no stream of changes.
- Book rows of the markets outside the three default ones (BTC, ETH, SOL) are thinned when stored. About 5.7 GB a day is received (measured over 3 minutes, scaled to a day) and about 1.4 GB a day is stored (measured over 105 minutes, scaled to a day).
- `li` rises within a market, but not by one.
- `d` of a trade says what the taker did to a position: `open_long` and `close_short` become a buy, `open_short` and `close_long` a sell. Against the book of the 1.5 seconds before, 1,979 of 2,032 trades (97%) agreed with this mapping.
- A `tc` that ends in `liquidation` (`market_liquidation` and the like) marks a liquidation trade. `normal` and `game_settlement` were the other values received.
- Times (`t`, `timestamp`) are milliseconds.

## Known limits

- The book is ten levels a side and always a snapshot. Deeper levels and per-level changes are not in this stream.
- `open_interest` is taken as an amount of the coin. The row does not state the unit; it was judged by the size of the values.
- `mid`, `yesterday_price` and `volume_24h` of `prices` are not converted, so there is no ticker record. The values stay in the original.
- The funding interval and the next funding time are not in the row: `funding_interval_sec` and `next_funding_ts_us` stay empty.
- Spot markets are not subscribed, and the spot entries that come inside a `prices` row give no record.
- `li` and `it` of a trade and the order count `n` of a book level are not kept in the records.
- Candles and the best bid and offer stream (`bbo`) are not collected and have no parser.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| perpetual · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary pacifica_perp_20261231T130000Z.jsonl
wsvault read pacifica_perp_20261231T130000Z.jsonl --limit 5
```
