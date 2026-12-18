# Container format (WSA4)

An archive is a sequence of self-contained compressed **blocks**, a **catalog** that describes
them, and a **footer** that indexes them. The file extension is always `.wsvault`; readers tell
the containers apart by their first four bytes only.

| Magic | Written by | Notes |
|---|---|---|
| `WSA1`, `WSA2` | 0.1–0.4 (`wrap`, `repack`) | single-object containers; still read by every command |
| `WSA3` | 0.3–0.4 | blocks and footer, no labels |
| `WSA4` | 0.5 and later | WSA3 blocks plus labels; with a catalog since 0.6.0 |

**Core invariant:** every archive restores the original bytes exactly (SHA-256 identical) and
needs nothing outside itself: no external dictionary, database or configuration.

## Layout

```text
| Preamble (16 B): "WSA4\0\4\0\0" | u64 feature flags                          |
| Meta header (8 B): u32 meta_len (<= 1 MiB) | u32 CRC32C(meta)              |
| Meta (meta_len B): canonical JSON object (labels)                          |
| Block 0: fixed header (128 B) | lane groups (each with its CRC32C)        |
| Block 1 ...                                                                |
| Catalog: summary (zstd) | detail (zstd) | catalog trailer (48 B)           |
| Global footer: block table | member manifest | file SHA-256 | meta SHA-256 |
| Trailer (16 B): footer_len u32 | footer CRC32C u32 | block_count u32 | "4ASW" |
```

Readers find the footer from the end of the file and the blocks from the footer's absolute
offsets. Bytes between the last block and the footer (the catalog) are not needed to restore, so
readers written before the catalog existed read these archives unchanged.

## Feature flags

A `u64` in the preamble. Bits 0–31 are **required**: a reader that meets an unknown required bit
must stop with an error naming it. Bits 32–63 are **optional** and may be ignored.

| Bit | Name | Meaning |
|---|---|---|
| 0 | `HAS_SYM_GROUP` | rows grouped by symbol inside blocks |
| 1 | `HAS_SPARSE_LANE` | sparse correction lane |
| 2 | `HAS_FALLBACK_SIDE_LANE` | rows kept verbatim in a side lane |
| 3 | `HAS_MEXC_PB_UNPACK` | MEXC protobuf frames unpacked into lanes |
| 4 | `HAS_OB_DIFF3_LRU` | order-book difference coding |
| 5 | `HAS_COLUMNAR3` | generic JSON column coding |
| 6 | `HAS_ZERO_PARSE_SUBBLOCKS` | merged sub-blocks |
| 7 | `HAS_SEEK_CHECKPOINTS` | seek checkpoints inside blocks |
| 8 | `HAS_4GROUP_LANES` | four independent lane groups per block |
| 9 | `HAS_XSTREAM_REF` | some blocks are coded against earlier blocks of the same file |
| 32 | `HAS_SYMBOL_BLOOM_128` | 128-bit symbol filter per block |
| 33 | `HAS_VIRTUAL_MANIFEST` | member manifest (bundles) |
| 34 | `HAS_CANONICAL_MODE` | no source name or creation time: same input, same bytes |
| 35 | `HAS_DRIFT_TELEMETRY` | fast-path hit rate per block |

## Meta

Canonical JSON (keys sorted bytewise at every level, compact separators), checked by its CRC32C
and by `meta_sha256` in the footer, so neither can be swapped alone.

| Key | Value |
|---|---|
| `wsa_meta` | `1` |
| `exchange` | lower-case exchange name |
| `market` | `spot`, `perp`, `futures`, or `deriv` (several markets; rows name their own) |
| `stream` | `trade`, `orderbook`, `raw`, `trade+ticker`, … |
| `source_name` | original file name (left out with `--canonical`) |
| `labels_from` | `file_name`, `options`, or `file_name+options` |
| other keys | free labels from `pack --meta KEY=VALUE` (string values) |

Readers ignore keys they do not know.

## Blocks

Each block holds whole rows and restores alone. Its fixed 128-byte header:

| Field | Type |
|---|---|
| `ts_min_us`, `ts_max_us` | i64, receive-time range |
| `raw_bytes`, `comp_bytes` | u64 |
| `row_count` | u32 |
| `tier_counts` | 3 × u32 |
| `transform_id` (adapter), `codec_id` | u8, u8 |
| `group_count`, `subblock_count` | u8, u8 |
| `fast_path_hit_ppm` | u32 |
| `sym_count` | u32 |
| `symbol_bloom` | 16 bytes |
| `orig_block_sha256` | 32 bytes, SHA-256 of the block's original rows |
| `recipe` | 16 bytes, encoder record (not needed to decode) |
| `header_crc32c` | u32, CRC32C of the first 124 bytes |

The payload is up to four lane groups, each compressed with the block's codec:

| `codec_id` | Codec |
|---|---|
| 0 | none |
| 1 | zstd 19, long distance matching |
| 2 | zstd 3 |
| 3 | LZMA2 (raw stream, lc 1 lp 0 pb 0) |
| 4 | zstd 22, long distance matching |
| 5 | LZMA2 for text (lc 3 lp 0 pb 2) |
| 6 | brotli, quality 11 (window ≤ 2^24) |
| 7 | per lane group: one byte (3 or 6) then that codec's stream |

The adapter (`transform_id`) turns rows into lanes: `0` keeps rows as they are; the others split
exchange rows into columns (symbols, decimals as integer and scale, times as deltas, the JSON
skeleton). A row an adapter cannot reproduce byte for byte goes to a fallback lane verbatim, so
any input is accepted. Adapters are versioned inside their payload; a reader refuses a version it
does not know instead of guessing.

## Catalog

```text
| summary (zstd 19, JSON) | detail (zstd 9, JSON) | trailer (48 B) |
trailer: u64 summary_len | u64 detail_len | u32 CRC32C(summary) | u32 CRC32C(detail)
         | u32 catalog_ver (1) | u32 parser_version | 8 B reserved | "WSC1\0\0\0\0"
```

- **Summary:** `catalog_ver`, `parser_version`, `footer_digest` (SHA-256 of the encoded footer, so
  a catalog never describes another footer), exchange, market, streams, member / block / row
  counts, raw bytes, receive-time range (`recv_ms`) and event-time range (`event_us`), records
  per type, rows per kind (`records`, `unsupported`, `unknown`, `bad`, `backfill_excluded`),
  `recv_outliers`, a minute coverage bitmap, and `symbols: [[name, records, first_ms, last_ms]]`.
  `inspect` reads only this — a few kilobytes.
- **Detail:** per member its name, stream, hour, raw bytes, SHA-256, rows, the same counts,
  coverage, symbol ids, first block and block count; per block the exact symbol ids; and
  `stream_sha`, the SHA-256 state of the whole restored stream, so an append extends the file
  SHA-256 without reading old blocks.
- **Source provenance (optional keys, per member):** `source_name` (no folders),
  `source_sha256` and `source_size` (the input file's own bytes, before decompression), and
  `source_chain` (the files before it, oldest first, `[{name, sha256, size}]`). Absent means not
  recorded; readers take a missing key as `null`. `catalog_ver` is unchanged and earlier readers
  ignore keys they do not know. How they are filled: [source provenance and
  receipts](../guide/merging-and-migration.md#source-provenance).
- **Coverage** is by receive time. With q01 and q99 the 1st and 99th percentile of the rows'
  receive times and `m = max(q99 − q01, 60 min)`, minutes in `[q01 − m, q99 + m]` (clamped to the
  median ± 31 days) are set; rows outside are only counted (`recv_outliers`), so one bad clock
  cannot make the bitmap huge.
- `parser_version: 0` means no canonical parser for the exchange: symbols and record kinds are
  empty, rows, times and coverage are filled.

## Footer

The block table (offset, length, time range, rows, codec, adapter, symbol filter, SHA-256 per
block), the member manifest of a bundle (name, first row, row count, SHA-256 per member), the
SHA-256 of the whole original stream, and `meta_sha256`. A 16-byte trailer follows: the footer's
length, its CRC32C, the block count and the magic `4ASW`, so a reader finds everything with one
seek to the last 16 bytes.

## Append

`pack --append` adds members in place:

1. The bytes from the end of the last block to the end of the file (old catalog and footer) are
   saved with their offset, the original file length and their SHA-256 to
   `ARCHIVE.append-journal` (`"WSAJRNL1" | orig_len | offset | sha256 | bytes`), and synced.
2. New members are written as new blocks from that offset; the last old block is never reopened.
3. The new catalog and footer are written; the file is synced, reopened, and the new blocks
   verified.
4. The journal is deleted.

A run that finds a journal first writes the saved bytes back and truncates to the saved length,
which restores the archive exactly. `verify` and `unpack` refuse an archive with a journal.

## Integrity

- SHA-256 per block (original rows), per member and for the whole stream; CRC32C on every
  header, the meta, the catalog parts and the footer.
- SHA-256 detects corruption; it does not authenticate. Archives are not encrypted.
- A reader refuses an unknown required feature bit, codec id or adapter version with an error,
  never a wrong restore. Keep a reader (or the WASI restorer) next to long-term archives.
