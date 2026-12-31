# Polymarket

Exchange name in archives and options: `polymarket` · prediction market · `market_type` is `spot`

## Support matrix

The [exchange list](index.md) explains "not normalized". Every original message is stored losslessly.

| Message (`event_type`) | Canonical record (`read`) |
|---|---|
| `last_trade_price` | trade |
| `book`, and the array of `book` after subscribing | orderbook (snapshot) |
| `price_change` | orderbook (updates) |
| `best_bid_ask` | bbo (quantities are `null`) |
| `new_market`, `market_resolved`, `tick_size_change` | not normalized (raw kept losslessly) |

## Field mapping

**common**

| Exchange field | Canonical field |
|---|---|
| `asset_id` (number of the outcome token) | symbol / raw_symbol |
| `timestamp` (ms) | event_ts_us |

**trade**

| Exchange field | Canonical field |
|---|---|
| `price` / `size` | price (USDC a share) / base_qty (shares) |
| `side`: BUY / SELL | side 1 / -1 |
| no trade id: `{event_ts_us}_0` | trade_id |

**orderbook**

| Exchange field | Canonical field |
|---|---|
| `price`, `size` of `bids` / `asks` | levels |
| `price`, `size`, `side` of `price_changes[]` (`size` 0 deletes the price) | levels |
| `seq` | seq_start, seq_end |

**bbo**

| Exchange field | Canonical field |
|---|---|
| `best_bid` / `best_ask` | bid_px / ask_px |

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**spot · trade**

```json
{"r":1798359770971,"us":1798359770971071,"v":"polymarket","c":"spot","m":{"market":"0xf3…","asset_id":"86560392400613304833861312064102931788466635678444294731001218644578125922370","price":"0.021","size":"142","fee_rate_bps":"0","side":"SELL","timestamp":"1798359770821","event_type":"last_trade_price","transaction_hash":""}}
```

```json
{"record_type":"trade","exchange":"polymarket","market_type":"spot","symbol":"86560392400613304833861312064102931788466635678444294731001218644578125922370","raw_symbol":"86560392400613304833861312064102931788466635678444294731001218644578125922370","recv_ts_ns":1798359770971071000,"event_ts_us":1798359770821000,"recv_seq":5,"sub_idx":0,"trade_id":"1798359770821000_0","price":"0.021","base_qty":"142","quote_qty":"2.982","side":-1,"is_snapshot":false}
```

**spot · bbo**

```json
{"r":1798359749313,"us":1798359749313526,"v":"polymarket","c":"spot","m":{"market":"0xf3…","asset_id":"10692678541556664208626045903196366532721240569792869134483048218329347578282","best_bid":"0.972","best_ask":"0.979","spread":"0.007","timestamp":"1798359749199","event_type":"best_bid_ask"}}
```

```json
{"record_type":"bbo","exchange":"polymarket","market_type":"spot","symbol":"10692678541556664208626045903196366532721240569792869134483048218329347578282","raw_symbol":"10692678541556664208626045903196366532721240569792869134483048218329347578282","recv_ts_ns":1798359749313526000,"event_ts_us":1798359749199000,"recv_seq":2,"sub_idx":0,"bid_px":"0.972","ask_px":"0.979","mid_px":"0.9755","spread":"0.007"}
```

**spot · orderbook**

```json
{"r":1798359722185,"us":1798359722185673,"v":"polymarket","c":"spot","m":{"market":"0xf3…","price_changes":[{"asset_id":"10692678541556664208626045903196366532721240569792869134483048218329347578282","price":"0.963","size":"33.5","side":"BUY","hash":"","best_bid":"0.972","best_ask":"0.978","epoch":"371564ca-edde-4579-80fc-a75df4de108f","seq":1279096},{"asset_id":"86560392400613304833861312064102931788466635678444294731001218644578125922370","price":"0.037","size":"33.5","side":"SELL","hash":"","best_bid":"0.022","best_ask":"0.028","epoch":"371564ca-edde-4579-80fc-a75df4de108f","seq":1279096}],"timestamp":"1798359721814","event_type":"price_change"}}
```

```json
{"record_type":"orderbook","exchange":"polymarket","market_type":"spot","symbol":"10692678541556664208626045903196366532721240569792869134483048218329347578282","raw_symbol":"10692678541556664208626045903196366532721240569792869134483048218329347578282","recv_ts_ns":1798359722185673000,"event_ts_us":1798359721814000,"recv_seq":0,"sub_idx":0,"is_snapshot":false,"seq_start":1279096,"seq_end":1279096,"bids":[["0.963","33.5"]],"asks":[]}
```
<!-- /samples -->

## Collecting notes

- The built-in collector does not take every market. More than 40,000 are open (2026-12-27). At each connection it reads the list of markets with the most 24-hour volume and takes two tokens a market from the top, 12 in all.
- So the markets may change after a reconnect, and two collectors running side by side may choose different ones. To keep fixed markets, name their token numbers in `asset_ids` of the setting `credentials`.
- One subscribe request a connection names all tokens.
- It sends the text `PING` every 20 seconds and reconnects after 120 seconds without data.
- From some places the exchange refuses with HTTP 451. The data cannot be collected from there.
- `book` is the whole book and `price_change` the changed prices. A book with changes thinned out cannot be rebuilt.

## Known limits

- `symbol` is the long number of the outcome token. Trade and book messages do not hold the market's question or the outcome's name; look them up in the market list that the collector stores with the rows. The two outcomes of a market have different tokens.
- The built trade id uses the time alone, so trades of one token in the same millisecond share a `trade_id`. Do not remove duplicates by this id alone.
- One `price_change` holds changes of both outcome tokens. Apply them token by token.
- That `side` is the taker's was checked against the best quote just before each trade (all 458 agreed).
- Book arrays may not start at the best price. In the sample `bids` began at the lowest price.
- Fields the data could not settle are `null`, never guessed. See [Canonical schema](../spec/canonical.md).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 14% | 5.4% | 100% | 5.1% | 1.5% | 1.2% | 1.2% | 12× smaller |
| order book | 88.1 MB | 13% | 5.3% | 100% | 5.1% | 1.4% | 1.1% | 1.1% | 12× smaller |
| best bid/ask | 2.27 MB | 11% | 5.2% | 100% | 5.0% | 1.3% | 0.92% | 0.92% | 13× smaller |
| messages without records | 9.20 MB | 14% | 4.1% | 100% | 4.0% | 2.6% | 2.0% | 2.0% | 7.0× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 13.8 | 0.09 | 126 | 0.05 | 333 |
| Parquet zstd | 5.38 | 0.15 | 127 | 0.06 | 325 |
| WSVault level 1 | 100 | 0.83 | 146 | 0.57 | 140 |
| WSVault level 2 | 5.13 | 1.3 | 149 | 0.66 | 172 |
| WSVault level 3 | 1.50 | 3.8 | 309 | 0.51 | 253 |
| WSVault level 4 | 1.17 | 15.6 | 241 | 0.37 | 181 |
| WSVault level 5 | 1.17 | 15.8 | 239 | 0.49 | 181 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->

## Examples

```sh
wsvault read --summary polymarket_spot_20261228T000000Z_live_run-1-1.jsonl
wsvault read polymarket_spot_20261228T000000Z_live_run-1-1.jsonl -t trade --limit 5
```
