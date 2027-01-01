# Zaif

Exchange name in archives and options: `zaif` · Markets: spot (yen and bitcoin pairs) · Symbols: `btc_jpy` → `BTC-JPY`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| socket row (book) | orderbook (snapshot) | `bids` / `asks` / `timestamp` → bids / asks / event_ts_us |
| `trades` of a socket row | trade | `tid` / `price` / `amount` / `trade_type` / `date` → trade_id / price / base_qty / side / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798774889952,"us":1798774889952021,"v":"zaif","c":"spot4","m":{"asks":[[1e-08,19416.0],[2e-08,122511.0],"… 18 more"],"last_price":{"action":"bid","price":1e-08},"target_users":["abcdef0123"],"trades":[{"currenty_pair":"xem_btc","trade_type":"bid","price":1e-08,"currency_pair":"xem_btc","date":1798432434,"amount":226.0,"tid":180716045},{"currenty_pair":"xem_btc","trade_type":"bid","price":1e-08,"currency_pair":"xem_btc","date":1797739238,"amount":680.0,"tid":180708808},"… 19 more"],"bids":[],"currency_pair":"xem_btc","timestamp":"2026-12-31 18:40:12.023280","itayose_data":[{},{},"… 18 more"]}}
```

```json
{"record_type":"trade","exchange":"zaif","market_type":"spot","symbol":"XEM-BTC","raw_symbol":"xem_btc","recv_ts_ns":1798774889952021000,"event_ts_us":1779896540000000,"recv_seq":3,"sub_idx":1,"trade_id":"180546877","price":"0.00000002","base_qty":"104.0","quote_qty":"0.00000208","side":1,"is_snapshot":true}
```

**spot · orderbook**

```json
{"r":1798774889952,"us":1798774889952021,"v":"zaif","c":"spot4","m":{"asks":[[1e-08,19416.0],[2e-08,122511.0],"… 18 more"],"last_price":{"action":"bid","price":1e-08},"target_users":["abcdef0123"],"trades":[{"currenty_pair":"xem_btc","trade_type":"bid","price":1e-08,"currency_pair":"xem_btc","date":1798432434,"amount":226.0,"tid":180716045},{"currenty_pair":"xem_btc","trade_type":"bid","price":1e-08,"currency_pair":"xem_btc","date":1797739238,"amount":680.0,"tid":180708808},"… 19 more"],"bids":[],"currency_pair":"xem_btc","timestamp":"2026-12-31 18:40:12.023280","itayose_data":[{},{},"… 18 more"]}}
```

```json
{"record_type":"orderbook","exchange":"zaif","market_type":"spot","symbol":"XEM-BTC","raw_symbol":"xem_btc","recv_ts_ns":1798774889952021000,"event_ts_us":1798710012023280,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[],"asks":[["0.00000001","19416.0"],["0.00000002","122511.0"],"… 18 more"]}
```
<!-- /samples -->

## Collecting notes

- No account: the collector connects to `wss://ws.zaif.jp/stream?currency_pair=btc_jpy`, one connection a pair. There is no subscription message.
- The pair list is read from `GET https://api.zaif.jp/api/1/currency_pairs/all`. Only pairs that are not tokens (`is_token` false) are collected: 5 on the day of the sample.
- The documents ask for about 4 new connections a second and 10 REST calls a second at most. The collector opens its connections more slowly than that.
- Each row holds the whole book (20 levels a side) and the list of the last trades, so a trade comes again in many rows. For each pair `read` gives only trades with a higher id than the last one read.
- A pair that hardly trades can send no row for more than 30 minutes. The collector connects again after 30 quiet minutes and then gets the present book of the pair once. In 10 hours it connected again 45 times, always for this reason.
- One side of a book can be empty (for `xem_btc` the bids were empty through all 10 hours of the sample).
- `trade_type` is the side of the taker: `bid` is a buy, `ask` a sell. All 166 trades that happened during the sample agreed with the best price on that side just before.
- The documents do not explain `target_users` and `itayose_data`. They stay in the original and are not part of the records. The values of `target_users` repeat, so they may mark other users: take care when you publish rows. The value in the messages above is invented.
- `timestamp` of a book is Japan time (UTC+9) without a zone; `read` turns it into UTC. `date` of a trade is in seconds.
- About 0.23 GB a day is received (measured over 10 hours, scaled to a day).
- **Terms of use:** the API terms of Zaif restrict commercial use and redistribution. Read them yourself before you use data you collected. The messages above are a short excerpt for studying the format.

## Known limits

- The trades in the first row after connecting are past ones, so their `is_snapshot` is `true`.
- A row holds the last 21 trades. If more happen between two rows, some never arrive. In the 10 hours of the sample this showed once (`xem_jpy`): two lists in a row had no trade in common.
- With no sequence number the `seq_*` fields are empty.
- Token pairs are not collected.

## Example

```sh
wsvault read --summary zaif_spot_20270101T034128Z.jsonl
wsvault read zaif_spot_20270101T034128Z.jsonl --limit 5
```
