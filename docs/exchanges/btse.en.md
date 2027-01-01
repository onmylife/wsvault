# BTSE

Exchange name in archives and options: `btse` · Markets: spot, perp · Symbols: `BTC-USD` → `BTC-USD`, `BTCPFC` → `BTC-USD` (perp)

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `tradeHistoryApi` (spot) | trade | `tradeId` / `price` / `size` / `side` / `timestamp` → trade_id / price / base_qty / side / event_ts_us |
| `tradeHistoryApi` (perpetual) | trade | `tradeId` / `price` / `size` / `side` / `timestamp` → trade_id / price / raw_contracts / side / event_ts_us |
| `update:<market>_0` | orderbook (snapshot, changes) | `bids` / `asks` / `seqNum` / `prevSeqNum` / `timestamp` → bids / asks / seq_start, seq_end / seq_prev / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798720543239,"us":1798720543239035,"v":"btse","c":"perp_trades2","m":{"topic":"tradeHistoryApi","data":[{"price":135.84,"size":8,"side":"SELL","symbol":"NVDAPFC","tradeId":49467890,"timestamp":1798720545428}]}}
```

```json
{"record_type":"trade","exchange":"btse","market_type":"perp","symbol":"NVDA-USD","raw_symbol":"NVDAPFC","recv_ts_ns":1798720543239035000,"event_ts_us":1798720545428000,"recv_seq":4,"sub_idx":0,"trade_id":"49467890","price":"135.84","side":-1,"is_snapshot":false,"raw_contracts":"8"}
```

**perp · orderbook**

```json
{"r":1798720543674,"us":1798720543674933,"v":"btse","c":"perp_book1","m":{"topic":"update:BTCPFC_0","data":{"bids":[["50962.2","700"]],"asks":[["51004.7","343150"],["50978.3","0"]],"seqNum":7362707,"prevSeqNum":7362706,"type":"delta","symbol":"BTCPFC","timestamp":1798720545864}}}
```

```json
{"record_type":"orderbook","exchange":"btse","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCPFC","recv_ts_ns":1798720543674933000,"event_ts_us":1798720545864000,"recv_seq":5,"sub_idx":0,"is_snapshot":false,"seq_start":7362707,"seq_end":7362707,"seq_prev":7362706,"bids":[["50962.2",null,{"qty_contracts":"700"}]],"asks":[["50978.3",null,{"qty_contracts":"0"}],["51004.7",null,{"qty_contracts":"343150"}]]}
```

**spot · trade**

```json
{"r":1798720536458,"us":1798720536458086,"v":"btse","c":"spot_trades1","m":{"topic":"tradeHistoryApi:ADA-ETH","data":[{"symbol":"ADA-ETH","side":"SELL","size":12.08,"price":0.0000837,"tradeId":59468933,"timestamp":1798167611977}]}}
```

```json
{"record_type":"trade","exchange":"btse","market_type":"spot","symbol":"ADA-ETH","raw_symbol":"ADA-ETH","recv_ts_ns":1798720536458086000,"event_ts_us":1798167611977000,"recv_seq":2,"sub_idx":0,"trade_id":"59468933","price":"0.0000837","base_qty":"12.08","quote_qty":"0.001011096","side":-1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798720539611,"us":1798720539611167,"v":"btse","c":"spot_book2","m":{"topic":"update:BTC-USD_0","data":{"bids":[["50947.9","0.01955"],["50947.8","0.06205"],"… 48 more"],"asks":[["50956.6","0.03550"],["50956.5","0.08800"],"… 48 more"],"seqNum":15221180,"prevSeqNum":15221179,"type":"snapshot","symbol":"BTC-USD","timestamp":1798720541698}}}
```

```json
{"record_type":"orderbook","exchange":"btse","market_type":"spot","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1798720539611167000,"event_ts_us":1798720541698000,"recv_seq":6,"sub_idx":0,"is_snapshot":true,"seq_start":15221180,"seq_end":15221180,"seq_prev":15221179,"bids":[["50947.9","0.01955"],["50947.8","0.06205"],"… 48 more"],"asks":[["50950.2","0.00200"],["50950.5","0.00600"],"… 48 more"]}
```
<!-- /samples -->

## Collecting notes

- No account, four addresses. Trades come from `wss://ws.btse.com/ws/spot` and `.../ws/futures`, books from `wss://ws.btse.com/ws/oss/spot` and `.../ws/oss/futures`. Subscriptions look like `{"op":"subscribe","args":["tradeHistoryApi:BTC-USD"]}` and `{"op":"subscribe","args":["update:BTC-USD_0"]}`.
- The market lists are read once each from `GET https://api.btse.com/spot/api/v3.2/market_summary` and `GET https://api.btse.com/futures/api/v2.1/market_summary`. On the day of the sample there were 935 active spot pairs and 241 perpetuals. The 4 dated futures are not collected.
- The documents state no limit for websocket connections or topics (REST: 15 requests a second). The collector took 100 markets a socket and 20 topics a request, on 26 sockets with 64 requests, without a refusal. Nine of those were book sockets that held no market whose book is taken and so subscribed nothing; such sockets are no longer opened (17 sockets). It sends the text `ping` every 30 seconds and gets `pong`.
- Trades are collected for every market; books only for three default markets a market type (spot `BTC-USD`, `ETH-USD`, `BTC-USDT`; perpetual `BTCPFC`, `ETHPFC`, `SOLPFC`). Books of every market, received for 2 minutes 30 seconds, came to about 230 GB a day for spot and about 32 GB a day for perpetuals.
- A book starts with a snapshot of 50 levels a side, then changes. `prevSeqNum` of a change equals `seqNum` of the row before it in the same market (all 94,460 rows received). An amount of `0` means the level is gone; changes with both `bids` and `asks` empty also come.
- The trade topic of perpetuals carries no market (`"topic":"tradeHistoryApi"`); the market is in `symbol` of each trade.
- Amounts of a perpetual are contracts. The size of one contract is `contractSize` in the market list (0.00001 BTC for `BTCPFC` on the day of the sample).
- `price` and `size` of a trade are JSON numbers. Times are milliseconds.
- About 6.9 GB a day is received (measured over 30 minutes, scaled to a day).

## Known limits

- The past trades sent right after subscribing carry no mark, so their `is_snapshot` is `false`. Up to 50 a market come, for spot and perpetuals alike (an empty list for a spot pair without trades), and they can be days old. Tell them by `trade_id` or time.
- A perpetual trade has an empty `base_qty` and its contracts in `raw_contracts`. Amounts in a perpetual book are contracts too (`qty_contracts`). The amount of the coin is the contracts times `contractSize`.
- Books outside the three default markets are not collected.
- Ticker, funding and open interest streams are not collected, so there are no ticker or derivative records.
- Books in other groupings (`update:<market>_1` and up) and candles are not collected.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| spot · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
| perpetual · 2027-01-01 | 59.2 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## Example

```sh
wsvault read --summary btse_spot_20261231T131400Z.jsonl
wsvault read btse_perp_20261231T131400Z.jsonl --limit 5
```
