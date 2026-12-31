# Bitkub

`bitkub` · `THB_BTC → BTC-THB`

Bitkub `depthchanged` (pairing_id 1) is a two-sided BTC-THB snapshot at receive time. Bids descend and asks ascend. Each side has 100 levels in the feed. `price` is THB per BTC, `base_volume` is BTC and `quote_volume` is the THB amount. Preserve source order. Single-sided and duplicate-price lists remain excluded.

## Channels and source fields

- `market.trade.* → trade`
- `txn / rat / amt / ts`
- `market.ticker.* → ticker`
- `last / highestBid / lowestAsk / open / high24hr / low24hr / baseVolume / quoteVolume`
- `depthchanged → orderbook (snapshot)`
- `data.bids / data.asks: price / base_volume`

bid and sid identify orders, so side is unknown (0). Tickers use receive time. Skip repeated tradeschanged history, capped lists with duplicate prices and single-sided bidschanged and askschanged.

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1797476421139,"us":1797476421139055,"v":"bitkub","c":"tr_tk","m":{"stream":"market.trade.thb_btc","sym":"THB_BTC","txn":"6b2350457cc461f2394e60dfm8a2qe","rat":1518556.22,"amt":0.00019706,"bid":"6b235045ca440abce4245d3em8a2qe","sid":"6b235042dda4a574bc94af53m8a2qe","ts":1797476421069}}
```

```json
{"record_type":"trade","exchange":"bitkub","market_type":"spot","symbol":"BTC-THB","raw_symbol":"THB_BTC","recv_ts_ns":1797476421139055000,"event_ts_us":1797476421069000,"recv_seq":4,"sub_idx":0,"trade_id":"6b2350457cc461f2394e60dfm8a2qe","price":"1518556.22","base_qty":"0.00019706","quote_qty":"299.2466887132","side":0,"is_snapshot":false}
```

**spot · ticker**

```json
{"r":1797476400288,"us":1797476400288539,"v":"bitkub","c":"tr_tk","m":{"stream":"market.ticker.thb_btc","id":1,"last":1520069,"lowestAsk":1518556.23,"lowestAskSize":0.05550964,"highestBid":1517848.96,"highestBidSize":0.0655816,"change":-3476.84,"percentChange":-0.23,"baseVolume":227.89642957,"quoteVolume":338745913.09,"isFrozen":0,"high24hr":1538000,"low24hr":1445110,"open":1523545.84,"close":1520069}}
```

```json
{"record_type":"ticker","exchange":"bitkub","market_type":"spot","symbol":"BTC-THB","raw_symbol":"thb_btc","recv_ts_ns":1797476400288539000,"event_ts_us":1797476400288539,"recv_seq":0,"sub_idx":0,"last_px":"1520069","bid_px":"1517848.96","bid_qty":"0.0655816","ask_px":"1518556.23","ask_qty":"0.05550964","open_24h":"1523545.84","high_24h":"1538000","low_24h":"1445110","vol_24h_base":"227.89642957","turnover_24h_quote":"338745913.09","window_type":"rolling_24h"}
```

**spot · orderbook**

```json
{"r":1797725938397,"us":1797725938397821,"v":"bitkub","c":"ob","m":{"data":{"bids":[{"price":1600064.89,"base_volume":0.06020736,"quote_volume":96335.69},{"price":1599264.96,"base_volume":1.4439724,"quote_volume":2309294.47}],"asks":[{"price":1600287.85,"base_volume":0.06067876,"quote_volume":97103.49},{"price":1600287.86,"base_volume":0.0062051,"quote_volume":9929.95}]},"event":"depthchanged","pairing_id":1}}
```

```json
{"record_type":"orderbook","exchange":"bitkub","market_type":"spot","symbol":"BTC-THB","raw_symbol":"THB_BTC","recv_ts_ns":1797725938397821000,"event_ts_us":1797725938397821,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"depth_limit":100,"bids":[["1600064.89","0.06020736"],["1599264.96","1.4439724"]],"asks":[["1600287.85","0.06067876"],["1600287.86","0.0062051"]]}
```
<!-- /samples -->

## Collecting notes

- Trades and tickers need no subscribe message; the address names the pairs. The built-in collector takes trades of every active pair, up to 120 in one address. There were 357 pairs on 2026-12-29 and none was refused.
- Ticker and book are taken for `THB_BTC` only, each on its own connection.
- Connections drop often here. Mostly the data stops and the collector reconnects: after 10 seconds without data for the book, 12 for the ticker and 120 for trades (up to 30 minutes for trades while the exchange answers pings). The exchange also closes connections without a closing signal at times.
- Pings go out every 6 seconds.
- One frame may hold several messages separated by newlines. Store each message as its own row.
- Every `depthchanged` message is the whole book.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary bitkub_spot_20261218T030000Z.jsonl
wsvault read bitkub_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 18% | 5.2% | 100% | 4.8% | 2.4% | 1.6% | 1.6% | 12× smaller |
| order book | 38.7 MB | 10% | 1.1% | 100% | 1.1% | 0.74% | 0.59% | 0.59% | 17× smaller |
| trades | 34.7 MB | 17% | 9.6% | 100% | 9.5% | 4.1% | 2.7% | 2.7% | 6.3× smaller |
| ticker | 5.91 MB | 9.6% | 4.7% | 100% | 4.8% | 1.6% | 1.3% | 1.3% | 7.3× smaller |
| messages without records | 20.7 MB | 9.4% | 2.3% | 100% | 2.2% | 1.7% | 1.3% | 1.3% | 7.3× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 18.5 | 0.15 | 143 | 0.06 | 337 |
| Parquet zstd | 5.16 | 0.19 | 142 | 0.07 | 339 |
| WSVault level 1 | 100.0 | 1.0 | 148 | 0.61 | 172 |
| WSVault level 2 | 4.77 | 1.6 | 143 | 0.67 | 218 |
| WSVault level 3 | 2.38 | 5.8 | 345 | 0.70 | 315 |
| WSVault level 4 | 1.56 | 63.4 | 545 | 0.67 | 271 |
| WSVault level 5 | 1.56 | 55.0 | 533 | 0.70 | 271 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->
