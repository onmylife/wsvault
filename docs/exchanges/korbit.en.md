# Korbit

Exchange name in archives and options: `korbit` · Markets: spot (KRW)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade` | trade |
| `ticker` | ticker |
| `orderbook` | orderbook (snapshot) |
| collector best-quote rows | bbo |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `korbit_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Payload `{"type":..,"symbol":"btc_krw","data":..}`; `btc_krw` becomes `BTC-KRW`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `qty` | price / base_qty |
| `isBuyerTaker` | side 1 / -1 |
| `tradeId` | trade_id |
| `snapshot` | is_snapshot |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `close` / `open` / `high` / `low` | last_px / open_24h / high_24h / low_24h |
| `bestBidPrice` / `bestAskPrice` | bid_px / ask_px |
| `volume` / `quoteVolume` | vol_24h_base / turnover_24h_quote |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids[]` / `asks[]` `price`, `qty` | levels |

**bbo** (collector best-quote rows)

| Exchange field | Canonical field |
|---|---|
| `c` | symbol / raw_symbol |
| `b` / `bs` | bid_px / bid_qty (that side `null` when its price or size is 0) |
| `a` / `as` | ask_px / ask_qty (likewise) |
| (computed) | mid_px / spread, with both sides |
| `t` | event_ts_us |
| — | update_id `null` |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · orderbook**

```json
{"r":1797300000211,"m":{"symbol":"qtum_krw","timestamp":1797300000188,"type":"orderbook","data":{"timestamp":1797300000157,"asks":[{"price":"736.5","qty":"140.52972449"},{"price":"791","qty":"12.64222503"},"… 28 more"],"bids":[{"price":"712.5","qty":"119.88694215"},{"price":"708.4","qty":"12.7649106"},"… 28 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"korbit","market_type":"spot","symbol":"QTUM-KRW","raw_symbol":"qtum_krw","recv_ts_ns":1797300000211000000,"event_ts_us":1797300000157000,"recv_seq":6,"sub_idx":0,"is_snapshot":true,"depth_limit":30,"bids":[["712.5","119.88694215"],["708.4","12.7649106"],"… 28 more"],"asks":[["736.5","140.52972449"],["791","12.64222503"],"… 28 more"]}
```

**spot · trade**

```json
{"r":1798531995733,"us":1798531995733534,"v":"korbit","c":"trade+orderbook+ticker","m":{"symbol":"cfg_krw","timestamp":1798531995709,"type":"trade","data":[{"timestamp":1798531995700,"price":"80.92","qty":"787","isBuyerTaker":true,"tradeId":299019}]}}
```

```json
{"record_type":"trade","exchange":"korbit","market_type":"spot","symbol":"CFG-KRW","raw_symbol":"cfg_krw","recv_ts_ns":1798531995733534000,"event_ts_us":1798531995700000,"recv_seq":1,"sub_idx":0,"trade_id":"299019","price":"80.92","base_qty":"787","quote_qty":"63684.04","side":1,"is_snapshot":false}
```

**spot · ticker**

```json
{"r":1798531791170,"us":1798531791170531,"v":"korbit","c":"trade+orderbook+ticker","m":{"symbol":"rare_krw","timestamp":1798531791146,"type":"ticker","data":{"open":"15","high":"15","low":"15","close":"15","prevClose":"15","priceChange":"0","priceChangePercent":"0","volume":"0","quoteVolume":"0","bestAskPrice":"23.7","bestBidPrice":"15","lastTradedAt":1798264736850}}}
```

```json
{"record_type":"ticker","exchange":"korbit","market_type":"spot","symbol":"RARE-KRW","raw_symbol":"rare_krw","recv_ts_ns":1798531791170531000,"event_ts_us":1798531791146000,"recv_seq":0,"sub_idx":0,"last_px":"15","bid_px":"15","ask_px":"23.7","open_24h":"15","high_24h":"15","low_24h":"15","vol_24h_base":"0","turnover_24h_quote":"0","window_type":"rolling_24h"}
```
<!-- /samples -->

## Known limits

- No sequence numbers in order books.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws-api.korbit.co.kr/v2/public`. The built-in collector asks for `trade`, `orderbook` and `ticker` of every market with the status `launched` on one connection.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- The first messages after a subscription carry `snapshot: true`. Tell those trades apart by `is_snapshot`; they may repeat trades already received.

## History

- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week. One answer gives 200. There are no 3-minute and no monthly candles.
- Daily candles begin at 15:00 UTC (00:00 KST).
- The answer does not name the market.
- Answers hold candles from outside the period asked for: 27% of the rows when asking year by year. Filter them by time.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 25% | 5.0% | 100% | 4.1% | 0.89% | 0.70% | 0.67% | 35× smaller |
| order book | 93.0 MB | 24% | 4.2% | 100% | 3.8% | 0.83% | 0.65% | 0.62% | 36× smaller |
| ticker | 6.69 MB | 29% | 6.2% | 100% | 5.6% | 1.7% | 1.3% | 1.3% | 21× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 24.8 | 0.20 | 118 | 0.07 | 310 |
| Parquet zstd | 5.01 | 0.20 | 116 | 0.07 | 257 |
| WSVault level 1 | 100 | 1.2 | 254 | 0.88 | 204 |
| WSVault level 2 | 4.12 | 4.2 | 154 | 0.88 | 220 |
| WSVault level 3 | 0.89 | 5.1 | 455 | 0.79 | 391 |
| WSVault level 4 | 0.70 | 8.7 | 363 | 0.49 | 232 |
| WSVault level 5 | 0.67 | 42.7 | 347 | 0.67 | 233 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack korbit_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst -o korbit.wsvault
wsvault read --summary korbit.wsvault
wsvault read korbit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("korbit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('korbit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
