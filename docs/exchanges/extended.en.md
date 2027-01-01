# Extended

Exchange name in archives and options: `extended` · Market: perp (a few spot markets among them) · Symbols: `BTC-USD` → `BTC-USD`

## Support matrix

| Stream (end of the address) | Record (`read`) | Source fields → canonical fields |
|---|---|---|
| `publicTrades` | trade | `i` / `p` / `q` / `S` / `tT` / `T` → trade_id / price / base_qty / side / is_liquidation / event_ts_us |
| `orderbooks` | orderbook (snapshot, changes) | `b` / `a` (`p`, `q` in a snapshot, `c` in a change) / `seq` / `ts` → bids / asks / seq_start, seq_end / event_ts_us |
| `prices/mark` | derivative (mark_funding) | `p` → mark_px |
| `prices/index` | derivative (mark_funding) | `p` → index_px |
| `funding` | derivative (mark_funding) | `f` / `T` → funding_rate / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798711125899,"us":1798711125899223,"v":"extended","c":"trades","m":{"data":[{"i":2138575581099331585,"m":"SPX500m-USD","S":"BUY","tT":"TRADE","T":1798711126004,"p":"7313.5","q":"0.002"},{"i":2138575581099331586,"m":"SPX500m-USD","S":"BUY","tT":"TRADE","T":1798711126004,"p":"7314.0","q":"0.011"}],"ts":1798711126016,"seq":2}}
```

```json
{"record_type":"trade","exchange":"extended","market_type":"perp","symbol":"SPX500M-USD","raw_symbol":"SPX500m-USD","recv_ts_ns":1798711125899223000,"event_ts_us":1798711126004000,"recv_seq":13,"sub_idx":0,"trade_id":"2138575581099331585","price":"7313.5","base_qty":"0.002","quote_qty":"14.627","side":1,"is_snapshot":false,"is_liquidation":false}
```

**perp · orderbook**

```json
{"r":1798711124062,"us":1798711124062934,"v":"extended","c":"book","m":{"type":"DELTA","data":{"t":"DELTA","m":"BTC-USD","b":[{"q":"0.00203","p":"49317","c":"0.00214"}],"a":[],"d":"f"},"ts":1798711086226,"seq":2}}
```

```json
{"record_type":"orderbook","exchange":"extended","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1798711124062934000,"event_ts_us":1798711086226000,"recv_seq":0,"sub_idx":0,"is_snapshot":false,"seq_start":2,"seq_end":2,"bids":[["49317","0.00214"]],"asks":[]}
```

**perp · derivative**

```json
{"r":1798711125475,"us":1798711125475355,"v":"extended","c":"mark","m":{"type":"MP","data":{"m":"FHE-USD","p":"0.02170274","ts":0},"ts":1798711125445,"seq":1}}
```

```json
{"record_type":"derivative","exchange":"extended","market_type":"perp","symbol":"FHE-USD","raw_symbol":"FHE-USD","recv_ts_ns":1798711125475355000,"event_ts_us":1798711125445000,"recv_seq":10,"sub_idx":0,"sub_event":"mark_funding","mark_px":"0.02170274"}
```

**spot · trade**

```json
{"r":1798711124235,"us":1798711124235087,"v":"extended","c":"trades","m":{"data":[{"i":2138575136494718984,"m":"XTEN-USD","S":"SELL","tT":"TRADE","T":1798711020002,"p":"0.16500","q":"414"},{"i":2138575157264912384,"m":"MU_24_5-USD","S":"BUY","tT":"TRADE","T":1798711024954,"p":"688.16","q":"0.100"},"… 48 more"],"ts":1798711124352,"seq":1}}
```

```json
{"record_type":"trade","exchange":"extended","market_type":"spot","symbol":"XTENSPOT-USD","raw_symbol":"XTENSPOT-USD","recv_ts_ns":1798711124235087000,"event_ts_us":1798711050004000,"recv_seq":6,"sub_idx":9,"trade_id":"2138575262332227586","price":"0.16543","base_qty":"11.000000","quote_qty":"1.81973","side":1,"is_snapshot":false,"is_liquidation":false}
```
<!-- /samples -->

## Collecting notes

- No account. There is no subscription message: the address selects the stream, and an address without a market brings every market on one connection. So there are five sockets only: book, trades, funding, mark price, index price.
- A request must carry a `User-Agent` header. The server pings every 15 seconds and wants a pong within 10 (WebSocket pings, answered by the client by itself).
- The documents give no limit for WebSocket connections or rates. REST allows 1,000 requests a minute an address; the market list is read once.
- The book comes whole once for each market, then as changed levels every 0.1 seconds, and whole again from time to time: the documents say every minute, received were gaps of 30 or 60 seconds a market.
- A level of a book change has two values: `q` is the change (it can be negative), `c` the size left at that level after it. `c` 0 means the level is gone.
- `seq` numbers the rows of that connection, all markets together, by one. It is not a number per market.
- Mark and index prices come about every 2 seconds a market, funding about once a minute a market.
- About 17 GB arrive a day (30 minutes scaled up to a day).

## Known limits

- `seq_start` and `seq_end` of a book record are the connection's row number, so the records of one market skip numbers. A missing row shows only in the numbers of the whole connection (all rows whose `c` is `book`).
- A mark price row sends 0 as its own time (`data.ts`); `event_ts_us` is then the row's `ts`.
- `T` of a funding row is when that rate was calculated. The next funding time and the interval are not in the stream.
- A market whose coin name ends in `SPOT` (`BTCSPOT-USD` and three more) is marked spot and keeps its name.
- A trade with `tT` `DELEVERAGE` is in the documents only, none was received (`LIQUIDATION`: 5 in 30 minutes). It is treated like a plain trade (`is_liquidation: false`).
- The candle streams and the best-quote stream (`depth=1`) are not collected and have no parser.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| perpetual · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary extended_perp_20261231T100000Z.jsonl
wsvault read extended_perp_20261231T100000Z.jsonl --limit 5
```
