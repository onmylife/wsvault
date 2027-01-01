# WSVault

**Lossless archives of WebSocket market data (JSONL), with a catalog you can scan without decoding.**

A market-data collector writes one JSON row per WebSocket message, with its receive time, into
hourly files. WSVault keeps those files for years at a few percent of their size and gives them
back byte for byte:

- **`pack`** turns files into `.wsvault` archives: column blocks per exchange and stream; how much smaller
  they get is in the table below.
- **`unpack`** restores the original bytes. Every block, member and file is checked by SHA-256.
- **`read`** streams [Canonical Schema](spec/canonical.md) records — trades, best quotes,
  tickers, order books, derivatives and candles — for [59 exchanges](exchanges/index.md), with
  the exchange's own decimal digits.
- **`inspect`** tells what a folder of archives holds (exchanges, symbols, record kinds, time
  range, minute coverage) from the last few kilobytes of each file.
- **`get`** reads by exchange, kind, symbol and day, without choosing files, and can download history
  that is missing.

## Lossless by construction

An archive keeps key order, number spelling and whitespace. Nothing goes through floating point.
SHA-256 is checked per block, per member and per file, and the catalog is tied to its footer by a
digest. A pure-Rust WASI restorer, built separately from the CLI, restores the same bytes, so an
archive can be checked by an independent implementation.

## How small

<!-- bench-auto: written by scripts/bench/auto.py -->
Medians over what has been measured so far of the 94 [benchmark samples](reference/samples.md). Where rows count different numbers of samples, compare them with that in mind. Speed is MB of original rows a processor second. A scheduled job keeps this table current; the values of each exchange are in [Benchmarks](reference/benchmarks.md#auto).

| Format | Samples measured | Size against the original | Write speed | Speed of reading all | Write memory (MB) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 1 | 34.5% | – | – | – | – |
| Parquet zstd | 1 | 11.0% | – | – | – | – |
| zstd -19 | 1 | 5.3% | – | – | – | – |
| WSVault level 1 | 3 | 100.0% | 76 | 150 | 266 | 137 |
| WSVault level 2 | 3 | 13.6% | 29 | 110 | 191 | 251 |
| WSVault level 3 | 3 | 5.1% | 6.5 | 82 | 538 | 302 |
| WSVault level 4 | 3 | 3.7% | 1.7 | 77 | 530 | 406 |
| WSVault level 5 | 1 | 1.7% | 2.1 | 89 | 625 | 574 |
<!-- /bench-auto -->

More in [Benchmarks](reference/benchmarks.md).

## Where to start

- [Install](getting-started/install.md) the CLI, the Python or Node.js package, or the WASI restorer.
- [Quick start](getting-started/quickstart.md): pack at the edge, re-pack for storage, read.
- [Finding and reading data](guide/reading.md): registering folders, reading in one line, downloading.
- [Collector spec](guide/collector-spec.md): file names and row envelope a collector should write.
- [Hub operations](integration/hub.md): running collectors, and the screens.
