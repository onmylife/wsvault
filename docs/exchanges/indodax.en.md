# Indodax

Exchange name in archives and options: `indodax` · Markets: spot (`btcidr`, `btcusdt` → `BTC-IDR`, `BTC-USDT` and others)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `market:trade-activity-<pair>` | trade |
| `market:order-book-<pair>` | orderbook (snapshot) |
| connect / subscribe replies (`id`) | not normalized (raw kept losslessly) |

Sample (2026-12-18, 10:00 UTC hour): 10,303 rows, 0 rows not normalized.

## Collection and envelope

- File name: `indodax_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Centrifugo layout `{"result":{"channel","data":{"data":..,"offset"}}}`.
- When one WebSocket frame carries two messages separated by a space, the collector keeps the frame as one row (`"m":{..} {..}`). `read` reads both messages, `sub_idx` running on (1,762 of 509,446 rows in a three-day sample).

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `[pair, time (s), id, taker side, price, quote amount, base amount]` | raw_symbol, event_ts_us, trade_id, side, price, -, base_qty |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `price` and `<base>_volume` (such as `btc_volume`) of `bid` / `ask` | levels |
| `offset` (the channel's publication number) | seq_start, seq_end |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797437547534,"us":1797437547534435,"v":"indodax","c":"btc","m":{"result":{"channel":"market:trade-activity-btcidr","data":{"data":[["btcidr",1797437546,45775164,"buy",791696000,"148340.00000000","0.00018737"]],"offset":15053709}}}}
```

```json
{"record_type":"trade","exchange":"indodax","market_type":"spot","symbol":"BTC-IDR","raw_symbol":"btcidr","recv_ts_ns":1797437547534435000,"event_ts_us":1797437546000000,"recv_seq":5,"sub_idx":0,"trade_id":"45775164","price":"791696000","base_qty":"0.00018737","quote_qty":"148340.07952","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797437535956,"us":1797437535956596,"v":"indodax","c":"btc","m":{"result":{"channel":"market:order-book-btcidr","data":{"data":{"pair":"btcidr","ask":[{"price":"792106000","btc_volume":"0.07000000","idr_volume":"55447420"},{"idr_volume":"79737998","price":"792206000","btc_volume":"0.10065311"},"… 48 more"],"bid":[{"idr_volume":"87703143","price":"791647000","btc_volume":"0.11078567"},{"price":"791557000","btc_volume":"0.00611049","idr_volume":"4836801"},"… 48 more"]},"offset":80947434}}}}
```

```json
{"record_type":"orderbook","exchange":"indodax","market_type":"spot","symbol":"BTC-IDR","raw_symbol":"btcidr","recv_ts_ns":1797437535956596000,"event_ts_us":1797437535956596,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"seq_start":80947434,"seq_end":80947434,"bids":[["791647000","0.11078567"],["791557000","0.00611049"],"… 48 more"],"asks":[["792106000","0.07000000"],["792206000","0.10065311"],"… 48 more"]}
```
<!-- /samples -->

## Known limits

- `quote_qty` is price × base (the row's quote amount is cut to whole units). The side was checked by the price direction of trades at one time (2 of 473 the other way).
- Times are whole seconds; book rows carry no exchange time (the receive time is used).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The built-in collector takes trades of every pair that is not under maintenance. Books are taken for `btcidr` and `btcusdt` only.
- **One connection takes 128 subscriptions.** The 129th is refused with `limit exceeded` (code 106; seen 2026-12-29, not in the exchange's documents). Book subscriptions count too. The collector puts up to 110 pairs on one connection, so 411 pairs use four connections opened one second apart.
- The first request on a connection needs the token the exchange publishes. The built-in collector reads it from the environment variable `INDODAX_PUBLIC_TOKEN` and sends it on every connection.
- Answer the server's `{}` with `{}`.
- The collector reconnects after 45 seconds without data. Connections of rarely traded pairs may stay quiet for up to 30 minutes while the exchange's signals keep coming.
- The exchange sometimes closes with code 3010 (`insufficient state`, `reconnect: true`). Just connect again. It also drops connections without a closing signal at times.
- Every book message is the whole book.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 19% | 5.2% | 100% | 4.9% | 4.6% | 1.9% | 1.6% | 10× smaller |
| order book | 97.6 MB | 19% | 4.6% | 100% | 4.5% | 4.2% | 1.6% | 1.3% | 12× smaller |
| trades | 2.37 MB | 30% | 19% | 100% | 18% | 8.1% | 7.0% | 7.0% | 4.3× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 19.3 | 0.10 | 136 | 0.05 | 335 |
| Parquet zstd | 5.19 | 0.10 | 129 | 0.06 | 294 |
| WSVault level 1 | 100.0 | 0.83 | 190 | 0.49 | 172 |
| WSVault level 2 | 4.94 | 1.2 | 183 | 0.51 | 218 |
| WSVault level 3 | 4.59 | 10.6 | 377 | 0.77 | 300 |
| WSVault level 4 | 1.93 | 62.5 | 431 | 0.74 | 242 |
| WSVault level 5 | 1.55 | 201.3 | 435 | 0.67 | 246 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack indodax_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o indodax.wsvault
wsvault read --summary indodax.wsvault
wsvault read indodax.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("indodax.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('indodax.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
