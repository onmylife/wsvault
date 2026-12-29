# Crypto.com

Exchange name in archives and options: `cryptocom` · Markets: spot, perps (`-PERP`)

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trade` | trade |
| `ticker` | ticker (+ open interest on perps) |
| `book` | orderbook (snapshot) |
| `candlestick` | candle |
| `mark`, `index`, `funding`, `estimatedfunding` | derivative |
| heartbeats, replies without `result.channel` | not normalized (raw kept losslessly) |

## Collection and envelope

- File name: `cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"id","method":"subscribe","result":{"channel","instrument_name","data"}}`; `id` 1 is the subscription reply with recent history (`is_snapshot`), -1 a push.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `p` / `q` / `s` / `d` / `t` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `a`, `b` `bs`, `k` `ks`, `h`, `l`, `v`, `vv` | last_px, bid, ask, high, low, vol_24h_base, turnover_24h_quote |
| `oi` | open_interest_base |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` / `u` | levels / seq |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `v` | mark_px / index_px / funding_rate / next_funding_rate, by channel |

**candle** (`candlestick`)

| Exchange field | Canonical field |
|---|---|
| `interval` | interval / interval_sec |
| `t` | open_ts_us |
| `o` / `h` / `l` / `c` | open / high / low / close |
| `v` | vol_base |
| `ut` | event_ts_us |

## Known limits

- Tickers send no open.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://stream.crypto.com/exchange/v1/market`. Wait 1 second after connecting before the first request. The limit is 100 requests a second.
- When the exchange sends `public/heartbeat`, answer `public/respond-heartbeat` with the same `id`.

| Market | Channels the built-in collector asks |
|---|---|
| every spot pair open for trading (516) | `trade`, `book` with 50 levels, `ticker`, 1-minute `candlestick` |
| every perp (408) | the same four, and `mark`, `funding` |

- Futures with an expiry date are not taken. `index` and `estimatedfunding` can be read but are not asked.
- One connection took 400 channels and refused more (error 40107 `EXCEED_MAX_SUBSCRIPTIONS`, 2026-12-27). The documents do not give this number. The collector puts 360 on a connection.
- `book` with 50 levels is the whole book every 500 ms. It can be read without the rows before it, so the collector keeps every book only for BTC_USDT and BTCUSD-PERP and one a minute for the others. Of `ticker` it keeps one every 10 seconds for every symbol.
- The exchange drops single connections now and then. Connect again.

Traps in the data:

- The subscription reply holds past trades. They come again after every reconnect, so remove duplicates by `trade_id`.
- The checksum `cs` of a book is not carried into the record.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 67.1 MB | 39% | 8.1% | 100% | 7.2% | 6.2% | 1.7% | 1.7% | 22× smaller |
| spot, order book | 61.5 MB | 40% | 6.9% | 100% | 6.1% | 6.1% | 1.6% | 1.6% | 25× smaller |
| spot, trades | 1.24 MB | 18% | 10% | 100% | 9.4% | 4.1% | 3.6% | 3.6% | 4.9× smaller |
| spot, ticker | 3.24 MB | 31% | 11% | 100% | 11% | 5.0% | 2.7% | 2.7% | 12× smaller |
| spot, candles | 1.12 MB | 17% | 9.4% | 100% | 8.8% | 5.1% | 2.7% | 2.7% | 6.1× smaller |
| **perpetual, all channels** | 67.1 MB | 24% | 8.1% | 100% | 7.4% | 3.6% | 1.2% | 1.2% | 19× smaller |
| perpetual, order book | 26.7 MB | 30% | 6.6% | 100% | 6.2% | 6.2% | 1.6% | 1.6% | 19× smaller |
| perpetual, ticker | 2.81 MB | 31% | 10% | 100% | 9.4% | 4.7% | 2.3% | 2.3% | 13× smaller |
| perpetual, funding, open interest | 36.1 MB | 14% | 7.0% | 100% | 6.3% | 1.8% | 0.77% | 0.77% | 19× smaller |
| perpetual, candles | 1.06 MB | 16% | 8.5% | 100% | 7.7% | 4.3% | 2.2% | 2.2% | 7.5× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 26.1 | 0.23 | 120 | 0.06 | 333 |
| Parquet zstd | 5.41 | 0.17 | 121 | 0.06 | 339 |
| WSVault level 1 | 67.1 | 0.84 | 154 | 1.7 | 140 |
| WSVault level 2 | 4.81 | 2.2 | 127 | 1.8 | 138 |
| WSVault level 3 | 4.18 | 7.8 | 229 | 1.9 | 234 |
| WSVault level 4 | 1.16 | 16.9 | 495 | 2.5 | 407 |
| WSVault level 5 | 1.14 | 43.0 | 486 | 2.1 | 404 |

Time and memory for the 67.1 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 15.9 | 0.19 | 128 | 0.07 | 340 |
| Parquet zstd | 5.45 | 0.23 | 124 | 0.08 | 330 |
| WSVault level 1 | 67.1 | 1.1 | 229 | 1.6 | 204 |
| WSVault level 2 | 4.99 | 1.9 | 210 | 1.6 | 223 |
| WSVault level 3 | 2.44 | 9.4 | 459 | 2.1 | 381 |
| WSVault level 4 | 0.83 | 35.6 | 375 | 1.8 | 301 |
| WSVault level 5 | 0.83 | 33.6 | 372 | 1.6 | 301 |
<!-- /size-table -->

## Examples

```sh
wsvault pack cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o cryptocom.wsvault
wsvault read --summary cryptocom.wsvault
wsvault read cryptocom.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("cryptocom.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('cryptocom.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
