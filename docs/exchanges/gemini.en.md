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

Live messages stored in each format with nothing lost, measured 2026-12-29. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 67.1 MB | 15% | 8.7% | 100% | 8.8% | 2.8% | 2.0% | 2.0% | 7.5× smaller |
| order book | 66.2 MB | 15% | 8.6% | 100% | 8.7% | 2.7% | 2.0% | 2.0% | 7.5× smaller |

Time and memory for the 67.1 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 10.0 | 0.12 | 153 | 0.05 | 337 |
| Parquet zstd | 5.83 | 0.19 | 152 | 0.08 | 253 |
| WSVault level 1 | 67.1 | 0.62 | 258 | 0.61 | 204 |
| WSVault level 2 | 5.90 | 1.1 | 172 | 0.58 | 224 |
| WSVault level 3 | 1.89 | 4.3 | 492 | 1.1 | 366 |
| WSVault level 4 | 1.33 | 22.8 | 472 | 0.62 | 225 |
| WSVault level 5 | 1.33 | 22.0 | 470 | 0.80 | 225 |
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
