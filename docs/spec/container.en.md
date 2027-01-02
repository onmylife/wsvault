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

Each block holds whole rows, at most 128 MiB of them, and restores alone (blocks of codec 8 are an
[exception](#stored-files)). Its fixed 128-byte header:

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
| 8 | the bytes of a zstd file written by another program, unchanged (`pack -l 1`, 0.8.0) |

The adapter (`transform_id`) turns rows into lanes: `0` keeps rows as they are; the others split
exchange rows into columns (symbols, decimals as integer and scale, times as deltas, the JSON
skeleton). A row an adapter cannot reproduce byte for byte goes to a fallback lane verbatim, so
any input is accepted. Adapters are versioned inside their payload; a reader refuses a version it
does not know instead of guessing.

### Adapters added in 0.8.0

| `transform_id` | For |
|---|---|
| 30, 31 | Hyperliquid collector rows and on-chain fill files |
| 32 | mixed rows of Upbit, Bithumb and MEXC, split by kind |
| 33 | order book rows |
| 34, 37 | envelope and exchange message compressed apart |
| 35 | REST candle answers |
| 36 | tables copied out of a database |
| 38 | rows split into fields, for any exchange |
| 39 | answers of REST sources, the members of their list as rows |
| 40 | rows collected from Hyperliquid (trades, contexts, candles, books): what follows from the block and earlier trades is not stored |
| 41 | on-chain Hyperliquid fill files: what follows from earlier fills and the block is not stored (31 before) |

Readers up to 0.7.1 refuse these blocks, readers up to 0.8.0-rc58 those of 39, readers up to 0.8.0-rc67 those of 40 and 41 and newer blocks of 38 (versions 4 and 5), readers up to 0.8.0-rc68 version 6 of 38 and version 2 of 20, 21, 22 and 24: blocks in which the very small numbers of Upbit and Bithumb (`1E-7`) are stored as numbers. `recipe` in the block header says by which method the block was made. It is not
used to restore; [`upgrade`](../guide/merging-and-migration.md#upgrade) goes by it to find blocks to pack again.

### Files stored as they are (codec 8) {#stored-files}

A `.jsonl.zst` file taken in at level 1 is cut, byte for byte, into consecutive blocks. Put together in order they are the
original file. Reading its rows means decoding from the first of these blocks. `transform_id` is 0; the first value of
`tier_counts` is the block's place in the file and the second is 1 in its last block. The WASI restorer cannot decode codec
8: it names the block and stops.

### Historical book coding in 0.7.0

Blocks decode independently. Versions 27 v2 and 26 v3 keep up to eight and sixteen distinct increases respectively per price in most-recent-first order on each side.
The cancellation predictor uses units of 10⁻⁸. Tokens that cannot be represented exactly bypass this predictor.
Clear the side table immediately before the next eligible update at 16,384 price keys.
A decrease to a nonzero quantity can reference a matching increase by index and original decimal scale.
Remove a matched slot on decrease and clear the queue at zero. Snapshots reset increases and active prices. A match describes arithmetic equality and does not identify an order.

**Bybit 27 v2.** An extra G2 sub-blob after the v1 deletion mask carries numeric quantities when no same-price quantity reference was supplied.
Quantity tag 2 stores the absolute mantissa using ZigZag. Quantity tags 16–23 refer to slots 0–7 and consume one byte from the quantity scale lane. Apply history updates in input order at the end of each side.

**OKX 26 v3.** G0 holds structure, counts and deletion bits. Counts and the mask each end with their own u64 LE byte length.
G1 follows v2. For G2 the first price reference is the best known price on that side at the current scale, truncated toward zero.
Use zero when unavailable. Later levels reference the previous numeric price in the run. Each side keeps 32 recent prices. Tags 128–159 select an entry followed by its scale and move the selected price to the front. Encode scale and a ZigZag integer difference, or tag 255 followed by length and literal bytes.
Update active prices and increases after each level. Remove deleted prices from the active set.
G3 has five quantity streams selected by count change in order of zero, −1, +1, other positive or literal count, other negative.
Each stream after the first ends with its own u64 LE byte length. Quantity tags 128–143 carry a slot index followed by the scale byte.
The final G3 byte is 0 for no dictionary or 1 for a dictionary of absolute quantity tokens and its u64 LE byte length just before the mode byte.
Tags 192–223 select dictionary entries 0–31. The L4 LZMA2 path uses a fast estimate. The L5 mixed codec compresses both forms of G3 and retains a dictionary only if the complete compressed group shrinks.
The basic count and same-price residual codes follow v2. No history crosses a block boundary.

### Earlier adapter versions

OKX historical L2 `okx_l2` (26, version 2) separates runs and counts (G0), JSON literals
and millisecond deltas (G1), price deltas (G2) and quantities (G3). Readers also accept version 1.
Version 2 keeps the last quantity and count per exact price spelling within a block.
Both sides share this table. Skip updates for keys longer than 34 bytes and clear the table
immediately before the next eligible update at 16,384 entries. Unrepresentable quantities
and literal counts independently set their predictors to zero.
G0 ends with a deletion mask in level order, least significant bit first, then its byte length (u64 LE).
A set bit reconstructs the three-field level `[price,"0.0","0"]` without updating history.
Four-field levels and other zero spellings use regular tokens. The high count bit indicates four fields.
The low seven bits encode a ZigZag delta for counts 0–63 or a literal escape (127).
Adding 64 to the G3 scale byte signals a delta from the previous quantity at that scale.

Bybit historical `bybit_ob` (27, version 1) uses ObDiff3 generation 5.
The G2 price stream starts with an integer tick per block (uvarint, 1–1000).
For ticks above one, multiply the decoded ZigZag delta by the tick unless the code is `u128::MAX`,
which precedes the original unscaled ZigZag value. G2 ends with a sub-blob of deletion bits
in quantity coding order, least significant bit first with zero padding.
A set bit restores exactly `"0"` without consuming a quantity token.
The `domestic_ob` (24) layout is unchanged. Readers through 0.6.1 cannot decode 26 or 27.

Catalog parser revision 3 includes
official Bybit and OKX order books. A member with no final LF ends at a block boundary
and its final row counts in both the manifest and block header.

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

### Derived amounts (28 v1, 0.7.0)

The adapter prefix in G0 has one metadata byte. Zero means the rest of G0 contains the abbreviated rows.
One means the rest of G0 and G1–G3 form an inner columnar3 block. G4 has one opcode per row in original order,
including a final unterminated row. Opcode 0 copies a row, 1 restores Bybit CSV amounts, 2 restores Bitso amounts.
After each nonzero opcode, each omitted field has a byte tag. Zero means recompute, otherwise copy the next tag minus
one bytes literally. Encoders compare bytes before omitting any value. CRLF and trailing zeros matter.

For unquoted 11-column CSV, grossValue, homeNotional and foreignNotional are left empty in the abbreviated text.
Restore home from size, foreign from size × price, then gross from the restored foreign × 10⁸. Read tags in this order.
Use separate binary64 multiplications, no fused operation. Render finite nonnegative values using Rust shortest
round-trip digits (ties upward), fixed notation except for values ≥ 10⁶ or strictly between 0 and 10⁻⁴.
Use lowercase e, explicit sign and at least two exponent digits. For Bitso, each compact a, r, v string triple
in that order within a brace-delimited segment leaves v empty. Use exact decimal a × r at eight places.
Inexact products, unsupported inputs and other spellings retain the literal. State resets per block.

Older decoders cannot read adapter 28. Both verify and unpack check SHA-256 by default.
For single files only, unpack --allow-derived-mismatch can retain unverified bytes on a derived block SHA mismatch.
It warns, returns verified=false and both hashes. CRC, structural failures and other block mismatches remain errors.

## Catalog parser revision 5

Revision 5 adds BtcTurk, Foxbit, BloFin and Lighter. Container layout and adapter 28 v1 opcodes are unchanged. Read existing files directly or refresh their catalog with `pack ARCHIVE -o NEW`.

## Catalog parser revision 8

Revision 6 added Bitkub order books, 7 corrected times, units and symbol spellings of some exchanges, and 8 adds [16 exchanges](canonical.md#new-venues). The container layout is unchanged.
