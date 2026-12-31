# HTX

Exchange name in archives and options: `htx` · Markets: spot, USDT linear swaps

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `market.*.trade.detail` | trade |
| `market.*.bbo` | bbo |
| `market.*.depth.*`, `market.*.mbp.refresh.N` | orderbook (snapshot) |
| `market.*.ticker` (spot), `market.*.detail` | ticker |
| `market.*.kline.*` | candle |
| `market.*.mark_price.*`, `market.*.index.*` | derivative (the close is the current value) |
| notify `funding_rate`, `liquidation_orders` | derivative |
| `ping`, `subbed`, `op` replies | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 51,786 rows, 8 not normalized: subscription replies (`id`).

## Collection and envelope

- File name: `htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- The collector stores the gunzipped JSON. `{"ch","ts","tick"}`; swap notifications `{"op":"notify","topic","data"}`. A symbol with a hyphen (`BTC-USDT`) is a swap.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| spot `amount` / `tradeId` | base_qty / trade_id |
| swap `quantity` / `amount` / `id` | base_qty / raw_contracts / trade_id |
| `direction` | side |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `lastPrice` or `close`, `bid`, `ask`, `open`, `high`, `low` | ticker fields (open, high and low of swaps are null, see limits) |
| `amount` / `vol` (swap: `trade_turnover`) | vol_24h_base / turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `funding_rate` / `estimated_rate` / `settlement_time` | funding_rate / next_funding_rate / next_funding_ts_us |
| `direction`, `price`, `amount` | liq_side (sell closes a long), liq_px, liq_base_qty |

**candle**

| Exchange field | Canonical field |
|---|---|
| `id` / OHLC / `amount` / `vol` / `count` | open_ts_us / OHLC / vol_base / turnover_quote / trade_count |

**bbo** (`market.SYM.bbo`)

| Exchange field | Canonical field |
|---|---|
| spot `bid` / `bidSize`, `ask` / `askSize` | bid / ask |
| perp `bid` / `ask` `[price, contracts]` | bid / ask; contracts × the confirmed size |
| spot `seqId`, perp `version` | update_id |
| `quoteTime`, else `ts` | event_ts_us |

**orderbook** (`depth.*`, `mbp.refresh.N`)

| Exchange field | Canonical field |
|---|---|
| `tick.bids` / `tick.asks` `[price, qty]` | snapshot levels (perp: contracts × the confirmed size; contracts, `qty_contracts`, where the size is unknown) |
| `mbp.refresh.N` | depth_limit N |
| spot `seqNum`, else `version`; perp `mrid` | seq_start = seq_end |
| `tick.ts`, else `ts` | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · orderbook**

```json
{"p":"{\"ch\":\"market.BTC-USDT.depth.step0\",\"ts\":1798070401508,\"tick\":{\"mrid\":100138555125819,\"id\":179807040… (4012 characters)","s":"linear","t":1798070401515428,"v":"htx"}
```

```json
{"record_type":"orderbook","exchange":"htx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1798070401515428000,"event_ts_us":1798070401507000,"recv_seq":18,"sub_idx":0,"is_snapshot":true,"seq_start":100138555125819,"seq_end":100138555125819,"bids":[["47029.9","0.498"],["47026.6","0.001"],"… 148 more"],"asks":[["47030","0.67"],["47033.1","0.086"],"… 148 more"]}
```

**perp · ticker**

```json
{"p":"{\"ch\":\"market.BTC-USDT.detail\",\"ts\":1798070400003,\"tick\":{\"id\":1798070400,\"mrid\":100138555124121,\"op… (275 characters)","s":"linear","t":1798070400106408,"v":"htx"}
```

```json
{"record_type":"ticker","exchange":"htx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1798070400106408000,"event_ts_us":1798070400003000,"recv_seq":2,"sub_idx":0,"last_px":"47023.8","bid_px":"47029.9","bid_qty":"2.172","ask_px":"47030","ask_qty":"0.669","vol_24h_base":"6873.754","turnover_24h_quote":"323357229.3326","window_type":"rolling_24h"}
```

**perp · candle**

```json
{"p":"{\"ch\":\"market.BTC-USDT.kline.1min\",\"ts\":1798070400003,\"tick\":{\"id\":1798070400,\"mrid\":100138555124121… (214 characters)","s":"linear","t":1798070400106394,"v":"htx"}
```

```json
{"record_type":"candle","exchange":"htx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1798070400106394000,"event_ts_us":1798070400003000,"recv_seq":1,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1798070400000000,"open":"47023.8","high":"47023.8","low":"47023.8","close":"47023.8","vol_base":"0.0","turnover_quote":"0.0","trade_count":0}
```

**perp · trade**

```json
{"r":1797432407012,"local_ts_us":1797432407012947,"m":{"ch":"market.ETH-USDT.trade.detail","ts":1797432407007,"tick":{"id":100122541229431,"ts":1797432407004,"data":[{"amount":4,"quantity":0.04,"trade_turnover":53.8,"ts":1797432407004,"id":1001225412294310000,"price":1345.0,"direction":"buy","is_rpi_trade":false}]}}}
```

```json
{"record_type":"trade","exchange":"htx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407012947000,"event_ts_us":1797432407004000,"recv_seq":21,"sub_idx":0,"trade_id":"1001225412294310000","price":"1345.0","base_qty":"0.04","quote_qty":"53.8","side":1,"is_snapshot":false,"raw_contracts":"4"}
```

**perp · bbo**

```json
{"r":1797432406895,"local_ts_us":1797432406895884,"m":{"ch":"market.ETH-USDT.bbo","ts":1797432406883,"tick":{"mrid":100122541229252,"id":1797432406,"bid":[1344.99,18923],"ask":[1345,258],"ts":1797432406882,"version":100122541229252,"ch":"market.ETH-USDT.bbo"}}}
```

```json
{"record_type":"bbo","exchange":"htx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432406895884000,"event_ts_us":1797432406882000,"recv_seq":13,"sub_idx":0,"bid_px":"1344.99","bid_qty":"189.23","ask_px":"1345","ask_qty":"2.58","mid_px":"1344.995","spread":"0.01","update_id":100122541229252}
```

**perp · derivative**

```json
{"r":1797432407654,"local_ts_us":1797432407654005,"m":{"ch":"market.ETH-USDT.index.1min","tick":{"id":1797432360,"open":"1343.065","close":"1345.206","high":"1345.206","low":"1342.8925","amount":"0","vol":"0","count":0},"ts":1797432407648}}
```

```json
{"record_type":"derivative","exchange":"htx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407654005000,"event_ts_us":1797432407648000,"recv_seq":9,"sub_idx":0,"sub_event":"mark_funding","index_px":"1345.206"}
```

**spot · trade**

```json
{"r":1797432407041,"local_ts_us":1797432407041277,"m":{"ch":"market.ethusdt.trade.detail","ts":1797432407034,"tick":{"id":178208392714,"ts":1797432407033,"data":[{"id":1782083927141757377973458460,"ts":1797432407033,"tradeId":102512876673,"amount":0.8063,"price":1345.99,"direction":"buy","isRpiTrade":false}]}}}
```

```json
{"record_type":"trade","exchange":"htx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ethusdt","recv_ts_ns":1797432407041277000,"event_ts_us":1797432407033000,"recv_seq":24,"sub_idx":0,"trade_id":"102512876673","price":"1345.99","base_qty":"0.8063","quote_qty":"1085.271737","side":1,"is_snapshot":false}
```

**spot · bbo**

```json
{"r":1797432406904,"local_ts_us":1797432406904567,"m":{"ch":"market.ethusdt.bbo","ts":1797432406896,"tick":{"seqId":178208392614,"ask":1345.85,"askSize":1.8226,"bid":1345.83,"bidSize":0.9661,"quoteTime":1797432406895,"symbol":"ethusdt"}}}
```

```json
{"record_type":"bbo","exchange":"htx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ethusdt","recv_ts_ns":1797432406904567000,"event_ts_us":1797432406895000,"recv_seq":15,"sub_idx":0,"bid_px":"1345.83","bid_qty":"0.9661","ask_px":"1345.85","ask_qty":"1.8226","mid_px":"1345.84","spread":"0.02","update_id":178208392614}
```

**spot · orderbook**

```json
{"r":1797432406895,"local_ts_us":1797432406895419,"m":{"ch":"market.ethusdt.mbp.refresh.20","ts":1797432406844,"tick":{"seqNum":178208392579,"bids":[[1345.81,11.6705],[1345.66,9.712],"… 18 more"],"asks":[[1345.82,1.8226],[1345.83,1.8226],"… 18 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"htx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ethusdt","recv_ts_ns":1797432406895419000,"event_ts_us":1797432406844000,"recv_seq":11,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":178208392579,"seq_end":178208392579,"bids":[["1345.81","11.6705"],["1345.66","9.712"],"… 18 more"],"asks":[["1345.82","1.8226"],["1345.83","1.8226"],"… 18 more"]}
```

**spot · ticker**

```json
{"r":1797432406966,"local_ts_us":1797432406966709,"m":{"ch":"market.ethusdt.ticker","ts":1797432406957,"tick":{"open":1391.92,"high":1422.71,"low":1334.25,"close":1345.11,"amount":54957.48640672246,"vol":7.609545141451128E7,"count":17041,"bid":1345.97,"bidSize":9.712,"ask":1345.98,"askSize":1.8226,"lastPrice":1345.11,"lastSize":38.1203}}}
```

```json
{"record_type":"ticker","exchange":"htx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ethusdt","recv_ts_ns":1797432406966709000,"event_ts_us":1797432406957000,"recv_seq":18,"sub_idx":0,"last_px":"1345.11","last_qty":"38.1203","bid_px":"1345.97","bid_qty":"9.712","ask_px":"1345.98","ask_qty":"1.8226","open_24h":"1391.92","high_24h":"1422.71","low_24h":"1334.25","vol_24h_base":"54957.48640672246","turnover_24h_quote":"76095451.41451128","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797432406895,"local_ts_us":1797432406895468,"m":{"ch":"market.ethusdt.kline.1min","ts":1797432399204,"tick":{"id":1797432360,"open":1343.78,"close":1345.11,"low":1343.78,"high":1345.11,"amount":20.4454,"vol":27499.313552,"count":16}}}
```

```json
{"record_type":"candle","exchange":"htx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ethusdt","recv_ts_ns":1797432406895468000,"event_ts_us":1797432399204000,"recv_seq":12,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1343.78","high":"1345.11","low":"1343.78","close":"1345.11","vol_base":"20.4454","turnover_quote":"27499.313552","trade_count":16}
```
<!-- /samples -->

## Known limits

- Contract sizes used: `BTC-USDT` 0.001, `ETH-USDT` 0.01; other swaps still give trades, mark prices and indexes, and their `depth.*` books in contracts. Their `bbo`, `detail` and `kline` give no record (counted as `rows_bad`; raw rows kept losslessly).
- Open, high and low of a swap `detail` belong to the day that begins at 16:00 UTC, not to the last 24 hours, so they are null. The volumes cover the last 24 hours.
- `version` of a swap book is a time in seconds and repeats. `mrid` is used as the sequence number.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- Spot uses `wss://api.huobi.pro/ws`, swaps `wss://api.hbdm.com/linear-swap-ws`. The messages arrive compressed with gzip.
- The built-in collector asks for `trade.detail` of every spot pair and swap.
- The book `depth.step0` sends all 150 levels every time. It is taken only for BTC, ETH, SOL and XRP on spot and for the swaps BTC-USDT and ETH-USDT; tickers and 1-minute candles for BTC only.
- One connection holds 100 symbols, asked for 0.05 s apart. No limit on subscriptions was found in the documentation.
- The server sends `{"ping":…}` and expects a `pong` with the same value. Connections were closed after about 100 minutes with `1003 "ping check expired"` (2026-12-24).
- A connection that brings nothing for 75 s is taken for dead and opened anew.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- After a subscription the last trades come once more. They are marked `is_snapshot: true`.
- Liquidation and funding notices need another connection; the built-in collector does not take them.

## History

- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month.
- Spot ignores the period asked for and always gives the newest 2,000 candles. Older spot candles cannot be had this way. Swaps accept a start and an end.
- The last spot candle is not finished yet, and daily candles begin at 16:00 UTC.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 36% | 10% | 100% | 9.4% | 4.4% | 3.2% | 3.2% | 11× smaller |
| spot, order book | 56.4 MB | 29% | 5.0% | 100% | 4.9% | 2.5% | 2.1% | 2.1% | 14× smaller |
| spot, trades | 41.5 MB | 27% | 15% | 100% | 14% | 6.2% | 4.2% | 4.2% | 6.3× smaller |
| spot, ticker | 2.03 MB | 13% | 6.5% | 100% | 5.8% | 2.5% | 2.1% | 2.1% | 6.0× smaller |
| **perpetual, all channels** | 100.0 MB | 22% | 3.8% | 100% | 3.6% | 1.5% | 1.1% | 1.1% | 19× smaller |
| perpetual, order book | 97.0 MB | 21% | 3.3% | 100% | 3.2% | 1.4% | 1.0% | 1.0% | 21× smaller |
| perpetual, trades | 2.83 MB | 24% | 13% | 100% | 13% | 5.4% | 4.0% | 4.0% | 5.9× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 35.9 | 0.19 | 124 | 0.06 | 318 |
| Parquet zstd | 10.0 | 0.18 | 124 | 0.06 | 242 |
| WSVault level 1 | 100.0 | 0.77 | 222 | 0.46 | 203 |
| WSVault level 2 | 9.37 | 1.6 | 170 | 0.46 | 223 |
| WSVault level 3 | 4.43 | 5.2 | 464 | 0.72 | 420 |
| WSVault level 4 | 3.20 | 60.4 | 567 | 0.83 | 425 |
| WSVault level 5 | 3.20 | 56.1 | 573 | 1.0 | 425 |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 21.7 | 0.11 | 134 | 0.04 | 305 |
| Parquet zstd | 3.75 | 0.09 | 126 | 0.04 | 245 |
| WSVault level 1 | 100.0 | 0.61 | 227 | 0.42 | 203 |
| WSVault level 2 | 3.56 | 2.3 | 147 | 0.40 | 221 |
| WSVault level 3 | 1.52 | 7.3 | 923 | 0.92 | 655 |
| WSVault level 4 | 1.11 | 27.0 | 782 | 1.1 | 659 |
| WSVault level 5 | 1.11 | 25.8 | 802 | 1.0 | 659 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o htx.wsvault
wsvault read --summary htx.wsvault
wsvault read htx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("htx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('htx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
