# Benchmarks

Five one-hour collector files from 2026-12, compressed by WSVault and by general-purpose
compressors on the same bytes. Measured on one Windows x64 machine (16 cores) with one thread per
process (`-j 1`). Times are wall-clock seconds and include reading and writing the files.
Every archive was restored and compared byte for byte.

!!! note "Measured with a build before 0.8.0"
    Level 4 of 0.8.0 is faster than this, and smaller for some exchanges. These streams were not measured again. Values measured
    with 0.8.0 are [below](#080).

| Stream | Content |
|---|---|
| Upbit best quotes | spot, all KRW markets, best bid / ask rows |
| Bithumb order book | spot, order-book snapshots |
| MEXC trades | spot, protobuf trade frames (base64 in the envelope) |
| OKX mixed derivatives | one connection: trades, books, tickers, funding, open interest of swaps and spot |
| Binance tickers | `!miniTicker@arr` arrays, spot and USDⓈ-M |

## Against Parquet (levels 1 to 5) {#parquet}

Live messages of many exchanges stored as Parquet and as WSVault levels 1 to 5. Both kinds of Parquet and every WSVault
level keep the received lines so that they restore to the same bytes, and that was checked.

### Which to choose

| When | Choose | Why |
|---|---|---|
| Keeping data for long | level 4 (default) | smaller than zstd Parquet in every market and every kind of data |
| Compressing while collecting | level 3 | far less processor time than level 4, and in most markets much smaller than Parquet |
| Bundling now, compressing later | level 1 or 2 | level 1 does not compress; level 2 is about the size of zstd Parquet |
| Hardly ever read, and size is everything | level 5 | from the next version level 5 also codes the rows a second way and keeps the smaller result. On 20 samples it was 21.8% smaller on average than the earlier level 5 (0 to 49.5%). The price: about 9 times as long to write, and reading at 0.1 to 0.5 MB a second, so minutes to a quarter of an hour for 100 MB; reading one symbol still decodes a whole unit (at most 127 MiB). The level 5 figures in the tables below were measured with the earlier way |
| Reading the same data many times in analysis tools | Parquet | much faster to write and to read, and many tools open it directly |

Keeping the originals in WSVault and turning only the period in use into Parquet, from the output of `read`, gives the
strengths of both.

<!-- size-table: written by scripts/bench/venue_pages.py -->
### At a glance

Medians over 75 markets of 58 exchanges, all channels together, on one core. Speed is MB of original rows a second.

| Format | Size against the original | Write speed | Speed of reading all | Write memory (MB) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet default (snappy) | 25.8% | 510 | 1,400 | 128 | 320 |
| Parquet zstd | 12.2% | 370 | 1,040 | 126 | 304 |
| WSVault level 1 | 100.0% | 110 | 180 | 238 | 203 |
| WSVault level 2 | 11.3% | 55 | 160 | 170 | 222 |
| WSVault level 3 | 4.6% | 16 | 130 | 398 | 355 |
| WSVault level 4 | 3.4% | 4.2 | 120 | 382 | 282 |
| WSVault level 5 | 3.2% | 1.9 | 130 | 387 | 279 |

### By kind of data

Median size against the original. "Values only" keeps the fields such as price and quantity and drops the message, which cannot be restored from it.

| Data | Markets | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Parquet, values only (zstd) | Level 4 against default Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| all channels | 75 | 25.8% | 12.2% | 100.0% | 11.3% | 4.6% | 3.4% | 3.2% | – | 7.3× |
| order book | 72 | 26.0% | 11.8% | 100.0% | 11.3% | 4.3% | 3.5% | 3.5% | 7.0% | 6.9× |
| trades | 55 | 21.9% | 13.0% | 100.0% | 12.4% | 4.3% | 3.4% | 3.4% | 8.1% | 6.2× |
| ticker | 37 | 23.0% | 8.4% | 100.0% | 7.1% | 3.1% | 2.5% | 2.5% | 4.5% | 7.7× |
| best bid/ask | 9 | 18.3% | 10.4% | 100.0% | 10.5% | 3.1% | 2.7% | 2.7% | 6.4% | 6.6× |
| funding, open interest | 8 | 18.5% | 8.9% | 100.0% | 8.3% | 2.5% | 1.9% | 1.9% | 4.6% | 9.7× |
| candles | 10 | 17.3% | 10.2% | 100.1% | 9.4% | 3.5% | 2.9% | 2.9% | 6.9% | 6.7× |
| messages without records | 10 | 20.5% | 11.2% | 100.0% | 10.9% | 5.0% | 3.7% | 3.7% | – | 5.9× |

### Processor and memory by thread count

Binance perpetual, 1,122 MB of original rows. "Cores used" is processor time divided by elapsed time.

| Level | `-j` | Write (s) | Cores used | Write memory (MB) | Read `--raw` (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 9.3 | 0.6 | 315 | 6.5 | 168 |
| 1 | 2 | 12.1 | 0.7 | 433 | 3.2 | 280 |
| 1 | 4 | 11.3 | 0.8 | 668 | 3.0 | 489 |
| 1 | 8 | 8.7 | 0.9 | 994 | 3.0 | 1,097 |
| 2 | 1 | 34.0 | 1.0 | 174 | 8.0 | 251 |
| 2 | 2 | 26.9 | 1.1 | 223 | 2.7 | 399 |
| 2 | 4 | 25.4 | 1.2 | 348 | 3.2 | 675 |
| 2 | 8 | 28.2 | 1.3 | 623 | 2.8 | 1,165 |
| 3 | 1 | 137.4 | 1.0 | 367 | 15.8 | 273 |
| 3 | 2 | 91.6 | 1.7 | 643 | 11.9 | 457 |
| 3 | 4 | 66.4 | 2.7 | 1,164 | 6.8 | 815 |
| 3 | 8 | 50.3 | 4.3 | 2,300 | 4.0 | 1,522 |
| 4 | 1 | 563.2 | 1.0 | 1,081 | 11.4 | 650 |
| 4 | 2 | 331.3 | 1.8 | 2,129 | 4.5 | 1,165 |
| 4 | 4 | 212.7 | 3.2 | 3,819 | 4.5 | 2,270 |
| 4 | 8 | 146.8 | 5.4 | 7,560 | 4.4 | 3,914 |
| 5 | 1 | 1,611.4 | 1.0 | 1,102 | 10.3 | 651 |
| 5 | 2 | 1,048.3 | 1.8 | 2,062 | 4.9 | 1,231 |
| 5 | 4 | 666.4 | 3.4 | 4,102 | 3.7 | 2,220 |
| 5 | 8 | 440.6 | 5.6 | 7,646 | 4.8 | 3,802 |

Upbit spot, 1,122 MB of original rows. "Cores used" is processor time divided by elapsed time.

| Level | `-j` | Write (s) | Cores used | Write memory (MB) | Read `--raw` (s) | Read memory (MB) |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 13.4 | 0.6 | 601 | 4.5 | 645 |
| 1 | 2 | 7.2 | 0.9 | 1,039 | 2.2 | 1,152 |
| 1 | 4 | 9.5 | 0.8 | 1,658 | 1.7 | 1,842 |
| 1 | 8 | 9.6 | 1.1 | 3,114 | 1.8 | 2,455 |
| 2 | 1 | 30.2 | 1.0 | 416 | 5.9 | 734 |
| 2 | 2 | 27.8 | 1.1 | 578 | 3.2 | 851 |
| 2 | 4 | 22.3 | 1.2 | 1,078 | 1.9 | 1,423 |
| 2 | 8 | 27.1 | 1.3 | 2,119 | 2.0 | 2,584 |
| 3 | 1 | 63.2 | 1.0 | 742 | 15.5 | 829 |
| 3 | 2 | 47.5 | 1.5 | 1,306 | 6.3 | 1,403 |
| 3 | 4 | 37.1 | 2.0 | 2,147 | 4.1 | 2,345 |
| 3 | 8 | 28.8 | 2.6 | 3,841 | 3.2 | 3,080 |
| 4 | 1 | 148.5 | 1.0 | 720 | 14.1 | 835 |
| 4 | 2 | 98.3 | 1.7 | 1,290 | 7.5 | 1,321 |
| 4 | 4 | 65.1 | 2.7 | 2,453 | 4.3 | 2,046 |
| 4 | 8 | 47.2 | 3.9 | 4,731 | 3.0 | 3,263 |
| 5 | 1 | 408.1 | 1.0 | 754 | 13.8 | 833 |
| 5 | 2 | 231.9 | 1.8 | 1,251 | 6.1 | 1,346 |
| 5 | 4 | 148.3 | 3.1 | 2,447 | 4.5 | 2,208 |
| 5 | 8 | 101.7 | 5.1 | 4,772 | 3.0 | 2,902 |

### By exchange

All channels stored together, as a share of the original, and the speed of one core in MB of original rows a second. Each name leads to the table by kind of data.

| Exchange | Original MB | Parquet default (snappy) | Parquet zstd | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Level 4 against default Parquet | Level 4 write | Level 4 read |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [Aster](../exchanges/aster.md) perpetual | 100.0 | 28.9% | 10.0% | 100.0% | 9.7% | 2.9% | 2.1% | 2.1% | 14× | 4.1 | 180 |
| [Backpack](../exchanges/backpack.md) spot | 100.0 | 28.1% | 16.1% | 100.0% | 15.8% | 5.5% | 4.7% | 4.5% | 6.0× | 6.2 | 150 |
| [Backpack](../exchanges/backpack.md) perpetual | 100.0 | 27.2% | 15.4% | 100.0% | 15.2% | 5.6% | 4.8% | 4.7% | 5.7× | 4.0 | 93 |
| [Binance](../exchanges/binance.md) spot | 100.0 | 30.6% | 14.3% | 100.0% | 13.6% | 5.2% | 3.9% | 3.9% | 7.9× | 2.8 | 140 |
| [Binance](../exchanges/binance.md) perpetual | 99.9 | 26.4% | 13.5% | 100.0% | 11.7% | 3.2% | 2.7% | 2.7% | 9.8× | 4.9 | 110 |
| [BingX](../exchanges/bingx.md) perpetual | 100.0 | 26.2% | 13.3% | 100.0% | 12.3% | 3.4% | 2.9% | 2.9% | 8.9× | 2.4 | 100 |
| [bitbank](../exchanges/bitbank.md) spot | 100.0 | 24.4% | 11.9% | 100.0% | 11.6% | 4.9% | 4.2% | 4.2% | 5.8× | 2.3 | 120 |
| [Bitfinex](../exchanges/bitfinex.md) spot | 45.3 | 16.9% | 9.1% | 100.0% | 9.6% | 4.8% | 3.4% | 3.2% | 5.0× | 8.8 | 140 |
| [Bitfinex](../exchanges/bitfinex.md) perpetual | 11.8 | 15.8% | 9.6% | 100.0% | 9.8% | 4.9% | 3.7% | 3.7% | 4.3× | 1.3 | 84 |
| [bitFlyer](../exchanges/bitflyer.md) spot | 100.0 | 23.7% | 6.5% | 100.0% | 6.3% | 3.1% | 2.6% | 2.5% | 9.2× | 6.5 | 100 |
| [Bitget](../exchanges/bitget.md) spot | 100.0 | 18.1% | 8.2% | 100.0% | 8.5% | 3.5% | 2.6% | 2.6% | 7.0× | 7.2 | 130 |
| [Bitget](../exchanges/bitget.md) perpetual | 100.0 | 17.7% | 8.3% | 100.0% | 8.5% | 3.1% | 2.5% | 2.5% | 7.1× | 5.4 | 140 |
| [Bithumb](../exchanges/bithumb.md) spot | 100.0 | 27.0% | 9.8% | 100.0% | 9.5% | 2.3% | 2.0% | 1.9% | 14× | 5.9 | 74 |
| [Bitkub](../exchanges/bitkub.md) spot | 100.0 | 18.5% | 5.2% | 100.0% | 4.8% | 2.4% | 1.6% | 1.6% | 12× | 1.6 | 150 |
| [BitMart](../exchanges/bitmart.md) spot | 13.5 | 23.8% | 12.9% | 100.0% | 13.1% | 4.9% | 4.0% | 3.7% | 5.9× | 6.0 | 120 |
| [BitoPro](../exchanges/bitopro.md) spot | 100.0 | 16.5% | 5.2% | 100.0% | 4.9% | 2.1% | 1.5% | 1.4% | 11× | 5.8 | 140 |
| [Bitrue](../exchanges/bitrue.md) spot | 100.0 | 56.9% | 32.0% | 100.0% | 31.4% | 3.5% | 3.1% | 3.0% | 19× | 8.1 | 93 |
| [Bitso](../exchanges/bitso.md) spot | 100.0 | 23.1% | 13.3% | 100.0% | 13.7% | 5.1% | 4.4% | 4.3% | 5.3× | 9.5 | 150 |
| [Bitstamp](../exchanges/bitstamp.md) spot | 100.0 | 31.8% | 18.4% | 100.0% | 18.6% | 7.7% | 6.7% | 6.7% | 4.7× | 7.5 | 100 |
| [Bitunix](../exchanges/bitunix.md) perpetual | 100.0 | 37.4% | 15.3% | 100.0% | 14.9% | 4.9% | 4.1% | 4.0% | 9.0× | 7.5 | 130 |
| [Bitvavo](../exchanges/bitvavo.md) spot | 100.0 | 33.2% | 19.3% | 100.0% | 19.1% | 9.9% | 8.3% | 8.2% | 4.0× | 5.2 | 97 |
| [BloFin](../exchanges/blofin.md) perpetual | 100.0 | 16.8% | 9.2% | 100.0% | 8.3% | 2.8% | 2.4% | 2.4% | 7.1× | 2.2 | 140 |
| [BTC Markets](../exchanges/btcmarkets.md) spot | 100.0 | 17.8% | 10.1% | 100.0% | 10.5% | 5.3% | 3.6% | 3.6% | 4.9× | 0.9 | 120 |
| [BtcTurk](../exchanges/btcturk.md) spot | 100.0 | 14.6% | 2.5% | 100.0% | 2.4% | 1.1% | 0.9% | 0.9% | 16× | 10 | 150 |
| [Bybit](../exchanges/bybit.md) spot | 100.0 | 29.0% | 16.9% | 100.0% | 17.0% | 6.3% | 5.0% | 5.0% | 5.8× | 4.2 | 93 |
| [Bybit](../exchanges/bybit.md) perpetual | 100.0 | 32.9% | 19.0% | 100.0% | 19.1% | 9.5% | 8.1% | 8.0% | 4.1× | 3.0 | 110 |
| [Coinbase](../exchanges/coinbase.md) spot | 100.0 | 31.8% | 18.0% | 100.0% | 17.9% | 9.6% | 8.0% | 7.9% | 4.0× | 3.2 | 93 |
| [Coincheck](../exchanges/coincheck.md) spot | 100.0 | 29.2% | 18.8% | 100.0% | 18.5% | 9.0% | 7.9% | 7.6% | 3.7× | 3.0 | 74 |
| [CoinDCX](../exchanges/coindcx.md) spot | 100.0 | 16.2% | 7.8% | 100.0% | 7.6% | 6.3% | 4.4% | 3.9% | 3.7× | 1.6 | 150 |
| [Coinone](../exchanges/coinone.md) spot | 100.0 | 23.0% | 7.4% | 100.0% | 6.4% | 1.4% | 1.2% | 1.2% | 20× | 9.9 | 170 |
| [Coins.ph](../exchanges/coinsph.md) spot | 100.0 | 34.7% | 12.9% | 100.0% | 12.5% | 5.5% | 4.6% | 4.6% | 7.5× | 6.3 | 150 |
| [Crypto.com](../exchanges/cryptocom.md) spot | 100.0 | 38.9% | 8.4% | 100.0% | 7.4% | 2.6% | 1.8% | 1.8% | 21× | 9.7 | 120 |
| [Crypto.com](../exchanges/cryptocom.md) perpetual | 100.0 | 23.7% | 8.2% | 100.0% | 7.5% | 1.8% | 1.3% | 1.3% | 18× | 3.6 | 140 |
| [Deribit](../exchanges/deribit.md) perpetual | 100.0 | 23.4% | 12.8% | 100.0% | 12.8% | 7.6% | 6.2% | 6.1% | 3.8× | 3.4 | 78 |
| [DigiFinex](../exchanges/digifinex.md) spot | 100.0 | 36.5% | 18.8% | 100.0% | 18.0% | 9.9% | 8.1% | 8.0% | 4.5× | 3.0 | 71 |
| [dYdX v4](../exchanges/dydx.md) perpetual | 62.0 | 12.0% | 6.2% | 100.0% | 6.3% | 1.9% | 1.5% | 1.5% | 8.0× | 7.3 | 130 |
| [Foxbit](../exchanges/foxbit.md) spot | 100.0 | 21.7% | 13.4% | 100.0% | 14.5% | 9.9% | 5.7% | 5.6% | 3.8× | 1.7 | 92 |
| [Gate](../exchanges/gate.md) spot | 100.0 | 32.9% | 20.3% | 100.0% | 20.2% | 4.8% | 3.6% | 3.6% | 9.1× | 8.1 | 110 |
| [Gate](../exchanges/gate.md) perpetual | 100.0 | 19.3% | 10.7% | 100.0% | 10.4% | 2.8% | 2.2% | 2.2% | 8.6× | 15 | 110 |
| [Gemini](../exchanges/gemini.md) spot | 100.0 | 14.6% | 8.5% | 100.0% | 8.5% | 2.6% | 1.9% | 1.9% | 7.8× | 1.6 | 140 |
| [GMO Coin](../exchanges/gmocoin.md) spot | 100.0 | 12.6% | 5.8% | 100.0% | 5.8% | 2.5% | 2.0% | 2.0% | 6.3× | 11 | 130 |
| [HashKey Global](../exchanges/hashkey.md) spot | 100.0 | 26.3% | 4.8% | 100.0% | 4.5% | 1.9% | 1.4% | 1.4% | 18× | 1.1 | 120 |
| [HTX](../exchanges/htx.md) spot | 100.0 | 35.9% | 10.0% | 100.0% | 9.4% | 4.4% | 3.2% | 3.2% | 11× | 1.7 | 120 |
| [HTX](../exchanges/htx.md) perpetual | 100.0 | 21.7% | 3.8% | 100.0% | 3.6% | 1.5% | 1.1% | 1.1% | 19× | 3.7 | 92 |
| [Hyperliquid](../exchanges/hyperliquid.md) spot | 100.0 | 26.9% | 13.8% | 100.0% | 13.8% | 9.2% | 6.8% | 6.8% | 4.0× | 0.6 | 84 |
| [Hyperliquid](../exchanges/hyperliquid.md) perpetual | 66.9 | 33.5% | 17.0% | 100.0% | 16.6% | 13.4% | 10.1% | 10.0% | 3.3× | 1.5 | 120 |
| [Independent Reserve](../exchanges/indepres.md) spot | 100.0 | 16.8% | 8.8% | 100.0% | 8.9% | 3.5% | 2.8% | 2.8% | 5.9× | 1.8 | 170 |
| [Indodax](../exchanges/indodax.md) spot | 100.0 | 19.3% | 5.2% | 100.0% | 4.9% | 4.6% | 1.9% | 1.6% | 10× | 1.6 | 130 |
| [Korbit](../exchanges/korbit.md) spot | 100.0 | 24.8% | 5.0% | 100.0% | 4.1% | 0.9% | 0.7% | 0.7% | 35× | 11 | 200 |
| [Kraken](../exchanges/kraken.md) spot | 100.0 | 18.6% | 10.5% | 100.0% | 10.3% | 5.4% | 3.7% | 3.7% | 5.0× | 1.8 | 160 |
| [Kraken](../exchanges/kraken.md) perpetual (unified API) | 67.1 | 16.8% | 9.7% | 100.0% | 9.4% | 5.6% | 3.7% | 3.6% | 4.5× | 5.7 | 140 |
| [Kraken](../exchanges/kraken.md) perpetual | 100.0 | 17.8% | 9.8% | 100.0% | 9.8% | 2.9% | 2.3% | 2.3% | 7.8× | 5.5 | 150 |
| [KuCoin](../exchanges/kucoin.md) spot | 100.0 | 16.7% | 4.4% | 100.0% | 4.0% | 1.7% | 1.3% | 1.3% | 13× | 1.7 | 130 |
| [KuCoin](../exchanges/kucoin.md) perpetual | 100.0 | 16.4% | 7.1% | 100.0% | 7.0% | 2.3% | 1.7% | 1.7% | 9.7× | 1.7 | 110 |
| [LBank](../exchanges/lbank.md) spot (V3 feed) | 65.6 | 38.7% | 24.1% | 100.0% | 23.7% | 10.8% | 8.8% | 8.8% | 4.4× | 1.3 | 120 |
| [LBank](../exchanges/lbank.md) spot | 100.0 | 28.1% | 16.4% | 100.0% | 16.4% | 4.8% | 3.8% | 3.7% | 7.5× | 15 | 140 |
| [Lighter](../exchanges/lighter.md) perpetual | 100.0 | 25.6% | 13.0% | 100.0% | 12.9% | 7.6% | 6.4% | 6.1% | 4.0× | 7.2 | 150 |
| [MAX](../exchanges/max.md) spot | 100.0 | 22.7% | 13.9% | 100.0% | 14.7% | 4.0% | 3.0% | 3.0% | 7.7× | 2.6 | 100 |
| [MEXC](../exchanges/mexc.md) spot | 100.0 | 29.7% | 13.3% | 100.0% | 11.3% | 2.0% | 1.7% | 1.7% | 18× | 9.2 | 100 |
| [MEXC](../exchanges/mexc.md) perpetual | 67.0 | 36.4% | 22.2% | 100.0% | 20.6% | 6.7% | 5.4% | 5.3% | 6.8× | 4.0 | 62 |
| [NDAX](../exchanges/ndax.md) spot | 100.0 | 32.7% | 17.8% | 100.0% | 17.8% | 16.3% | 9.7% | 9.7% | 3.4× | 0.7 | 100 |
| [OKX](../exchanges/okx.md) spot | 100.0 | 31.7% | 18.2% | 100.0% | 18.0% | 6.9% | 6.0% | 6.0% | 5.3× | 6.3 | 100 |
| [OKX](../exchanges/okx.md) perpetual | 100.0 | 26.6% | 14.8% | 100.0% | 14.2% | 4.7% | 4.0% | 3.9% | 6.7× | 9.6 | 93 |
| [Orderly](../exchanges/orderly.md) perpetual | 100.0 | 35.3% | 4.1% | 100.0% | 3.8% | 1.2% | 0.9% | 0.9% | 40× | 5.3 | 120 |
| [Phemex](../exchanges/phemex.md) spot | 100.0 | 21.8% | 13.6% | 100.0% | 13.8% | 8.9% | 6.1% | 6.0% | 3.6× | 3.1 | 110 |
| [Phemex](../exchanges/phemex.md) perpetual | 100.0 | 32.9% | 16.2% | 100.0% | 16.2% | 10.0% | 7.5% | 7.3% | 4.4× | 1.4 | 81 |
| [Pionex](../exchanges/pionex.md) spot | 100.0 | 38.4% | 14.0% | 100.0% | 14.0% | 4.7% | 4.1% | 4.0% | 9.3× | 8.2 | 130 |
| [Poloniex](../exchanges/poloniex.md) spot | 100.0 | 25.8% | 12.2% | 100.0% | 10.9% | 3.5% | 2.9% | 2.8% | 8.9× | 11 | 160 |
| [Polymarket](../exchanges/polymarket.md) spot | 100.0 | 13.8% | 5.4% | 100.0% | 5.1% | 1.5% | 1.2% | 1.2% | 12× | 6.4 | 270 |
| [Tokocrypto](../exchanges/tokocrypto.md) spot | 100.0 | 16.9% | 8.2% | 100.0% | 8.6% | 2.8% | 2.3% | 2.3% | 7.3× | 6.3 | 110 |
| [Toobit](../exchanges/toobit.md) spot | 100.0 | 48.2% | 10.0% | 100.0% | 9.4% | 2.5% | 2.1% | 2.0% | 23× | 7.2 | 130 |
| [Upbit](../exchanges/upbit.md) spot | 100.0 | 34.5% | 11.1% | 100.0% | 10.4% | 2.3% | 1.9% | 1.9% | 18× | 8.6 | 130 |
| [WEEX](../exchanges/weex.md) perpetual | 100.0 | 26.8% | 13.7% | 100.0% | 13.2% | 4.0% | 2.9% | 2.9% | 9.2× | 2.8 | 140 |
| [WhiteBIT](../exchanges/whitebit.md) spot | 100.0 | 31.5% | 18.5% | 100.0% | 17.6% | 6.0% | 4.8% | 4.8% | 6.6× | 3.3 | 130 |
| [WhiteBIT](../exchanges/whitebit.md) perpetual | 100.0 | 25.1% | 14.9% | 100.0% | 14.3% | 4.6% | 3.7% | 3.7% | 6.8× | 3.5 | 130 |
<!-- /size-table -->

### Good to know

- **Threads help from level 3 up.** On 1.1 GB of input, `-j 8` was 3.1 to 3.8 times as fast as `-j 1` at level 4 and 3.7
  to 4.0 times at level 5. Levels 1 and 2 hardly change, because the file's catalog is built on one thread after the
  blocks are compressed.
- **More threads need more memory.** Binance perpetuals at level 4 took 1.1 GB with `-j 1` and 7.6 GB with `-j 8`. Lower
  `-j` on a machine with little memory.
- Blocks hold up to 128 MB, so on an input of a few hundred MB, threads beyond the number of blocks add nothing.
- `read --raw`, which returns the original lines, was mostly 2 to 5 times as fast with `-j 8`; `read`, which returns
  decoded records, only 1.3 to 1.6 times.
- On data with many channels mixed, level 3 can come out about the size of level 2 (Binance spot, Bitrue, Foxbit,
  Indodax, NDAX, Orderly). Level 4 makes such data much smaller.
- The samples were 67 MB (64 MiB) when measured, one or two blocks, so reading only trades or only one symbol takes about as long as reading
  everything. In a large archive the blocks that are not needed are skipped: see [Finding and reading
  data](../guide/reading.md).
- A file of one block gets the codec search of level 5 at level 4 too. That is why levels 4 and 5 come out nearly the same
  in size and time on samples as small as these. On large files of many blocks level 5 takes 2.7 to 2.9 times as long.
- `inspect`, which shows what a file holds, finished within 0.03 s.
- Live data changes with the market, so the ratios can differ a little on another day.

### Method

- **Samples:** from the last six hours of each market's newest archive, consecutive rows up to 67 MB (64 MiB), or as many as there
  were. The [benchmark samples](samples.md) now continue the same rows to 100 MB and leave out messages about the
  connection; sizes and times in the tables are the measured values restated in proportion (shares and memory as measured). For the tables by kind, those rows were divided by the kind of record `read` gives and stored separately.
- **Parquet:** pyarrow 25. The receive time is an integer column, the rest of the envelope and the message are text
  columns. Only the codec was chosen: snappy is pyarrow's default, zstd is level 3.
- **Time:** processor time on one core. For WSVault it includes reading and writing files; for Parquet it is writing and
  reading a table already in memory, so splitting the JSONL lines into columns is not counted.
- **Memory:** the peak of the program. The Parquet figures include 38 MB for Python and pyarrow themselves.
- **Machine:** Intel Core Ultra 7 356H, Windows 11, a development build of 0.8.0. Other work was running.
- CoinEx is left out: too little data had been collected.
- To repeat it, use `scripts/bench/venue_parquet.py` in the repository.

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

## Measured with 0.8.0 {#080}

| What | Value | Measured |
|---|---|---|
| level 4, 700 MB of Binance futures | 691 s → 151 s, same bytes | 2026-12-28 |
| level 1, eight `.jsonl.zst` files of 151 MB | 6–11 s (level 4: 122 s) | 2026-12-27 |
| rows split into fields, 69 markets | 45 smaller, none larger | 2026-12-28 |

Sizes per exchange are in [Compression levels](../guide/compression-levels.md), reading speed in [Finding and reading
data](../guide/reading.md). Other work was running on the PC, so the times are approximate.
