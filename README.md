# WSVault

Lossless archives of WebSocket market data (JSONL), with a catalog you can scan without decoding.

- **`pack`** turns a collector's hourly JSONL files into `.wsvault` archives at a few percent of
  their size; **`unpack`** gives them back byte for byte, checked by SHA-256.
- **`read`** streams normalized records (trades, best quotes, tickers, order books, derivatives,
  candles) for 24 exchanges, with the exchange's own decimal digits.
- **`inspect`** tells what a folder of archives holds from the last few kilobytes of each file.

**Documentation:** the `docs/` folder of this repository, published with GitHub Pages.

- [Install](docs/getting-started/install.md) · [Quick start](docs/getting-started/quickstart.md)
- [Compression levels](docs/guide/compression-levels.md) · [Collector spec](docs/guide/collector-spec.md) · [Merging and migration](docs/guide/merging-and-migration.md)
- [Container format](docs/spec/container.md) · [Canonical schema](docs/spec/canonical.md) · [Exchanges](docs/exchanges/index.md)
- [Command line](docs/reference/cli.md) · [Python](docs/reference/python.md) · [Node.js](docs/reference/nodejs.md) · [Benchmarks](docs/reference/benchmarks.md)

Binaries (Windows x64, Linux ARM64, a WASI restorer) are distributed with each release, with
`SHA256SUMS`. This repository holds the documentation only.

Build the site locally:

```sh
pip install -r requirements.txt
mkdocs serve
```
