# GMO Coin

`gmocoin` · `BTC, BTC_JPY → BTC-JPY` · `SOL, SOL_JPY → SOL-JPY`

## Channels and source fields

- `trades → trade`
- `price / size / side / timestamp`
- `orderbooks → orderbook (snapshot)`
- `ticker → ticker`
- `last / bid / ask / high / low / volume`

A bare coin name such as `BTC` is spot. A name with `_JPY`, such as `BTC_JPY`, is a leveraged product and uses the market bucket `perp`. For consecutive trades per product with identical timestamp, price and size and opposite sides, keep the first leg once. A missing leg at a file boundary cannot be identified.

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1797476410746,"us":1797476410746391,"v":"gmocoin","c":"btc","m":{"channel":"trades","price":"7240133","side":"SELL","size":"0.004","symbol":"BTC_JPY","timestamp":"2026-12-17T03:00:10.737Z"}}
```

```json
{"record_type":"trade","exchange":"gmocoin","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476410746391000,"event_ts_us":1797476410737000,"recv_seq":5,"sub_idx":0,"trade_id":"1797476410737000_0","price":"7240133","base_qty":"0.004","quote_qty":"28960.532","side":-1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1797476400261,"us":1797476400261177,"v":"gmocoin","c":"btc","m":{"channel":"orderbooks","asks":[{"price":"7242852","size":"0.01"},{"price":"7242853","size":"0.002"}],"bids":[{"price":"7240267","size":"0.01"},{"price":"7240266","size":"0.012"}],"symbol":"BTC_JPY","timestamp":"2026-12-17T03:00:00.119Z","grouping":"1"}}
```

```json
{"record_type":"orderbook","exchange":"gmocoin","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476400261177000,"event_ts_us":1797476400119000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"bids":[["7240267","0.01"],["7240266","0.012"]],"asks":[["7242852","0.01"],["7242853","0.002"]]}
```

**perp · ticker**

```json
{"r":1797476410747,"us":1797476410747251,"v":"gmocoin","c":"btc","m":{"channel":"ticker","ask":"7241945","bid":"7240133","high":"7337884","last":"7240133","low":"7081306","symbol":"BTC_JPY","timestamp":"2026-12-17T03:00:10.737Z","volume":"2450.917"}}
```

```json
{"record_type":"ticker","exchange":"gmocoin","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476410747251000,"event_ts_us":1797476410737000,"recv_seq":7,"sub_idx":0,"last_px":"7240133","bid_px":"7240133","ask_px":"7241945","high_24h":"7337884","low_24h":"7081306","vol_24h_base":"2450.917","window_type":"rolling_24h"}
```

**spot · trade**

```json
{"r":1797476401547,"us":1797476401547092,"v":"gmocoin","c":"btc","m":{"channel":"trades","price":"7249099","side":"BUY","size":"0.00055","symbol":"BTC","timestamp":"2026-12-17T03:00:01.535Z"}}
```

```json
{"record_type":"trade","exchange":"gmocoin","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC","recv_ts_ns":1797476401547092000,"event_ts_us":1797476401535000,"recv_seq":2,"sub_idx":0,"trade_id":"1797476401535000_0","price":"7249099","base_qty":"0.00055","quote_qty":"3987.00445","side":1,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1797476400362,"us":1797476400362458,"v":"gmocoin","c":"btc","m":{"channel":"orderbooks","asks":[{"price":"7249099","size":"0.005"},{"price":"7249100","size":"0.004"}],"bids":[{"price":"7246924","size":"0.07155"},{"price":"7246923","size":"0.06979"}],"symbol":"BTC","timestamp":"2026-12-17T03:00:00.356Z","grouping":"1"}}
```

```json
{"record_type":"orderbook","exchange":"gmocoin","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC","recv_ts_ns":1797476400362458000,"event_ts_us":1797476400356000,"recv_seq":1,"sub_idx":0,"is_snapshot":true,"bids":[["7246924","0.07155"],["7246923","0.06979"]],"asks":[["7249099","0.005"],["7249100","0.004"]]}
```

**spot · ticker**

```json
{"r":1797476401548,"us":1797476401548906,"v":"gmocoin","c":"btc","m":{"channel":"ticker","ask":"7249099","bid":"7246924","high":"7340000","last":"7249099","low":"7090218","symbol":"BTC","timestamp":"2026-12-17T03:00:01.535Z","volume":"546.69888"}}
```

```json
{"record_type":"ticker","exchange":"gmocoin","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC","recv_ts_ns":1797476401548906000,"event_ts_us":1797476401535000,"recv_seq":4,"sub_idx":0,"last_px":"7249099","bid_px":"7246924","ask_px":"7249099","high_24h":"7340000","low_24h":"7090218","vol_24h_base":"546.69888","window_type":"rolling_24h"}
```
<!-- /samples -->

## Collecting notes

- The built-in collector takes trades of every trading symbol. Books and tickers are taken for `BTC` and `BTC_JPY` only. There were 33 symbols on 2026-12-29.
- The exchange's documents allow one subscribe request a second per IP address. The collector sends them 1.6 seconds apart on one connection, so it takes about a minute after connecting until every symbol is in.
- The collector reconnects after 75 seconds without data.
- Every `orderbooks` message is the whole book.
- Trades carry no id. `trade_id` is built as `{trade time in µs}_{count at that time}`. It is not the exchange's number, so do not use it to match trades of two separately collected files.

Quantities are in the base coin of each pair. Use `read --raw` to inspect skipped messages. [Canonical schema](../spec/canonical.md)

```sh
wsvault read --summary gmocoin_spot_20261218T030000Z.jsonl
wsvault read gmocoin_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## Size and speed

Live messages stored in each format with nothing lost, measured 2026-12-31. Percentages are the size against the original JSONL: smaller is better. The method and the other exchanges are in [benchmarks](../reference/benchmarks.md#parquet).

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **all channels** | 100.0 MB | 13% | 5.8% | 100% | 5.8% | 2.5% | 2.0% | 2.0% | 6.3× smaller |
| order book | 96.2 MB | 12% | 5.7% | 100% | 5.5% | 2.4% | 1.9% | 1.9% | 6.6× smaller |
| trades | 1.59 MB | 20% | 13% | 100% | 11% | 5.8% | 4.1% | 4.1% | 4.9× smaller |

Time and memory for the 100.0 MB of all spot channels on one core:

| Format | Size (MB) | Write (s) | Write memory (MB) | Read all (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 12.6 | 0.08 | 146 | 0.03 | 254 |
| Parquet zstd | 5.81 | 0.13 | 125 | 0.06 | 252 |
| WSVault level 1 | 100 | 0.70 | 256 | 0.54 | 204 |
| WSVault level 2 | 5.76 | 1.1 | 170 | 0.51 | 224 |
| WSVault level 3 | 2.51 | 3.7 | 347 | 0.77 | 319 |
| WSVault level 4 | 1.99 | 8.9 | 346 | 0.74 | 311 |
| WSVault level 5 | 1.96 | 29.5 | 367 | 0.79 | 313 |

Sizes and times were measured on the first 64 MiB of the [benchmark sample](../reference/samples.md) and restated in proportion for the file as it is now. Shares and memory are as measured.
<!-- /size-table -->
