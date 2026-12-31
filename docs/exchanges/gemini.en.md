# Gemini

Exchange name in archives and options: `gemini` · Markets: spot

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `l2_updates` | orderbook (the first per symbol is the whole book) and its recent trades |
| `trade` | trade |
| `candles_*_updates` | candle |
| `heartbeat` | not normalized (raw kept losslessly) |

## Collection and envelope

- File name: `gemini_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Market data v2 rows `{"type",..}`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `quantity` / `side` / `tid` / `timestamp` | price / base_qty / side / trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `changes` `[side, price, quantity]` | levels |

**candle**

| Exchange field | Canonical field |
|---|---|
| `changes` `[MTS, OPEN, HIGH, LOW, CLOSE, VOLUME]` | candle fields |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797432485109,"local_ts_us":1797432485109772,"m":{"event_id":1794984568522414,"price":"1339.36","quantity":"0.53631","side":"buy","symbol":"ETHUSD","tid":2840141040718155,"timestamp":1797432484876,"type":"trade"}}
```

```json
{"record_type":"trade","exchange":"gemini","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETHUSD","recv_ts_ns":1797432485109772000,"event_ts_us":1797432484876000,"recv_seq":20,"sub_idx":0,"trade_id":"2840141040718155","price":"1339.36","base_qty":"0.53631","quote_qty":"718.3121616","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797432408238,"local_ts_us":1797432408238572,"m":{"changes":[["buy","1343.02","0.0"]],"symbol":"ETHUSD","type":"l2_updates"}}
```

```json
{"record_type":"orderbook","exchange":"gemini","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETHUSD","recv_ts_ns":1797432408238572000,"event_ts_us":1797432408238572,"recv_seq":2,"sub_idx":0,"is_snapshot":false,"bids":[["1343.02","0.0"]],"asks":[]}
```

**spot · candle**

```json
{"r":1797432420725,"local_ts_us":1797432420725498,"m":{"changes":[[1797432360000,1340.17,1344.46,1340.17,1344.46,0.016451]],"symbol":"ETHUSD","type":"candles_1m_updates"}}
```

```json
{"record_type":"candle","exchange":"gemini","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETHUSD","recv_ts_ns":1797432420725498000,"event_ts_us":1797432420725498,"recv_seq":13,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1340.17","high":"1344.46","low":"1340.17","close":"1344.46","vol_base":"0.016451"}
```
<!-- /samples -->

## Known limits

- Order book rows carry no exchange time or sequence.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://api.gemini.com/v2/marketdata`. The exchange files its document under old ones. When it will close is not confirmed.
- The built-in collector asks `l2` and `candles_1m` for every spot symbol. Names containing `perp` are left out. Symbols must be asked in capitals.
- The exchange advises not to request a symbol more than once a minute. No limit on connections is named. The collector gives each connection 100 symbols and asks for them all in one request per channel.
- Trades cannot be subscribed to separately; they come with `l2`. It is therefore asked for every symbol, but book changes are kept for btcusd only and dropped for the others. All trades are kept.

Traps in the data:

- The first `l2_updates` of a symbol holds the whole book and recent trades. Those trades have `is_snapshot` true and come again after every reconnect. Remove duplicates by `trade_id`.
- After that the book comes as changes. There is no sequence, so a missing row cannot be noticed.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 15% | 8.5% | 100% | 8.5% | 2.6% | 1.9% | 1.9% | 7.8× smaller |
| order book | 98.9 MB | 15% | 8.5% | 100% | 8.5% | 2.6% | 1.9% | 1.9% | 7.8× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 14.6 | 0.14 | 154 | 0.06 | 336 |
| Parquet zstd | 8.49 | 0.22 | 152 | 0.08 | 313 |
| WSVault level 1 | 100 | 0.67 | 253 | 0.58 | 204 |
| WSVault level 2 | 8.51 | 1.3 | 177 | 0.57 | 223 |
| WSVault level 3 | 2.64 | 4.2 | 439 | 0.92 | 355 |
| WSVault level 4 | 1.87 | 61.7 | 484 | 0.70 | 222 |
| WSVault level 5 | 1.87 | 52.9 | 477 | 0.63 | 222 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack gemini_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o gemini.wsvault
wsvault read --summary gemini.wsvault
wsvault read gemini.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("gemini.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('gemini.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
