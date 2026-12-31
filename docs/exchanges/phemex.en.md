# Phemex

Exchange name in archives and options: `phemex` · Markets: spot (scaled integers), USDT perps (real values, `_p` channels), coin-margined perps (24-hour figures; trades and book of `BTCUSD`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| spot `trades`, perp `trades_p` | trade |
| spot `book`, perp `orderbook_p` | orderbook |
| spot `kline`, perp `kline_p` | candle |
| `spot_market24h` (USDT symbols) | ticker |
| `perp_market24h_pack_p` | ticker + derivative |
| `market24h` (coin-margined perps) | ticker + derivative |
| `trades` of `BTCUSD` (coin-margined) | trade · the quantity is an amount in USD (`quote_qty`, `raw_contracts`), no base quantity |
| `book` of `BTCUSD` (coin-margined) | orderbook · `qty_quote` |
| `trades`, `book` of other coin-margined perps | not normalized (raw kept losslessly) · no scale in the row |
| `tick_p` (`.M<SYM>`) | derivative (mark price) |
| `result` / `error` replies | not normalized (raw kept losslessly) |

## Collection and envelope

- File name: `phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Spot values are scaled integers (`Ep`, `Ev`); the scale comes from the row (`priceScale`, `qtyScale`, `valueScale`) or a known symbol.
- The 24-hour pack sends its 14 field names only once after connecting. A file begun in the middle of a connection does not have them; its rows are then read in the known order if they have 14 values.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `[ts_ns, side, price, qty]` | event_ts_us, side, price, base_qty; trade_id `{ts_ns}_{i}` (none is sent) |
| `BTCUSD` `[ts_ns, side, priceEp, qty]` | price is `priceEp` divided by 10,000; `qty` (contracts of 1 USD) → quote_qty and raw_contracts; base_qty `null` |

**ticker and derivative (pack)**

| Exchange field | Canonical field |
|---|---|
| `lastRp`, `bidRp`, `askRp`, `openRp`, `highRp`, `lowRp`, `volumeRq`, `turnoverRv` | ticker fields |
| `markRp`, `indexRp`, `fundingRateRr`, `predFundingRateRr` | derivative fields |

**ticker and derivative (`market24h`)**

| Exchange field | Canonical field |
|---|---|
| `close`, `open`, `high`, `low` | ticker prices (divided by 10,000) |
| `volume` / `turnover` | turnover_24h_quote (USD) / vol_24h_base (divided by 100,000,000) |
| `markPrice` / `indexPrice` | mark_px / index_px (divided by 10,000) |
| `fundingRate` / `predFundingRate` | funding_rate / next_funding_rate (divided by 100,000,000) |
| `openInterest` | open_interest_quote (USD) |

**candle**

| Exchange field | Canonical field |
|---|---|
| `[ts, interval, lastClose, open, high, low, close, volume, turnover]` | candle fields |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| spot `book` `bids` / `asks` `[priceEp, qtyEv]` | levels divided by `priceScale` / `qtyScale` |
| perp `orderbook_p` `bids` / `asks` `[price, qty]` | levels (real values) |
| `BTCUSD` `book` `bids` / `asks` `[priceEp, qty]` | price divided by 10,000; the quantity in USD as `qty_quote` (0 removes the price) |
| `type` `snapshot` / `incremental`, `depth` | is_snapshot, depth_limit (snapshots) |
| `sequence` | seq_start = seq_end |
| `timestamp` | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797432414889,"local_ts_us":1797432414889304,"m":{"dts":1797432414831335323,"mts":1797432414830615552,"sequence":74015034425,"symbol":"BTCUSDT","trades_p":[[1797432414826290954,"Buy","43578.8","0.1"]],"type":"incremental"}}
```

```json
{"record_type":"trade","exchange":"phemex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797432414889304000,"event_ts_us":1797432414826290,"recv_seq":20,"sub_idx":0,"trade_id":"1797432414826290954_0","price":"43578.8","base_qty":"0.1","quote_qty":"4357.88","side":1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1797432407430,"local_ts_us":1797432407430505,"m":{"depth":30,"dts":1797432407114337065,"mts":1797432407112843498,"orderbook_p":{"asks":[["43559.1","5.014"],["43563.4","0.094"],["43598.2","0"]],"bids":[["43554.6","0"],["43538.2","0.803"],"… 4 more"]},"sequence":74015025045,"symbol":"BTCUSDT","timestamp":1797432407108494776,"type":"incremental"}}
```

```json
{"record_type":"orderbook","exchange":"phemex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797432407430505000,"event_ts_us":1797432407108494,"recv_seq":9,"sub_idx":0,"is_snapshot":false,"seq_start":74015025045,"seq_end":74015025045,"bids":[["43554.6","0"],["43538.2","0.803"],"… 4 more"],"asks":[["43559.1","5.014"],["43563.4","0.094"],["43598.2","0"]]}
```

**perp · ticker**

```json
{"r":1797432413379,"local_ts_us":1797432413379750,"m":{"data":[["ANTUSDT","127.97","135.16","126.68","132.92","19458.75","2565831.5952","17941.09","132.986","132.92","0","0","132.91","133.07"],["PATHUSDT","9.19","9.26","8.91","9.02","2196.05","19928.7343","69200.57","8.9749","8.97","0","0","8.96","9.01"],"… 130 more"],"method":"perp_market24h_pack_p.update","timestamp":1797432413337818938,"type":"incremental"}}
```

```json
{"record_type":"ticker","exchange":"phemex","market_type":"perp","symbol":"ANT-USDT","raw_symbol":"ANTUSDT","recv_ts_ns":1797432413379750000,"event_ts_us":1797432413337818,"recv_seq":19,"sub_idx":0,"last_px":"132.92","bid_px":"132.91","ask_px":"133.07","open_24h":"127.97","high_24h":"135.16","low_24h":"126.68","vol_24h_base":"19458.75","turnover_24h_quote":"2565831.5952","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1797432407430,"local_ts_us":1797432407430589,"m":{"tick_p":{"last":"43556.3","symbol":".MBTCUSDT","timestamp":1797432406964065119}}}
```

```json
{"record_type":"derivative","exchange":"phemex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797432407430589000,"event_ts_us":1797432406964065,"recv_seq":10,"sub_idx":0,"sub_event":"mark_funding","mark_px":"43556.3"}
```

**perp · candle**

```json
{"r":1797432407429,"local_ts_us":1797432407429918,"m":{"dts":1797432400385864531,"kline_p":[[1797432360,60,"43515.7","43511.1","43553.4","43497.1","43527.8","1.117","48620.9198"]],"mts":1797432400384275421,"sequence":74015014852,"symbol":"BTCUSDT","type":"incremental"}}
```

```json
{"record_type":"candle","exchange":"phemex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797432407429918000,"event_ts_us":1797432407429918,"recv_seq":6,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43511.1","high":"43553.4","low":"43497.1","close":"43527.8","vol_base":"1.117","turnover_quote":"48620.9198"}
```

**spot · trade**

```json
{"r":1797432411363,"local_ts_us":1797432411363165,"m":{"sequence":41191254550,"symbol":"sBTCUSDT","trades":[[1797432411270062301,"Sell",4358051000000,6238100]],"type":"incremental"}}
```

```json
{"record_type":"trade","exchange":"phemex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"sBTCUSDT","recv_ts_ns":1797432411363165000,"event_ts_us":1797432411270062,"recv_seq":14,"sub_idx":0,"trade_id":"1797432411270062301_0","price":"43580.51","base_qty":"0.062381","quote_qty":"2718.59579431","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797432407449,"local_ts_us":1797432407449929,"m":{"book":{"asks":[[4359709000000,0],[4363919000000,445640100]],"bids":[]},"depth":30,"sequence":41191253882,"symbol":"sBTCUSDT","timestamp":1797432407112390354,"type":"incremental"}}
```

```json
{"record_type":"orderbook","exchange":"phemex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"sBTCUSDT","recv_ts_ns":1797432407449929000,"event_ts_us":1797432407112390,"recv_seq":11,"sub_idx":0,"is_snapshot":false,"seq_start":41191253882,"seq_end":41191253882,"bids":[],"asks":[["43597.09","0"],["43639.19","4.456401"]]}
```

**spot · ticker**

```json
{"r":1797432407442,"local_ts_us":1797432407442172,"m":{"spot_market24h":{"askEp":13840000,"bidEp":13760000,"highEp":15260000,"indexEp":13789978,"lastEp":13840000,"lowEp":13620000,"openEp":14260000,"symbol":"sPONSUSDT","turnoverEv":10424388492000,"volumeEv":73362050000000},"timestamp":1797432406670651148}}
```

```json
{"record_type":"ticker","exchange":"phemex","market_type":"spot","symbol":"PONS-USDT","raw_symbol":"sPONSUSDT","recv_ts_ns":1797432407442172000,"event_ts_us":1797432406670651,"recv_seq":7,"sub_idx":0,"last_px":"0.1384","bid_px":"0.1376","ask_px":"0.1384","open_24h":"0.1426","high_24h":"0.1526","low_24h":"0.1362","turnover_24h_quote":"104243.88492","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797432407442,"local_ts_us":1797432407442127,"m":{"kline":[[1797432360,60,4352899000000,4352752000000,4357295000000,4352299000000,4357001000000,138708900,6040112580804]],"priceScale":8,"qtyScale":8,"sequence":41191253636,"symbol":"sBTCUSDT","type":"incremental","valueScale":8}}
```

```json
{"record_type":"candle","exchange":"phemex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"sBTCUSDT","recv_ts_ns":1797432407442127000,"event_ts_us":1797432407442127,"recv_seq":6,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43527.52","high":"43572.95","low":"43522.99","close":"43570.01","vol_base":"1.387089","turnover_quote":"60401.12580804"}
```
<!-- /samples -->

## Known limits

- Spot trades, books and candles are converted only when the row has a scale or the symbol is known (`sBTCUSDT`). Of the others only the raw rows are kept.
- `spot_market24h` gives prices and turnover of USDT symbols (prices have 8 decimals, checked on 1,019 markets, 2026-12-28). The decimals of the volume differ by coin, so it is `null` except for `sBTCUSDT`. Symbols in other currencies are not converted.
- Coin-margined `trades` and `book` rows carry no scale. Only `BTCUSD` is converted: its price has 4 decimals as in its `market24h` rows, and one contract is 1 USD. Between two `market24h` rows the 24-hour `volume` grew by exactly the sum of the trade quantities, and `turnover` by the sum of quantity ÷ price, in 1,264 of 1,327 pairs with trades in between (2026-12-29, three hours). Other coin-margined symbols give no trade or book record.
- `BTCUSD` `Buy` is a buying taker: of 1,546 trades set against the book rebuilt from the same file, 614 buys were at or above the best ask and 593 sells at or below the best bid, 336 lay between the two and 3 on the other side (2026-12-27).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws.phemex.com`. The old one, `wss://phemex.com/ws`, answers HTTP 410 (gone; seen 2026-12-27).
- Send `server.ping` every 15 seconds.
- The documented limits are 5 connections, 20 subscriptions on each and one symbol per subscription. The trades of all 311 perps can therefore not be taken.

| Connection | What the built-in collector asks |
|---|---|
| spot | trades, book and 1-minute candles of sBTCUSDT; `spot_market24h` of every spot market |
| perps | trades, book, 1-minute candles and mark price of BTCUSDT; trades and book of BTCUSD; the 24-hour pack of every USDT perp; `market24h` of eight coin-margined contracts |

- `spot_market24h` of every market brings about 84 rows a second (2026-12-28). Every row is kept unless a [`ticker_s`](../integration/hub.md#thinning) is set; with 10 it keeps one row per symbol every 10 seconds.
- The book is whole only once, then comes as changes.

Traps in the data:

- There are no trade ids. `trade_id` is made from the time and the place in the message. Two equal trades in one message are both real.
- Times of trades and books are in nanoseconds.
- On coin-margined contracts `volume` is an amount in USD and `turnover` a quantity of coins, which is easily taken the other way round.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 22% | 14% | 100% | 14% | 8.9% | 6.1% | 6.0% | 3.6× smaller |
| spot, order book | 85.0 MB | 22% | 14% | 100% | 14% | 9.1% | 6.3% | 6.3% | 3.6× smaller |
| spot, trades | 2.68 MB | 28% | 18% | 100% | 16% | 8.9% | 6.6% | 6.6% | 4.3× smaller |
| spot, candles | 4.40 MB | 24% | 15% | 100% | 12% | 7.5% | 6.2% | 6.2% | 3.9× smaller |
| spot, messages without records | 7.89 MB | 13% | 7.2% | 100% | 7.3% | 7.3% | 2.4% | 2.4% | 5.6× smaller |
| **perpetual, all channels** | 100.0 MB | 33% | 16% | 100% | 16% | 10.0% | 7.5% | 7.3% | 4.4× smaller |
| perpetual, order book | 52.2 MB | 27% | 17% | 100% | 17% | 7.1% | 6.4% | 6.4% | 4.2× smaller |
| perpetual, ticker | 29.8 MB | 32% | 12% | 100% | 12% | 12% | 6.6% | 6.6% | 4.9× smaller |
| perpetual, messages without records | 16.9 MB | 26% | 17% | 100% | 16% | 9.8% | 7.1% | 7.1% | 3.6× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 21.8 | 0.18 | 184 | 0.08 | 333 |
| Parquet zstd | 13.6 | 0.34 | 174 | 0.10 | 280 |
| WSVault level 1 | 100 | 3.3 | 230 | 0.42 | 204 |
| WSVault level 2 | 13.8 | 4.2 | 152 | 0.51 | 228 |
| WSVault level 3 | 8.86 | 16.6 | 436 | 0.83 | 391 |
| WSVault level 4 | 6.09 | 32.1 | 415 | 0.92 | 248 |
| WSVault level 5 | 5.97 | 68.3 | 449 | 0.82 | 248 |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 32.9 | 0.29 | 124 | 0.10 | 363 |
| Parquet zstd | 16.2 | 0.41 | 125 | 0.14 | 331 |
| WSVault level 1 | 100.0 | 1.8 | 195 | 0.66 | 172 |
| WSVault level 2 | 16.2 | 3.0 | 157 | 0.79 | 255 |
| WSVault level 3 | 9.98 | 9.0 | 328 | 0.92 | 319 |
| WSVault level 4 | 7.52 | 72.6 | 507 | 1.2 | 393 |
| WSVault level 5 | 7.29 | 171.9 | 544 | 1.3 | 395 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o phemex.wsvault
wsvault read --summary phemex.wsvault
wsvault read phemex.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("phemex.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('phemex.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
