# dYdX v4

Exchange name in archives and options: `dydx` · Markets: perp

## Support matrix

!!! note "Every row is archived losslessly; this table is about `read` only"
    "Not normalized" in this table means the row is not converted into a canonical record by `read`.
    Every original message is still compressed 100% losslessly by `pack` and restored byte for byte by
    `unpack` and `read --raw`. In `read --summary` such rows count as `rows_unsupported`; rows the
    parser does not recognise count as `rows_unknown`. Both are archived just the same.

| Channel | Canonical record (`read`) |
|---|---|
| `v4_trades` | trade |
| `v4_orderbook` | orderbook (snapshot / update) |
| `v4_candles` | candle |
| `v4_markets` | derivative (oracle price as index, next funding, open interest) |
| `connected`, `unsubscribed`, `error` and any type other than `subscribed` / `channel_data` | not normalized (raw kept losslessly) |

## Collection and envelope

- File name: `dydx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` (see [Collector spec](../guide/collector-spec.md)).
- Indexer rows `{"type":"subscribed"|"channel_data","channel","id","contents"}`; `subscribed` rows are snapshots.

## Field mapping

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `size` / `side` / `id` / `createdAt` | price / base_qty / side / trade_id / event_ts_us |
| `type` (`LIQUIDATED`) | is_liquidation |

**derivative**

| Exchange field | Canonical field |
|---|---|
| `oraclePrice` / `nextFundingRate` / `openInterest` | index_px / next_funding_rate / open_interest_base |

**candle**

| Exchange field | Canonical field |
|---|---|
| `startedAt` / `resolution` / OHLC / `baseTokenVolume` / `usdVolume` / `trades` | candle fields |

**orderbook** (`v4_orderbook`)

| Exchange field | Canonical field |
|---|---|
| `subscribed` `contents.bids` / `asks` `{price, size}` | snapshot |
| `channel_data` `contents.bids` / `asks` `[price, size]` | update (size 0 deletes) |
| — | seq_*, checksum `null`; event_ts_us = receive time (no exchange time) |

## Known limits

- Order book rows carry no exchange time or sequence.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://indexer.dydx.trade/v4/ws`. The built-in collector asks only `v4_trades` and `v4_orderbook` of BTC-USD. `v4_candles` and `v4_markets` can be read but are not asked.
- The limits on connections and subscriptions are not confirmed.

Traps in the data:

- The first answer, `subscribed`, holds past trades and the whole book. Those trades have `is_snapshot` true. They come again after every reconnect, so remove duplicates by `trade_id`.
- After that the book comes as changes. There is no sequence, so a missing row cannot be noticed.
- Price levels have two shapes: `{price, size}` in the first answer, `[price, size]` in changes.
- The exchange sends only the oracle price, so `mark_px` is `null`.

## History

- WSVault has no download of past candles or trades for this exchange.
- `/v4/perpetualMarkets` gives oracle price, open interest, volume and next funding of the moment only. Past values cannot be had from it.

## Examples

```sh
wsvault pack dydx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o dydx.wsvault
wsvault read --summary dydx.wsvault
wsvault read dydx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("dydx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('dydx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
