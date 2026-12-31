# Gate

Exchange name in archives and options: `gate` · Markets: spot, USDT perp

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `spot.trades`, `futures.trades` | trade |
| `*.book_ticker` | bbo |
| `spot.order_book`, `futures.order_book` | orderbook (snapshot) |
| `*.order_book_update` | orderbook (update; `full` = snapshot) |
| `spot.tickers` | ticker |
| `futures.tickers` | ticker + derivative + open interest |
| `*.candlesticks` | candle |
| `futures.public_liquidates` | derivative (liquidation) |
| `subscribe` replies, `*.pong` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `gate_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"time","time_ms","channel","event","result"}`; only `event` `update` / `all` carry data.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| spot `amount` | base_qty |
| futures `size` (signed contracts) | side from the sign; raw_contracts; base_qty = abs(size) × contract size |
| `id` / `create_time_ms` | trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` or `b` / `a` | levels (futures × contract size; contracts, `qty_contracts`, where the size is unknown) |
| `U` / `u` / `lastUpdateId` / `id` | seq_start / seq_end |

**ticker**

| Exchange field | Canonical field |
|---|---|
| spot `last`, `highest_bid`, `lowest_ask`, `high_24h`, `low_24h`, `base_volume`, `quote_volume` | ticker fields |
| futures `volume_24h_base` / `volume_24h_quote` | vol_24h_base / turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `mark_price` / `index_price` / `funding_rate` / `funding_rate_indicative` | mark_funding fields |
| `funding_interval` / `funding_next_apply` | funding_interval_sec / next_funding_ts_us |
| `total_size` | open_interest_base (× contract size) |

**candle**

| Exchange field | Canonical field |
|---|---|
| spot `a` / `v` | vol_base / turnover_quote |
| futures `v` / `a` | vol_base (× size) / turnover_quote |
| `w` | is_closed |

**bbo** (`*.book_ticker`)

| Exchange field | Canonical field |
|---|---|
| `s` | symbol |
| `b` / `B`, `a` / `A` | bid / ask; futures sizes are contracts × the confirmed size |
| `u` | update_id |
| `t` (ms) | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797432406906,"local_ts_us":1797432406906462,"m":{"time":1797432406,"time_ms":1797432406900,"channel":"futures.trades","event":"update","result":[{"id":943775203,"size":1,"create_time":1797432406,"create_time_ms":1797432406889,"price":"43549.6","contract":"BTC_USDT"}]}}
```

```json
{"record_type":"trade","exchange":"gate","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406906462000,"event_ts_us":1797432406889000,"recv_seq":10,"sub_idx":0,"trade_id":"943775203","price":"43549.6","base_qty":"0.0001","quote_qty":"4.35496","side":1,"is_snapshot":false,"raw_contracts":"1"}
```

**perp · bbo**

```json
{"r":1797432406913,"local_ts_us":1797432406913658,"m":{"time":1797432406,"time_ms":1797432406906,"channel":"futures.book_ticker","event":"update","result":{"t":1797432406900,"u":120725619993,"s":"ETH_USDT","b":"1344.9","B":3459,"a":"1344.91","A":3}}}
```

```json
{"record_type":"bbo","exchange":"gate","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432406913658000,"event_ts_us":1797432406900000,"recv_seq":14,"sub_idx":0,"bid_px":"1344.9","bid_qty":"34.59","ask_px":"1344.91","ask_qty":"0.03","mid_px":"1344.905","spread":"0.01","update_id":120725619993}
```

**perp · orderbook**

```json
{"r":1797432406948,"local_ts_us":1797432406948598,"m":{"time":1797432406,"time_ms":1797432406942,"channel":"futures.order_book","event":"all","result":{"t":1797432406941,"id":141381908806,"contract":"BTC_USDT","asks":[{"p":"43550","s":173},{"p":"43551","s":1},"… 18 more"],"bids":[{"p":"43549.9","s":12119},{"p":"43549.8","s":111},"… 18 more"],"l":"20"}}}
```

```json
{"record_type":"orderbook","exchange":"gate","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406948598000,"event_ts_us":1797432406941000,"recv_seq":16,"sub_idx":0,"is_snapshot":true,"seq_start":141381908806,"seq_end":141381908806,"bids":[["43549.9","1.2119"],["43549.8","0.0111"],"… 18 more"],"asks":[["43550","0.0173"],["43551","0.0001"],"… 18 more"]}
```

**perp · ticker**

```json
{"r":1797432407247,"local_ts_us":1797432407247244,"m":{"time":1797432407,"time_ms":1797432407241,"channel":"futures.tickers","event":"update","result":[{"contract":"BTC_USDT","last":"43555.1","change_percentage":"-3.4660","total_size":"783974420","volume_24h":"946045600","volume_24h_base":"94604.56","volume_24h_quote":"4120511070","volume_24h_settle":"4120511070","mark_price":"43548","funding_rate":"0.0000444","funding_rate_indicative":"0.0000444","funding_interval":28800,"funding_offset":0,"funding_next_apply":1797436800,"index_price":"43554.45","quanto_base_rate":"","low_24h":"43230.1","high_24h":"45866.8","price_type":"last","change_from":"24h","change_price":"-1563.8","t":1797432407174}]}}
```

```json
{"record_type":"ticker","exchange":"gate","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432407247244000,"event_ts_us":1797432407174000,"recv_seq":23,"sub_idx":0,"last_px":"43555.1","high_24h":"45866.8","low_24h":"43230.1","vol_24h_base":"94604.56","turnover_24h_quote":"4120511070","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1797432418283,"local_ts_us":1797432418283120,"m":{"time":1797432418,"time_ms":1797432418272,"channel":"futures.public_liquidates","event":"update","result":[{"contract":"ETH_USDT","price":"1349.9","time":1797432417808,"size":411}]}}
```

```json
{"record_type":"derivative","exchange":"gate","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432418283120000,"event_ts_us":1797432417808000,"recv_seq":28,"sub_idx":0,"sub_event":"liquidation","liq_side":-1,"liq_px":"1349.9","liq_base_qty":"4.11"}
```

**perp · candle**

```json
{"r":1797432407390,"local_ts_us":1797432407390297,"m":{"time":1797432407,"time_ms":1797432407384,"channel":"futures.candlesticks","event":"update","result":[{"t":1797432360,"c":"43553.6","h":"43554.9","l":"43491.7","o":"43511.4","a":"1925002.4807","n":"1m_BTC_USDT","w":false,"v":442378}]}}
```

```json
{"record_type":"candle","exchange":"gate","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432407390297000,"event_ts_us":1797432407384000,"recv_seq":25,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43511.4","high":"43554.9","low":"43491.7","close":"43553.6","vol_base":"44.2378","turnover_quote":"1925002.4807","is_closed":false}
```

**spot · trade**

```json
{"r":1797432406902,"local_ts_us":1797432406902528,"m":{"time":1797432406,"time_ms":1797432406894,"channel":"spot.trades","event":"update","result":{"id":241994867,"id_market":241994867,"create_time":1797432406,"create_time_ms":"1797432406894.258000","side":"buy","currency_pair":"BTC_USDT","amount":"0.0015","price":"43569.1","range":"241994867-241994867","stock":"BTC","money":"USDT","trade_mode":0}}}
```

```json
{"record_type":"trade","exchange":"gate","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406902528000,"event_ts_us":1797432406894258,"recv_seq":15,"sub_idx":0,"trade_id":"241994867","price":"43569.1","base_qty":"0.0015","quote_qty":"65.35365","side":1,"is_snapshot":false}
```

**spot · bbo**

```json
{"r":1797432406902,"local_ts_us":1797432406902513,"m":{"time":1797432406,"time_ms":1797432406894,"channel":"spot.book_ticker","event":"update","result":{"t":1797432406886,"u":42940100967,"s":"BTC_USDT","b":"43569","B":"0.016413","a":"43569.1","A":"0.003"}}}
```

```json
{"record_type":"bbo","exchange":"gate","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406902513000,"event_ts_us":1797432406886000,"recv_seq":14,"sub_idx":0,"bid_px":"43569","bid_qty":"0.016413","ask_px":"43569.1","ask_qty":"0.003","mid_px":"43569.05","spread":"0.1","update_id":42940100967}
```

**spot · orderbook**

```json
{"r":1797432406896,"local_ts_us":1797432406896689,"m":{"time":1797432406,"time_ms":1797432406863,"channel":"spot.order_book_update","event":"update","result":{"t":1797432406861,"l":"100","e":"depthUpdate","E":1797432406,"s":"BTC_USDT","U":42940100911,"u":42940100957,"b":[["43566.4","0"],["43565.2","0.082001"],"… 10 more"],"a":[["43569.6","0"],["43572.1","0"],"… 4 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"gate","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406896689000,"event_ts_us":1797432406861000,"recv_seq":10,"sub_idx":0,"is_snapshot":false,"depth_limit":100,"seq_start":42940100911,"seq_end":42940100957,"bids":[["43566.4","0"],["43565.2","0.082001"],"… 10 more"],"asks":[["43569.6","0"],["43572.1","0"],"… 4 more"]}
```

**spot · ticker**

```json
{"r":1797432406990,"local_ts_us":1797432406990202,"m":{"time":1797432406,"time_ms":1797432406984,"channel":"spot.tickers","event":"update","result":{"currency_pair":"BTC_USDT","last":"43569","lowest_ask":"43570","highest_bid":"43569.9","change_percentage":"-3.4704","base_volume":"20290.173166","quote_volume":"904967653.4567712","high_24h":"45866.6","low_24h":"43265.9"}}}
```

```json
{"record_type":"ticker","exchange":"gate","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432406990202000,"event_ts_us":1797432406984000,"recv_seq":22,"sub_idx":0,"last_px":"43569","bid_px":"43569.9","ask_px":"43570","high_24h":"45866.6","low_24h":"43265.9","vol_24h_base":"20290.173166","turnover_24h_quote":"904967653.4567712","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797432409987,"local_ts_us":1797432409987877,"m":{"time":1797432409,"time_ms":1797432409981,"channel":"spot.candlesticks","event":"update","result":{"t":"1797432360","v":"1003891.2847104","c":"43582.3","h":"43582.3","l":"43511","o":"43527.3","n":"1m_BTC_USDT","a":"23.057","w":false}}}
```

```json
{"record_type":"candle","exchange":"gate","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432409987877000,"event_ts_us":1797432409981000,"recv_seq":26,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43527.3","high":"43582.3","low":"43511","close":"43582.3","vol_base":"23.057","turnover_quote":"1003891.2847104","is_closed":false}
```
<!-- /samples -->

## Known limits

- Confirmed contract sizes: `BTC_USDT` 0.0001, `ETH_USDT` 0.01.
- The size of other contracts is not guessed. Trades have `raw_contracts` only, books are given in contracts, open interest and liquidation quantities are null. `futures.book_ticker` and `futures.candlesticks` give no record (counted as `rows_bad`). Every raw row is kept.
- Futures fills below one contract arrive as size 0: their quantity is null.
- Spot tickers send no open.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- Spot uses `wss://api.gateio.ws/ws/v4/`, futures `wss://fx-ws.gateio.ws/v4/ws/usdt`. The built-in collector asks for the trades of every spot pair and USDT perp.
- Book changes (`order_book_update`) are taken only for BTC, ETH, SOL and XRP_USDT. For the other spot pairs the 20-level snapshot `spot.order_book` is taken, and one a minute is kept for each symbol. The books of the other futures are not taken.
- The futures server closes the connection when the whole books of every contract are asked for (2026-12-28).
- Tickers and candles are taken for BTC only. `futures.public_liquidates` with `!all` brings the liquidations of all contracts.
- A futures connection holds 100 contracts, asked for 0.15 s apart; a spot connection holds 200 pairs, 0.05 s apart. No limit on subscriptions was found in the documentation.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- A level of a futures book is an object `{"p","s"}`, not an array.

## History

- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week. wsvault asks for a period of 900 candles at a time. With less than 0.5 s between requests the connection is cut.
- `download.gatedata.org` also holds files: spot 1-minute candles, spot trades and futures funding rates by month, spot and futures order books by hour.
- The side of downloaded spot trades is 1 = buy, 2 = sell: 19 trades of 2026-11-30 matched `side` of `/api/v4/spot/trades` by trade id. The spot order book files are the reverse: 1 = ask, 2 = bid.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 33% | 20% | 100% | 20% | 4.8% | 3.6% | 3.6% | 9.1× smaller |
| spot, order book | 60.5 MB | 40% | 26% | 100% | 26% | 5.3% | 4.2% | 4.2% | 9.5× smaller |
| spot, trades | 38.7 MB | 18% | 10% | 100% | 9.6% | 3.8% | 2.6% | 2.6% | 7.1× smaller |
| **perpetual, all channels** | 100.0 MB | 19% | 11% | 100% | 10% | 2.8% | 2.2% | 2.2% | 8.6× smaller |
| perpetual, order book | 35.7 MB | 23% | 14% | 100% | 14% | 4.0% | 3.4% | 3.4% | 6.9× smaller |
| perpetual, trades | 62.4 MB | 15% | 8.2% | 100% | 7.9% | 1.9% | 1.4% | 1.4% | 10× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 32.9 | 0.23 | 125 | 0.08 | 348 |
| Parquet zstd | 20.3 | 0.40 | 125 | 0.12 | 333 |
| WSVault level 1 | 100 | 1.1 | 272 | 0.46 | 205 |
| WSVault level 2 | 20.2 | 2.2 | 212 | 0.54 | 223 |
| WSVault level 3 | 4.76 | 9.4 | 478 | 1.00 | 433 |
| WSVault level 4 | 3.61 | 12.3 | 325 | 0.91 | 274 |
| WSVault level 5 | 3.61 | 47.0 | 327 | 0.86 | 273 |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 19.3 | 0.21 | 163 | 0.07 | 267 |
| Parquet zstd | 10.7 | 0.35 | 164 | 0.13 | 255 |
| WSVault level 1 | 100 | 1.2 | 267 | 0.86 | 205 |
| WSVault level 2 | 10.4 | 2.2 | 230 | 0.95 | 226 |
| WSVault level 3 | 2.84 | 5.6 | 427 | 0.79 | 358 |
| WSVault level 4 | 2.24 | 6.6 | 284 | 0.91 | 252 |
| WSVault level 5 | 2.20 | 20.0 | 298 | 0.67 | 234 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack gate_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o gate.wsvault
wsvault read --summary gate.wsvault
wsvault read gate.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("gate.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('gate.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
