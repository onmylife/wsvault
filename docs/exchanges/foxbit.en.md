# Foxbit

`foxbit` · `spot` · btcbrl → BTC-BRL · ethbrl → ETH-BRL

| Channel | Record | Source fields |
|---|---|---|
| `SubscribeTrades / TradeDataUpdateEvent` | `trade` | [0] trade_id, [2] base_qty, [3] price, [6] event_ts_us, [8] side |
| `SubscribeLevel1 / Level1UpdateEvent` | `ticker` | LastTradedPx, LastTradedQty, BestBid, BestOffer, Rolling24HrVolume |
| `SubscribeLevel2 / Level2UpdateEvent` | `orderbook` | [0] seq, [2] event_ts_us, [3] action, [6] price, [8] qty_base, [9] side |

The channel is n and o contains JSON text. Messages name an instrument only by its number (InstrumentId). Names come from the exchange's public list of 2026-12-29; a number not in the list stays a number. Indices start at zero. Trade [8] is 0 for buy and 1 for sell. Book [9] is 0 for bid and 1 for ask. Subscription rows form snapshots. Deltas retain event order and deletions require action=2 with zero size. Session highs and lows do not populate rolling fields.

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797477061806,"us":1797477061806460,"v":"foxbit","c":"btc","m":{"m":3,"i":1817262,"n":"TradeDataUpdateEvent","o":"[[49806905,1,\"0.0019587\",\"258206.0\",15641091072,15641091217,1797477061487,2,1,false,0]]"}}
```

```json
{"record_type":"trade","exchange":"foxbit","market_type":"spot","symbol":"BTC-BRL","raw_symbol":"btcbrl","recv_ts_ns":1797477061806460000,"event_ts_us":1797477061487000,"recv_seq":5,"sub_idx":0,"trade_id":"49806905","price":"258206.0","base_qty":"0.0019587","quote_qty":"505.7480922","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797476400007,"us":1797476400007183,"v":"foxbit","c":"btc","m":{"m":3,"i":1817104,"n":"Level2UpdateEvent","o":"[[69543459,0,1797476399917,2,258223,0,258417,1,0,1]]"}}
```

```json
{"record_type":"orderbook","exchange":"foxbit","market_type":"spot","symbol":"BTC-BRL","raw_symbol":"btcbrl","recv_ts_ns":1797476400007183000,"event_ts_us":1797476399917000,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"seq_start":69543459,"seq_end":69543459,"bids":[],"asks":[["258417","0"]]}
```

**spot · ticker**

```json
{"r":1797476402763,"us":1797476402763357,"v":"foxbit","c":"btc","m":{"m":3,"i":1817130,"n":"Level1UpdateEvent","o":"{\"OMSId\":1,\"InstrumentId\":1,\"MarketId\":\"btcbrl\",\"BestBid\":258206,\"BestOffer\":258222,\"LastTradedPx\":2… (476 characters)"}}
```

```json
{"record_type":"ticker","exchange":"foxbit","market_type":"spot","symbol":"BTC-BRL","raw_symbol":"btcbrl","recv_ts_ns":1797476402763357000,"event_ts_us":1797476403000000,"recv_seq":4,"sub_idx":0,"last_px":"258223","last_qty":"0.00076576","bid_px":"258206","ask_px":"258222","vol_24h_base":"128.08797156","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- The built-in collector takes trades of every running instrument. Ticker and book (20 levels) are taken for bitcoin (number 1) only.
- Subscriptions name an instrument by its number. The `GetInstruments` list holds numbers and names together. The raw files alone do not tell the names, so keep that list as well.
- We found no subscription limit in the exchange's documents. On 2026-12-29 all 133 instruments were asked on one connection and none was refused. Requests go out 0.25 seconds apart.
- The collector reconnects after 90 seconds without data.
- A trade subscription first brings up to 50 past trades of the instrument. The same trades may come again after a reconnect; records mark them `is_snapshot`.
- The whole book comes once on subscribing, then only the changed prices. In the whole book, [0] is the place in the list and not a sequence number, so `seq_start` and `seq_end` are `null`.

[Canonical schema](../spec/canonical.md) · Use `read --raw` to inspect skipped rows.

```sh
wsvault read --summary foxbit_spot_20261218T030000Z.jsonl
wsvault read foxbit_spot_20261218T030000Z.jsonl --limit 5
```

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->
