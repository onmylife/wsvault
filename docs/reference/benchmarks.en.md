# Benchmarks

Five one-hour collector files from 2026-12, compressed by WSVault and by general-purpose
compressors on the same bytes. Measured on one Windows x64 machine (16 cores) with one thread per
process (`-j 1`). Times are wall-clock seconds and include reading and writing the files.
Every archive was restored and compared byte for byte.

| Stream | Content |
|---|---|
| Upbit best quotes | spot, all KRW markets, best bid / ask rows |
| Bithumb order book | spot, order-book snapshots |
| MEXC trades | spot, protobuf trade frames (base64 in the envelope) |
| OKX mixed derivatives | one connection: trades, books, tickers, funding, open interest of swaps and spot |
| Binance tickers | `!miniTicker@arr` arrays, spot and USDⓈ-M |

## Size

MB, and the share of the JSONL.

| Stream | JSONL | gzip -9 | zstd -19 | xz -9e | WSVault L3 | L4 | L5 |
|---|---|---|---|---|---|---|---|
| Upbit best quotes | 235.9 MB | 43.11 (18.3%) | 16.20 (6.9%) | 15.09 (6.4%) | 12.18 (5.2%) | 10.76 (4.6%) | 10.64 (4.5%) |
| Bithumb order book | 233.1 MB | 21.26 (9.1%) | 7.64 (3.3%) | 7.04 (3.0%) | 3.33 (1.4%) | 2.80 (1.2%) | 2.74 (1.2%) |
| MEXC trades | 162.9 MB | 25.60 (15.7%) | 16.13 (9.9%) | 14.34 (8.8%) | 6.52 (4.0%) | 4.71 (2.9%) | 4.66 (2.9%) |
| OKX mixed derivatives | 59.8 MB | 4.26 (7.1%) | 3.09 (5.2%) | 2.83 (4.7%) | 5.16 (8.6%) | 2.84 (4.7%) | 2.84 (4.7%) |
| Binance tickers | 4.4 MB | 0.85 (19.3%) | 0.46 (10.5%) | 0.43 (9.8%) | 0.71 (16.1%) | 0.45 (10.2%) | 0.45 (10.2%) |

- Streams with a dedicated column coder (Upbit, Bithumb, MEXC) are 29–67% smaller at level 4
  than with xz -9e.
- Streams that are mostly rows kept as they are (OKX mixed channels, Binance ticker arrays: the
  encoder found raw rows smaller than its columns) end up about equal to xz -9e at levels 4–5,
  and level 3 (zstd 3) is then larger than zstd -19.
- Level 2 is within 1.5% of plain zstd -3 on the JSONL; level 1 stores the rows uncompressed.

## Compression time

Seconds.

| Stream | gzip -9 | zstd -3 | zstd -19 | xz -9e | L1 | L2 | L3 | L4 | L5 |
|---|---|---|---|---|---|---|---|---|---|
| Upbit best quotes | 8.3 | 0.3 | 139.3 | 257.4 | 3.9 | 3.8 | 8.2 | 13.6 | 59.6 |
| Bithumb order book | 10.6 | 0.2 | 69.3 | 155.7 | 5.9 | 6.1 | 8.2 | 11.2 | 34.2 |
| MEXC trades | 2.7 | 0.3 | 67.8 | 94.6 | 1.3 | 1.5 | 7.8 | 18.8 | 99.7 |
| OKX mixed derivatives | 2.2 | 0.1 | 28.5 | 56.8 | 0.8 | 0.8 | 1.4 | 31.5 | 30.6 |
| Binance tickers | 0.9 | 0.0 | 1.6 | 1.8 | 0.2 | 0.1 | 0.3 | 11.2 | 12.5 |

The general-purpose compressors ran in process on data already in memory; WSVault times include
reading the JSONL and writing the archive. Level 4 tries LZMA2 and brotli on small files, which is
why the 4 MB Binance file takes 11 s. `pack -j N` encodes blocks in parallel for large files.

## Restore, read and inspect

Seconds.

| Stream | `unpack` L2 | L3 | L4 | L5 | `read` L4 (all records) | `inspect` | `unpack` L4 throughput |
|---|---|---|---|---|---|---|---|
| Upbit best quotes | 1.00 | 1.17 | 1.50 | 1.47 | 5.68 | 0.02 | 158 MB/s |
| Bithumb order book | 1.04 | 2.41 | 2.46 | 2.42 | 7.02 | 0.02 | 95 MB/s |
| MEXC trades | 0.73 | 1.65 | 1.84 | 1.86 | 2.60 | 0.02 | 89 MB/s |
| OKX mixed derivatives | 0.31 | 0.32 | 0.42 | 0.44 | 1.32 | 0.01 | 144 MB/s |
| Binance tickers | 0.04 | 0.04 | 0.07 | 0.08 | 0.15 | 0.02 | 61 MB/s |

Throughput is JSONL bytes restored per second. `inspect` reads only the catalog at the end of
the file, so its time does not grow with the archive.

## Re-encoding or re-coding

Changing the level of an archive: a full re-encode (`pack ARCHIVE -l N`) against re-coding the
lanes only (`pack ARCHIVE -l N --fast`). MB and seconds; the last column is the size of `--fast`
against the full re-encode.

| Stream | Levels | Source | Re-encode | Time | `--fast` | Time | Size |
|---|---|---|---|---|---|---|---|
| Upbit best quotes | 3→4 | 12.18 | 10.76 | 21.3 | 10.76 | 5.1 | |
| Upbit best quotes | 3→5 | | 10.64 | 63.9 | 10.63 | 56.3 | |
| Bithumb order book | 3→4 | 3.33 | 2.80 | 16.7 | 2.80 | 4.2 | |
| Bithumb order book | 3→5 | | 2.74 | 39.4 | 2.76 | 26.7 | |
| MEXC trades | 3→4 | 6.52 | 4.71 | 21.0 | 4.71 | 6.2 | |
| MEXC trades | 3→5 | | 4.66 | 104.8 | 4.66 | 63.0 | |
| OKX mixed derivatives (1 block) | 3→4 | 5.16 | 2.84 | 42.6 | 2.84 | 32.8 | |
| OKX mixed derivatives (1 block) | 3→5 | | 2.84 | 35.9 | 2.84 | 38.0 | |
| Binance tickers (1 block) | 3→4 | 0.71 | 0.45 | 11.9 | 0.45 | 9.2 | |
| Binance tickers (1 block) | 3→5 | | 0.45 | 13.0 | 0.45 | 9.4 | |
| Upbit best quotes | 2→4 | 25.78 | 10.76 | 16.5 | 17.63 | 71.2 | +63.8% |
| Bithumb order book | 2→4 | 16.57 | 2.80 | 12.5 | 7.86 | 44.5 | +180.4% |
| MEXC trades | 2→4 | 23.35 | 4.71 | 27.6 | 16.08 | 50.4 | +241.4% |

From level 3, `--fast` gives the same size in a quarter of the time to level 4; to level 5 it
ranges from 6% slower (OKX, one block) to 1.7× quicker. From levels 1–2 the rows are not in
columns, so `--fast` keeps that layout and is much larger: use a full re-encode there (`pack`
warns).
