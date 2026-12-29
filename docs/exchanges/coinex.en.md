# CoinEx

Exchange name in archives and options: `coinex` · Market: spot, perp · Symbols: `BTCUSDT` → `BTC-USDT`

!!! warning "This exchange has closed"
    CoinEx closed in 2026; the exact day is not confirmed. A connection on 2026-12-27 brought 17 rows in 90 seconds and no market data. Use this page to read files you already have.

## Support matrix

| Channel | Record (`read`) | Source field → canonical field |
|---|---|---|
| `deals.update` | trade | `deal_id` / `price` / `amount` / `created_at` → trade_id / price / base_qty / event_ts_us |
| `depth.update` | orderbook (snapshot, update) | `is_full` / `depth.bids` / `depth.asks` / `depth.updated_at` / `depth.checksum` → is_snapshot / bids / asks / event_ts_us / checksum |
| `depth.update` of coin-margined futures | not normalized (raw kept) |  |

Messages that are not converted are archived all the same; `read --raw` shows them. Field meanings: [canonical schema](../spec/canonical.md).

## Collecting notes

- The built-in collector subscribes BTCUSDT only, on spot and futures. No symbol list is read.
- Messages come compressed. `server.ping` goes out every 20 seconds.

## Known limits

- `side` is always 0 (unknown): too little data is left to check it.
- The quantity unit of coin-margined futures could not be proved, so `base_qty` is `null`.

## Example

```sh
wsvault read --summary coinex_spot_20261228T030000Z.jsonl
wsvault read coinex_spot_20261228T030000Z.jsonl --limit 5
```
