# WSVault

**Lossless archives of WebSocket market data (JSONL), with a catalog you can scan without decoding.**

A market-data collector writes one JSON row per WebSocket message, with its receive time, into
hourly files. WSVault keeps those files for years at a few percent of their size and gives them
back byte for byte:

- **`pack`** turns files into `.wsvault` archives: column blocks per exchange and stream, about
  1–5% of the JSONL at the default level for busy streams (see the table below).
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

| Stream (one hour, 2026-12) | JSONL | Level 3 (collector) | Level 4 (default) | Level 5 |
|---|---|---|---|---|
| Upbit best quotes | 235.9 MB | 12.18 MB (5.2%) | 10.76 MB (4.6%) | 10.63 MB (4.5%) |
| Bithumb order book | 233.1 MB | 3.33 MB (1.4%) | 2.80 MB (1.2%) | 2.74 MB (1.2%) |
| MEXC trades | 162.9 MB | 6.52 MB (4.0%) | 4.71 MB (2.9%) | 4.66 MB (2.9%) |
| OKX mixed derivatives | 59.8 MB | 5.16 MB (8.6%) | 2.84 MB (4.7%) | 2.84 MB (4.7%) |
| Binance tickers | 4.4 MB | 0.71 MB (16.1%) | 0.45 MB (10.2%) | 0.45 MB (10.2%) |

More in [Benchmarks](reference/benchmarks.md).

## Where to start

- [Install](getting-started/install.md) the CLI, the Python or Node.js package, or the WASI restorer.
- [Quick start](getting-started/quickstart.md): pack at the edge, re-pack for storage, read.
- [Finding and reading data](guide/reading.md): registering folders, reading in one line, downloading.
- [Collector spec](guide/collector-spec.md): file names and row envelope a collector should write.
- [Hub operations](integration/hub.md): running collectors, and the screens.
