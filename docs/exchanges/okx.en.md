# OKX

Exchange name in archives and options: `okx` · Markets: spot, USDT-margined swaps, coin-margined swaps (`-USD-SWAP`), futures

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `trades` | trade |
| `bbo-tbt` | bbo |
| `books5` | orderbook (snapshot, depth 5) |
| `books`, `books-l2-tbt`, `books50-l2-tbt` | orderbook (snapshot / update) |
| `tickers` | ticker |
| `mark-price`, `index-tickers`, `funding-rate`, `open-interest` | derivative |
| `liquidation-orders` | derivative (liquidation) |
| `candle*` | candle |
| `event` replies | not normalized (raw kept losslessly) |
| books of coin-margined swaps | not normalized (raw kept losslessly) · sizes in USD contracts |

A1 sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 80,000 rows, 4,854 not normalized: `books5` of coin-margined swaps (`-USD-SWAP`, sizes in USD contracts).

## Collection and envelope

- File name: `okx_deriv_20261216T220000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- `{"arg":{"channel","instId"},"action"?,"data":[..]}` in the collector envelope. The market of each record comes from `instId` (`-SWAP` perp, two hyphens futures), so one file may mix markets.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `px` | price |
| `sz` (spot) | base_qty |
| `sz` (linear swap) | raw_contracts; base_qty = sz × contract size |
| `sz` (`BTC-USD-SWAP`) | raw_contracts; quote_qty = sz × 100 USD |
| `side` | side |
| `tradeId` / `ts` | trade_id / event_ts_us |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `bids` / `asks` | levels (× contract size on swaps) |
| `seqId` / `prevSeqId` | seq_start, seq_end / seq_prev |
| `checksum` (full books only) | checksum |

**ticker**

| Exchange field | Canonical field |
|---|---|
| `last`, `lastSz`, `bidPx` `bidSz`, `askPx` `askSz` | last_px, last_qty, bid, ask |
| `open24h` / `high24h` / `low24h` | 24h fields |
| spot `vol24h` / `volCcy24h` | vol_24h_base / turnover_24h_quote |
| swap `volCcy24h` | vol_24h_base |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `markPx` / `idxPx` | mark_px / index_px |
| `fundingRate` / `nextFundingRate` | funding_rate / next_funding_rate |
| `fundingTime`, `nextFundingTime` | next_funding_ts_us, funding_interval_sec |
| `oiCcy` | open_interest_base |
| `details[].side`, `bkPx`, `sz` | liq_side (sell closes a long), liq_px, liq_base_qty |

**bbo** (`bbo-tbt`)

| Exchange field | Canonical field |
|---|---|
| `bids[0]` / `asks[0]` `[px, sz, …]` | bid / ask; swap sizes are contracts × the confirmed size |
| `seqId` | update_id |
| `ts` | event_ts_us |

**candle** (`candle1m`, `candle1H`, …)

| Exchange field | Canonical field |
|---|---|
| channel name | interval / interval_sec |
| `[ts, o, h, l, c, vol, volCcy, volCcyQuote, confirm]` | open_ts_us, open, high, low, close |
| `vol` (spot) / `volCcy` (swaps) | vol_base |
| `volCcyQuote` | turnover_quote |
| `confirm` = `1` | is_closed |

## Known limits

- Contract sizes used: `BTC-USDT-SWAP` 0.01, `ETH-USDT-SWAP` 0.1 base; `BTC-USD-SWAP` 100 USD. Other swaps keep `raw_contracts` with `base_qty: null`.
- `books5` sends checksum 0: written as null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Examples

```sh
wsvault pack okx_deriv_20261216T220000Z_raw_run-1-1.jsonl.zst -o okx.wsvault
wsvault read --summary okx.wsvault
wsvault read okx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("okx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('okx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
