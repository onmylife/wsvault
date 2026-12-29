# MEXC

Exchange name in archives and options: `mexc` · Markets: spot

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `spot@public.aggre.deals.v3.api.pb` (protobuf 314) | trade |
| `spot@public.limit.depth.v3.api.pb@SYM@N` (303) | orderbook (snapshot) |
| `spot@public.miniTicker(s)` (309 / 310) | ticker |
| REST backfill rows (`"source":"rest-agg"`) | trade with `is_backfill: true` (left out unless `--include-backfill`) |
| collector best-quote rows | bbo |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `mexc_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- The binary frame is kept as `{"protobufBase64":".."}` in the envelope and decoded on read.
- Backfill rows: `{"r","event_ms","symbol","source":"rest-agg","m":{"p","q","T","m",..}}`.

## Field mapping

**trade (deals)**

| Exchange field | Canonical field |
|---|---|
| field 1 / 2 | price / base_qty |
| field 3 (1 buy, 2 sell) | side |
| field 4 | event_ts_us |
| field 5 | trade_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| field 1 / 2 levels | asks / bids |
| field 4 (version) | seq_start / seq_end |

**ticker**

| Exchange field | Canonical field |
|---|---|
| fields 2 / 5 / 6 | last_px / high_24h / low_24h |
| fields 8 / 7 | vol_24h_base / turnover_24h_quote |

**backfill trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` | price / base_qty |
| `m` (buyer is maker) | side |
| `T` (cut to the second) | event_ts_us |
| — | trade_id `bf_{event_ts_us}_{recv_seq}_{sub_idx}` |

**bbo** (collector best-quote rows)

| Exchange field | Canonical field |
|---|---|
| `c` | symbol / raw_symbol |
| `b` / `bs` | bid_px / bid_qty (that side `null` when its price or size is 0) |
| `a` / `as` | ask_px / ask_qty (likewise) |
| (computed) | mid_px / spread, with both sides |
| `t` | event_ts_us |
| — | update_id `null` |

## Known limits

- Backfill trades may repeat WebSocket trades of the same hour; they are left out by default (`backfill_excluded` in the summary).
- Mini tickers send no open: `open_24h` is null.
- Futures messages are stored as received by the collector, but not yet turned into records.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- Spot uses `wss://wbs-api.mexc.com/ws`; the messages are binary (protobuf).
- The built-in collector asks for the trades (`aggre.deals`, 100 ms) and the 20-level book (`limit.depth`) of every tradable USDT pair. One connection takes `miniTickers` of all symbols.
- Pairs without USDT are not taken: 299 of 1,503, about 3% of the turnover (2026-12-28).
- One connection holds 15 symbols (30 subscriptions), which makes a little over 80 connections. The edge for one IP was 95 to 117 connections (2026-12-27).
- A refusal is the message `{"id":0,"code":0,"msg":"IP cannot access."}` or a close with `Bye`. The collector opens one connection a second and waits at least 60 s after a refusal.
- The exchange sometimes drops dozens of connections at once.
- At 18:00 and 21:00 UTC the connections of several exchanges were cut at the same moment two days in a row (2026-12-28 and 29). Most exchanges were back within 1 to 2 s; MEXC may refuse new connections for 60 to 70 s.
- `{"method":"PING"}` keeps a connection open.
- REST `aggTrades` merges trades of the same price, so its number of trades cannot be compared with the live rows. Compare the summed quantity by second, price and side.
- Trade ids can be meaningless, such as `X0_X0`. Do not remove duplicates by id.
- Some symbols contain Chinese characters or brackets (`GOLD(PAXG)USDT`).
- Futures are stored apart under the name `mexcperp`. The address is `wss://contract.mexc.com/edge`; `sub.deal`, `sub.ticker` and books are taken. Only `BTC_USDT` gets the book changes; for the others a 20-level book is kept once a minute. One connection holds 60 contracts.

## History

- Spot candles: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month, 1,000 in one answer. Futures have the same kinds; a period of 1,900 candles is asked for at a time.
- Gaps in the live spot trades can be filled from REST `aggTrades`. For BTC all 250 minutes compared agreed with the 1-minute candles (2026-12-28). These rows have no trade id and their time is cut to the second. This does not work for futures.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 30% | 15% | 100% | 13% | 2.4% | 2.0% | 1.9% | 15× smaller |
| spot, order book | 50.6 MB | 29% | 12% | 100% | 11% | 1.7% | 1.5% | 1.5% | 19× smaller |
| spot, trades | 15.0 MB | 26% | 14% | 100% | 14% | 4.1% | 3.0% | 3.0% | 8.8× smaller |
| spot, ticker | 1.49 MB | 48% | 26% | 100% | 27% | 7.8% | 6.9% | 6.9% | 7.0× smaller |
| **perpetual, all channels** | 67.1 MB | 38% | 23% | 100% | 22% | 13% | 6.4% | 6.4% | 5.9× smaller |
| perpetual, messages without records | 67.1 MB | 38% | 23% | 100% | 22% | 13% | 6.4% | 6.4% | 5.9× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 20.3 | 0.18 | 127 | 0.06 | 341 |
| Parquet zstd | 9.84 | 0.25 | 126 | 0.10 | 344 |
| WSVault level 1 | 67.1 | 1.2 | 293 | 0.72 | 205 |
| WSVault level 2 | 8.66 | 1.8 | 199 | 0.72 | 227 |
| WSVault level 3 | 1.58 | 5.5 | 284 | 1.7 | 215 |
| WSVault level 4 | 1.32 | 10.1 | 311 | 1.8 | 218 |
| WSVault level 5 | 1.30 | 32.2 | 310 | 1.7 | 227 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 25.3 | 0.27 | 125 | 0.08 | 301 |
| Parquet zstd | 15.5 | 0.45 | 125 | 0.14 | 282 |
| WSVault level 1 | 67.1 | 1.2 | 282 | 0.67 | 204 |
| WSVault level 2 | 14.9 | 2.1 | 201 | 0.69 | 224 |
| WSVault level 3 | 8.96 | 7.1 | 402 | 0.91 | 404 |
| WSVault level 4 | 4.32 | 29.1 | 529 | 1.5 | 449 |
| WSVault level 5 | 4.28 | 32.7 | 513 | 1.6 | 450 |
<!-- /size-table -->

## Examples

```sh
wsvault pack mexc_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o mexc.wsvault
wsvault read --summary mexc.wsvault
wsvault read mexc.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("mexc.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('mexc.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
