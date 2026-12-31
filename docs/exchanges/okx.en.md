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
| Inverse books | orderbook · `qty_contracts` |

Before inverse book support · Sample (2026-12-18, 03:00 UTC hour, first 40,000 rows of each file): 80,000 rows, 4,854 not normalized: `books5` of coin-margined swaps (`-USD-SWAP`, sizes in USD contracts).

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
| `bids` / `asks` | levels (× contract size on swaps; contracts, `qty_contracts`, where the size is unknown) |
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

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · orderbook**

```json
{"instId":"BTC-USDT","action":"update","ts":"1672444800177","asks":[["16100.0","0.96904562","6"],["16454.2","0.34905394","9"],"… 3 more"],"bids":[["16462.0","0.43074960","7"],["16543.7","0.40959581","2"],"… 3 more"]}
```

```json
{"record_type":"orderbook","exchange":"okx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1672444800177000000,"event_ts_us":1672444800177000,"recv_seq":17,"sub_idx":0,"is_snapshot":false,"bids":[["16896.7","0.77632476"],["16543.7","0.40959581"],"… 3 more"],"asks":[["16100.0","0.96904562"],["16454.2","0.34905394"],"… 3 more"]}
```

**perp · candle**

```json
{"r":1797432406896,"local_ts_us":1797432406896988,"m":{"arg":{"channel":"candle1m","instId":"BTC-USDT-SWAP"},"data":[["1797432360000","43513.9","43555.0","43494.7","43548.8","9730.86","97.3086","4235372.38205000","0"]]}}
```

```json
{"record_type":"candle","exchange":"okx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT-SWAP","recv_ts_ns":1797432406896988000,"event_ts_us":1797432406896988,"recv_seq":4,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43513.9","high":"43555.0","low":"43494.7","close":"43548.8","vol_base":"97.3086","turnover_quote":"4235372.38205000","is_closed":false}
```

**spot · candle**

```json
{"r":1797432406896,"local_ts_us":1797432406896975,"m":{"arg":{"channel":"candle1m","instId":"ETH-USDT"},"data":[["1797432360000","1343.34","1345.12","1342.83","1345.12","58.481716","78585.24555280","78585.24555280","0"]]}}
```

```json
{"record_type":"candle","exchange":"okx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432406896975000,"event_ts_us":1797432406896975,"recv_seq":2,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1343.34","high":"1345.12","low":"1342.83","close":"1345.12","vol_base":"58.481716","turnover_quote":"78585.24555280","is_closed":false}
```

**perp · trade**

```json
{"r":1797458400278,"us":1797458400278952,"v":"okx","c":"pub","m":{"arg":{"channel":"trades","instId":"BTC-USD-SWAP"},"data":[{"instId":"BTC-USD-SWAP","tradeId":"494898149","px":"43898.2","sz":"4","side":"buy","ts":"1797458400057","count":"1","source":"0","seqId":105041572226}]}}
```

```json
{"record_type":"trade","exchange":"okx","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD-SWAP","recv_ts_ns":1797458400278952000,"event_ts_us":1797458400057000,"recv_seq":1,"sub_idx":0,"trade_id":"494898149","price":"43898.2","quote_qty":"400","side":1,"is_snapshot":false,"raw_contracts":"4"}
```

**perp · orderbook**

```json
{"r":1797458400279,"us":1797458400279071,"v":"okx","c":"pub","m":{"arg":{"channel":"books5","instId":"BTC-USD-SWAP"},"data":[{"asks":[["43898.2","97.9","0","7"],["43901.5","6.7","0","2"],"… 3 more"],"bids":[["43898.1","30","0","6"],["43896","3","0","1"],"… 3 more"],"instId":"BTC-USD-SWAP","ts":"1797458400100","seqId":105041572279}]}}
```

```json
{"record_type":"orderbook","exchange":"okx","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD-SWAP","recv_ts_ns":1797458400279071000,"event_ts_us":1797458400100000,"recv_seq":7,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"seq_start":105041572279,"seq_end":105041572279,"bids":[["43898.1",null,{"qty_contracts":"30"}],["43896",null,{"qty_contracts":"3"}],"… 3 more"],"asks":[["43898.2",null,{"qty_contracts":"97.9"}],["43901.5",null,{"qty_contracts":"6.7"}],"… 3 more"]}
```

**perp · ticker**

```json
{"r":1797458400279,"us":1797458400279015,"v":"okx","c":"pub","m":{"arg":{"channel":"tickers","instId":"BTC-USDT-SWAP"},"data":[{"instType":"SWAP","instId":"BTC-USDT-SWAP","last":"43960.4","lastSz":"0.38","askPx":"43960.5","askSz":"849.41","bidPx":"43960.4","bidSz":"158.96","open24h":"45214.3","high24h":"45373.7","low24h":"42466.4","sodUtc0":"44281.2","sodUtc8":"42824.5","volCcy24h":"211302.9237","vol24h":"21130292.37","ts":"1797458399969"}]}}
```

```json
{"record_type":"ticker","exchange":"okx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT-SWAP","recv_ts_ns":1797458400279015000,"event_ts_us":1797458399969000,"recv_seq":4,"sub_idx":0,"last_px":"43960.4","last_qty":"0.0038","bid_px":"43960.4","bid_qty":"1.5896","ask_px":"43960.5","ask_qty":"8.4941","open_24h":"45214.3","high_24h":"45373.7","low_24h":"42466.4","vol_24h_base":"211302.9237","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1797458437676,"us":1797458437676761,"v":"okx","c":"pub","m":{"arg":{"channel":"open-interest","instId":"BTC-USD-SWAP"},"data":[{"instId":"BTC-USD-SWAP","instType":"SWAP","oi":"5523854.8999999995","oiCcy":"12574.7639893371202032","oiUsd":"552385489.99999995","ts":"1797458437658"}]}}
```

```json
{"record_type":"derivative","exchange":"okx","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD-SWAP","recv_ts_ns":1797458437676761000,"event_ts_us":1797458437658000,"recv_seq":27,"sub_idx":0,"sub_event":"open_interest","open_interest_base":"12574.7639893371202032"}
```

**spot · trade**

```json
{"r":1797458400279,"us":1797458400279222,"v":"okx","c":"pub","m":{"arg":{"channel":"trades","instId":"BTC-USDT"},"data":[{"instId":"BTC-USDT","tradeId":"1108022575","px":"43979.4","sz":"0.05","side":"sell","ts":"1797458400156","count":"1","source":"0","seqId":87458668680}]}}
```

```json
{"record_type":"trade","exchange":"okx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797458400279222000,"event_ts_us":1797458400156000,"recv_seq":13,"sub_idx":0,"trade_id":"1108022575","price":"43979.4","base_qty":"0.05","quote_qty":"2198.97","side":-1,"is_snapshot":false}
```

**spot · ticker**

```json
{"r":1797458400278,"us":1797458400278997,"v":"okx","c":"pub","m":{"arg":{"channel":"tickers","instId":"BTC-USDT"},"data":[{"instType":"SPOT","instId":"BTC-USDT","last":"43979.5","lastSz":"0.00001","askPx":"43979.5","askSz":"0.91000154","bidPx":"43979.4","bidSz":"1.12708981","open24h":"45233.8","high24h":"45395.8","low24h":"42511.6","sodUtc0":"44306.4","sodUtc8":"42842.9","volCcy24h":"673641434.067448346","vol24h":"15362.39437712","ts":"1797458399969"}]}}
```

```json
{"record_type":"ticker","exchange":"okx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797458400278997000,"event_ts_us":1797458399969000,"recv_seq":3,"sub_idx":0,"last_px":"43979.5","last_qty":"0.00001","bid_px":"43979.4","bid_qty":"1.12708981","ask_px":"43979.5","ask_qty":"0.91000154","open_24h":"45233.8","high_24h":"45395.8","low_24h":"42511.6","vol_24h_base":"15362.39437712","turnover_24h_quote":"673641434.067448346","window_type":"rolling_24h"}
```

**perp · bbo**

```json
{"r":1797432407143,"local_ts_us":1797432407143401,"m":{"arg":{"channel":"bbo-tbt","instId":"ETH-USDT-SWAP"},"data":[{"asks":[["1345","5608.73","0","16"]],"bids":[["1344.99","1634.6","0","33"]],"ts":"1797432407135","seqId":364378436546}]}}
```

```json
{"record_type":"bbo","exchange":"okx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT-SWAP","recv_ts_ns":1797432407143401000,"event_ts_us":1797432407135000,"recv_seq":47,"sub_idx":0,"bid_px":"1344.99","bid_qty":"163.46","ask_px":"1345","ask_qty":"560.873","mid_px":"1344.995","spread":"0.01","update_id":364378436546}
```

**spot · bbo**

```json
{"r":1797432407111,"local_ts_us":1797432407111554,"m":{"arg":{"channel":"bbo-tbt","instId":"BTC-USDT"},"data":[{"asks":[["43575","0.155","0","1"]],"bids":[["43574.9","1.22430808","0","13"]],"ts":"1797432407102","seqId":87408673702}]}}
```

```json
{"record_type":"bbo","exchange":"okx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797432407111554000,"event_ts_us":1797432407102000,"recv_seq":21,"sub_idx":0,"bid_px":"43574.9","bid_qty":"1.22430808","ask_px":"43575","ask_qty":"0.155","mid_px":"43574.95","spread":"0.1","update_id":87408673702}
```
<!-- /samples -->

## Known limits

- Confirmed contract sizes: `BTC-USDT-SWAP` 0.01, `ETH-USDT-SWAP` 0.1 base; `BTC-USD-SWAP` 100 USD.
- The size of other swaps is not guessed. Trades have `raw_contracts` with `base_qty` null, books are given in contracts (`["price", null, {"qty_contracts":"..."}]`), the last, bid and ask quantities of tickers and the liquidation quantity are null. `bbo-tbt` gives no record (counted as `rows_bad`). Every raw row is kept.
- `bbo-tbt` of inverse swaps is not normalized.
- `books5` sends checksum 0: written as null.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

## Collecting notes

- The address is `wss://ws.okx.com/ws/v5/public`; candles alone are at `wss://ws.okx.com/ws/v5/business`.
- The built-in collector asks for `trades` of every live spot pair and swap, and for `funding-rate` and `open-interest` of every swap.
- The full book (`books`, a snapshot and then changes) is taken only for the USDT spot pairs and swaps of BTC, ETH, SOL and XRP and for `BTC-USD-SWAP`. For the others the 5-level snapshot `books5` is taken, and one a minute is kept for each symbol.
- `tickers`, `mark-price` and `candle1m` are taken for BTC only. `liquidation-orders` covers swaps, dated futures, margin and options.
- One connection holds 100 symbols, one subscribe request 50. Connections are opened 0.5 s apart.
- Documented limits: 3 connections a second per address, 480 subscribe requests an hour per connection, 64 KB per request.
- The plain text `ping` keeps a connection open.
- After a drop the collector waits 1, 2, 4 s and so on, up to 5 minutes, before it connects again. After a refusal (429 and the like) it waits at least 60 s.
- The checksum is always 0 and cannot be used to check a book. To find a missing message, check that `prevSeqId` follows `seqId`.

## History

- Candles that can be downloaded: 1, 3, 5, 15 and 30 minutes, 1 and 4 hours, day, week, month (spot and perps). One answer gives 100. Days, weeks and months are taken by UTC date.
- The answer does not name the symbol.
- Order books come as one file a day (400 levels, tar.gz) for spot and perps. From the file of 2026-08-05 on the format is a CSV with many columns.
- Funding rates reach back only about 3 months. The documented limit is 10 requests per 2 s.
- The BTC long/short ratio covers the latest 180 days.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **spot, all channels** | 100.0 MB | 32% | 18% | 100% | 18% | 6.9% | 6.0% | 6.0% | 5.3× smaller |
| spot, order book | 66.2 MB | 36% | 21% | 100% | 21% | 10% | 7.7% | 7.7% | 4.7× smaller |
| spot, trades | 29.0 MB | 19% | 10% | 100% | 9.9% | 3.0% | 2.4% | 2.4% | 8.0× smaller |
| spot, ticker | 4.43 MB | 14% | 7.4% | 100% | 7.1% | 2.9% | 2.5% | 2.5% | 5.7× smaller |
| **perpetual, all channels** | 100.0 MB | 27% | 15% | 100% | 14% | 4.7% | 4.0% | 3.9% | 6.7× smaller |
| perpetual, order book | 36.6 MB | 34% | 20% | 100% | 19% | 8.3% | 7.2% | 7.2% | 4.7× smaller |
| perpetual, trades | 41.0 MB | 19% | 9.4% | 100% | 9.1% | 2.3% | 1.8% | 1.8% | 10× smaller |
| perpetual, ticker | 2.32 MB | 13% | 6.8% | 100% | 6.2% | 2.1% | 1.7% | 1.7% | 7.7× smaller |
| perpetual, funding, open interest | 19.8 MB | 22% | 10% | 100% | 10% | 2.8% | 2.2% | 2.2% | 9.8× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 31.7 | 0.26 | 130 | 0.08 | 340 |
| Parquet zstd | 18.2 | 0.43 | 129 | 0.12 | 329 |
| WSVault level 1 | 100 | 1.2 | 250 | 0.57 | 204 |
| WSVault level 2 | 18.0 | 2.2 | 198 | 0.74 | 221 |
| WSVault level 3 | 6.94 | 7.4 | 615 | 0.79 | 496 |
| WSVault level 4 | 6.00 | 15.9 | 475 | 0.95 | 361 |
| WSVault level 5 | 5.95 | 42.4 | 472 | 0.91 | 359 |

Time and memory for the 100.0 MB of all perpetual channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 26.6 | 0.19 | 141 | 0.07 | 317 |
| Parquet zstd | 14.8 | 0.31 | 139 | 0.12 | 305 |
| WSVault level 1 | 100 | 1.00 | 256 | 0.63 | 204 |
| WSVault level 2 | 14.2 | 1.8 | 201 | 0.79 | 220 |
| WSVault level 3 | 4.72 | 8.7 | 501 | 0.98 | 429 |
| WSVault level 4 | 3.98 | 10.4 | 348 | 1.1 | 302 |
| WSVault level 5 | 3.94 | 35.3 | 347 | 1.1 | 303 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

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
