# Compression levels

`pack -l N` picks one of five levels. Every level is lossless; they trade CPU for size.

| `-l` | Name | Layout | Codec | Use |
|---|---|---|---|---|
| 1 | raw | as received | none (a `.jsonl.zst` input keeps its own zstd bytes) | taking files in fast; inspection |
| 2 | fast | rows as they are | zstd 3 | throughput first |
| 3 | edge | exchange columns | zstd 3 | the collector machine (low CPU) |
| 4 | archive (default) | exchange columns | LZMA2 or brotli, chosen per file | long-term storage |
| 5 | cold | exchange columns, or the rows' text by context mixing | LZMA2 or brotli per lane, and also an integer context-mixing coder (codec 9); the smaller is kept | smallest; very slow to write and to read (0.1 to 0.5 MB a second) |

**Exchange columns** means the rows of each exchange and stream are split into typed lanes
(symbols, prices, quantities, times, the JSON skeleton) with stream-specific transforms such as
order-book differences, before the codec runs. Restoring rebuilds every byte of every row.

## Level 1: as received

Level 1 writes nothing of its own. Plain rows are stored uncompressed. A `.jsonl.zst` file is
stored as the file it is: its bytes go into the archive unchanged, and one pass over them records
the row count, the SHA-256 of the file and of its rows, and the time range of every block. The
archive is the size of the file plus a few kilobytes, and taking it in costs one zstd decode.

```sh
wsvault pack DIR -o OUT --group-by month --append -l 1   # take files in now
wsvault upgrade OUT                                     # compress them later (level 4)
wsvault unpack BUNDLE.wsvault --as-is -o DIR            # the .zst files again, byte for byte
```

Reads, `verify` and `unpack` work on such an archive as on any other. A read of one time range
decodes a stored file from its beginning up to the rows asked for, so it is slower than on a
level 3 to 5 archive. Programs older than 0.8.0 and the WASI restorer read the other members of the
archive and refuse these (`unsupported WSA3 codec_id: 8`). `-l 1 --codec raw` stores the rows of a `.zst` input
uncompressed, as level 1 did before.

Eight `.jsonl.zst` files (151 MB) took 6–11 s at level 1 and 122 s at level 4; the archives were 151.3 MB and 49.6 MB
(2026-12-27). That is why files that must be moved quickly go in at level 1 and are upgraded later.

## The two-step pipeline

Write at level 3 where the data arrives, and re-pack at level 4 or 5 where it is stored:

```sh
# collector, each closed hour
wsvault pack HOUR.jsonl.zst -l 3
# storage, later
wsvault pack incoming/ -o archive/ --group-by day --append -l 4
```

Level 3 costs little CPU and already removes most of the size; level 4 takes another 12–45% off (see the table below and [Benchmarks](../reference/benchmarks.md)).

## Changing the level of an archive

```sh
wsvault pack old.wsvault -o new.wsvault -l 5          # full re-encode from the rows
wsvault pack old.wsvault -o new.wsvault -l 4 --fast   # re-code the lanes only
wsvault pack old.wsvault --in-place -l 4              # replace after a round-trip check
wsvault pack old.wsvault -o new.wsvault               # no -l: keep the blocks, rewrite labels and catalog
```

For a whole folder use [`wsvault upgrade`](merging-and-migration.md#upgrade); it packs again only the blocks that need it.

`--fast` keeps the column layout and re-compresses each lane with the new codec. From a level-3
archive it gives the same size as a full re-encode in a fraction of the time. From a level 1–2
archive (rows as they are) it keeps that layout and is much larger; `pack` reports a `warning`
then. Measured on one hour each (one thread per file, a build before 0.8.0; level 4 is faster now):

| Stream | Level | Re-encode | Time | `--fast` | Time | Size |
|---|---|---|---|---|---|---|
| Upbit best quotes | 3→4 | 10.76 MB | 21.3 s | 10.76 MB | 5.1 s | -0.0% |
| Bithumb order book | 3→4 | 2.80 MB | 16.7 s | 2.80 MB | 4.2 s | -0.0% |
| MEXC trades | 3→4 | 4.71 MB | 21.0 s | 4.71 MB | 6.2 s | +0.0% |
| Upbit best quotes | 3→5 | 10.64 MB | 63.9 s | 10.63 MB | 56.3 s | -0.1% |
| MEXC trades | 3→5 | 4.66 MB | 104.8 s | 4.66 MB | 63.0 s | -0.0% |
| Upbit best quotes | 2→4 | 10.76 MB | 16.5 s | 17.63 MB | 71.2 s | +63.8% |
| Bithumb order book | 2→4 | 2.80 MB | 12.5 s | 7.86 MB | 44.5 s | +180.4% |

The full table is in [Benchmarks](../reference/benchmarks.md#re-encoding-or-re-coding).

## How levels 4 and 5 choose

Levels 4 and 5 try several layouts for each block and keep the smallest. 0.8.0 adds one that splits rows into fields
without looking at the exchange's name. It finds by itself which values follow from others: an amount that is price ×
quantity, a running total, an id that goes up by one. Size against the original rows, 50 MB samples (2026-12-28):

| Exchange | Before | After |
|---|---|---|
| Bitrue | 20.5% | 3.1% |
| WhiteBIT | 11.2% | 4.8% |
| LBank | 9.9% | 3.8% |
| WEEX | 5.3% | 3.0% |
| Crypto.com spot | 3.5% | 1.8% |
| Kraken futures | 3.7% | 2.3% |

Of 69 markets measured 45 became smaller and none larger. `pack` turns every transformed block back and compares it
with the original before writing; a layout that differs is not used.

**Programs older than 0.8.0 cannot read these blocks.** Update the readers first, then the writers.

### Files that mix several kinds of rows

Where one file holds trades, book rows and tickers together, levels 4 and 5 try the layouts for each kind of row apart
and keep the smallest for each kind. Level 3 leaves these trials out to save time; `pack -l 3 --kinds` asks for them at
level 3 too, for about a third more time. Over the 94 public samples level 3 came out 2.6% smaller (4.4% with
`--kinds`) and level 4 1.5% smaller; no sample grew by more than 16 bytes.

## Threads {#threads}

`pack -j N` encodes N blocks at once and `unpack` / `read` / `verify -j N` decode ahead. The
output is byte-identical for any N. The default is 1, and `auto` for `upgrade`.

### `-j auto`

`-j auto` looks at the machine every two seconds and changes how many blocks it does at once. It suits a PC that has
other work.

- A quarter of the cores (at least one) stays idle. It adds one while there is room and takes away what is missing.
- The most is the number of cores, never above 16; `auto:N` sets a lower limit.
- A disk 70% busy stops it from growing, and at 90% it goes down by one.
- **It falls to 1** when free memory is below a sixteenth of the total or 2 GiB, whichever is larger, and does not grow
  until twice that is free. One large block can take up to 12 times its size in memory.

If `auto` stays at 1, look at free memory first. `threads_auto` in the report shows what was used.

**Run heavy jobs one at a time.** Several jobs that each look for idle cores slow each other down. The same
recompression once took 7 times as long while another program used most of the CPU (2026-12-29). For long jobs a fixed
`-j N` is better than `auto`.

Level 4 became several times faster in 0.8.0: 700 MB of Binance futures went from 691 s to 151 s, with the same bytes
(2026-12-28).

## Catalog

Every archive written by `pack` carries a catalog (`--catalog full`, the default): symbols and
record kinds from the exchange parser, receive and event time ranges, and minute coverage.
`--catalog basic` keeps only rows and receive times, for exchanges whose rows should not be parsed
at write time.
