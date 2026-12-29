# Bitget

Exchange name in archives and options: `bitget` · Markets: spot, USDT-M perp

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade` | trade |
| `books1` | bbo |
| `books5`, `books15` | orderbook (snapshot) |
| `books` | orderbook (snapshot / update) |
| `ticker` | ticker (+ derivative and open interest on perps) |
| `candle*` | candle |
| subscription replies, `pong` | not normalized (raw kept losslessly) |

Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 0 rows not normalized.

## Collection and envelope

- File name: `bitget_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"action","arg":{"instType","channel","instId"},"data":[..],"ts"}`; `instType` `SPOT` is spot, anything else perp.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `size` / `side` / `tradeId` / `ts` | price / base_qty / side / trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` | levels |
| `seq` / `pseq` | seq_start, seq_end / seq_prev |
| `checksum` (`books` only) | checksum |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `lastPr`, `bidPr` `bidSz`, `askPr` `askSz`, `open24h`, `high24h`, `low24h` | ticker fields |
| `baseVolume` / `quoteVolume` | vol_24h_base / turnover_24h_quote |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPrice` / `indexPrice` / `fundingRate` / `nextFundingTime` | mark_funding fields |
| `holdingAmount` | open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `[ts, o, h, l, c, baseVol, quoteVol]` | open_ts_us, OHLC, vol_base, turnover_quote |

**bbo** (`books1`)

| Exchange field | Canonical field |
|---|---|
| `bids[0]` / `asks[0]` `[price, size]` | bid / ask (0 → `null` side) |
| `seq` | update_id |
| `ts` | event_ts_us |

## Known limits

- Coin-margined (`BTCUSD`) contracts are not covered.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws.bitget.com/v2/ws/public`. The built-in collector asks for `trade` of every trading spot pair and USDT perp.
- `books15` and `ticker` are taken only for BTC, ETH, SOL and XRPUSDT, `candle1m` only for the BTCUSDT perp. For every symbol, `books15` would bring about 12,000 rows a second and `ticker` about 17,000 (2026-12-28).
- One connection holds 100 symbols, one subscribe request 40. Connections are opened 1 s apart.
- Documented limits: 1,000 channels per connection (fewer than 50 recommended), 240 subscribe requests an hour, 4,096 bytes per request, 100 connections per address.
- The plain text `ping` keeps a connection open. A connection with only rarely traded symbols can be silent for long; it is alive as long as `pong` comes back.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- At 18:00 and 21:00 UTC the connections of several exchanges were cut at the same moment two days in a row (2026-12-28 and 29). They were usually back within 1 to 2 s.
- Some symbols contain Chinese characters (`哈基米USDT`). A candle request for this one was answered with `invalid symbol`.

## History

- Candles that can be downloaded: 1, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month (spot and perps). One answer gives 200.
- Requests 0.35 s apart get the connection cut without any refusal message. wsvault sends them 0.5 s apart.
- Daily spot candles begin at 16:00 UTC; daily perp candles are taken with days from 00:00 UTC. Do not compare the two by date.
- The exchange has a page for downloading past trades. Whether it can be used automatically is not confirmed.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 17% | 7.5% | 100% | 7.8% | 3.3% | 2.3% | 2.3% | 7.4× smaller |
| spot, order book | 44.1 MB | 15% | 6.3% | 100% | 6.3% | 2.3% | 1.8% | 1.8% | 8.1× smaller |
| spot, trades | 12.6 MB | 20% | 12% | 100% | 11% | 4.5% | 3.8% | 3.8% | 5.4× smaller |
| spot, ticker | 10.1 MB | 13% | 6.2% | 100% | 5.6% | 3.5% | 1.5% | 1.5% | 8.5× smaller |
| **perpetual, all channels** | 67.1 MB | 17% | 7.5% | 100% | 7.7% | 2.7% | 2.2% | 2.2% | 7.5× smaller |
| perpetual, order book | 26.3 MB | 16% | 7.3% | 100% | 7.2% | 2.6% | 2.0% | 2.0% | 8.0× smaller |
| perpetual, trades | 19.5 MB | 18% | 10% | 100% | 10.0% | 3.8% | 3.4% | 3.4% | 5.2× smaller |
| perpetual, ticker | 21.1 MB | 10% | 4.0% | 100% | 3.6% | 1.1% | 0.85% | 0.85% | 12× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 11.5 | 0.14 | 123 | 0.05 | 346 |
| Parquet zstd | 5.07 | 0.16 | 125 | 0.07 | 351 |
| WSVault level 1 | 67.1 | 0.77 | 290 | 1.5 | 203 |
| WSVault level 2 | 5.24 | 1.5 | 149 | 1.6 | 222 |
| WSVault level 3 | 2.23 | 6.7 | 317 | 1.5 | 282 |
| WSVault level 4 | 1.56 | 21.1 | 337 | 2.0 | 282 |
| WSVault level 5 | 1.53 | 74.7 | 343 | 1.6 | 282 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 11.2 | 0.17 | 126 | 0.06 | 327 |
| Parquet zstd | 5.03 | 0.25 | 124 | 0.09 | 334 |
| WSVault level 1 | 67.1 | 1.1 | 254 | 1.6 | 205 |
| WSVault level 2 | 5.18 | 2.1 | 210 | 1.7 | 224 |
| WSVault level 3 | 1.84 | 11.2 | 329 | 1.9 | 239 |
| WSVault level 4 | 1.50 | 27.9 | 335 | 1.5 | 256 |
| WSVault level 5 | 1.49 | 109.8 | 348 | 1.9 | 254 |
<!-- /size-table -->

## Examples

```sh
wsvault pack bitget_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitget.wsvault
wsvault read --summary bitget.wsvault
wsvault read bitget.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitget.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitget.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
