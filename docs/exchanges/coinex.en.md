# CoinEx

Exchange name in archives and options: `coinex` · Market: spot, perp · Symbols: `BTCUSDT` → `BTC-USDT`

!!! warning "This exchange has closed"
    CoinEx closed on 2026-12-22, as its own notice says. A connection on 2026-12-27 brought 17 rows in 90 seconds and no market data. Use this page to read files you already have.

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `deals.update` | trade | `deal_id` / `price` / `amount` / `created_at` → trade_id / price / base_qty / event_ts_us |
| `depth.update` | orderbook (snapshot, update) | `is_full` / `depth.bids` / `depth.asks` / `depth.updated_at` / `depth.checksum` → is_snapshot / bids / asks / event_ts_us / checksum |
| `depth.update` of coin-margined futures | not normalized (raw kept) |  |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

<!-- samples -->
## Sample messages

Rows as the collector stored them, and the first record `wsvault read` gives for each. Long lists are cut (`… N more`); fields that are `null` are left out of the record.

**perp · trade**

```json
{"r":1798359720275,"us":1798359720275918,"v":"coinex","c":"perp","m":{"method":"deals.update","data":{"market":"BTCUSDT","deal_list":[{"deal_id":2894508603,"created_at":1790047072900,"side":"sell","price":"85618","amount":"0.0070"},{"deal_id":2894508601,"created_at":1790047072900,"side":"sell","price":"85618","amount":"0.0397"},"… 68 more"]},"id":null}}
```

```json
{"record_type":"trade","exchange":"coinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1798359720275918000,"event_ts_us":1790047072900000,"recv_seq":0,"sub_idx":0,"trade_id":"2894508603","price":"85618","base_qty":"0.0070","quote_qty":"599.326","side":0,"is_snapshot":false}
```

**perp · orderbook**

```json
{"r":1798359720527,"us":1798359720527159,"v":"coinex","c":"perp","m":{"method":"depth.update","data":{"market":"BTCUSDT","is_full":true,"depth":{"asks":[],"bids":[],"last":"86570","updated_at":1798359720490,"checksum":0}},"id":null}}
```

```json
{"record_type":"orderbook","exchange":"coinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1798359720527159000,"event_ts_us":1798359720490000,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"checksum":0,"bids":[],"asks":[]}
```

**spot · trade**

```json
{"r":1798359720204,"us":1798359720204777,"v":"coinex","c":"spot","m":{"method":"deals.update","data":{"market":"BTCUSDT","deal_list":[{"deal_id":7354414404,"created_at":1790648479042,"side":"sell","price":"82796","amount":"0.00000224"},{"deal_id":7354414395,"created_at":1790648470372,"side":"sell","price":"82796","amount":"0.00000234"},"… 68 more"]},"id":null}}
```

```json
{"record_type":"trade","exchange":"coinex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1798359720204777000,"event_ts_us":1790648479042000,"recv_seq":0,"sub_idx":0,"trade_id":"7354414404","price":"82796","base_qty":"0.00000224","quote_qty":"0.18546304","side":0,"is_snapshot":false}
```

**spot · orderbook**

```json
{"r":1798359720556,"us":1798359720556956,"v":"coinex","c":"spot","m":{"method":"depth.update","data":{"market":"BTCUSDT","is_full":true,"depth":{"asks":[],"bids":[],"last":"82796","updated_at":1798359720551,"checksum":0}},"id":null}}
```

```json
{"record_type":"orderbook","exchange":"coinex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1798359720556956000,"event_ts_us":1798359720551000,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"checksum":0,"bids":[],"asks":[]}
```
<!-- /samples -->

## Collecting notes

- The exchange has closed, so the built-in collector no longer connects to it. It used to subscribe BTCUSDT only, on spot and futures.
- Messages came compressed; the collector stored them unpacked.

## Known limits

- `side` is always 0 (unknown): too little data is left to check it.
- The quantity unit of coin-margined futures could not be proved, so `base_qty` is `null`.

## Example

```sh
wsvault read --summary coinex_spot_20261228T030000Z.jsonl
wsvault read coinex_spot_20261228T030000Z.jsonl --limit 5
```
