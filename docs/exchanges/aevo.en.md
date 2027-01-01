# Aevo

Exchange name in archives and options: `aevo` · Markets: perpetual futures · Symbols: `BTC-PERP` → `BTC-USDC`

## Support matrix

| Stream | Record (`read`) | Source field → canonical field |
|---|---|---|
| `trades:<instrument>` | trade | `price` / `amount` / `side` / `trade_id` / `created_timestamp` → price / base_qty / side / trade_id / event_ts_us |
| `orderbook-100ms:<instrument>` | orderbook (snapshot, then changes) | `bids` / `asks` / `checksum` / `last_updated` → bids / asks / checksum / event_ts_us |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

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
- Options (2,500 instruments on the day of the sample) are not collected.

## Known limits

- With no sequence number the `seq_*` fields are empty, and the records alone cannot show a missed change. The `checksum` of a snapshot is kept as sent but not verified: the documents do not say how it is computed.
- Option rows are not read.
- `BTC-PERP` is written `BTC-USDC`, after `quote_asset` (USDC) in the instrument list.

## Size and speed

A sample taken from 2026-12-31 to 2027-01-01 (267,427 rows, 100.0 MB, 94 minutes over two runs) on one core. Percentages are the size against the original JSONL. Levels 3 and 4 were measured; at both the SHA-256 of the restored rows equalled the original's. The sample is the rows of two runs joined in the order received, so two minutes (00:30:01 to 00:31:50 UTC) are empty and the instrument-list row appears twice.

| Level | Size (MB) | Of original | Compress (s) | Compress memory (MB) | Full read (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|---:|
| 3 | 8.68 | 8.7% | 11.4 | 362 | 1.4 | 150 |
| 4 | 5.84 | 5.8% | 48.7 | 409 | 1.8 | 177 |

## Example

```sh
wsvault read --summary aevo_perp_20261231T234502Z.jsonl
wsvault read aevo_perp_20261231T234502Z.jsonl --limit 5
```
