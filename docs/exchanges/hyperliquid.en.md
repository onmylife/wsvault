# Hyperliquid

Exchange name in archives and options: `hyperliquid` · Markets: perp (USDC), spot pairs (`PURR/USDC`, `@107`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades` | trade |
| `bbo` | bbo |
| `l2Book`, `l2Book_REF` | orderbook (snapshot) |
| `candle` | candle |
| `activeAssetCtx` (perp) | derivative (mark_funding, open_interest) |
| spot `activeAssetCtx`, `1M` candles, `l2Book_AGG*`, `subscriptionResponse`, `pong` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 14,540 rows, 4 not normalized: `subscriptionResponse`.

## Collection and envelope

- File name: `hyperliquid_perp_20261217T000000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Either the collector envelope `{"r","us","m":{"channel","data"}}` or recorder rows `{"stream","ts_utc","raw"}`.
- Perp coins (`BTC`) become `BTC-USDC`.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `px` / `sz` | price / base_qty |
| `side` (`B` / `A`) | side 1 / -1 |
| `tid` | trade_id |
| `time` | event_ts_us |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `ctx.markPx` / `oraclePx` / `funding` | mark_px / index_px / funding_rate |
| `ctx.openInterest` | open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `t` / `o h l c` / `v` / `n` | open_ts_us / OHLC / vol_base / trade_count |

**bbo** (`bbo`)

| Exchange field | Canonical field |
|---|---|
| `bbo[0]` / `bbo[1]` `{px, sz}` | bid / ask (`null` or 0 → that side `null`) |
| `time` | event_ts_us; update_id `null` |

**orderbook** (`l2Book`, `l2Book_REF`)

| Exchange field | Canonical field |
|---|---|
| `levels[0]` / `levels[1]` `{px, sz}` | bids / asks (snapshot) |
| — | depth_limit = the longer side; seq_*, checksum `null` |
| `time` | event_ts_us |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797467266334,"us":1797467266334497,"v":"hyperliquid","c":"btc","m":{"channel":"trades","data":[{"coin":"BTC","side":"A","px":"43898.0","sz":"0.00068","time":1797467265842,"hash":"0x68…","tid":600969503440667,"users":["0x65…","0xfc…"]}]}}
```

```json
{"record_type":"trade","exchange":"hyperliquid","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC","recv_ts_ns":1797467266334497000,"event_ts_us":1797467265842000,"recv_seq":6,"sub_idx":0,"trade_id":"600969503440667","price":"43898.0","base_qty":"0.00068","quote_qty":"29.85064","side":-1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1797467283525,"us":1797467283525400,"v":"hyperliquid","c":"btc","m":{"channel":"l2Book","data":{"coin":"BTC","time":1797467283227,"levels":[[{"px":"44041.0","sz":"12.48106","n":54},{"px":"44040.0","sz":"1.78468","n":5},"… 18 more"],[{"px":"44042.0","sz":"2.75727","n":14},{"px":"44043.0","sz":"0.01817","n":1},"… 18 more"]]}}}
```

```json
{"record_type":"orderbook","exchange":"hyperliquid","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC","recv_ts_ns":1797467283525400000,"event_ts_us":1797467283227000,"recv_seq":13,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[["44041.0","12.48106"],["44040.0","1.78468"],"… 18 more"],"asks":[["44042.0","2.75727"],["44043.0","0.01817"],"… 18 more"]}
```

**perp · derivative**

```json
{"r":1797467267419,"us":1797467267419274,"v":"hyperliquid","c":"btc","m":{"channel":"activeAssetCtx","data":{"coin":"BTC","ctx":{"funding":"0.0000125","openInterest":"48754.093","prevDayPx":"44483.0","dayNtlVlm":"4009785384.675154686","premium":"-0.0001935535","oraclePx":"43915.5","markPx":"43898.0","midPx":"43906.5","impactPxs":["43906.0","43907.0"],"dayBaseVlm":"91642.4256899999"}}}}
```

```json
{"record_type":"derivative","exchange":"hyperliquid","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC","recv_ts_ns":1797467267419274000,"event_ts_us":1797467267419274,"recv_seq":11,"sub_idx":0,"sub_event":"mark_funding","mark_px":"43898.0","index_px":"43915.5","funding_rate":"0.0000125"}
```

**perp · candle**

```json
{"r":1797467266411,"us":1797467266411534,"v":"hyperliquid","c":"btc","m":{"channel":"candle","data":{"t":1797467220000,"T":1797467279999,"s":"BTC","i":"1m","o":"43906.0","c":"43898.0","h":"43906.0","l":"43889.0","v":"8.2186","n":137}}}
```

```json
{"record_type":"candle","exchange":"hyperliquid","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC","recv_ts_ns":1797467266411534000,"event_ts_us":1797467266411534,"recv_seq":9,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797467220000000,"open":"43906.0","high":"43906.0","low":"43889.0","close":"43898.0","vol_base":"8.2186","trade_count":137}
```
<!-- /samples -->

## Known limits

- 24-hour context fields (`prevDayPx`, `dayBaseVlm`, `dayNtlVlm`) are not mapped: their window is not settled by the data.
- Candles carry no closed flag.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- There is one address, `wss://api.hyperliquid.xyz/ws`. Send `{"method":"ping"}` every 20 seconds.
- What the built-in collector asks:

| Channel | Symbols |
|---|---|
| `trades` | every listed perp (177 on 2026-12-29) and every spot pair traded in the last day (183 of 363 on 2026-12-29). Spot names containing `#` are left out |
| `l2Book` | BTC, ETH, SOL, XRP, HYPE perps |
| `activeAssetCtx`, 1-minute `candle` | BTC perp |

- The limits for one address (IP) are 10 connections, 30 new connections a minute, 1,000 subscriptions and 2,000 messages a minute. The collector puts up to 250 symbols on a connection and sends subscription requests 0.12 seconds apart.
- The exchange may close a connection itself. One was closed after about 10,531 seconds with code 1000 `Expired` (2026-12-24). This is not an error: connect again.
- `l2Book` is the whole book every time, not changes.

Traps in the data:

- The first `trades` message after subscribing repeats past trades. They have `is_snapshot` true. Of 857,503 trades 580 were repeats, but the same messages also held 290 trades not seen before. Do not drop the message; remove duplicates by `trade_id`.
- One `activeAssetCtx` row gives a funding record and an open interest record with the same `sub_idx`. Tell them apart by `sub_event`.
- Some names are unusual: `kPEPE` starts in lower case, `cash:TSLA` has a colon, `@107` is only a number. Some cannot be used in a file name as they are.
- 1-minute candles matched the trades of their minute in 89.7% of cases (2026-12-24, one hour).

## History

- Perp candles: `candleSnapshot` of `POST /info`, in 1m, 3m, 5m, 15m, 30m, 1h, 4h, 1d, 1w and 1M. WSVault asks from 2023-06-01 on. How many candles one answer can hold is not confirmed.
- Hourly funding: `fundingHistory`, up to 500 rows an answer. A request weighs 20 plus 1 for every 20 rows; the limit is 1,200 a minute per address.
- Past open interest is not served. `metaAndAssetCtxs` gives only the value of the moment.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 27% | 14% | 100% | 14% | 9.2% | 6.8% | 6.8% | 4.0× smaller |
| spot, order book | 4.90 MB | 33% | 21% | 100% | 21% | 9.3% | 8.0% | 8.0% | 4.2× smaller |
| spot, trades | 61.8 MB | 29% | 15% | 100% | 14% | 11% | 8.8% | 8.6% | 3.3× smaller |
| spot, funding, open interest | 20.2 MB | 18% | 9.9% | 100% | 10% | 4.4% | 3.8% | 3.8% | 4.7× smaller |
| spot, candles | 12.9 MB | 16% | 9.8% | 100% | 9.5% | 2.8% | 2.3% | 2.3% | 7.0× smaller |
| **perpetual, all channels** | 66.9 MB | 33% | 17% | 100% | 17% | 13% | 10% | 10.0% | 3.3× smaller |
| perpetual, order book | 3.50 MB | 34% | 20% | 100% | 20% | 9.0% | 7.3% | 7.3% | 4.6× smaller |
| perpetual, trades | 57.8 MB | 34% | 17% | 100% | 16% | 14% | 10% | 9.9% | 3.3× smaller |
| perpetual, funding, open interest | 2.98 MB | 19% | 11% | 100% | 11% | 5.0% | 4.3% | 4.3% | 4.4× smaller |
| perpetual, candles | 2.30 MB | 17% | 10% | 100% | 9.3% | 3.0% | 2.4% | 2.4% | 7.0× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 26.9 | 0.14 | 130 | 0.05 | 317 |
| Parquet zstd | 13.8 | 0.24 | 133 | 0.07 | 310 |
| WSVault level 1 | 100 | 0.92 | 144 | 0.46 | 140 |
| WSVault level 2 | 13.8 | 2.0 | 132 | 0.63 | 175 |
| WSVault level 3 | 9.18 | 7.0 | 306 | 0.75 | 286 |
| WSVault level 4 | 6.80 | 181.8 | 473 | 1.2 | 236 |
| WSVault level 5 | 6.80 | 186.7 | 473 | 0.79 | 236 |

Time and memory for the 66.9 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 22.4 | 0.11 | 127 | 0.04 | 315 |
| Parquet zstd | 11.4 | 0.18 | 126 | 0.06 | 307 |
| WSVault level 1 | 66.9 | 0.58 | 229 | 0.31 | 172 |
| WSVault level 2 | 11.1 | 1.2 | 136 | 0.36 | 255 |
| WSVault level 3 | 8.96 | 3.4 | 283 | 0.41 | 151 |
| WSVault level 4 | 6.73 | 43.8 | 308 | 0.58 | 157 |
| WSVault level 5 | 6.67 | 116.8 | 337 | 0.53 | 165 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault pack hyperliquid_perp_20261217T000000Z_raw_run-1-1.jsonl.zst -o hyperliquid.wsvault
wsvault read --summary hyperliquid.wsvault
wsvault read hyperliquid.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("hyperliquid.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('hyperliquid.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
