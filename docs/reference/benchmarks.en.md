# Benchmarks

Every table of sizes and speeds on this page and on the exchange pages is measured on the [benchmark samples](samples.md) and rewritten
by a scheduled job. The guide holds no measurement written by hand. A cell that was not measured yet shows `–` and is filled as the job
goes on.

## What to choose {#parquet}

The same rows are stored as Parquet and as WSVault levels 1 to 5. Both Parquet and WSVault keep the received lines so that the same bytes
come back, and that is checked.

| When | Choose | Why |
|---|---|---|
| Keeping data for years | Level 4 (the default) | The best balance of size and time |
| Compressing while collecting | Level 3 | Far less CPU than level 4, and most of the size is already gone |
| Bundling now, compressing later | Levels 1, 2 | Level 1 does not compress; level 2 is the rows as they are under zstd |
| Hardly ever read, size is everything | Level 5 | The smallest, and very slow to write and to read. Reading one symbol still decodes whole blocks |
| Reading the same data many times with analysis tools | Parquet | Parquet writes and reads far faster, and many tools open it directly |

Keeping the original as WSVault and making Parquet with `read` for the periods in use gives both. How small and how fast each one really is
stands in the tables below.

## Current measurements {#auto}

<!-- bench-auto: written by scripts/bench/auto.py -->
### At a glance {#medians}

Medians over 3 of the 94 benchmark samples. Where rows count different numbers of samples, compare them with that in mind. Packing used 2 threads and reading one; speed is MB of original rows a processor second. Parquet and zstd are measured for size only.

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

### By exchange {#by-exchange}

The size of one whole sample against the original. `–` is a cell not measured yet, which the scheduled job fills. The name of an exchange leads to its table with speeds and the version measured with.

| Data | Original MB | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [Aevo](../exchanges/aevo.md#measured) · options · 2027-01-01 | 44.9 | – | – | – | – | – | – | – | – |
| [Aevo](../exchanges/aevo.md#measured) · perpetual · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [ApeX Omni](../exchanges/apex.md#measured) · perpetual · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Aster](../exchanges/aster.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Backpack](../exchanges/backpack.md#measured) · spot · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [Backpack](../exchanges/backpack.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Binance](../exchanges/binance.md#measured) · spot · 2026-12-29 | 100.0 | – | – | 100% | 14% | 5.1% | 3.7% | – | – |
| [Binance](../exchanges/binance.md#measured) · perpetual · 2026-12-29 | 99.9 | – | – | – | – | – | – | – | – |
| [Binance.US](../exchanges/binanceus.md#measured) · spot · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [BingX](../exchanges/bingx.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [bitbank](../exchanges/bitbank.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitfinex](../exchanges/bitfinex.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitfinex](../exchanges/bitfinex.md#measured) · spot · named · 2026-12-30 | 45.3 | – | – | – | – | – | – | – | – |
| [Bitfinex](../exchanges/bitfinex.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitfinex](../exchanges/bitfinex.md#measured) · perpetual · named · 2026-12-30 | 11.8 | – | – | – | – | – | – | – | – |
| [bitFlyer](../exchanges/bitflyer.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitget](../exchanges/bitget.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitget](../exchanges/bitget.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bithumb](../exchanges/bithumb.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitkub](../exchanges/bitkub.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [BitMart](../exchanges/bitmart.md#measured) · spot · 2026-12-27 | 13.5 | – | – | – | – | – | – | – | – |
| [BitoPro](../exchanges/bitopro.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitrue](../exchanges/bitrue.md#measured) · spot · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitso](../exchanges/bitso.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitstamp](../exchanges/bitstamp.md#measured) · spot · 2026-12-22 | 100.0 | – | – | – | – | – | – | – | – |
| [BitTrade](../exchanges/bittrade.md#measured) · spot · 2026-12-31 | 52.2 | – | – | – | – | – | – | – | – |
| [Bitunix](../exchanges/bitunix.md#measured) · perpetual · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitvavo](../exchanges/bitvavo.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [BloFin](../exchanges/blofin.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [BTC Markets](../exchanges/btcmarkets.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [BtcTurk](../exchanges/btcturk.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [BTSE](../exchanges/btse.md#measured) · spot · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [BTSE](../exchanges/btse.md#measured) · perpetual · 2027-01-01 | 59.2 | – | – | – | – | – | – | – | – |
| [Bullish](../exchanges/bullish.md#measured) · spot · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Bullish](../exchanges/bullish.md#measured) · perpetual · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Bybit](../exchanges/bybit.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bybit](../exchanges/bybit.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Coinbase](../exchanges/coinbase.md#measured) · spot · exchange · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Coincheck](../exchanges/coincheck.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [CoinDCX](../exchanges/coindcx.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Coinone](../exchanges/coinone.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Coins.ph](../exchanges/coinsph.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Coinstore](../exchanges/coinstore.md#measured) · spot · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Crypto.com](../exchanges/cryptocom.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Crypto.com](../exchanges/cryptocom.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Deribit](../exchanges/deribit.md#measured) · perpetual · 2026-12-23 | 100.0 | – | – | – | – | – | – | – | – |
| [DigiFinex](../exchanges/digifinex.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [dYdX v4](../exchanges/dydx.md#measured) · perpetual · 2026-12-30 | 62.0 | – | – | – | – | – | – | – | – |
| [edgeX](../exchanges/edgex.md#measured) · perpetual · 2026-12-31 | 99.9 | – | – | – | – | – | – | – | – |
| [Extended](../exchanges/extended.md#measured) · perpetual · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Foxbit](../exchanges/foxbit.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Gate](../exchanges/gate.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Gate](../exchanges/gate.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Gemini](../exchanges/gemini.md#measured) · spot · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [GMO Coin](../exchanges/gmocoin.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [GRVT](../exchanges/grvt.md#measured) · perpetual · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [HashKey Global](../exchanges/hashkey.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Hotcoin](../exchanges/hotcoin.md#measured) · spot · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [HTX](../exchanges/htx.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [HTX](../exchanges/htx.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Hyperliquid](../exchanges/hyperliquid.md#measured) · spot · 2026-12-23 | 100.0 | – | – | – | – | – | – | – | – |
| [Hyperliquid](../exchanges/hyperliquid.md#measured) · perpetual · 2026-12-28 | 66.9 | – | – | – | – | – | – | – | – |
| [Independent Reserve](../exchanges/indepres.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Indodax](../exchanges/indodax.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Korbit](../exchanges/korbit.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Kraken](../exchanges/kraken.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Kraken](../exchanges/kraken.md#measured) · perpetual · unified · 2026-12-30 | 68.3 | – | – | – | – | – | – | – | – |
| [Kraken](../exchanges/kraken.md#measured) · perpetual · v1 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [KuCoin](../exchanges/kucoin.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [KuCoin](../exchanges/kucoin.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [LBank](../exchanges/lbank.md#measured) · spot · v3 · 2026-12-30 | 65.6 | – | – | 100% | 24% | 11% | 8.9% | – | – |
| [Lighter](../exchanges/lighter.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [MAX](../exchanges/max.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [MEXC](../exchanges/mexc.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [MEXC](../exchanges/mexc.md#measured) · perpetual · 2026-12-29 | 67.0 | – | – | – | – | – | – | – | – |
| [NDAX](../exchanges/ndax.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [OKX](../exchanges/okx.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [OKX](../exchanges/okx.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [One Trading](../exchanges/onetrading.md#measured) · spot · 2026-12-31 | 4.45 | – | – | – | – | – | – | – | – |
| [One Trading](../exchanges/onetrading.md#measured) · futures · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Orderly](../exchanges/orderly.md#measured) · perpetual · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Pacifica](../exchanges/pacifica.md#measured) · perpetual · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Phemex](../exchanges/phemex.md#measured) · spot · 2026-12-27 | 100.0 | – | – | – | – | – | – | – | – |
| [Phemex](../exchanges/phemex.md#measured) · perpetual · 2026-12-27 | 100.0 | – | – | – | – | – | – | – | – |
| [Pionex](../exchanges/pionex.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Poloniex](../exchanges/poloniex.md#measured) · spot · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [Polymarket](../exchanges/polymarket.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Tokocrypto](../exchanges/tokocrypto.md#measured) · spot · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Toobit](../exchanges/toobit.md#measured) · spot · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [Upbit](../exchanges/upbit.md#measured) · spot · 2026-12-29 | 100.0 | 34% | 11% | 100% | 10% | 2.0% | 1.7% | 1.7% | 20× |
| [WazirX](../exchanges/wazirx.md#measured) · spot · 2026-12-31 | 98.1 | – | – | – | – | – | – | – | – |
| [WEEX](../exchanges/weex.md#measured) · perpetual · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [WhiteBIT](../exchanges/whitebit.md#measured) · spot · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [WhiteBIT](../exchanges/whitebit.md#measured) · perpetual · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## How they are kept current {#how}

Nobody measures everything again when the program or the samples change. A scheduled job measures once an hour, for a set time.

- **What is measured:** one whole [benchmark sample](samples.md) is packed at levels 1 to 5 and read again, and the SHA-256 is compared
  with the original. A pack that differs is recorded as failed and never reaches a table. Every sample is measured at every level.
- **Order:** what was never measured first, then the oldest measurement first. Levels 1 to 4 of everything come before any level 5. Level 5
  packs very slowly, so it is filled in over days, one or two samples a run. A level 1 to 4 that becomes due meanwhile goes first.
- **When it is measured again:** a sample that is new or was cut again (another SHA-256 in `samples.json`) is measured at every level.
  When the program changes, only the levels it would now pack differently are measured again. That is read first from the encoder record
  in the archive (`recipe_status` of `inspect`); where that does not tell, the first 8 MiB of the sample are packed to see whether the size
  changed. If it did not, the earlier measurement stands.
- **Parquet and zstd:** the size of the same rows as Parquet (snappy, zstd 3) and as zstd -19. These depend on the sample only, so they are
  measured once for each cut of a sample. Parquet is written by pyarrow with the time of receipt as an integer and the rest of the envelope
  and the message as text columns; only the codec is set, everything else is the default. Both Parquet files are checked to give the
  original lines back. Their time and memory are not measured.
- **"Measured with (build date)":** the version of the program that measured the row, and the day that program was built. One version name
  can have several builds, which the date tells apart. While later builds pack the sample to the same result, the row stays. One table can
  therefore hold rows of different versions; every size is also true of the current program. Speed and memory are those of the day of
  measuring.
- **How:** packing uses two threads (`-j 2`), reading is `read --raw` with one. Speed is MB of original rows a processor second; memory is
  the peak. Reading and writing the files is included. The PC does other work at the same time, so speeds are approximate.
- **Pausing:** the "Benchmarks" screen of the [hub](../integration/hub.md) can pause the job. It ends the sample it is measuring and stays
  paused until it is told to go on. The same screen asks for chosen samples, or for everything, oldest first, to be measured again.
- **All values:** [`benchmarks.json`](https://github.com/onmylife/wsvault/blob/main/docs/reference/benchmarks.json) has, for each sample and level, the size, wall and processor time of packing and
  reading, memory, rows, the version and build date, and the time of measuring (UTC); and for each sample the Parquet and zstd sizes.
- For a quick check after a change of the program, `scripts/bench/auto.py guard` in the repository packs the first 8 MiB of twelve varied
  samples at levels 3 and 4 and reports which grew and which do not read back.

## Notes

- **Threads pay off from level 3.** Levels 1 and 2 hardly change with more threads, because the step that builds the file's index after
  the blocks runs on one thread.
- **More threads use more memory.** Lower `-j` on a machine with little memory.
- A block is at most 128 MB, so more threads than blocks do not make a file faster.
- The samples have one or two blocks, which is why reading "trades only" or "one symbol" takes about as long as reading everything. In a
  large archive the blocks that are not needed are skipped. See [Finding and reading data](../guide/reading.md).
- `inspect` reads only the catalog at the end of a file, so it does not get slower as an archive grows.
- When changing the level of an archive, `pack --fast` gives the size of a full re-encode only from level 3. From levels 1 and 2 use the
  full re-encode. [Compression levels](../guide/compression-levels.md) explains why.
- Live data differs with the market. Samples of another day give slightly different ratios.

## What this page no longer has

Earlier there were tables measured once by hand. Such tables go stale unless someone measures again, so they were all removed and only the
tables that are measured automatically remain. Removed: five one-hour files against gzip and xz, sizes by kind of data (order book, trades
and so on), CPU and memory by number of threads, Parquet's write and read time and memory, and the time of `--fast` recompression. The old
values remain in the history of the repository.
