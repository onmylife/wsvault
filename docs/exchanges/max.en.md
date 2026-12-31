# MAX

Exchange name in archives and options: `max` · Markets: spot (`btctwd`, `btcusdt` → `BTC-TWD`, `BTC-USDT` and others)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `book` `snapshot` / `update` | orderbook (snapshot / updates) |
| `trade` | trade (`snapshot`: recent trades, `is_snapshot`) |
| `ticker` | ticker |
| `kline` | candle |
| `subscribed` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 10:00 UTC hour): 49,366 rows, 0 rows not normalized.

## Collection and envelope

- File name: `max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"c","e","M",..,"T"}`: `c` the channel, `e` `snapshot` / `update`, `M` the market, `T` ms.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `v` / `T` | price / base_qty / event_ts_us |
| `tr`: up → buy, down → sell (the taker) | side |
| no trade id: `<T>_<index in the message>` | trade_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `fi` / `li` | seq_start / seq_end |
| `b` / `a` (quantity 0 deletes the price) | levels |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `tk`: `C`, `O`, `H`, `L`, `v` | last_px, open_24h, high_24h, low_24h, vol_24h_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `k`: `ST` / `R` / `O`, `H`, `L`, `C` / `v` / `qv` / `x` | open_ts_us / interval / open, high, low, close / vol_base / turnover_quote / is_closed |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797440358308,"us":1797440358308345,"v":"max","c":"btc","m":{"c":"trade","M":"btctwd","e":"update","t":[{"p":"1422331.3","v":"0.005","T":1797440358246,"tr":"up","rpi":false}],"T":1797440358270}}
```

```json
{"record_type":"trade","exchange":"max","market_type":"spot","symbol":"BTC-TWD","raw_symbol":"btctwd","recv_ts_ns":1797440358308345000,"event_ts_us":1797440358246000,"recv_seq":25,"sub_idx":0,"trade_id":"1797440358246_0","price":"1422331.3","base_qty":"0.005","quote_qty":"7111.6565","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797440285817,"us":1797440285817341,"v":"max","c":"btc","m":{"c":"book","M":"btcusdt","e":"update","a":[["42975.7","0.0036"],["43238.09","0"]],"b":[],"T":1797440285778,"fi":335601,"li":335601,"v":1797410730835}}
```

```json
{"record_type":"orderbook","exchange":"max","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"btcusdt","recv_ts_ns":1797440285817341000,"event_ts_us":1797440285778000,"recv_seq":10,"sub_idx":0,"is_snapshot":false,"seq_start":335601,"seq_end":335601,"bids":[],"asks":[["42975.7","0.0036"],["43238.09","0"]]}
```

**spot · ticker**

```json
{"r":1797440287422,"us":1797440287422944,"v":"max","c":"btc","m":{"c":"ticker","M":"btcusdt","e":"update","tk":{"M":"btcusdt","O":"45091.6","H":"45841.58","L":"42565.0","C":"42807.35","v":"14.7451","V":"14.7451"},"T":1797440287385}}
```

```json
{"record_type":"ticker","exchange":"max","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"btcusdt","recv_ts_ns":1797440287422944000,"event_ts_us":1797440287385000,"recv_seq":15,"sub_idx":0,"last_px":"42807.35","open_24h":"45091.6","high_24h":"45841.58","low_24h":"42565.0","vol_24h_base":"14.7451","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797588001086,"us":1797588001086623,"v":"max","c":"btc","m":{"c":"kline","M":"btcusdt","e":"update","T":1797588001042,"k":{"ST":1797587940000,"ET":1797587999999,"M":"btcusdt","R":"1m","O":"44400","H":"44400","L":"44400","C":"44400","v":"0","qv":"0","ti":158699435,"x":true}}}
```

```json
{"record_type":"candle","exchange":"max","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"btcusdt","recv_ts_ns":1797588001086623000,"event_ts_us":1797588001042000,"recv_seq":27,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797587940000000,"open":"44400","high":"44400","low":"44400","close":"44400","vol_base":"0","turnover_quote":"0","is_closed":true}
```
<!-- /samples -->

## Known limits

- That `tr` gives the taker's side was checked by the book side that shrank in the update right after each trade (up: ask shrank 849 times, bid 0; down: bid 663, ask 0). A 1-minute candle's volume equals the minute's trades (248 of 327 minutes).
- Trades carry no id, so `trade_id` is `<T>_<index>` and may repeat across messages of the same millisecond. Tickers have no best quotes and no turnover: `null`. The `rpi` flag is not carried over.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The built-in collector takes trades of every active market. Books (`depth` 20), tickers and 1-minute candles are taken for `btctwd` and `btcusdt` only.
- We found no subscription limit in the exchange's documents. The collector puts up to 100 markets on one connection and 50 in one request; 94 markets were taken this way on 2026-12-29.
- The collector reconnects after 60 seconds without data. Connections of rarely traded markets may stay quiet for up to 30 minutes while the exchange answers pings.
- The whole book comes once after subscribing, then only the changed prices. A book with rows thinned out cannot be rebuilt.
- The trade channel sends a list of recent trades (`snapshot`) after every subscription, so trades you already have may come again after a reconnect.
- Trades carry no id. Two trades in one message with the same time, price and quantity are two trades; do not merge them.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 23% | 14% | 100% | 15% | 4.0% | 3.0% | 3.0% | 7.7× smaller |
| order book | 93.9 MB | 23% | 14% | 100% | 15% | 4.0% | 2.9% | 2.9% | 7.8× smaller |
| trades | 1.95 MB | 26% | 17% | 100% | 16% | 7.3% | 6.4% | 6.4% | 4.1× smaller |
| ticker | 3.21 MB | 14% | 7.9% | 100% | 6.9% | 1.7% | 1.3% | 1.3% | 11× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 22.7 | 0.27 | 155 | 0.10 | 304 |
| Parquet zstd | 13.9 | 0.45 | 154 | 0.19 | 330 |
| WSVault level 1 | 100 | 1.4 | 255 | 0.91 | 204 |
| WSVault level 2 | 14.7 | 2.3 | 174 | 0.98 | 219 |
| WSVault level 3 | 4.05 | 6.8 | 468 | 0.92 | 394 |
| WSVault level 4 | 2.96 | 38.4 | 340 | 0.98 | 279 |
| WSVault level 5 | 2.96 | 38.6 | 336 | 0.77 | 279 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o max.wsvault
wsvault read --summary max.wsvault
wsvault read max.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("max.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('max.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
