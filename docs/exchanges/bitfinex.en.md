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

This exchange has more than one version of its feed. The same kind of record is shown for each.

**perp · trade · recorded before 0.8.0**

```json
{"r":1797432407191,"local_ts_us":1797432407191696,"m":[510317,"te",[2031777060,1797432407077,0.01,1346.3]]}
```

```json
{"record_type":"trade","exchange":"bitfinex","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"tETHF0:USTF0","recv_ts_ns":1797432407191696000,"event_ts_us":1797432407077000,"recv_seq":16,"sub_idx":0,"trade_id":"2031777060","price":"1346.3","base_qty":"0.01","quote_qty":"13.463","side":1,"is_snapshot":false}
```

**perp · orderbook · recorded before 0.8.0**

```json
{"r":1797432408485,"local_ts_us":1797432408485017,"m":[510315,[43592,0,1]]}
```

```json
{"record_type":"orderbook","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1797432408485017000,"event_ts_us":1797432408485017,"recv_seq":29,"sub_idx":0,"is_snapshot":false,"bids":[["43592","0"]],"asks":[]}
```

**perp · ticker · recorded before 0.8.0**

```json
{"r":1797432407074,"local_ts_us":1797432407074802,"m":[510314,[43554,14.86404984,43578,35.62102434,-1619,-0.03583682,43558,2433.75207403,45881,43278,1562164542332]]}
```

```json
{"record_type":"ticker","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1797432407074802000,"event_ts_us":1797432407074802,"recv_seq":2,"sub_idx":0,"last_px":"43558","bid_px":"43554","bid_qty":"14.86404984","ask_px":"43578","ask_qty":"35.62102434","open_24h":"45177","high_24h":"45881","low_24h":"43278","vol_24h_base":"2433.75207403","window_type":"rolling_24h"}
```

**perp · derivative · recorded before 0.8.0**

```json
{"r":1797432407075,"local_ts_us":1797432407075736,"m":[2506,[["pos",196060209,1797431172040,null,"tETHF0:USTF0",7.91024115,1367.6,null,1,1,null,1344.3]]]}
```

```json
{"record_type":"derivative","exchange":"bitfinex","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"tETHF0:USTF0","recv_ts_ns":1797432407075736000,"event_ts_us":1797431172040000,"recv_seq":10,"sub_idx":0,"sub_event":"liquidation","liq_side":1,"liq_px":"1344.3","liq_base_qty":"7.91024115"}
```

**perp · candle · recorded before 0.8.0**

```json
{"t":1797467267696098,"v":"bitfinex","s":"btc","p":"[463105,[1797467160000,43910,43941,43951,43910,0.7782222]]"}
```

```json
{"record_type":"candle","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1797467267696098000,"event_ts_us":1797467267696098,"recv_seq":30,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797467160000000,"open":"43910","high":"43951","low":"43910","close":"43941","vol_base":"0.7782222"}
```

**spot · trade · recorded before 0.8.0**

```json
{"t":1797467267764104,"v":"bitfinex","s":"btc","p":"[455625,\"te\",[2031967646,1797467267633,-0.00182124,43926]]"}
```

```json
{"record_type":"trade","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"tBTCUST","recv_ts_ns":1797467267764104000,"event_ts_us":1797467267633000,"recv_seq":32,"sub_idx":0,"trade_id":"2031967646","price":"43926","base_qty":"0.00182124","quote_qty":"79.99978824","side":-1,"is_snapshot":false}
```

**spot · orderbook · recorded before 0.8.0**

```json
{"t":1797467268360925,"v":"bitfinex","s":"btc","p":"[458550,[43950,0,1]]"}
```

```json
{"record_type":"orderbook","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USD","raw_symbol":"tBTCUSD","recv_ts_ns":1797467268360925000,"event_ts_us":1797467268360925,"recv_seq":53,"sub_idx":0,"is_snapshot":false,"bids":[["43950","0"]],"asks":[]}
```

**spot · ticker · recorded before 0.8.0**

```json
{"t":1797467267152089,"v":"bitfinex","s":"btc","p":"[463102,[34214,6.6830989,34611,0.02204063,-400,-0.01149029,34412,0.04636,35216,33432,1522334457000]]"}
```

```json
{"record_type":"ticker","exchange":"bitfinex","market_type":"spot","symbol":"BTC-GBP","raw_symbol":"tBTCGBP","recv_ts_ns":1797467267152089000,"event_ts_us":1797467267152089,"recv_seq":12,"sub_idx":0,"last_px":"34412","bid_px":"34214","bid_qty":"6.6830989","ask_px":"34611","ask_qty":"0.02204063","open_24h":"34812","high_24h":"35216","low_24h":"33432","vol_24h_base":"0.04636","window_type":"rolling_24h"}
```

**spot · candle · recorded before 0.8.0**

```json
{"t":1797467267297949,"v":"bitfinex","s":"btc","p":"[463104,[[1797467220000,43951,43949,43951,43938,0.12795726999999998],[1797467160000,43950,43947,4396… (12569 characters)"}
```

```json
{"record_type":"candle","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USD","raw_symbol":"tBTCUSD","recv_ts_ns":1797467267297949000,"event_ts_us":1797467267297949,"recv_seq":25,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797467220000000,"open":"43951","high":"43951","low":"43938","close":"43949","vol_base":"0.12795726999999998"}
```

**perp · trade · since 0.8.0**

```json
{"r":1798616119301,"us":1798616119301818,"v":"bitfinex","c":"trades:tZECF0:USTF0","m":[1061647,"te",[2036858115,1798616119169,10,941]]}
```

```json
{"record_type":"trade","exchange":"bitfinex","market_type":"perp","symbol":"ZEC-USDT","raw_symbol":"tZECF0:USTF0","recv_ts_ns":1798616119301818000,"event_ts_us":1798616119169000,"recv_seq":0,"sub_idx":0,"trade_id":"2036858115","price":"941","base_qty":"10","quote_qty":"9410","side":1,"is_snapshot":false}
```

**perp · orderbook · since 0.8.0**

```json
{"r":1798615569292,"us":1798615569292710,"v":"bitfinex","c":"book:tBTCF0:USTF0","m":[1126728,[48604,0,1]]}
```

```json
{"record_type":"orderbook","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1798615569292710000,"event_ts_us":1798615569292710,"recv_seq":1,"sub_idx":0,"is_snapshot":false,"bids":[["48604","0"]],"asks":[]}
```

**perp · ticker · since 0.8.0**

```json
{"r":1798617122177,"us":1798617122177392,"v":"bitfinex","c":"ticker:tBTCF0:USTF0","m":[1162610,[48638,11.93088596,48647,10.838741,43,0.00088465,48650,431.057673,48908,47717,1562164542332]]}
```

```json
{"record_type":"ticker","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1798617122177392000,"event_ts_us":1798617122177392,"recv_seq":2,"sub_idx":0,"last_px":"48650","bid_px":"48638","bid_qty":"11.93088596","ask_px":"48647","ask_qty":"10.838741","open_24h":"48607","high_24h":"48908","low_24h":"47717","vol_24h_base":"431.057673","window_type":"rolling_24h"}
```

**perp · derivative · since 0.8.0**

```json
{"r":1798617616508,"us":1798617616508651,"v":"bitfinex","c":"status:liq:global","m":[2845,[["pos",178485971,1798617616296,null,"tZECF0:USTF0",60,61.61572893,null,0,1,null,null]]]}
```

```json
{"record_type":"derivative","exchange":"bitfinex","market_type":"perp","symbol":"ZEC-USDT","raw_symbol":"tZECF0:USTF0","recv_ts_ns":1798617616508651000,"event_ts_us":1798617616296000,"recv_seq":4,"sub_idx":0,"sub_event":"liquidation","liq_side":1,"liq_base_qty":"60"}
```

**perp · candle · since 0.8.0**

```json
{"r":1798615864621,"us":1798615864621033,"v":"bitfinex","c":"candles:trade:1m:tBTCF0:USTF0","m":[1162611,[1798615860000,48547,48534,48547,48534,0.2]]}
```

```json
{"record_type":"candle","exchange":"bitfinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"tBTCF0:USTF0","recv_ts_ns":1798615864621033000,"event_ts_us":1798615864621033,"recv_seq":3,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1798615860000000,"open":"48547","high":"48547","low":"48534","close":"48534","vol_base":"0.2"}
```

**spot · trade · since 0.8.0**

```json
{"r":1798617923966,"us":1798617923966316,"v":"bitfinex","c":"trades:tBTCUSD","m":[7639,"te",[2036859885,1798617923860,0.02,48655]]}
```

```json
{"record_type":"trade","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USD","raw_symbol":"tBTCUSD","recv_ts_ns":1798617923966316000,"event_ts_us":1798617923860000,"recv_seq":0,"sub_idx":0,"trade_id":"2036859885","price":"48655","base_qty":"0.02","quote_qty":"973.1","side":1,"is_snapshot":false}
```

**spot · orderbook · since 0.8.0**

```json
{"r":1798615567271,"us":1798615567271365,"v":"bitfinex","c":"book:tBTCUSD","m":[985484,[48588,0,1]]}
```

```json
{"record_type":"orderbook","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USD","raw_symbol":"tBTCUSD","recv_ts_ns":1798615567271365000,"event_ts_us":1798615567271365,"recv_seq":1,"sub_idx":0,"is_snapshot":false,"bids":[["48588","0"]],"asks":[]}
```

**spot · ticker · since 0.8.0**

```json
{"r":1798615831166,"us":1798615831166224,"v":"bitfinex","c":"ticker:tBTCEUR","m":[1063583,[45501,6.98467127,45644,7.05192,-65,-0.0014216,45658,8.04329533,45831,44783,1495181781000]]}
```

```json
{"record_type":"ticker","exchange":"bitfinex","market_type":"spot","symbol":"BTC-EUR","raw_symbol":"tBTCEUR","recv_ts_ns":1798615831166224000,"event_ts_us":1798615831166224,"recv_seq":2,"sub_idx":0,"last_px":"45658","bid_px":"45501","bid_qty":"6.98467127","ask_px":"45644","ask_qty":"7.05192","open_24h":"45723","high_24h":"45831","low_24h":"44783","vol_24h_base":"8.04329533","window_type":"rolling_24h"}
```

**spot · candle · since 0.8.0**

```json
{"r":1798616106605,"us":1798616106605442,"v":"bitfinex","c":"candles:trade:1m:tBTCUSD","m":[1085801,[1798616100000,48523,48523,48523,48523,0.00102]]}
```

```json
{"record_type":"candle","exchange":"bitfinex","market_type":"spot","symbol":"BTC-USD","raw_symbol":"tBTCUSD","recv_ts_ns":1798616106605442000,"event_ts_us":1798616106605442,"recv_seq":3,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1798616100000000,"open":"48523","high":"48523","low":"48523","close":"48523","vol_base":"0.00102"}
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
| **spot, all channels** | 45.3 MB | 17% | 9.1% | 100% | 9.6% | 4.8% | 3.4% | 3.2% | 5.0× smaller |
| spot, order book | 43.0 MB | 16% | 8.3% | 100% | 9.1% | 4.2% | 3.1% | 3.1% | 5.0× smaller |
| spot, trades | 1.19 MB | 37% | 24% | 100% | 21% | 13% | 8.4% | 8.4% | 4.3× smaller |
| **perpetual, all channels** | 11.8 MB | 16% | 9.6% | 100% | 9.8% | 4.9% | 3.7% | 3.7% | 4.3× smaller |
| perpetual, order book | 10.4 MB | 12% | 7.6% | 100% | 8.7% | 3.9% | 3.1% | 3.1% | 4.0× smaller |

Time and memory for the 45.3 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 7.66 | 0.07 | 103 | 0.02 | 229 |
| Parquet zstd | 4.11 | 0.09 | 105 | 0.04 | 191 |
| WSVault level 1 | 45.3 | 0.42 | 173 | 0.22 | 130 |
| WSVault level 2 | 4.37 | 0.80 | 125 | 0.19 | 137 |
| WSVault level 3 | 2.16 | 2.0 | 311 | 0.34 | 220 |
| WSVault level 4 | 1.52 | 4.7 | 334 | 0.34 | 190 |
| WSVault level 5 | 1.47 | 13.0 | 343 | 0.33 | 172 |

Time and memory for the 11.8 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 1.85 | 0.02 | 74 | 0.01 | 138 |
| Parquet zstd | 1.13 | 0.03 | 79 | 0.01 | 141 |
| WSVault level 1 | 11.8 | 0.25 | 66 | 0.05 | 57 |
| WSVault level 2 | 1.16 | 0.31 | 54 | 0.08 | 48 |
| WSVault level 3 | 0.57 | 0.64 | 136 | 0.11 | 88 |
| WSVault level 4 | 0.43 | 4.9 | 148 | 0.09 | 70 |
| WSVault level 5 | 0.43 | 5.0 | 159 | 0.06 | 70 |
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
