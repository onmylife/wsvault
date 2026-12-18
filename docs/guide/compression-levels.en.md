# Compression levels

`pack -l N` picks one of five levels. Every level is lossless; they trade CPU for size.

| `-l` | Name | Layout | Codec | Use |
|---|---|---|---|---|
| 1 | raw | rows as they are | none | inspection, debugging |
| 2 | fast | rows as they are | zstd 3 | throughput first |
| 3 | edge | exchange columns | zstd 3 | the collector machine (low CPU) |
| 4 | archive (default) | exchange columns | LZMA2 or brotli, chosen per file | long-term storage |
| 5 | cold | exchange columns | LZMA2 or brotli, chosen per lane | smallest; slowest to write |

**Exchange columns** means the rows of each exchange and stream are split into typed lanes
(symbols, prices, quantities, times, the JSON skeleton) with stream-specific transforms such as
order-book differences, before the codec runs. Restoring rebuilds every byte of every row.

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

`--fast` keeps the column layout and re-compresses each lane with the new codec. From a level-3
archive it gives the same size as a full re-encode in a fraction of the time. From a level 1–2
archive (rows as they are) it keeps that layout and is much larger; `pack` reports a `warning`
then. Measured on one hour each (one thread per file):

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

## Threads

`pack -j N` encodes N blocks at once and `unpack` / `read` / `verify -j N` decode ahead. The
output is byte-identical for any N.

## Catalog

Every archive written by `pack` carries a catalog (`--catalog full`, the default): symbols and
record kinds from the exchange parser, receive and event time ranges, and minute coverage.
`--catalog basic` keeps only rows and receive times, for exchanges whose rows should not be parsed
at write time.
