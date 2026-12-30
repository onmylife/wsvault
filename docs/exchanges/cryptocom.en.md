# Crypto.com

Exchange name in archives and options: `cryptocom` · Markets: spot, perps (`-PERP`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade` | trade |
| `ticker` | ticker (+ open interest on perps) |
| `book` | orderbook (snapshot) |
| `candlestick` | candle |
| `mark`, `index`, `funding`, `estimatedfunding` | derivative |
| heartbeats, replies without `result.channel` | not normalized (raw kept losslessly) |

## Collection and envelope

- File name: `cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"id","method":"subscribe","result":{"channel","instrument_name","data"}}`; `id` 1 is the subscription reply with recent history (`is_snapshot`), -1 a push.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` / `s` / `d` / `t` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `a`, `b` `bs`, `k` `ks`, `h`, `l`, `v`, `vv` | last_px, bid, ask, high, low, vol_24h_base, turnover_24h_quote |
| `oi` | open_interest_base |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` / `u` | levels / seq |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `v` | mark_px / index_px / funding_rate / next_funding_rate, by channel |

**candle** (`candlestick`)

| Exchange field | Canonical field |
|---|---|
| `interval` | interval / interval_sec |
| `t` | open_ts_us |
| `o` / `h` / `l` / `c` | open / high / low / close |
| `v` | vol_base |
| `ut` | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797432408862,"local_ts_us":1797432408862762,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"BTCUSD-PERP","subscription":"trade.BTCUSD-PERP","channel":"trade","data":[{"d":"1797432408849347516","t":1797432408849,"p":"43530.0","q":"0.0336","s":"BUY","i":"BTCUSD-PERP","m":"4611686018810395530"}]}}}
```

```json
{"record_type":"trade","exchange":"cryptocom","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD-PERP","recv_ts_ns":1797432408862762000,"event_ts_us":1797432408849000,"recv_seq":21,"sub_idx":0,"trade_id":"1797432408849347516","price":"43530.0","base_qty":"0.0336","quote_qty":"1462.608","side":1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1797432408862,"local_ts_us":1797432408862732,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"ETHUSD-PERP","subscription":"book.ETHUSD-PERP.10","channel":"book","depth":10,"data":[{"asks":[["1344.27","0.7000","1"],["1344.33","0.5719","2"],"… 8 more"],"bids":[["1344.23","0.0001","1"],["1344.18","0.2015","2"],"… 8 more"],"t":1797432408803,"tt":1797432408791,"u":414656990334496,"cs":-159872817}]}}}
```

```json
{"record_type":"orderbook","exchange":"cryptocom","market_type":"perp","symbol":"ETH-USD","raw_symbol":"ETHUSD-PERP","recv_ts_ns":1797432408862732000,"event_ts_us":1797432408803000,"recv_seq":20,"sub_idx":0,"is_snapshot":true,"depth_limit":10,"seq_start":414656990334496,"seq_end":414656990334496,"bids":[["1344.23","0.0001"],["1344.18","0.2015"],"… 8 more"],"asks":[["1344.27","0.7000"],["1344.33","0.5719"],"… 8 more"]}
```

**perp · ticker**

```json
{"r":1797432408562,"local_ts_us":1797432408562518,"m":{"id":1,"method":"subscribe","code":0,"result":{"instrument_name":"BTCUSD-PERP","subscription":"ticker.BTCUSD-PERP","channel":"ticker","data":[{"h":"45820.3","l":"43220.4","a":"43532.0","c":"-0.0337","b":"43528.2","bs":"0.0138","k":"43529.2","ks":"0.0751","i":"BTCUSD-PERP","v":"5241.1504","vv":"232602692.73","oi":"6069.6128","t":1797432408537}]}}}
```

```json
{"record_type":"ticker","exchange":"cryptocom","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD-PERP","recv_ts_ns":1797432408562518000,"event_ts_us":1797432408537000,"recv_seq":4,"sub_idx":0,"last_px":"43532.0","bid_px":"43528.2","bid_qty":"0.0138","ask_px":"43529.2","ask_qty":"0.0751","high_24h":"45820.3","low_24h":"43220.4","vol_24h_base":"5241.1504","turnover_24h_quote":"232602692.73","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1797432408571,"local_ts_us":1797432408571188,"m":{"id":1,"method":"subscribe","code":0,"result":{"instrument_name":"BTCUSD-PERP","subscription":"mark.BTCUSD-PERP","channel":"mark","data":[{"v":"43514.7","t":1797432408000}]}}}
```

```json
{"record_type":"derivative","exchange":"cryptocom","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD-PERP","recv_ts_ns":1797432408571188000,"event_ts_us":1797432408000000,"recv_seq":10,"sub_idx":0,"sub_event":"mark_funding","mark_px":"43514.7"}
```

**perp · candle**

```json
{"r":1797432409073,"local_ts_us":1797432409073824,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"BTCUSD-PERP","subscription":"candlestick.1m.BTCUSD-PERP","channel":"candlestick","interval":"1m","data":[{"o":"43482.6","h":"43534.8","l":"43466.5","c":"43534.8","v":"8.5923","t":1797432360000,"ut":1797432408877}]}}}
```

```json
{"record_type":"candle","exchange":"cryptocom","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD-PERP","recv_ts_ns":1797432409073824000,"event_ts_us":1797432408877000,"recv_seq":29,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43482.6","high":"43534.8","low":"43466.5","close":"43534.8","vol_base":"8.5923"}
```

**spot · trade**

```json
{"r":1797432409283,"local_ts_us":1797432409283315,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"BTC_USDT","subscription":"trade.BTC_USDT","channel":"trade","data":[{"d":"1797432409091934330","t":1797432409091,"p":"43577.33","q":"0.00005","s":"BUY","i":"BTC_USDT","m":"4611686018703357382"}]}}}
```

```json
{"record_type":"trade","exchange":"cryptocom","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432409283315000,"event_ts_us":1797432409091000,"recv_seq":24,"sub_idx":0,"trade_id":"1797432409091934330","price":"43577.33","base_qty":"0.00005","quote_qty":"2.1788665","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797432408290,"local_ts_us":1797432408290491,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"ETH_USDT","subscription":"book.ETH_USDT.10","channel":"book","depth":10,"data":[{"asks":[["1345.55","0.4177","2"],["1345.62","0.0009","1"],"… 8 more"],"bids":[["1345.54","0.3590","2"],["1345.47","0.0028","1"],"… 8 more"],"t":1797432408281,"tt":1797432408270,"u":414656985894272,"cs":933472064}]}}}
```

```json
{"record_type":"orderbook","exchange":"cryptocom","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432408290491000,"event_ts_us":1797432408281000,"recv_seq":12,"sub_idx":0,"is_snapshot":true,"depth_limit":10,"seq_start":414656985894272,"seq_end":414656985894272,"bids":[["1345.54","0.3590"],["1345.47","0.0028"],"… 8 more"],"asks":[["1345.55","0.4177"],["1345.62","0.0009"],"… 8 more"]}
```

**spot · ticker**

```json
{"r":1797432407863,"local_ts_us":1797432407863125,"m":{"id":1,"method":"subscribe","code":0,"result":{"instrument_name":"ETH_USDT","subscription":"ticker.ETH_USDT","channel":"ticker","data":[{"h":"1423.08","l":"1333.30","a":"1345.74","c":"-0.0314","b":"1345.58","bs":"0.2070","k":"1345.59","ks":"0.4919","i":"ETH_USDT","v":"30544.7895","vv":"42390517.06","oi":"0","t":1797432407854}]}}}
```

```json
{"record_type":"ticker","exchange":"cryptocom","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432407863125000,"event_ts_us":1797432407854000,"recv_seq":2,"sub_idx":0,"last_px":"1345.74","bid_px":"1345.58","bid_qty":"0.2070","ask_px":"1345.59","ask_qty":"0.4919","high_24h":"1423.08","low_24h":"1333.30","vol_24h_base":"30544.7895","turnover_24h_quote":"42390517.06","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797432409086,"local_ts_us":1797432409086509,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"ETH_USDT","subscription":"candlestick.1m.ETH_USDT","channel":"candlestick","interval":"1m","data":[{"o":"1343.35","h":"1345.82","l":"1342.65","c":"1345.82","v":"11.131","t":1797432360000,"ut":1797432408877}]}}}
```

```json
{"record_type":"candle","exchange":"cryptocom","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432409086509000,"event_ts_us":1797432408877000,"recv_seq":23,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1343.35","high":"1345.82","low":"1342.65","close":"1345.82","vol_base":"11.131"}
```
<!-- /samples -->

## Known limits

- Tickers send no open.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://stream.crypto.com/exchange/v1/market`. Wait 1 second after connecting before the first request. The limit is 100 requests a second.
- When the exchange sends `public/heartbeat`, answer `public/respond-heartbeat` with the same `id`.

| Market | Channels the built-in collector asks |
|---|---|
| every spot pair open for trading (516) | `trade`, `book` with 50 levels, `ticker`, 1-minute `candlestick` |
| every perp (408) | the same four, and `mark`, `funding` |

- Futures with an expiry date are not taken. `index` and `estimatedfunding` can be read but are not asked.
- One connection took 400 channels and refused more (error 40107 `EXCEED_MAX_SUBSCRIPTIONS`, 2026-12-27). The documents do not give this number. The collector puts 360 on a connection.
- `book` with 50 levels is the whole book every 500 ms. It can be read without the rows before it, so the collector keeps every book only for BTC_USDT and BTCUSD-PERP and one a minute for the others. Of `ticker` it keeps one every 10 seconds for every symbol.
- The exchange drops single connections now and then. Connect again.

Traps in the data:

- The subscription reply holds past trades. They come again after every reconnect, so remove duplicates by `trade_id`.
- The checksum `cs` of a book is not carried into the record.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 39% | 8.1% | 100% | 7.2% | 6.2% | 1.7% | 1.7% | 22× smaller |
| spot, order book | 61.5 MB | 40% | 6.9% | 100% | 6.1% | 6.1% | 1.6% | 1.6% | 25× smaller |
| spot, trades | 1.24 MB | 18% | 10% | 100% | 9.4% | 4.1% | 3.6% | 3.6% | 4.9× smaller |
| spot, ticker | 3.24 MB | 31% | 11% | 100% | 11% | 5.0% | 2.7% | 2.7% | 12× smaller |
| spot, candles | 1.12 MB | 17% | 9.4% | 100% | 8.8% | 5.1% | 2.7% | 2.7% | 6.1× smaller |
| **perpetual, all channels** | 67.1 MB | 24% | 8.1% | 100% | 7.4% | 3.6% | 1.2% | 1.2% | 19× smaller |
| perpetual, order book | 26.7 MB | 30% | 6.6% | 100% | 6.2% | 6.2% | 1.6% | 1.6% | 19× smaller |
| perpetual, ticker | 2.81 MB | 31% | 10% | 100% | 9.4% | 4.7% | 2.3% | 2.3% | 13× smaller |
| perpetual, funding, open interest | 36.1 MB | 14% | 7.0% | 100% | 6.3% | 1.8% | 0.77% | 0.77% | 19× smaller |
| perpetual, candles | 1.06 MB | 16% | 8.5% | 100% | 7.7% | 4.3% | 2.2% | 2.2% | 7.5× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 26.1 | 0.23 | 120 | 0.06 | 333 |
| Parquet zstd | 5.41 | 0.17 | 121 | 0.06 | 339 |
| WSVault level 1 | 67.1 | 0.84 | 154 | 1.7 | 140 |
| WSVault level 2 | 4.81 | 2.2 | 127 | 1.8 | 138 |
| WSVault level 3 | 4.18 | 7.8 | 229 | 1.9 | 234 |
| WSVault level 4 | 1.16 | 16.9 | 495 | 2.5 | 407 |
| WSVault level 5 | 1.14 | 43.0 | 486 | 2.1 | 404 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 15.9 | 0.19 | 128 | 0.07 | 340 |
| Parquet zstd | 5.45 | 0.23 | 124 | 0.08 | 330 |
| WSVault level 1 | 67.1 | 1.1 | 229 | 1.6 | 204 |
| WSVault level 2 | 4.99 | 1.9 | 210 | 1.6 | 223 |
| WSVault level 3 | 2.44 | 9.4 | 459 | 2.1 | 381 |
| WSVault level 4 | 0.83 | 35.6 | 375 | 1.8 | 301 |
| WSVault level 5 | 0.83 | 33.6 | 372 | 1.6 | 301 |
<!-- /size-table -->

## Examples

```sh
wsvault pack cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o cryptocom.wsvault
wsvault read --summary cryptocom.wsvault
wsvault read cryptocom.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("cryptocom.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('cryptocom.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
