# Node.js

```js
const w = require('wsvault');
```

The package runs the bundled `wsvault` executable (`WSVAULT_BIN` or `setBinary(path)` to use
another) and reads in process when its optional native addon is loaded (`w.nativeAvailable()`).
Output equals the CLI's. Typings are in `index.d.ts`. Errors reject with the CLI's message.

Times (`from` inclusive, `to` exclusive) are epoch seconds, milliseconds or microseconds, or a
string such as `"2026-12-17T05:00:00Z"`.

## Records

```js
for await (const rec of w.read('archive/', { types: 'trade', symbols: 'BTC-KRW',
                                             from: '2026-12-17T05:00Z', to: '2026-12-17T06:00Z' })) {
  console.log(rec.event_ts_us, rec.price, rec.base_qty, rec.side);
}
```

`read(paths, options?) → Records<CanonicalRecord>` (async iterable)

| Option | Meaning |
|---|---|
| `types` | record type or list (`w.RECORD_TYPES`) |
| `symbols` | canonical (`BTC-KRW`) or exchange (`KRW-BTC`) symbols |
| `from`, `to` | receive-time range |
| `limit` | records |
| `exchange`, `market` | labels for every input |
| `threads`, `batch` | read-ahead and batch size; output is identical |
| `raw` | yield `Buffer` JSON lines, byte-identical to the CLI |
| `includeBackfill` | also yield trades recovered from REST history |

- Decimals are strings. `recv_ts_ns` is a `bigint`, since nanoseconds exceed the exact range of
  `Number`; `JSON.stringify` throws on it, so use `raw: true` for JSON lines or a replacer.
- `records.summary()` gives the `read --summary` document so far; `records.nextBatch(n)` up to
  `n` records (native addon only).
- `sourceRow(path, n) → Promise<Buffer>`: the original line of row `n` (a record's `recv_seq`).

## Raw rows

`rows(paths, { symbols, from, to, member, grep, limit, mergeTs, noIndex, threads, batch })` is an
async iterable of the original lines (`Buffer`), as `wsvault read --raw`; `rows.stats()` gives
skip and decode counts.

## Archives

| Function | CLI |
|---|---|
| `pack(inputs, dest?, { level, append, copy, replace, inPlace, fast, groupBy, maxBundleSize, threads, catalog, canonical, exchange, market, stream, meta, adapter, codec, blockMib })` | `pack` |
| `unpack(archive, dest?, { members, from, to, threads })` | `unpack` |
| `verify(source)` | `verify` |
| `inspect(source, { members })` | `inspect FILE` |
| `scan(paths, { exchange, market, stream, symbols, types, from, to, cache, threads, members })` | `inspect --json` |
| `explain(source, { deep })` | `explain` |

Each returns a promise of the CLI's JSON report.

```js
await w.pack('hour.jsonl.zst', null, { level: 3 });
await w.pack('incoming', 'archive', { groupBy: 'day', append: true });
const hits = await w.scan('archive', { symbols: 'BTC-KRW', types: 'trade', from: '2026-12-17' });
await w.unpack('archive/upbit_spot_20261217_trade.wsvault', 'out', { members: 'T05' });
const { entries = [] } = await w.pack('incoming', 'archive', { groupBy: 'month', append: true });
for (const e of entries) console.log(e.source_path, e.source_sha256, e.bundle_path, e.status);
```

The report of `pack` (`PackReport`) holds one receipt per input member, `entries: PackEntry[]`
(`source_path`, `source_sha256`, `source_size`, `source_chain`, `bundle_path`, `member_name`,
`orig_sha256`, `orig_size`, `status`); `members` of `inspect(…, { members: true })` is
`CatalogMember[]` (with the provenance keys) and `scan(…, { members: true })` gives `member_list` per
file. See [source provenance and receipts](../guide/merging-and-migration.md#source-provenance).

There is no function for `wsvault get`, `library`, `table` or `upgrade`; run the program with `child_process`. See [Finding and
reading data](../guide/reading.md).
