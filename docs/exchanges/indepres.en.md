# Independent Reserve

Exchange name in archives and options: `indepres` · Markets: spot (`xbt-aud`, `xbt-sgd` and others → `BTC-AUD`, `BTC-SGD`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `ticker-*` `Trade` | trade |
| the second copy of a trade (see below) | not normalized (raw kept losslessly) |
| `orderbook-*` `NewOrder` / `OrderChanged` / `OrderCanceled` | not normalized (raw kept losslessly) · changes of single orders, with no snapshot to apply them to |
| `Subscriptions` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 10:00 UTC hour): of 487,378 rows, 46 trades give records; the rest (order events and second copies of trades) are not normalized.

## Collection and envelope

- File name: `indepres_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"Channel","Nonce","Data","Time","Event"}`.
- A trade comes once on every subscribed ticker channel, the copies back to back (trades of unsubscribed pairs such as `xbt-usd` and `xbt-nzd` too). A copy with the `TradeGuid` of the trade just before is skipped. In a three-day sample all 2,739 trades came twice, always adjacent.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `TradeGuid` / `Price` / `Volume` | trade_id / price / base_qty |
| `Side` (the taker's) | side |
| `Pair` (not the channel name) | raw_symbol |
| `TradeDate` (with its local offset) | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797443503011,"us":1797443503011235,"v":"indepres","c":"btc","m":{"Channel":"ticker-xbt-aud","Nonce":20,"Data":{"TradeGuid":"e879d78f-513c-47ef-b498-7a1318f6513d","Pair":"xbt-usd","TradeDate":"2026-12-17T04:51:42.9178727+11:00","Price":42900,"Volume":0.02,"BidGuid":"4d9bc947-a418-4a92-86f0-c7623092b77a","OfferGuid":"d82cd28e-99c4-4e79-bce3-56a567ec97ad","Side":"Sell"},"Time":1797443502947,"Event":"Trade"}}
```

```json
{"record_type":"trade","exchange":"indepres","market_type":"spot","symbol":"BTC-USD","raw_symbol":"xbt-usd","recv_ts_ns":1797443503011235000,"event_ts_us":1797443502917872,"recv_seq":23,"sub_idx":0,"trade_id":"e879d78f-513c-47ef-b498-7a1318f6513d","price":"42900","base_qty":"0.02","quote_qty":"858","side":-1,"is_snapshot":false}
```
<!-- /samples -->

## Known limits

- That `Side` is the taker's was checked by which of the two orders rested first (61 of 64).
- The book is not normalized (order events only, no snapshot).
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- There is no subscribe message. The `subscribe=` part of the address names the channels.
- The built-in collector takes `ticker-<coin>-aud` of every coin. One ticker channel brings the coin's trades against every currency, so one channel a coin is enough. With two, each trade comes twice.
- Order events (`orderbook-*`) are taken for `xbt-aud` and `xbt-sgd` only.
- We found no channel limit in the exchange's documents. On 2026-12-29 all 74 coins were asked in one address and none was refused.
- Order events come all the time, but often only one trade in several minutes. No trades does not mean a dead connection. The collector reconnects after 75 seconds without any data.
- Bitcoin is written `xbt`; in `symbol` it is `BTC`.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 17% | 8.8% | 100% | 8.9% | 3.5% | 2.8% | 2.8% | 5.9× smaller |
| messages without records | 99.5 MB | 17% | 8.7% | 100% | 8.7% | 3.4% | 2.7% | 2.7% | 6.1× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 16.8 | 0.10 | 148 | 0.05 | 299 |
| Parquet zstd | 8.83 | 0.17 | 128 | 0.07 | 333 |
| WSVault level 1 | 100 | 0.61 | 139 | 0.46 | 172 |
| WSVault level 2 | 8.86 | 0.86 | 163 | 0.57 | 219 |
| WSVault level 3 | 3.46 | 2.7 | 226 | 0.46 | 241 |
| WSVault level 4 | 2.83 | 54.9 | 396 | 0.58 | 183 |
| WSVault level 5 | 2.83 | 62.7 | 395 | 0.63 | 183 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack indepres_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o indepres.wsvault
wsvault read --summary indepres.wsvault
wsvault read indepres.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("indepres.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('indepres.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
