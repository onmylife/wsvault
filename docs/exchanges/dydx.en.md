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

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797432483016,"local_ts_us":1797432483016649,"m":{"type":"channel_data","connection_id":"ed8b2358-3f06-429c-a124-3250932306b9","message_id":38108,"id":"ETH-USD","channel":"v4_trades","version":"2.1.0","contents":{"trades":[{"id":"070c3d890000000200000002","size":"7.462","price":"1340","side":"SELL","createdAt":"2026-12-16T14:48:02.168Z","type":"LIMIT"}]}}}
```

```json
{"record_type":"trade","exchange":"dydx","market_type":"perp","symbol":"ETH-USD","raw_symbol":"ETH-USD","recv_ts_ns":1797432483016649000,"event_ts_us":1797432482168000,"recv_seq":22,"sub_idx":0,"trade_id":"070c3d890000000200000002","price":"1340","base_qty":"7.462","quote_qty":"9999.08","side":-1,"is_snapshot":false,"is_liquidation":false}
```

**perp · orderbook**

```json
{"r":1797432406938,"local_ts_us":1797432406938851,"m":{"type":"channel_data","connection_id":"ed8b2358-3f06-429c-a124-3250932306b9","message_id":8,"id":"BTC-USD","channel":"v4_orderbook","version":"1.0.0","contents":{"bids":[["43492","0"]]}}}
```

```json
{"record_type":"orderbook","exchange":"dydx","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1797432406938851000,"event_ts_us":1797432406938851,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"bids":[["43492","0"]],"asks":[]}
```

**perp · derivative**

```json
{"r":1797432408788,"local_ts_us":1797432408788064,"m":{"type":"channel_data","connection_id":"ed8b2358-3f06-429c-a124-3250932306b9","message_id":986,"channel":"v4_markets","version":"1.0.0","contents":{"oraclePrices":{"TIA-USD":{"oraclePrice":"0.22755912","effectiveAt":"2026-12-16T14:46:48.043Z","effectiveAtHeight":"118242568","marketId":33}}}}}
```

```json
{"record_type":"derivative","exchange":"dydx","market_type":"perp","symbol":"TIA-USD","raw_symbol":"TIA-USD","recv_ts_ns":1797432408788064000,"event_ts_us":1797432408043000,"recv_seq":10,"sub_idx":0,"sub_event":"mark_funding","index_px":"0.22755912"}
```

**perp · candle**

```json
{"r":1797432421821,"local_ts_us":1797432421821022,"m":{"type":"channel_data","connection_id":"ed8b2358-3f06-429c-a124-3250932306b9","message_id":7311,"id":"BTC-USD/1MIN","channel":"v4_candles","version":"1.0.0","contents":{"startedAt":"2026-12-16T14:46:00.000Z","ticker":"BTC-USD","resolution":"1MIN","low":"43470","high":"43470","open":"43470","close":"43470","baseTokenVolume":"0","usdVolume":"0","trades":0,"startingOpenInterest":"134.5858","orderbookMidPriceOpen":"43465.5","orderbookMidPriceClose":"43504.25"}}}
```

```json
{"record_type":"candle","exchange":"dydx","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1797432421821022000,"event_ts_us":1797432421821022,"recv_seq":12,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43470","high":"43470","low":"43470","close":"43470","vol_base":"0","turnover_quote":"0","trade_count":0}
```
<!-- /samples -->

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

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| perpetual · 2026-12-30 | 62.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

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
