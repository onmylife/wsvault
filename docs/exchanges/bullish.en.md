# Bullish

Exchange name in archives and options: `bullish` · Markets: spot, perp · Symbols: `BTCUSDC` → `BTC-USDC`, `BTC-USDC-PERP` → `BTC-USDC`

## Support matrix

| Channel | Record (`read`) | Source fields → canonical fields |
|---|---|---|
| `anonymousTrades` | trade | `tradeId` / `price` / `quantity` / `side` + `isTaker` / `createdAtTimestamp` → trade_id / price / base_qty / side / event_ts_us |
| `l2Orderbook` | orderbook (snapshot) | `bids` / `asks` (one list, prices and quantities in turn) / `sequenceNumberRange` / `timestamp` → bids / asks / seq_start, seq_end / event_ts_us |
| `tick` | ticker | `last` / `bestBid` / `bidVolume` / `bestAsk` / `askVolume` / `open` / `high` / `low` / `baseVolume` / `quoteVolume` → last_px / bid_px / bid_qty / ask_px / ask_qty / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| `tick` (perp) | derivative (mark_funding) | `markPrice` / `fundingRate` → mark_px / funding_rate |
| `tick` (perp) | derivative (open_interest) | `openInterest` / `openInterestUSD` → open_interest_base / open_interest_quote |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798704439421,"us":1798704439421484,"v":"bullish","c":"perp_trades","m":{"type":"snapshot","dataType":"V1TAAnonymousTradeUpdate","data":{"symbol":"ADA-USDC-PERP","createdAtTimestamp":"1796807529276","publishedAtTimestamp":"1798704439412","trades":[{"symbol":"ADA-USDC-PERP","tradeId":"100139000151753478","price":"0.1286","quantity":"284.77602","side":"SELL","isTaker":true,"createdAtTimestamp":"1796807529276","publishedAtTimestamp":"1796807529276","lastUpdatedTimestamp":"1796807529276","createdAtDatetime":"2026-12-09T09:12:09.276Z"}]}}}
```

```json
{"record_type":"trade","exchange":"bullish","market_type":"perp","symbol":"ADA-USDC","raw_symbol":"ADA-USDC-PERP","recv_ts_ns":1798704439421484000,"event_ts_us":1796807529276000,"recv_seq":0,"sub_idx":0,"trade_id":"100139000151753478","price":"0.1286","base_qty":"284.77602","quote_qty":"36.622196172","side":-1,"is_snapshot":true}
```

**perp · orderbook**

```json
{"r":1798704439708,"us":1798704439708865,"v":"bullish","c":"perp_book","m":{"type":"snapshot","dataType":"V1TALevel2","data":{"symbol":"AVAX-USDC-PERP","bids":[],"asks":[],"sequenceNumberRange":[429406047,429406047],"datetime":"2026-12-31T08:07:19.026Z","timestamp":"1798704439026","publishedAtTimestamp":"1798704439430"}}}
```

```json
{"record_type":"orderbook","exchange":"bullish","market_type":"perp","symbol":"AVAX-USDC","raw_symbol":"AVAX-USDC-PERP","recv_ts_ns":1798704439708865000,"event_ts_us":1798704439026000,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"seq_start":429406047,"seq_end":429406047,"bids":[],"asks":[]}
```

**perp · ticker**

```json
{"r":1798704440581,"us":1798704440581455,"v":"bullish","c":"perp_tick","m":{"type":"update","dataType":"V1TATickerResponse","data":{"askVolume":null,"average":null,"baseVolume":"0.00000000","change":"0.0000","close":null,"createdAtTimestamp":"1798704440572","publishedAtTimestamp":"1798704440572","high":null,"last":"7.5328","lastTradeDatetime":null,"lastTradeSize":"0","low":null,"open":null,"percentage":"0.00","quoteVolume":"0.0000","symbol":"AVAX-USDC-PERP","type":"ticker","vwap":null,"currentPrice":"19.1735","ammData":[{"feeTierId":"1","tierPrice":"19.1735","currentPrice":"19.1735","bidSpreadFee":"0.00000000","askSpreadFee":"0.00000000"},{"feeTierId":"2","tierPrice":"19.1773347","currentPrice":"19.1773","bidSpreadFee":"0.00020000","askSpreadFee":"0.00020000"},"… 20 more"],"createdAtDatetime":"2026-12-31T08:07:20.572Z","markPrice":"5.7243","fundingRate":"0.000000","openInterest":"19.37705851","openInterestUSD":"110.8968","otcBaseVolume":"0.00000000"}}}
```

```json
{"record_type":"ticker","exchange":"bullish","market_type":"perp","symbol":"AVAX-USDC","raw_symbol":"AVAX-USDC-PERP","recv_ts_ns":1798704440581455000,"event_ts_us":1798704440572000,"recv_seq":12,"sub_idx":0,"last_px":"7.5328","vol_24h_base":"0.00000000","turnover_24h_quote":"0.0000","window_type":"rolling_24h"}
```

**perp · derivative**

```json
{"r":1798704440581,"us":1798704440581455,"v":"bullish","c":"perp_tick","m":{"type":"update","dataType":"V1TATickerResponse","data":{"askVolume":null,"average":null,"baseVolume":"0.00000000","change":"0.0000","close":null,"createdAtTimestamp":"1798704440572","publishedAtTimestamp":"1798704440572","high":null,"last":"7.5328","lastTradeDatetime":null,"lastTradeSize":"0","low":null,"open":null,"percentage":"0.00","quoteVolume":"0.0000","symbol":"AVAX-USDC-PERP","type":"ticker","vwap":null,"currentPrice":"19.1735","ammData":[{"feeTierId":"1","tierPrice":"19.1735","currentPrice":"19.1735","bidSpreadFee":"0.00000000","askSpreadFee":"0.00000000"},{"feeTierId":"2","tierPrice":"19.1773347","currentPrice":"19.1773","bidSpreadFee":"0.00020000","askSpreadFee":"0.00020000"},"… 20 more"],"createdAtDatetime":"2026-12-31T08:07:20.572Z","markPrice":"5.7243","fundingRate":"0.000000","openInterest":"19.37705851","openInterestUSD":"110.8968","otcBaseVolume":"0.00000000"}}}
```

```json
{"record_type":"derivative","exchange":"bullish","market_type":"perp","symbol":"AVAX-USDC","raw_symbol":"AVAX-USDC-PERP","recv_ts_ns":1798704440581455000,"event_ts_us":1798704440572000,"recv_seq":12,"sub_idx":1,"sub_event":"mark_funding","mark_px":"5.7243","funding_rate":"0.000000"}
```

**spot · trade**

```json
{"r":1798704438127,"us":1798704438127757,"v":"bullish","c":"spot_trades4","m":{"type":"update","dataType":"V1TAAnonymousTradeUpdate","data":{"symbol":"USDCVUSDC","createdAtTimestamp":"1798704438102","publishedAtTimestamp":"1798704438102","trades":[{"symbol":"USDCVUSDC","tradeId":"100141000021770522","price":"0.9996","quantity":"30.975345","side":"SELL","isTaker":false,"createdAtTimestamp":"1798704438102","publishedAtTimestamp":"1798704438102","lastUpdatedTimestamp":"1798704438102","createdAtDatetime":"2026-12-31T08:07:18.102Z"}]}}}
```

```json
{"record_type":"trade","exchange":"bullish","market_type":"spot","symbol":"USDCV-USDC","raw_symbol":"USDCVUSDC","recv_ts_ns":1798704438127757000,"event_ts_us":1798704438102000,"recv_seq":11,"sub_idx":0,"trade_id":"100141000021770522","price":"0.9996","base_qty":"30.975345","quote_qty":"30.962954862","side":0,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798704435551,"us":1798704435551478,"v":"bullish","c":"spot_book1","m":{"type":"snapshot","dataType":"V1TALevel2","data":{"symbol":"AAVEAUSD","bids":[],"asks":[],"sequenceNumberRange":[8509427,8509427],"datetime":"2026-12-31T08:07:15.026Z","timestamp":"1798704435026","publishedAtTimestamp":"1798704435535"}}}
```

```json
{"record_type":"orderbook","exchange":"bullish","market_type":"spot","symbol":"AAVEAUSD","raw_symbol":"AAVEAUSD","recv_ts_ns":1798704435551478000,"event_ts_us":1798704435026000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"seq_start":8509427,"seq_end":8509427,"bids":[],"asks":[]}
```

**spot · ticker**

```json
{"r":1798704438024,"us":1798704438024620,"v":"bullish","c":"spot_tick1","m":{"type":"snapshot","dataType":"V1TATickerResponse","data":{"askVolume":null,"average":null,"baseVolume":"0.00000000","change":"0.0000","close":null,"createdAtTimestamp":"1798597683869","publishedAtTimestamp":"1798704438012","high":null,"last":"79.0000","lastTradeDatetime":null,"lastTradeSize":"0","low":null,"open":null,"percentage":"0.00","quoteVolume":"0.0000","symbol":"AAVEUSD","type":"ticker","vwap":null,"currentPrice":"79.0000","ammData":[{"feeTierId":"1","tierPrice":"79","currentPrice":"79.0000","bidSpreadFee":"0.00000000","askSpreadFee":"0.00000000"},{"feeTierId":"2","tierPrice":"79","currentPrice":"79.0000","bidSpreadFee":"0.00020000","askSpreadFee":"0.00020000"},"… 20 more"],"createdAtDatetime":"2026-12-30T02:28:03.869Z","otcBaseVolume":"0.00000000"}}}
```

```json
{"record_type":"ticker","exchange":"bullish","market_type":"spot","symbol":"AAVE-USD","raw_symbol":"AAVEUSD","recv_ts_ns":1798704438024620000,"event_ts_us":1798597683869000,"recv_seq":9,"sub_idx":0,"last_px":"79.0000","vol_24h_base":"0.00000000","turnover_24h_quote":"0.0000","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- No account. Book, trades and ticks are three different addresses, so a market needs three kinds of socket. A subscription is one JSON-RPC request for one market.
- The only limit in the documents is "100 open connections an address without a key"; subscriptions per socket and the request rate are not given. A socket carries 50 markets and one request goes out every 0.1 seconds. 180 spot and 13 perpetual markets took 15 sockets (2026-12-31). Book sockets among them that held no market whose book is taken subscribed nothing; such sockets are no longer opened.
- The server closes a connection that was idle for 5 minutes. A `keepalivePing` is sent every 60 seconds.
- `l2Orderbook` sends the whole book (up to 200 levels a side) at every change; there is no channel of changes. All spot markets together bring about 3.7 MB a second, and the sockets that carried 50 books each were cut by the server after about two minutes. So the book is taken for the default markets only (spot BTCUSD, ETHUSD, BTCUSDC; perp BTC-USDC-PERP, ETH-USDC-PERP). Trades and ticks are taken for every market.
- With these settings about 41 GB arrive a day (book 35, trades 4.4, ticks 2.2; 15 minutes scaled up to a day). One book socket was cut once after 14 minutes and connected again at once.
- The trade and tick channels send one snapshot right after subscribing (for trades a batch of recent trades, `is_snapshot` in the record).
- The market list is read from public REST and again every six hours. Options and dated futures are not collected.

## Known limits

- A trade's `side` is filled only when that side took (`isTaker: true`). A trade with `isTaker: false` (58% of the spot sample, none of the perpetual one) has `side` 0: the documents do not say what `side` means then, and a comparison with the quotes did not settle it (64% against 36%).
- A spot name is coin and money written together (`GALAUSD`), so a name that ends in more than one known money is not split and stays whole (`GALAUSD`, `AAVEAUSD`, `BTT1MUSD` and others). A market in a new money also comes out unsplit.
- The tick's window is the exchange's own; whether it is exactly the last 24 hours was not checked.
- The next funding time and the funding interval are not in the tick and so are in no record.
- The tick's `ammData` (prices by fee tier), `vwap`, `average` and `currentPrice` are not carried into records.
- The index price (`indexPrice`) and the auction channels are not collected and have no parser.

## Size and speed

4 minutes 26 seconds of spot markets received on 2026-12-31 (32,516 rows, 100.0 MB: book 76%, trades 15%, ticks 6%), on one core. Percentages are the size against the original JSONL. At all five levels the SHA-256 of the restored rows equalled the original's. Another measurement was running beside this one, so the times are approximate.

| Level | Size (MB) | Of the original | Pack (s) | Pack memory (MB) | Full read (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 100.0 | 100% | 4.9 | 197 | 1.3 | 168 |
| 2 | 7.18 | 7.2% | 6.3 | 195 | 1.4 | 249 |
| 3 | 6.42 | 6.4% | 14.1 | 395 | 1.6 | 236 |
| 4 | 3.66 | 3.7% | 124 | 502 | 1.9 | 254 |
| 5 | 3.34 | 3.3% | 332 | 595 | 2.0 | 254 |

15 minutes 49 seconds of perpetual markets (10,978 rows, 100.0 MB, mostly the books of two markets), measured the same way. A perpetual book changes 17 to 18% of its levels from one row to the next and a spot book 31 to 46%, so spot shrinks less.

| Level | Size (MB) | Of the original | Pack (s) | Pack memory (MB) | Full read (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 100.0 | 100% | 5.5 | 197 | 1.4 | 168 |
| 2 | 3.64 | 3.6% | 7.5 | 170 | 1.6 | 248 |
| 3 | 2.00 | 2.0% | 14.9 | 391 | 2.6 | 174 |
| 4 | 1.54 | 1.5% | 60.7 | 525 | 3.1 | 143 |
| 5 | 1.51 | 1.5% | 243 | 535 | 2.3 | 166 |

## Example

```sh
wsvault read --summary bullish_spot_20261231T080000Z.jsonl
wsvault read bullish_perp_20261231T080000Z.jsonl --limit 5
```
