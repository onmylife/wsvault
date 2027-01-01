# edgeX

Exchange name in archives and options: `edgex` · Market: perp · Symbols: `BTCUSDC` → `BTC-USDC`

## Support matrix

| Channel | Record (`read`) | Source fields → canonical fields |
|---|---|---|
| `trades.{contractId}` | trade | `ticketId` / `price` / `size` / `value` / `isBuyerMaker` / `time` → trade_id / price / base_qty / quote_qty / side / event_ts_us |
| `depth.{contractId}.200` | orderbook (snapshot, changes) | `bids` / `asks` (`price`, `size`) / `startVersion` / `endVersion` / `level` → bids / asks / seq_start / seq_end / depth_limit |
| `ticker.all.1s`, `ticker.{contractId}` | ticker | `lastPrice` / `bestBidPrice` / `bestAskPrice` / `open` / `high` / `low` / `size` / `value` → last_px / bid_px / ask_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| same row | derivative (mark_funding) | `markPrice` / `indexPrice` / `fundingRate` / `nextFundingTime` → mark_px / index_px / funding_rate / next_funding_ts_us |
| same row | derivative (open_interest) | `openInterest` → open_interest_base |
| `fundingRate.all`, `fundingRate.{contractId}` | not normalized | names its contract by number only |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798698890442,"us":1798698890442210,"v":"edgex","c":"perp_all","m":{"type":"quote-event","channel":"trades.30000003","content":{"channel":"trades.30000003","data":[{"contractId":"30000003","contractName":"SOLUSDC","isBestMatch":true,"isBuyerMaker":false,"makerOrderId":"833403558001903511","price":"61.32","size":"6.0","takerOrderId":"833403568152118176","ticketId":"fedd86bf-cdd9-437e-8252-acee5d52307e","time":"1798698894539","value":"367.920"}],"dataType":"changed"}}}
```

```json
{"record_type":"trade","exchange":"edgex","market_type":"perp","symbol":"SOL-USDC","raw_symbol":"SOLUSDC","recv_ts_ns":1798698890442210000,"event_ts_us":1798698894539000,"recv_seq":13,"sub_idx":0,"trade_id":"fedd86bf-cdd9-437e-8252-acee5d52307e","price":"61.32","base_qty":"6.0","quote_qty":"367.920","side":1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1798698889427,"us":1798698889427636,"v":"edgex","c":"perp_all","m":{"type":"quote-event","channel":"depth.30000001.200","content":{"channel":"depth.30000001.200","data":[{"asks":[{"price":"51144.6","size":"1.389"},{"price":"51145.6","size":"0"},"… 6 more"],"bids":[{"price":"51142.8","size":"1.639"}],"contractId":"30000001","contractName":"BTCUSDC","depthType":"CHANGED","endVersion":"3963086287","level":200,"startVersion":"3963086278"}],"dataType":"changed"}}}
```

```json
{"record_type":"orderbook","exchange":"edgex","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTCUSDC","recv_ts_ns":1798698889427636000,"event_ts_us":1798698889427636,"recv_seq":8,"sub_idx":0,"is_snapshot":false,"depth_limit":200,"seq_start":3963086278,"seq_end":3963086287,"bids":[["51142.8","1.639"]],"asks":[["51144.6","1.389"],["51145.6","0"],"… 6 more"]}
```
<!-- /samples -->

## Collecting notes

- One public address, no account. A contract is subscribed by its number (`contractId`); numbers and names come from the public metadata list, which is read again every six hours.
- By default: trades of every contract that is shown and trading, the ticker of all contracts (`ticker.all.1s`) and the funding of all contracts (`fundingRate.all`). The book (`depth.{contractId}.200`) is taken for BTC, ETH and SOL only unless set otherwise.
- The server sends `{"type":"ping","time":".."}` about every 10 seconds and must be answered with `{"type":"pong","time":".."}` carrying the same `time`. A socket silent for 45 seconds is opened again.
- The documents give no number for subscriptions per socket or for the request rate. A socket carries up to 50 contracts; a request names one channel, and one goes out every 0.2 seconds. With these settings 131 contracts were received for 35 minutes with no disconnect and no refusal (2026-12-31).
- The book comes whole once (200 levels), then as changed levels. Every row has `startVersion` and `endVersion`, and a row's `startVersion` equals the `endVersion` of the row before (no break in 3,718 change rows).
- The trade channel sends one batch of recent trades right after subscribing (`dataType: Snapshot`, `is_snapshot` in the record).
- `ticker.all.1s` sends every contract in one row each second; a row is about 129 KB (204 contracts, those not shown included). Most of the bytes received are this channel (from 35 minutes: about 11.6 GB a day, the three books 1.2 GB, trades 0.6 GB; about 13 GB together).

## Known limits

- A book row has no time of its own; `event_ts_us` is the receive time. The same holds for ticker records.
- `side` comes from `isBuyerMaker` (true: the taker sold, −1). This follows the exchange's documents. Against the best quotes of the one-second ticker, 78% of 3,373 trades at or beyond a quote agreed with that meaning (the quotes are up to a second old, so not all can).
- The ticker's window is the exchange's own (`startTime` to `endTime`), not exactly the last 24 hours.
- Rows of the funding channel carry only the contract number and make no record. Mark, index and funding rate come from the ticker rows. The predicted funding rate (`predictedFundingRate`) and the funding interval (`fundingRateIntervalMin`) are in the funding channel only and so are in no record.
- A row of another contract on a one-contract channel (`ticker.{contractId}` and the like) is left as an unknown row.
- Candles (`kline.*`) and the 15-level book (`depth.{contractId}.15`) are not collected by default and have no parser.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| perpetual · 2026-12-31 | 99.9 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

Most bytes of this data are ticker rows, which pack far smaller than the other rows.

## Example

```sh
wsvault read --summary edgex_perp_20261231T060000Z.jsonl
wsvault read edgex_perp_20261231T060000Z.jsonl --limit 5
```
