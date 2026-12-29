# Consumer guide

WSVault operators own collection and venue credentials. Consumers locate files, enforce policy and verification, then stream local rows.

On the PC that holds the data, `wsvault get` is the easiest: no file has to be chosen. See [Finding and reading data](../guide/reading.md). This page is about the Hub's list and reading from a program.

## Inventory of the central Hub

Query the loopback Hub with `GET /api/v1/catalog/files?venue=binance&kind=live&exclude_nc=true`. Join each volume ID to `GET /api/v1/catalog/state` volumes and check mounted and node before resolving the relative path. For a disconnected disk queue a retry. Treat the volume and path pair as a location, and sha as the incoming artifact identifier. Multiple input segments may resolve to one monthly file. Read each distinct location once. For live mixed streams select the desired Canonical record type while reading. The CLI catalog commands below target the offline catalog.

## 1. Query from the CLI

```sh
wsvault catalog query --home vault --venue okx --market spot --kind orderbook --symbol BTC-USDT --start 2022-12-31 --end 2022-12-31 --exclude-nc --limit 100 --offset 0
wsvault catalog verify archive.wsvault --home vault
wsvault read archive.wsvault --summary
wsvault read archive.wsvault --type orderbook --symbol BTC-USDT --limit 10
```

Dates use inclusive UTC days. Add `--status verified` to require full verification. Results contain one entry per physical path. Set `--limit` from 1 to 1000 and advance `--offset` for pagination. Deduplicate by path and hash during updates. Apply time filters again when reading monthly files. `--exclude-nc` alone does not establish usage rights. Enforce an explicit provenance and license allowlist.

## 2. REST & WebSocket

```sh
curl "http://127.0.0.1:8050/api/v1/catalog/files?venue=okx&market=spot&kind=orderbook&symbol=BTC-USDT&exclude_nc=true&status=verified&limit=100&offset=0"
curl "http://127.0.0.1:8050/api/v1/catalog/coverage?start=2022-12-01&end=2022-12-31&kind=orderbook&exclude_nc=true"
curl "http://127.0.0.1:8050/api/v1/catalog/venues"
curl "http://127.0.0.1:8050/api/v1/catalog/state"
```

`files` returns JSON objects with path, node, disk, venue, market, symbol, kind, time range, rows, hash, level, format, provenance, license, verification and size. `start_ms` and `end_ms` use milliseconds. `rows` counts source rows. `symbol` may be a serialized JSON array. Unknown fields are `null`. Paths refer to the Hub host. This API does not transfer file contents. `coverage` aggregates entries and verified counts per UTC day. Connect to `ws://127.0.0.1:8050/api/v1/live` for recent jobs and a server timestamp every two seconds. Refresh `state` after reconnecting.

Use `Content-Type: application/json` and `X-WSVault: 1` for writes. Send the body below to `POST /api/v1/catalog/preview` or `POST /api/v1/catalog/jobs/backfill`. The latter returns a job ID. `jobs/migrate` and `jobs/verify` accept a `paths` array of indexed paths. Only one writer runs at once. Check HTTP status and error text.

```json
{"venue":"okx","market":"spot","symbol":"BTC-USDT","kind":"orderbook","start":"2022-12-31","end":"2022-12-31"}
```

## 3. Python

```python
from urllib.request import urlopen
import json
import wsvault

url = "http://127.0.0.1:8050/api/v1/catalog/files"
params = "?venue=okx&kind=orderbook&status=verified&exclude_nc=true"
with urlopen(url + params, timeout=20) as response:
    files = json.load(response)
for f in files:
    if (f["provenance"], f["license_id"]) != ("official_archive", "exchange-tos"):
        continue
    for record in wsvault.read(f["path"], types=["orderbook"],
                               symbols=["BTC-USDT"], start="2022-12-31T00:00:00Z",
                               end="2023-01-01T00:00:00Z"):
        print(record)
```

## 4. Rust

```rust
use wsvault_core::api::{NormalizeQuery, NormalizeStream};
fn main() -> anyhow::Result<()> {
    let path = std::env::args_os().nth(1).expect("verified archive");
    let q = NormalizeQuery {
        types: vec!["orderbook".into()],
        symbols: vec!["BTC-USDT".into()],
        from: Some("2022-12-31T00:00:00Z".into()),
        to: Some("2023-01-01T00:00:00Z".into()),
        ..Default::default()
    };
    let mut rows = NormalizeStream::open(&[path.into()], &q)?;
    while let Some(record) = rows.next_record()? {
        println!("{}", record);
    }
    Ok(())
}
```

Add `crates/wsvault-core` from an authorized local checkout as a Rust path dependency. Use Python `rows` or Rust `RowStream` for source lines. Order files explicitly and checkpoint the file hash and source row together.

## 5. Schema and units

Streaming time ranges include the start and exclude the end. `recv_ts_ns` is in nanoseconds and `event_ts_us` in microseconds. Official Bybit and OKX books substitute exchange time when receive time is missing. Preserve decimal strings and use decimal arithmetic. Spot levels use `["price","qty_base"]`. Inverse OKX levels, and linear contracts of unknown size, use `["price",null,{"qty_contracts":"5"}]`. Inverse Bybit and Deribit levels use `["price",null,{"qty_quote":"20"}]`. Missing base quantity is not zero. Never infer a contract multiplier from price. Initialize the book from a snapshot and apply subsequent deltas in order. After a gap wait for a new snapshot.

[Full Canonical schema](../spec/canonical.md) · [Venues and access](venues.md) · [Hub operations](hub.md)
