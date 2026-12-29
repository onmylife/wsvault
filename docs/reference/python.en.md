# Python

```python
import wsvault
```

The package runs the bundled `wsvault` executable for archive commands and, when its native
extension is loaded (`wsvault.native_available()`), reads in process. Both paths give the same
output as the CLI. Errors raise `wsvault.ArchiveError` with the CLI's message.

Times (`start` inclusive, `end` exclusive) are epoch seconds, milliseconds or microseconds, or a
string such as `"2026-12-17T05:00:00Z"`. `paths` is a file or folder, or a list of them.

## Records

```python
for rec in wsvault.read("archive/", types="trade", symbols="BTC-KRW",
                        start="2026-12-17T05:00Z", end="2026-12-17T06:00Z"):
    print(rec["event_ts_us"], rec["price"], rec["base_qty"], rec["side"])
```

`read(paths, *, types=None, symbols=None, start=None, end=None, limit=None, exchange=None,
market=None, threads=1, batch=4096, raw=False, include_backfill=False) -> Records`

- Records are `dict`s of the [Canonical schema](../spec/canonical.md); decimals stay `str`.
  `raw=True` yields the JSON lines as `bytes`, byte-identical to `wsvault read`.
- `types`: a record type or a list (`wsvault.RECORD_TYPES`). `symbols`: canonical (`"BTC-KRW"`)
  or exchange (`"KRW-BTC"`) symbols. `limit`: records.
- `exchange` / `market`: labels for every input, overriding the archive's and the file name's.
- `include_backfill`: also yield trades recovered from REST history.
- `Records.next_batch(n)` returns up to `n` records (an empty list at the end).
  `Records.summary()` returns the `read --summary` document for what was read so far (native
  extension only, else `None`).

`source_row(path, n) -> bytes` — the original line of row `n` (a record's `recv_seq`).

## Raw rows

`rows(paths, *, symbols=None, start=None, end=None, member=None, grep=None, limit=None,
merge_ts=False, no_index=False, batch=4096, threads=1)` iterates the original lines (`bytes`,
newline included), as `wsvault read --raw`. Blocks that cannot match are skipped undecoded.
`member`: bundle member name part; `merge_ts`: merge inputs by receive time.

## Archives

| Function | CLI | Returns |
|---|---|---|
| `pack(inputs, dest=None, *, level=None, append=False, copy=False, replace=False, in_place=False, fast=False, group_by=None, max_bundle_size=None, threads=1, catalog=None, canonical=False, exchange=None, market=None, stream=None, meta=None, adapter=None, codec=None, block_mib=None)` | `pack` | report `dict` (`entries`: a list of `PackEntry`) |
| `unpack(archive, dest=None, *, members=None, start=None, end=None, threads=1)` | `unpack` | report `dict` |
| `verify(source, *, threads=1)` | `verify` | report `dict` (`ok`) |
| `inspect(source, *, members=False)` | `inspect FILE` | `dict` with `catalog` (`members`: a list of `CatalogMember`) |
| `scan(paths, *, exchange=None, market=None, stream=None, symbols=None, types=None, start=None, end=None, cache=None, threads=None, members=False)` | `inspect --json` | `dict` with `groups` and `files` (`members=True`: `member_list` per file) |
| `explain(source, *, deep=False)` | `explain` | `dict` |

`meta` is a `dict` of further labels (`{"host": "edge1"}`); `group_by` is `"day"`, `"month"` or
`"year"`; `max_bundle_size` a size such as `"4G"`.

```python
wsvault.pack("hour.jsonl.zst", level=3)
wsvault.pack("incoming", "archive", group_by="day", append=True)
info = wsvault.inspect("archive/upbit_spot_20261217_trade.wsvault", members=True)
hits = wsvault.scan("archive", symbols="BTC-KRW", types="trade", start="2026-12-17")
wsvault.unpack("archive/upbit_spot_20261217_trade.wsvault", "out", members="T05")
receipt = wsvault.pack("incoming", "archive", group_by="month", append=True)
for e in receipt["entries"]:   # PackEntry: source_path, source_sha256, bundle_path, member_name, status ...
    print(e["source_path"], e["source_sha256"], e["bundle_path"], e["status"])
assert wsvault.verify("archive/upbit_spot_20261217_trade.wsvault")["ok"]
```

## Diagnosis

`events(paths, …, exact=False)` yields `(kind, ts_us, recv_us, symbol, price, qty, side, bid0,
bid0_qty, ask0, ask0_qty)` tuples (`wsvault.EVENT_FIELDS`) without JSON parsing; numbers are
`float`, or exact `str` with `exact=True`.

There is no function for `wsvault get`, `library`, `table` or `upgrade`. Run the program instead:

```python
import json, subprocess
cmd = ["wsvault", "get", "upbit", "trade", "BTC", "2026-12-24"]
with subprocess.Popen(cmd, stdout=subprocess.PIPE, text=True, encoding="utf-8") as p:
    for line in p.stdout:
        rec = json.loads(line)
```
