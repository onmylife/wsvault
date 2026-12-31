# Bitvavo

Exchange name in archives and options: `bitvavo` · Markets: spot (`BTC-EUR`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade` | trade |
| `book` | orderbook (updates) |
| `ticker24h` | ticker |
| `candle` | candle |
| `subscribed` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 10:00 UTC hour): 43,028 rows, 0 rows not normalized.

## Collection and envelope

- File name: `bitvavo_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"event",..}`, the market in `market`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `amount` / `id` | price / base_qty / trade_id |
| `side` (the taker's) | side |
| `timestampNs` (else `timestamp`) | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `nonce` | seq_start, seq_end |
| `bids` / `asks` (quantity 0 deletes the price) | levels |
| `timestamp` (ns) | event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `last`, `bid`/`bidSize`, `ask`/`askSize`, `open`, `high`, `low` | ticker fields |
| `volume` / `volumeQuote` | vol_24h_base / turnover_24h_quote |

**candle**

| Exchange field | Canonical field |
|---|---|
| `interval` | interval |
| `[open time, open, high, low, close, volume]` | open_ts_us, open, high, low, close, vol_base |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797440289853,"us":1797440289853056,"v":"bitvavo","c":"btc","m":{"event":"trade","id":"00000000-0000-0431-0000-000003be1f27","amount":"0.00014256","price":"40097","timestamp":1797440289728,"market":"BTC-EUR","side":"buy","timestampNs":1797440289728652532}}
```

```json
{"record_type":"trade","exchange":"bitvavo","market_type":"spot","symbol":"BTC-EUR","raw_symbol":"BTC-EUR","recv_ts_ns":1797440289853056000,"event_ts_us":1797440289728652,"recv_seq":8,"sub_idx":0,"trade_id":"00000000-0000-0431-0000-000003be1f27","price":"40097","base_qty":"0.00014256","quote_qty":"5.71622832","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797440286617,"us":1797440286617193,"v":"bitvavo","c":"btc","m":{"event":"book","market":"BTC-EUR","nonce":485910450,"bids":[["40090.00","0"],["39945.00","0"],"… 5 more"],"asks":[["40090.00","0.35867800"],["40091.00","0.70831845"],"… 4 more"],"timestamp":1797440286496105187}}
```

```json
{"record_type":"orderbook","exchange":"bitvavo","market_type":"spot","symbol":"BTC-EUR","raw_symbol":"BTC-EUR","recv_ts_ns":1797440286617193000,"event_ts_us":1797440286496105,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"seq_start":485910450,"seq_end":485910450,"bids":[["40090.00","0"],["40089.00","0.49351140"],"… 5 more"],"asks":[["40090.00","0.35867800"],["40091.00","0.70831845"],"… 4 more"]}
```

**spot · ticker**

```json
{"r":1797440287072,"us":1797440287072722,"v":"bitvavo","c":"btc","m":{"event":"ticker24h","data":[{"market":"BTC-EUR","timestamp":1797440283520,"open":"41784","high":"42525","low":"39822","last":"40093","bid":"40084","bidSize":"0.32427241","ask":"40085","askSize":"0.98830122","volume":"1932.82783315","volumeQuote":"79369035.46"}]}}
```

```json
{"record_type":"ticker","exchange":"bitvavo","market_type":"spot","symbol":"BTC-EUR","raw_symbol":"BTC-EUR","recv_ts_ns":1797440287072722000,"event_ts_us":1797440283520000,"recv_seq":4,"sub_idx":0,"last_px":"40093","bid_px":"40084","bid_qty":"0.32427241","ask_px":"40085","ask_qty":"0.98830122","open_24h":"41784","high_24h":"42525","low_24h":"39822","vol_24h_base":"1932.82783315","turnover_24h_quote":"79369035.46","window_type":"rolling_24h"}
```

**spot · candle**

```json
{"r":1797440287075,"us":1797440287075713,"v":"bitvavo","c":"btc","m":{"event":"candle","market":"BTC-EUR","interval":"1m","candle":[[1797440280000,"40086","40093","40086","40091","0.16235121"]]}}
```

```json
{"record_type":"candle","exchange":"bitvavo","market_type":"spot","symbol":"BTC-EUR","raw_symbol":"BTC-EUR","recv_ts_ns":1797440287075713000,"event_ts_us":1797440287075713,"recv_seq":5,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797440280000000,"open":"40086","high":"40093","low":"40086","close":"40091","vol_base":"0.16235121"}
```
<!-- /samples -->

## Known limits

- That `side` is the taker's was checked by the price direction of trades at one time (6 of 2,827 the other way). A 1-minute candle's volume equals the minute's trades (335 of 361 minutes).
- The collected `book` rows are updates only, with no snapshot. Whether a candle is closed is not in the row: `null`.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws.bitvavo.com/v2/`.

| Channel | Symbols |
|---|---|
| `trades` | every market open for trading (423 on 6 connections, 2026-12-28) |
| `book` | BTC-EUR, ETH-EUR, SOL-EUR, XRP-EUR |
| `ticker24h`, 1-minute `candles` | BTC-EUR |

- The documents name no limit on connections or subscriptions. The collector puts 100 markets on a connection and 50 in a request, and sends requests 0.2 seconds apart.
- `book` sends changes only. It never gives the whole book first, so the full book cannot be built from this channel alone.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 33% | 19% | 100% | 19% | 9.9% | 8.3% | 8.2% | 4.0× smaller |
| order book | 90.1 MB | 34% | 20% | 100% | 20% | 10% | 8.6% | 8.6% | 3.9× smaller |
| trades | 8.15 MB | 22% | 13% | 100% | 13% | 7.3% | 5.2% | 5.2% | 4.2× smaller |
| ticker | 1.65 MB | 9.7% | 6.2% | 100% | 6.0% | 2.4% | 1.8% | 1.8% | 5.3× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 33.2 | 0.20 | 152 | 0.06 | 309 |
| Parquet zstd | 19.3 | 0.33 | 151 | 0.10 | 279 |
| WSVault level 1 | 100 | 0.72 | 227 | 0.45 | 204 |
| WSVault level 2 | 19.1 | 1.7 | 242 | 0.57 | 222 |
| WSVault level 3 | 9.92 | 6.8 | 461 | 0.88 | 424 |
| WSVault level 4 | 8.29 | 19.2 | 359 | 1.0 | 299 |
| WSVault level 5 | 8.22 | 30.3 | 364 | 1.2 | 289 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack bitvavo_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o bitvavo.wsvault
wsvault read --summary bitvavo.wsvault
wsvault read bitvavo.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitvavo.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitvavo.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
