# Bitso

Exchange name in archives and options: `bitso` · Markets: spot (`btc_mxn`, `btc_usd`, `btc_usdt`, `btc_ars`, `btc_usds`, `usd_mxn` → `BTC-MXN` and so on)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades` | trade |
| REST book snapshots `{"success":true,"payload":{..}}` (recorded by the collector on connecting) | orderbook (snapshot) |
| `diff-orders`: changes of single orders (order id, amount left) | not normalized (raw kept losslessly) · not price levels, and the amount left of an order already resting is unknown, so they cannot be applied to a book |
| `orders`: the 20 best orders | not normalized (raw kept losslessly) |
| `ka` (keep-alive), subscription replies | not normalized (raw kept losslessly) |

Sample (2026-12-18, 10:00 UTC hour): of 240,094 rows the 74 trade rows give records; 239,840 `diff-orders` rows and 180 `ka` rows are not normalized.

## Collection and envelope

- File name: `bitso_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"type","book","payload"}`. REST snapshots carry `sequence`, `updated_at` and `bids` / `asks` (`{"book","price","amount"}`) in `payload`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `r` / `a` / `i` | price / base_qty / trade_id |
| `t` (the taker's side: 0 buy, 1 sell) | side |
| `x` (ms) | event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `price` / `amount` | levels |
| `sequence` | seq_start, seq_end |
| `updated_at` | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797440352103,"us":1797440352103762,"v":"bitso","c":"btc","m":{"payload":[{"a":"0.00017504","i":205988693,"mo":"OuQRrueejIvKDu5Z","r":"42837","t":0,"to":"KlkQR2mAvzNs234j","v":"7.49818848","x":1797440351928}],"sent":1797440352000,"book":"btc_usd","type":"trades"}}
```

```json
{"record_type":"trade","exchange":"bitso","market_type":"spot","symbol":"BTC-USD","raw_symbol":"btc_usd","recv_ts_ns":1797440352103762000,"event_ts_us":1797440351928000,"recv_seq":44,"sub_idx":0,"trade_id":"205988693","price":"42837","base_qty":"0.00017504","quote_qty":"7.49818848","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797440286861,"us":1797440286861119,"v":"bitso","c":"rest_snap","m":{"payload":{"updated_at":"2026-12-16T16:58:06+00:00","sequence":"237185108","bids":[{"book":"btc_usds","price":"42683","amount":"0.01167289"},{"book":"btc_usds","price":"42617","amount":"0.01688917"},"… 25 more"],"asks":[{"book":"btc_usds","price":"42999","amount":"0.02856917"},{"book":"btc_usds","price":"43000","amount":"0.01688917"},"… 40 more"]},"success":true}}
```

```json
{"record_type":"orderbook","exchange":"bitso","market_type":"spot","symbol":"BTC-USDS","raw_symbol":"btc_usds","recv_ts_ns":1797440286861119000,"event_ts_us":1797440286000000,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"seq_start":237185108,"seq_end":237185108,"bids":[["42683","0.01167289"],["42617","0.01688917"],"… 25 more"],"asks":[["42999","0.02856917"],["43000","0.01688917"],"… 40 more"]}
```
<!-- /samples -->

## Known limits

- That `t` is the taker's side was checked by finding the trade's maker order id (`mo`) in `diff-orders`: in all 146 cases the maker order is on the other side. `a` is in the base currency (`v` = `a` × `r`).
- The book is only the REST snapshot taken on connecting; later changes (`diff-orders`) are per order and are not converted.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws.bitso.com`.
- The built-in collector takes `trades` of every market. All 50 were asked on one connection and none was refused (2026-12-29). We found no documented limit. Subscription requests go out 0.12 seconds apart.
- `diff-orders` is asked for the bitcoin markets (`btc_*`) only. At every connection the whole book of each of them is fetched once from `https://api.bitso.com/v3/order_book/?book=…` and written alongside.
- `orders` is not asked. Keep-alive rows (`ka`) are no longer stored; older files still have them.
- Nearly all rows are `diff-orders`. It is normal that there are far fewer records than rows.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 23% | 13% | 100% | 14% | 5.1% | 4.4% | 4.3% | 5.3× smaller |
| messages without records | 99.3 MB | 23% | 13% | 100% | 14% | 5.0% | 4.3% | 4.2% | 5.3× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 23.1 | 0.20 | 164 | 0.07 | 320 |
| Parquet zstd | 13.3 | 0.33 | 163 | 0.10 | 304 |
| WSVault level 1 | 100 | 0.83 | 139 | 0.57 | 139 |
| WSVault level 2 | 13.7 | 1.2 | 160 | 0.54 | 174 |
| WSVault level 3 | 5.07 | 6.7 | 269 | 0.79 | 247 |
| WSVault level 4 | 4.37 | 10.6 | 242 | 0.66 | 167 |
| WSVault level 5 | 4.30 | 36.7 | 240 | 0.77 | 167 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack bitso_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o bitso.wsvault
wsvault read --summary bitso.wsvault
wsvault read bitso.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitso.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitso.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
