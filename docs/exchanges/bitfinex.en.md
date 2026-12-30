# Bitfinex

Exchange name in archives and options: `bitfinex` · Markets: spot, perps (`F0`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades` (`te`, snapshots) | trade |
| `trades` `tu` | not normalized (raw kept losslessly) · the same trade again |
| `ticker` | ticker |
| `book` | orderbook (snapshot / update) |
| `candles` | candle |
| `status` `deriv:*` | derivative (mark price, open interest) |
| `status` `liq:global` | derivative (liquidation) |
| `hb`, `cs`, `event` rows | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 80,000 rows, 1,233 not normalized: trade updates `tu` 713, heartbeats `hb` 453, `pong` 50, `subscribed` 17.

## Collection and envelope

- File name: `bitfinex_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Data rows are `[chanId, payload]` and name no symbol. Since 0.8.0 the collector writes the channel and symbol into `c` of every row: `trades:tBTCUSD`, `book:tBTCF0:USTF0`, `candles:trade:1m:tBTCUSD`, `status:liq:global`. The subscription replies are not stored.
- Earlier files have only the connection's name in `c` (`s` in the old envelope); the channel comes from their `{"event":"subscribed","chanId",..}` rows. They are read as before. Rows of a file without the replies are `unknown`.
- `tBTCUSD` becomes `BTC-USD`; `UST` (Tether) becomes `USDT`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `[ID, MTS, AMOUNT, PRICE]` | trade_id, event_ts_us, base_qty = abs(AMOUNT), side = sign, price |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `[BID, BID_SIZE, ASK, ASK_SIZE, CHANGE, _, LAST, VOLUME, HIGH, LOW]` | ticker fields; open_24h = LAST − CHANGE |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `[PRICE, COUNT, AMOUNT]` | a level; AMOUNT > 0 bid, < 0 ask; COUNT 0 deletes |

**derivative**

| Exchange field | Canonical field |
|---|---|
| status `[14]` / `[7]` / `[17]` | mark_px / next_funding_ts_us / open_interest_base |
| liquidation `[5]` / `[11]` | liq_side and liq_base_qty / liq_px |

**candle** (`candles`, key `trade:1m:tBTCUSD`)

| Exchange field | Canonical field |
|---|---|
| key `trade:INTERVAL:SYMBOL` | interval / interval_sec, symbol |
| `[MTS, OPEN, CLOSE, HIGH, LOW, VOLUME]` | open_ts_us, open, close, high, low, vol_base |
| — | turnover_quote, trade_count, is_closed `null`; a snapshot array gives one record per candle |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797432407191,"local_ts_us":1797432407191696,"m":[510317,"te",[2031777060,1797432407077,0.01,1346.3]]}
```

```json
{"record_type":"trade","exchange":"bitfinex","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"tETHF0:USTF0","recv_ts_ns":1797432407191696000,"event_ts_us":1797432407077000,"recv_seq":16,"sub_idx":0,"trade_id":"2031777060","price":"1346.3","base_qty":"0.01","quote_qty":"13.463","side":1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1797432408485,"local_ts_us":1797432408485017,"m":[510315,[43592,0,1]]}
```

```json
{"record_type":"orderbook","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1797432408485017000,"event_ts_us":1797432408485017,"recv_seq":29,"sub_idx":0,"is_snapshot":false,"bids":[["43592","0"]],"asks":[]}
```

**perp · ticker**

```json
{"r":1797432407074,"local_ts_us":1797432407074802,"m":[510314,[43554,14.86404984,43578,35.62102434,-1619,-0.03583682,43558,2433.75207403,45881,43278,1562164542332]]}
```

```json
{"record_type":"ticker","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1797432407074802000,"event_ts_us":1797432407074802,"recv_seq":2,"sub_idx":0,"last_px":"43558","bid_px":"43554","bid_qty":"14.86404984","ask_px":"43578","ask_qty":"35.62102434","open_24h":"45177","high_24h":"45881","low_24h":"43278","vol_24h_base":"2433.75207403","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1797432407075,"local_ts_us":1797432407075736,"m":[2506,[["pos",196060209,1797431172040,null,"tETHF0:USTF0",7.91024115,1367.6,null,1,1,null,1344.3]]]}
```

```json
{"record_type":"derivative","exchange":"bitfinex","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"tETHF0:USTF0","recv_ts_ns":1797432407075736000,"event_ts_us":1797431172040000,"recv_seq":10,"sub_idx":0,"sub_event":"liquidation","liq_side":1,"liq_px":"1344.3","liq_base_qty":"7.91024115"}
```

**perp · candle**

```json
{"t":1797467267696098,"v":"bitfinex","s":"btc","p":"[463105,[1797467160000,43910,43941,43951,43910,0.7782222]]"}
```

```json
{"record_type":"candle","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1797467267696098000,"event_ts_us":1797467267696098,"recv_seq":30,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797467160000000,"open":"43910","high":"43951","low":"43910","close":"43941","vol_base":"0.7782222"}
```

**spot · trade**

```json
{"t":1797467267764104,"v":"bitfinex","s":"btc","p":"[455625,\"te\",[2031967646,1797467267633,-0.00182124,43926]]"}
```

```json
{"record_type":"trade","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"tBTCUST","recv_ts_ns":1797467267764104000,"event_ts_us":1797467267633000,"recv_seq":32,"sub_idx":0,"trade_id":"2031967646","price":"43926","base_qty":"0.00182124","quote_qty":"79.99978824","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"t":1797467268360925,"v":"bitfinex","s":"btc","p":"[458550,[43950,0,1]]"}
```

```json
{"record_type":"orderbook","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USD","raw_symbol":"tBTCUSD","recv_ts_ns":1797467268360925000,"event_ts_us":1797467268360925,"recv_seq":53,"sub_idx":0,"is_snapshot":false,"bids":[["43950","0"]],"asks":[]}
```

**spot · ticker**

```json
{"t":1797467267152089,"v":"bitfinex","s":"btc","p":"[463102,[34214,6.6830989,34611,0.02204063,-400,-0.01149029,34412,0.04636,35216,33432,1522334457000]]"}
```

```json
{"record_type":"ticker","exchange":"bitfinex","market_type":"spot","symbol":"BTC-GBP","raw_symbol":"tBTCGBP","recv_ts_ns":1797467267152089000,"event_ts_us":1797467267152089,"recv_seq":12,"sub_idx":0,"last_px":"34412","bid_px":"34214","bid_qty":"6.6830989","ask_px":"34611","ask_qty":"0.02204063","open_24h":"34812","high_24h":"35216","low_24h":"33432","vol_24h_base":"0.04636","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"t":1797467267297949,"v":"bitfinex","s":"btc","p":"[463104,[[1797467220000,43951,43949,43951,43938,0.12795726999999998],[1797467160000,43950,43947,4396… (12569 characters)"}
```

```json
{"record_type":"candle","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USD","raw_symbol":"tBTCUSD","recv_ts_ns":1797467267297949000,"event_ts_us":1797467267297949,"recv_seq":25,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797467220000000,"open":"43951","high":"43951","low":"43938","close":"43949","vol_base":"0.12795726999999998"}
```
<!-- /samples -->

## Known limits

- The funding fields of `status` (accrued or current) are not mapped: the data does not settle them.
- Tickers carry no exchange time: `event_ts_us` is the receive time.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://api-pub.bitfinex.com/ws/2`. The collector sends a ping every 25 seconds.

| Channel | Symbols |
|---|---|
| `trades` | every spot pair (196) and every perp (94), 2026-12-29 |
| `book` (25 levels), `ticker` | spot tBTCUSD, tBTCEUR, tBTCGBP, tBTCUST and the perp tBTCF0:USTF0 |
| 1-minute `candles` | tBTCUSD, tBTCF0:USTF0 |
| `status` `liq:global` | all liquidations |

- `status` `deriv:*` can be read, but the collector does not ask for it.
- The documented limits are 20 new connections a minute and 25 channels a connection. In practice 290 channels, 30 on each of ten connections, were all accepted (2026-12-29). The collector puts 30 on a connection and opens connections 3.5 seconds apart.
- The book is whole only once, then comes as changes.
- `liq:global` can be silent. Once no row came for 90 seconds (2026-12-27).

Traps in the data:

- A channel number (`chanId`) belongs to one connection. Tell symbols apart by `c`, not by the number.
- Files from before 0.8.0 begin with the subscription replies again, with the time they were first received. Leave these rows out when working out the time range of a file.
- Heartbeats (`hb`) come every 15 seconds on each channel. The collector does not store them.
- Past trades come first after subscribing. They have `is_snapshot` true.
- A candle is ordered open, close, high, low, which is not the usual order.
- Prices of 1-minute candles all matched the trades, but volumes matched in only 83.05–88.18% of cases (sample of 2026-12-24).

## History

- Spot and perp candles: 1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w and 1M. One answer gives 1,000, oldest first. WSVault asks from 2013-04-01 on.
- Asking too often brings 429 (seen 2026-12-26), so WSVault leaves 2.2 seconds between requests. The documents say 10–90 requests a minute, depending on the kind.
- The answer does not name the symbol. Only the file name does. A perp is written there as `BTCF0_USTF0`.
- Past sizes of margin longs and shorts are available too (`pos.size` of `stats1`). `tickers?symbols=ALL` gives only the values of the moment.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-30. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 22% | 13% | 100% | 12% | 5.7% | 4.8% | 4.7% | 4.7× smaller |
| spot, messages without records | 67.1 MB | 22% | 13% | 100% | 12% | 5.7% | 4.8% | 4.7% | 4.7× smaller |
| **perpetual, all channels** | 61.5 MB | 21% | 13% | 100% | 12% | 6.0% | 5.0% | 4.8% | 4.2× smaller |
| perpetual, order book | 22.0 MB | 20% | 12% | 100% | 11% | 5.3% | 4.3% | 4.3% | 4.6× smaller |
| perpetual, messages without records | 39.2 MB | 21% | 13% | 100% | 12% | 6.1% | 5.1% | 4.9% | 4.2× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 15.1 | 0.13 | 130 | 0.05 | 312 |
| Parquet zstd | 8.79 | 0.17 | 139 | 0.08 | 305 |
| WSVault level 1 | 67.1 | 0.59 | 223 | 0.34 | 140 |
| WSVault level 2 | 8.02 | 1.1 | 163 | 0.58 | 254 |
| WSVault level 3 | 3.83 | 4.1 | 364 | 0.69 | 297 |
| WSVault level 4 | 3.20 | 8.8 | 342 | 0.72 | 293 |
| WSVault level 5 | 3.12 | 42.5 | 396 | 0.77 | 297 |

Time and memory for the 61.5 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 13.0 | 0.16 | 124 | 0.07 | 335 |
| Parquet zstd | 7.83 | 0.26 | 128 | 0.11 | 310 |
| WSVault level 1 | 61.5 | 0.77 | 150 | 0.47 | 135 |
| WSVault level 2 | 7.15 | 1.3 | 117 | 0.62 | 178 |
| WSVault level 3 | 3.69 | 5.1 | 327 | 0.84 | 271 |
| WSVault level 4 | 3.05 | 11.5 | 365 | 0.94 | 246 |
| WSVault level 5 | 2.95 | 52.7 | 366 | 0.92 | 250 |
<!-- /size-table -->

## Examples

```sh
wsvault pack bitfinex_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitfinex.wsvault
wsvault read --summary bitfinex.wsvault
wsvault read bitfinex.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitfinex.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitfinex.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
