# GRVT

Exchange name in archives and options: `grvt` · Market: perp · Symbols: `BTC_USDT_Perp` → `BTC-USDT`

## Support matrix

| Stream | Record (`read`) | Source fields → canonical fields |
|---|---|---|
| `v1.trade` | trade | `trade_id` / `price` / `size` / `is_taker_buyer` / `event_time` → trade_id / price / base_qty / side / event_ts_us |
| `v1.book.d` | orderbook (snapshot, changes) | `bids` / `asks` (`price`, `size`) / `sequence_number` / `prev_sequence_number` → bids / asks / seq_start, seq_end / seq_prev |
| `v1.ticker.d` | ticker | `last_price` / `last_size` / `best_bid_price` / `best_bid_size` / `best_ask_price` / `best_ask_size` / `open_price` / `high_price` / `low_price` → last_px / last_qty / bid_px / bid_qty / ask_px / ask_qty / open_24h / high_24h / low_24h |
| `v1.ticker.d` | derivative (mark_funding) | `mark_price` / `index_price` / `funding_interval_hours` / `next_funding_time` → mark_px / index_px / funding_interval_sec / next_funding_ts_us |
| `v1.ticker.d` | derivative (open_interest) | `open_interest` → open_interest_base |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798715570639,"us":1798715570639212,"v":"grvt","c":"perp1","m":{"stream":"v1.trade","selector":"AAOI_USDT_Perp@50","sequence_number":"0","feed":{"event_time":"1798704082306288461","instrument":"AAOI_USDT_Perp","is_taker_buyer":true,"size":"27.83","price":"29.71","mark_price":"29.690404496","index_price":"29.66381511","interest_rate":"0.0","forward_price":"0.0","trade_id":"247459181-1","venue":"ORDERBOOK","is_rpi":false},"prev_sequence_number":"0"}}
```

```json
{"record_type":"trade","exchange":"grvt","market_type":"perp","symbol":"AAOI-USDT","raw_symbol":"AAOI_USDT_Perp","recv_ts_ns":1798715570639212000,"event_ts_us":1798704082306288,"recv_seq":1,"sub_idx":0,"trade_id":"247459181-1","price":"29.71","base_qty":"27.83","quote_qty":"826.8293","side":1,"is_snapshot":true}
```

**perp · orderbook**

```json
{"r":1798715570868,"us":1798715570868630,"v":"grvt","c":"perp1","m":{"stream":"v1.book.d","selector":"BARD_USDT_Perp@100","sequence_number":"499014","feed":{"event_time":"1798715570900033582","instrument":"BARD_USDT_Perp","bids":[{"price":"0.10135","size":"0.0","num_orders":0}],"asks":[{"price":"0.10196","size":"0.0","num_orders":0}]},"prev_sequence_number":"499013"}}
```

```json
{"record_type":"orderbook","exchange":"grvt","market_type":"perp","symbol":"BARD-USDT","raw_symbol":"BARD_USDT_Perp","recv_ts_ns":1798715570868630000,"event_ts_us":1798715570900033,"recv_seq":4,"sub_idx":0,"is_snapshot":false,"seq_start":499014,"seq_end":499014,"seq_prev":499013,"bids":[["0.10135","0.0"]],"asks":[["0.10196","0.0"]]}
```

**perp · ticker**

```json
{"r":1798715571477,"us":1798715571477932,"v":"grvt","c":"perp1","m":{"stream":"v1.ticker.d","selector":"CC_USDT_Perp@500","sequence_number":"237961","feed":{"event_time":"1798715571500001476","instrument":"CC_USDT_Perp","mark_price":"0.105525199","mid_price":"0.10551","best_bid_price":"0.10549","best_bid_size":"98.0"},"prev_sequence_number":"237960"}}
```

```json
{"record_type":"ticker","exchange":"grvt","market_type":"perp","symbol":"CC-USDT","raw_symbol":"CC_USDT_Perp","recv_ts_ns":1798715571477932000,"event_ts_us":1798715571500001,"recv_seq":13,"sub_idx":0,"bid_px":"0.10549","bid_qty":"98.0","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1798715571477,"us":1798715571477956,"v":"grvt","c":"perp1","m":{"stream":"v1.ticker.d","selector":"COPPER_USDT_Perp@500","sequence_number":"193790","feed":{"event_time":"1798715571500001476","instrument":"COPPER_USDT_Perp","index_price":"6.001925533"},"prev_sequence_number":"193789"}}
```

```json
{"record_type":"derivative","exchange":"grvt","market_type":"perp","symbol":"COPPER-USDT","raw_symbol":"COPPER_USDT_Perp","recv_ts_ns":1798715571477956000,"event_ts_us":1798715571500001,"recv_seq":14,"sub_idx":1,"sub_event":"mark_funding","index_px":"6.001925533"}
```
<!-- /samples -->

## Collecting notes

- No account: connect to `wss://market-data.grvt.io/ws/full` and subscribe by JSON-RPC. One request may carry several selectors. A selector is `market@value`, and the value means something else for each stream: for trades the number of past trades sent at subscribing (50), for book changes the interval (100 ms), for the ticker the interval (500 ms).
- The market list is read once with `POST https://market-data.grvt.io/full/v1/all_instruments` (184 perpetuals).
- The documents give no limit for connections, subscriptions or message rates and no ping rule. 50 markets a socket (150 selectors, 50 a request) on 4 sockets were taken without a refusal.
- At subscribing, rows numbered 0 come first: for each market the last 50 trades, the whole book once and the whole ticker once. After that the number rises by one.
- `sequence_number` has a meaning only inside one subscription (stream and market) of one connection. After a reconnect the numbers are different.
- In a book change `size` `0.0` means that price level is gone.
- A ticker change carries only the fields that changed; a row may have three fields only.
- Times (`event_time`, `next_funding_time`) are nanoseconds.
- About 15 GB arrive a day (30 minutes scaled up to a day).

## Known limits

- `funding_rate` is not converted. The documents give its unit in two ways (centibeeps for the stream, percentage points for the REST endpoint) and which holds was not confirmed. The value is in the original rows.
- The 24-hour volume comes as taker buys and taker sells apart (`buy_volume_24h_b`, `sell_volume_24h_b`), and a change may carry one of them only, so `vol_24h_base` is left empty.
- A ticker record holds only the fields of its row. For the full state at a moment, carry the earlier values forward per market.
- The past trades sent at subscribing (number 0) are marked `is_snapshot: true`. After a reconnect the same trades come again.
- `is_rpi`, `venue`, and a trade row's `mark_price` and `index_price` are not in the records.
- Candles, the mini ticker and the snapshot streams (`v1.book.s`, `v1.ticker.s`) are not collected and have no parser.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| perpetual · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary grvt_perp_20261231T110000Z.jsonl
wsvault read grvt_perp_20261231T110000Z.jsonl --limit 5
```
