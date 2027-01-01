# Aevo

Exchange name in archives and options: `aevo` · Markets: perpetual futures, options · Symbols: `BTC-PERP` → `BTC-USDC`; options stay as `BTC-08JAN27-50000-C`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trades:<instrument>` | trade | `price` / `amount` / `side` / `trade_id` / `created_timestamp` → price / base_qty / side / trade_id / event_ts_us |
| `orderbook-100ms:<instrument>` | orderbook (snapshot, then changes) | `bids` / `asks` / `checksum` / `last_updated` → bids / asks / checksum / event_ts_us |
| `book-ticker:<asset>:OPTION` | bbo (one an option) | `bid.price` / `bid.amount` / `ask.price` / `ask.amount` / `timestamp` → bid_px / bid_qty / ask_px / ask_qty / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**option · bbo**

```json
{"r":1798769279404,"us":1798769279404457,"v":"aevo","c":"option","m":{"channel":"book-ticker:SOL:OPTION","data":{"timestamp":"1798769279405566388","tickers":[{"instrument_id":"159939","instrument_name":"SOL-01JAN27-61-C","instrument_type":"OPTION","bid":{},"ask":{}}]}}}
```

```json
{"record_type":"bbo","exchange":"aevo","market_type":"option","symbol":"SOL-01JAN27-61-C","raw_symbol":"SOL-01JAN27-61-C","recv_ts_ns":1798769279404457000,"event_ts_us":1798769279405566,"recv_seq":0,"sub_idx":0}
```

**perp · trade**

```json
{"r":1798764179529,"us":1798764179529774,"v":"aevo","c":"perp1","m":{"channel":"trades:BTC-PERP","data":{"trade_id":"4ZHnhJG2Ep4eQcKEjYCnzscrBrWjBadPudTuuTT75Hd9","instrument_id":"3396","instrument_name":"BTC-PERP","instrument_type":"PERPETUAL","side":"sell","price":"49172.9","amount":"0.065","created_timestamp":"1798764179665169496"}}}
```

```json
{"record_type":"trade","exchange":"aevo","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC-PERP","recv_ts_ns":1798764179529774000,"event_ts_us":1798764179665169,"recv_seq":8,"sub_idx":0,"trade_id":"4ZHnhJG2Ep4eQcKEjYCnzscrBrWjBadPudTuuTT75Hd9","price":"49172.9","base_qty":"0.065","quote_qty":"3196.2385","side":-1,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1798760703009,"us":1798760703009111,"v":"aevo","c":"perp1","m":{"channel":"orderbook-100ms:AMD-PERP","data":{"type":"update","instrument_id":"106501","instrument_name":"AMD-PERP","instrument_type":"PERPETUAL","bids":[["464.7","0"],["464.667","9.85"]],"asks":[],"last_updated":"1798760702917185861"}}}
```

```json
{"record_type":"orderbook","exchange":"aevo","market_type":"perp","symbol":"AMD-USDC","raw_symbol":"AMD-PERP","recv_ts_ns":1798760703009111000,"event_ts_us":1798760702917185,"recv_seq":2,"sub_idx":0,"is_snapshot":false,"bids":[["464.7","0"],["464.667","9.85"]],"asks":[]}
```
<!-- /samples -->

## Collecting notes

- No account: the collector connects to `wss://ws.aevo.xyz` and subscribes with `{"op":"subscribe","data":["trades:BTC-PERP","orderbook-100ms:BTC-PERP"]}`.
- The instrument list is read once from `GET https://api.aevo.xyz/markets`. On the day of the sample the 103 perpetuals (coins, and stock, commodity and currency instruments) were subscribed over 2 connections.
- The documents give no numbers for the limits (only that limits are per address and that subscribe requests are rate limited). The collector uses 60 instruments a connection, 10 instruments a request (20 channels) and one second between requests.
- It sends `{"id":1,"op":"ping"}` every 60 seconds. The documents say a connection closes after 15 idle minutes. There was no disconnect in 110 minutes.
- After subscribing the book comes whole once (`type` is `snapshot`, with a `checksum`), then as changes (`update`). Amount `0` removes that price. There is no sequence number, and a change carries no `checksum`.
- Trades are very rare: 2 over 103 instruments in 110 minutes. A trade id is the hash of the transaction.
- Times are nanoseconds. About 1.5 GB a day is stored (measured over 110 minutes, scaled to a day). Every book is stored without thinning.
- Options (2,500 instruments on the day of the sample) are not subscribed one by one but through the per-asset channels: `trades:<asset>` and `book-ticker:<asset>:OPTION` for BTC, ETH, SOL and HYPE on one connection. A row comes whenever the best bid or ask of an option changes and may carry several options (the first row after subscribing carries every option of the asset). The book of a single option (`orderbook-100ms`) is not collected.
- The option side stores about 1.6 GB a day (measured over 40 minutes, scaled to a day). No option trade came in those 40 minutes.

## Known limits

- With no sequence number the `seq_*` fields are empty, and the records alone cannot show a missed change. The `checksum` of a snapshot is kept as sent but not verified: the documents do not say how it is computed.
- Options have best quotes (bbo) only, no book. The greeks and implied volatility sent with each quote (`greeks`) are not kept in the records. A missing side (`{}`) leaves its fields empty.
- No option trade was ever received, so one is read as a `trade` record (market `option`) on the assumption that it has the shape of a perpetual trade. Fields special to options, such as strike and expiry, are not filled.
- `BTC-PERP` is written `BTC-USDC`, after `quote_asset` (USDC) in the instrument list.

<!-- bench-auto: written by scripts/bench/auto.py -->
## Compression size and speed {#measured}

One whole [benchmark sample](../reference/samples.md) stored, read again and compared with the original. Percentages are the size against the original JSONL, smaller is better; speed is MB of original rows a processor second. A scheduled job keeps this table current. `–` is a cell not measured yet, which that job fills. Only the rows a change of the program affects are measured again, so rows may name different versions. [How it is measured, and other exchanges](../reference/benchmarks.md#auto)

| Data | Original | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write (MB/s) | Level 4 read (MB/s) | Measured with (build date) | Measured |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| options · 2027-01-01 | 44.9 MB | – | – | – | – | – | – | – | – | – | – | – | – |
| perpetual · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

The perpetual sample joins the rows of two collections in the order they were received, so two minutes between them (00:30:01 to 00:31:50 UTC) are missing and the rows that list the instruments are there twice.

## Example

```sh
wsvault read --summary aevo_perp_20261231T234502Z.jsonl
wsvault read aevo_perp_20261231T234502Z.jsonl --limit 5
```
