# WhiteBIT

Exchange name in archives and options: `whitebit` · Markets: spot, perps (`_PERP`, settled in USDT)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades_update` | trade |
| `market_update` (period 86400) | ticker |
| `bookTicker_update` | bbo |
| `depth_update` | orderbook (snapshot on a full reload) |
| `candles_update` | not normalized (raw kept losslessly) · no interval in the row |
| replies | not normalized (raw kept losslessly) |

## Collection and envelope

- File name: `whitebit_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- JSON-RPC `{"method":"…_update","params":[..]}`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `amount` / `type` / `id` / `time` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `last`, `open`, `high`, `low`, `volume`, `deal` | ticker fields |

**bbo**

| Exchange field | Canonical field |
|---|---|
| `[time, msg time, market, update id, bid, bid qty, ask, ask qty]` | bbo fields |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `update_id` / `past_update_id` | seq_start, seq_end / seq_prev |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797432409938,"local_ts_us":1797432409938265,"m":{"method":"trades_update","params":["BTC_PERP",[{"id":25284173460,"time":1797432409.8239391,"price":"43560.2","amount":"11.363","type":"sell","rpi":false}]],"id":null}}
```

```json
{"record_type":"trade","exchange":"whitebit","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_PERP","recv_ts_ns":1797432409938265000,"event_ts_us":1797432409823939,"recv_seq":15,"sub_idx":0,"trade_id":"25284173460","price":"43560.2","base_qty":"11.363","quote_qty":"494974.5526","side":-1,"is_snapshot":false}
```

**perp · bbo**

```json
{"r":1797432408131,"local_ts_us":1797432408131378,"m":{"method":"bookTicker_update","params":[[1797432407.2768509,1797432407.7766881,"ETH_PERP",23600532624,"1344.58","0.19","1344.59","0.4"]],"id":null}}
```

```json
{"record_type":"bbo","exchange":"whitebit","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH_PERP","recv_ts_ns":1797432408131378000,"event_ts_us":1797432407276850,"recv_seq":8,"sub_idx":0,"bid_px":"1344.58","bid_qty":"0.19","ask_px":"1344.59","ask_qty":"0.4","mid_px":"1344.585","spread":"0.01","update_id":23600532624}
```

**perp · orderbook**

```json
{"r":1797432408131,"local_ts_us":1797432408131468,"m":{"method":"depth_update","params":[false,{"timestamp":1797432407.9463999,"update_id":27612701156,"past_update_id":27612701108,"asks":[["43560.3","0.05"]],"bids":[["43527.5","0"],["43523.3","0.259"]],"event_time":1797432407.9899521},"BTC_PERP"],"id":null}}
```

```json
{"record_type":"orderbook","exchange":"whitebit","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_PERP","recv_ts_ns":1797432408131468000,"event_ts_us":1797432407946399,"recv_seq":13,"sub_idx":0,"is_snapshot":false,"seq_start":27612701156,"seq_end":27612701156,"seq_prev":27612701108,"bids":[["43527.5","0"],["43523.3","0.259"]],"asks":[["43560.3","0.05"]]}
```

**perp · ticker**

```json
{"r":1797432408789,"local_ts_us":1797432408789715,"m":{"method":"market_update","params":["BTC_PERP",{"open":"45109.2","close":"43545","high":"45832.2","low":"43239.7","volume":"38163.892","deal":"1686416763.8691","last":"43545","period":86400}],"id":null}}
```

```json
{"record_type":"ticker","exchange":"whitebit","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_PERP","recv_ts_ns":1797432408789715000,"event_ts_us":1797432408789715,"recv_seq":14,"sub_idx":0,"last_px":"43545","open_24h":"45109.2","high_24h":"45832.2","low_24h":"43239.7","vol_24h_base":"38163.892","turnover_24h_quote":"1686416763.8691","window_type":"rolling_24h"}
```

**spot · trade**

```json
{"r":1797432409131,"local_ts_us":1797432409131209,"m":{"method":"trades_update","params":["ETH_USDT",[{"id":25284173122,"time":1797432408.795259,"price":"1345.9","amount":"0.20445","type":"buy","rpi":false}]],"id":null}}
```

```json
{"record_type":"trade","exchange":"whitebit","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432409131209000,"event_ts_us":1797432408795259,"recv_seq":11,"sub_idx":0,"trade_id":"25284173122","price":"1345.9","base_qty":"0.20445","quote_qty":"275.169255","side":1,"is_snapshot":false}
```

**spot · bbo**

```json
{"r":1797432409131,"local_ts_us":1797432409131162,"m":{"method":"bookTicker_update","params":[[1797432408.746048,1797432408.748467,"ETH_USDT",16259303710,"1345.74","0.18575","1345.9","0.39021"]],"id":null}}
```

```json
{"record_type":"bbo","exchange":"whitebit","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432409131162000,"event_ts_us":1797432408746048,"recv_seq":8,"sub_idx":0,"bid_px":"1345.74","bid_qty":"0.18575","ask_px":"1345.9","ask_qty":"0.39021","mid_px":"1345.82","spread":"0.16","update_id":16259303710}
```

**spot · orderbook**

```json
{"r":1797432409131,"local_ts_us":1797432409131309,"m":{"method":"depth_update","params":[false,{"timestamp":1797432408.8460441,"update_id":16360493960,"past_update_id":16360493953,"asks":[["43592.94","0"],["43594.06","0.05736"]],"bids":[["43575.02","0"],["43555.4","0.163009"]],"event_time":1797432408.9139709},"BTC_USDT"],"id":null}}
```

```json
{"record_type":"orderbook","exchange":"whitebit","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432409131309000,"event_ts_us":1797432408846044,"recv_seq":15,"sub_idx":0,"is_snapshot":false,"seq_start":16360493960,"seq_end":16360493960,"seq_prev":16360493953,"bids":[["43575.02","0"],["43555.4","0.163009"]],"asks":[["43592.94","0"],["43594.06","0.05736"]]}
```

**spot · ticker**

```json
{"r":1797432409131,"local_ts_us":1797432409131273,"m":{"method":"market_update","params":["ETH_USDT",{"open":"1391.72","close":"1345.9","high":"1422.48","low":"1333.74","volume":"308082.44784","deal":"426326281.2055252","last":"1345.9","period":86400}],"id":null}}
```

```json
{"record_type":"ticker","exchange":"whitebit","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432409131273000,"event_ts_us":1797432409131273,"recv_seq":14,"sub_idx":0,"last_px":"1345.9","open_24h":"1391.72","high_24h":"1422.48","low_24h":"1333.74","vol_24h_base":"308082.44784","turnover_24h_quote":"426326281.2055252","window_type":"rolling_24h"}
```
<!-- /samples -->

## Known limits

- Candles are not normalized (no interval in the row; raw rows kept losslessly).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://wss.whitebit.com/ws`.

| Channel | Symbols |
|---|---|
| `trades`, `market` | every spot market and perp open for trading. Some perps are not on coins, such as `XAU_PERP` |
| `bookTicker` | every market. Subscribing with an empty list brings them all on one connection |
| `depth` (50 levels) | BTC_USDT, BTC_PERP |

- `trades_subscribe` takes up to 100 markets in one request. Sent again on the same connection it **replaces** the earlier subscription instead of adding to it. Send it once per connection and open more connections beyond 100 markets.
- `depth_subscribe` takes one market a request. Its last value must be `true` to add to the earlier ones.
- The collector keeps every `bookTicker` of BTC_USDT and BTC_PERP and one a minute of other markets. Of `market` it keeps one every 10 seconds for every market.
- Candles are not asked, because the row does not give the interval.
- The book is whole only once, then comes as changes. `past_update_id` equalled the `update_id` of the row before in every row checked (2026-12-28). If it differs, a row is missing.
- Spot and perps come mixed on the one `bookTicker` connection. A name ending in `_PERP` is a perp.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 32% | 18% | 100% | 18% | 6.0% | 4.8% | 4.8% | 6.6× smaller |
| spot, order book | 57.3 MB | 35% | 20% | 100% | 19% | 6.7% | 5.4% | 5.4% | 6.5× smaller |
| spot, trades | 6.37 MB | 22% | 13% | 100% | 12% | 4.5% | 3.7% | 3.7% | 5.9× smaller |
| spot, ticker | 4.09 MB | 29% | 13% | 100% | 12% | 4.8% | 4.2% | 4.2% | 6.9× smaller |
| spot, best bid/ask | 32.2 MB | 22% | 13% | 100% | 12% | 4.4% | 3.7% | 3.7% | 6.1× smaller |
| **perpetual, all channels** | 100.0 MB | 25% | 15% | 100% | 14% | 4.6% | 3.7% | 3.7% | 6.8× smaller |
| perpetual, order book | 28.8 MB | 28% | 16% | 100% | 15% | 4.9% | 4.0% | 4.0% | 6.9× smaller |
| perpetual, trades | 45.4 MB | 20% | 12% | 100% | 12% | 3.9% | 3.3% | 3.3% | 6.2× smaller |
| perpetual, ticker | 8.72 MB | 28% | 12% | 100% | 11% | 3.8% | 3.3% | 3.3% | 8.7× smaller |
| perpetual, best bid/ask | 17.1 MB | 22% | 13% | 100% | 13% | 4.4% | 3.7% | 3.7% | 5.8× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 31.5 | 0.26 | 135 | 0.11 | 329 |
| Parquet zstd | 18.5 | 0.49 | 122 | 0.17 | 265 |
| WSVault level 1 | 100 | 1.4 | 158 | 0.63 | 140 |
| WSVault level 2 | 17.6 | 2.6 | 126 | 0.83 | 222 |
| WSVault level 3 | 6.01 | 7.5 | 355 | 0.66 | 317 |
| WSVault level 4 | 4.79 | 30.4 | 314 | 0.79 | 275 |
| WSVault level 5 | 4.79 | 27.0 | 312 | 0.79 | 275 |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 25.1 | 0.21 | 173 | 0.07 | 340 |
| Parquet zstd | 14.9 | 0.38 | 173 | 0.12 | 299 |
| WSVault level 1 | 100 | 1.1 | 148 | 0.57 | 172 |
| WSVault level 2 | 14.3 | 1.7 | 160 | 0.70 | 254 |
| WSVault level 3 | 4.60 | 8.8 | 274 | 0.83 | 283 |
| WSVault level 4 | 3.67 | 28.6 | 301 | 0.79 | 241 |
| WSVault level 5 | 3.67 | 32.8 | 300 | 0.88 | 241 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack whitebit_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o whitebit.wsvault
wsvault read --summary whitebit.wsvault
wsvault read whitebit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("whitebit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('whitebit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
