# Benchmark samples

Real messages of the exchanges, one file for each exchange, market and feed version. The size and speed tables of this guide are measured on them, and you can use them to test a parser or a compressor.

- Format: zstd-compressed JSON lines, one row for each message: the receive time and the message unchanged.
- A published file is never replaced. A new recording or feed version gets a new name, so older figures stay comparable.
- [`samples.json`](https://github.com/onmylife/wsvault/releases/download/bench-samples/samples.json) has the time range, sizes and SHA-256 of every file.
- Public market data recorded without an account. The terms of each exchange apply to it.

Not here yet: CoinEx, Coinbase Advanced Trade.

## Files (77) {#files}

| Exchange | Market | Feed | Received (UTC) | Rows | Unpacked | File |
|---|---|---|---|---:|---:|---|
| [aster](../exchanges/aster.md) | perp |  | 2026-12-29 10:10 | 253,536 | 67 MB | [5.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/aster_perp_20261229.jsonl.zst) |
| [backpack](../exchanges/backpack.md) | perp |  | 2026-12-29 07:00 | 174,259 | 67 MB | [7.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/backpack_perp_20261229.jsonl.zst) |
| [backpack](../exchanges/backpack.md) | spot |  | 2026-12-28 16:29 | 166,885 | 67 MB | [8.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/backpack_spot_20261228.jsonl.zst) |
| [binance](../exchanges/binance.md) | perp |  | 2026-12-29 13:40 | 169,166 | 67 MB | [5.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/binance_perp_20261229.jsonl.zst) |
| [binance](../exchanges/binance.md) | spot |  | 2026-12-29 07:36 | 138,878 | 67 MB | [7.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/binance_spot_20261229.jsonl.zst) |
| [bingx](../exchanges/bingx.md) | perp |  | 2026-12-29 07:50 | 179,634 | 67 MB | [6.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bingx_perp_20261229.jsonl.zst) |
| [bitbank](../exchanges/bitbank.md) | spot |  | 2026-12-29 06:59 | 102,414 | 61 MB | [5.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitbank_spot_20261229.jsonl.zst) |
| [bitfinex](../exchanges/bitfinex.md) | perp |  | 2026-12-29 07:00 | 727,962 | 62 MB | [5.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitfinex_perp_20261229.jsonl.zst) |
| [bitfinex](../exchanges/bitfinex.md) | perp | named | 2026-12-30 07:26 | 100,627 | 12 MB | [1.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitfinex_perp_named_20261230.jsonl.zst) |
| [bitfinex](../exchanges/bitfinex.md) | spot |  | 2026-12-29 06:59 | 799,596 | 67 MB | [6.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitfinex_spot_20261229.jsonl.zst) |
| [bitfinex](../exchanges/bitfinex.md) | spot | named | 2026-12-30 07:26 | 416,369 | 45 MB | [3.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitfinex_spot_named_20261230.jsonl.zst) |
| [bitflyer](../exchanges/bitflyer.md) | spot |  | 2026-12-29 07:59 | 76,293 | 67 MB | [3.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitflyer_spot_20261229.jsonl.zst) |
| [bitget](../exchanges/bitget.md) | perp |  | 2026-12-29 07:46 | 117,849 | 67 MB | [3.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitget_perp_20261229.jsonl.zst) |
| [bitget](../exchanges/bitget.md) | spot |  | 2026-12-29 07:37 | 111,317 | 67 MB | [4.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitget_spot_20261229.jsonl.zst) |
| [bithumb](../exchanges/bithumb.md) | spot |  | 2026-12-29 07:42 | 77,550 | 67 MB | [4.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bithumb_spot_20261229.jsonl.zst) |
| [bitkub](../exchanges/bitkub.md) | spot |  | 2026-12-29 07:42 | 121,474 | 67 MB | [2.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitkub_spot_20261229.jsonl.zst) |
| [bitmart](../exchanges/bitmart.md) | spot |  | 2026-12-27 10:44 | 43,465 | 13 MB | [1.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitmart_spot_20261227.jsonl.zst) |
| [bitopro](../exchanges/bitopro.md) | spot |  | 2026-12-29 01:00 | 24,796 | 67 MB | [2.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitopro_spot_20261229.jsonl.zst) |
| [bitrue](../exchanges/bitrue.md) | spot |  | 2026-12-28 03:20 | 70,260 | 67 MB | [18.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitrue_spot_20261228.jsonl.zst) |
| [bitso](../exchanges/bitso.md) | spot |  | 2026-12-29 07:00 | 231,908 | 67 MB | [7.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitso_spot_20261229.jsonl.zst) |
| [bitstamp](../exchanges/bitstamp.md) | spot |  | 2026-12-22 18:24 | 76,503 | 67 MB | [10.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitstamp_spot_20261222.jsonl.zst) |
| [bitunix](../exchanges/bitunix.md) | perp |  | 2026-12-28 03:18 | 151,953 | 67 MB | [8.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitunix_perp_20261228.jsonl.zst) |
| [bitvavo](../exchanges/bitvavo.md) | spot |  | 2026-12-29 07:51 | 152,290 | 67 MB | [10.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitvavo_spot_20261229.jsonl.zst) |
| [blofin](../exchanges/blofin.md) | perp |  | 2026-12-29 07:00 | 206,904 | 67 MB | [4.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/blofin_perp_20261229.jsonl.zst) |
| [btcmarkets](../exchanges/btcmarkets.md) | spot |  | 2026-12-29 08:10 | 250,941 | 67 MB | [5.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/btcmarkets_spot_20261229.jsonl.zst) |
| [btcturk](../exchanges/btcturk.md) | spot |  | 2026-12-29 07:52 | 27,301 | 67 MB | [1.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/btcturk_spot_20261229.jsonl.zst) |
| [bybit](../exchanges/bybit.md) | perp |  | 2026-12-29 08:02 | 129,958 | 67 MB | [10.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bybit_perp_20261229.jsonl.zst) |
| [bybit](../exchanges/bybit.md) | spot |  | 2026-12-29 07:46 | 175,365 | 67 MB | [8.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bybit_spot_20261229.jsonl.zst) |
| [coinbase](../exchanges/coinbase.md) | spot | exchange | 2026-12-29 07:28 | 133,274 | 67 MB | [9.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coinbase_spot_exchange_20261229.jsonl.zst) |
| [coincheck](../exchanges/coincheck.md) | spot |  | 2026-12-29 07:59 | 64,524 | 23 MB | [3.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coincheck_spot_20261229.jsonl.zst) |
| [coindcx](../exchanges/coindcx.md) | spot |  | 2026-12-29 06:59 | 158,360 | 67 MB | [3.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coindcx_spot_20261229.jsonl.zst) |
| [coinone](../exchanges/coinone.md) | spot |  | 2026-12-29 07:43 | 58,129 | 67 MB | [2.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coinone_spot_20261229.jsonl.zst) |
| [coinsph](../exchanges/coinsph.md) | spot |  | 2026-12-29 07:42 | 79,991 | 67 MB | [7.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coinsph_spot_20261229.jsonl.zst) |
| [cryptocom](../exchanges/cryptocom.md) | perp |  | 2026-12-29 07:51 | 166,923 | 67 MB | [3.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/cryptocom_perp_20261229.jsonl.zst) |
| [cryptocom](../exchanges/cryptocom.md) | spot |  | 2026-12-29 08:09 | 40,420 | 67 MB | [3.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/cryptocom_spot_20261229.jsonl.zst) |
| [deribit](../exchanges/deribit.md) | perp |  | 2026-12-23 03:50 | 69,135 | 67 MB | [6.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/deribit_perp_20261223.jsonl.zst) |
| [digifinex](../exchanges/digifinex.md) | spot |  | 2026-12-29 06:59 | 149,729 | 67 MB | [9.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/digifinex_spot_20261229.jsonl.zst) |
| [dydx](../exchanges/dydx.md) | perp |  | 2026-12-30 06:21 | 233,869 | 62 MB | [2.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/dydx_perp_20261230.jsonl.zst) |
| [foxbit](../exchanges/foxbit.md) | spot |  | 2026-12-29 06:59 | 340,134 | 67 MB | [7.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/foxbit_spot_20261229.jsonl.zst) |
| [gate](../exchanges/gate.md) | perp |  | 2026-12-29 12:14 | 199,046 | 67 MB | [5.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/gate_perp_20261229.jsonl.zst) |
| [gate](../exchanges/gate.md) | spot |  | 2026-12-29 07:46 | 118,914 | 67 MB | [11.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/gate_spot_20261229.jsonl.zst) |
| [gemini](../exchanges/gemini.md) | spot |  | 2026-12-28 23:55 | 443,178 | 67 MB | [4.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/gemini_spot_20261228.jsonl.zst) |
| [gmocoin](../exchanges/gmocoin.md) | spot |  | 2026-12-29 04:00 | 41,019 | 67 MB | [2.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/gmocoin_spot_20261229.jsonl.zst) |
| [hashkey](../exchanges/hashkey.md) | spot |  | 2026-12-29 07:59 | 22,797 | 67 MB | [2.2 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/hashkey_spot_20261229.jsonl.zst) |
| [htx](../exchanges/htx.md) | perp |  | 2026-12-29 08:11 | 20,897 | 67 MB | [1.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/htx_perp_20261229.jsonl.zst) |
| [htx](../exchanges/htx.md) | spot |  | 2026-12-29 12:51 | 91,274 | 67 MB | [5.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/htx_spot_20261229.jsonl.zst) |
| [hyperliquid](../exchanges/hyperliquid.md) | perp |  | 2026-12-28 15:17 | 93,617 | 67 MB | [9.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/hyperliquid_perp_20261228.jsonl.zst) |
| [hyperliquid](../exchanges/hyperliquid.md) | spot |  | 2026-12-23 03:50 | 122,613 | 67 MB | [8.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/hyperliquid_spot_20261223.jsonl.zst) |
| [indepres](../exchanges/indepres.md) | spot |  | 2026-12-29 07:40 | 236,536 | 67 MB | [5.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/indepres_spot_20261229.jsonl.zst) |
| [indodax](../exchanges/indodax.md) | spot |  | 2026-12-29 06:59 | 14,762 | 67 MB | [1.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/indodax_spot_20261229.jsonl.zst) |
| [korbit](../exchanges/korbit.md) | spot |  | 2026-12-29 08:09 | 37,476 | 67 MB | [2.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/korbit_spot_20261229.jsonl.zst) |
| [kraken](../exchanges/kraken.md) | perp | unified | 2026-12-30 06:21 | 249,213 | 68 MB | [3.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/kraken_perp_unified_20261230.jsonl.zst) |
| [kraken](../exchanges/kraken.md) | perp | v1 | 2026-12-29 13:18 | 314,987 | 67 MB | [4.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/kraken_perp_v1_20261229.jsonl.zst) |
| [kraken](../exchanges/kraken.md) | spot |  | 2026-12-29 13:47 | 246,688 | 67 MB | [5.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/kraken_spot_20261229.jsonl.zst) |
| [kucoin](../exchanges/kucoin.md) | perp |  | 2026-12-29 11:36 | 103,469 | 67 MB | [3.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/kucoin_perp_20261229.jsonl.zst) |
| [kucoin](../exchanges/kucoin.md) | spot |  | 2026-12-29 07:30 | 44,685 | 67 MB | [1.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/kucoin_spot_20261229.jsonl.zst) |
| [lbank](../exchanges/lbank.md) | spot | v2 | 2026-12-28 03:20 | 170,306 | 67 MB | [8.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/lbank_spot_v2_20261228.jsonl.zst) |
| [lbank](../exchanges/lbank.md) | spot | v3 | 2026-12-30 06:26 | 167,182 | 66 MB | [11.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/lbank_spot_v3_20261230.jsonl.zst) |
| [lighter](../exchanges/lighter.md) | perp |  | 2026-12-29 07:34 | 26,363 | 67 MB | [7.2 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/lighter_perp_20261229.jsonl.zst) |
| [max](../exchanges/max.md) | spot |  | 2026-12-29 00:59 | 290,826 | 67 MB | [7.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/max_spot_20261229.jsonl.zst) |
| [mexc](../exchanges/mexc.md) | perp |  | 2026-12-29 09:59 | 130,554 | 67 MB | [9.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/mexc_perp_20261229.jsonl.zst) |
| [mexc](../exchanges/mexc.md) | spot |  | 2026-12-29 07:44 | 35,732 | 67 MB | [5.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/mexc_spot_20261229.jsonl.zst) |
| [ndax](../exchanges/ndax.md) | spot |  | 2026-12-29 10:51 | 169,498 | 67 MB | [9.2 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/ndax_spot_20261229.jsonl.zst) |
| [okx](../exchanges/okx.md) | perp |  | 2026-12-29 09:59 | 170,721 | 67 MB | [6.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/okx_perp_20261229.jsonl.zst) |
| [okx](../exchanges/okx.md) | spot |  | 2026-12-29 07:54 | 132,825 | 67 MB | [9.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/okx_spot_20261229.jsonl.zst) |
| [orderly](../exchanges/orderly.md) | perp |  | 2026-12-29 03:27 | 14,408 | 67 MB | [1.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/orderly_perp_20261229.jsonl.zst) |
| [phemex](../exchanges/phemex.md) | perp |  | 2026-12-27 08:22 | 143,204 | 67 MB | [8.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/phemex_perp_20261227.jsonl.zst) |
| [phemex](../exchanges/phemex.md) | spot |  | 2026-12-27 08:22 | 214,771 | 67 MB | [7.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/phemex_spot_20261227.jsonl.zst) |
| [pionex](../exchanges/pionex.md) | spot |  | 2026-12-29 08:00 | 100,396 | 67 MB | [6.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/pionex_spot_20261229.jsonl.zst) |
| [poloniex](../exchanges/poloniex.md) | spot |  | 2026-12-28 22:36 | 189,607 | 67 MB | [5.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/poloniex_spot_20261228.jsonl.zst) |
| [polymarket](../exchanges/polymarket.md) | spot |  | 2026-12-29 06:59 | 75,473 | 67 MB | [2.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/polymarket_spot_20261229.jsonl.zst) |
| [tokocrypto](../exchanges/tokocrypto.md) | spot |  | 2026-12-29 06:59 | 161,672 | 67 MB | [4.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/tokocrypto_spot_20261229.jsonl.zst) |
| [toobit](../exchanges/toobit.md) | spot |  | 2026-12-28 01:36 | 19,659 | 67 MB | [4.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/toobit_spot_20261228.jsonl.zst) |
| [upbit](../exchanges/upbit.md) | spot |  | 2026-12-29 07:51 | 46,831 | 67 MB | [5.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/upbit_spot_20261229.jsonl.zst) |
| [weex](../exchanges/weex.md) | perp |  | 2026-12-28 03:20 | 233,944 | 67 MB | [6.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/weex_perp_20261228.jsonl.zst) |
| [whitebit](../exchanges/whitebit.md) | perp |  | 2026-12-28 01:36 | 214,891 | 67 MB | [7.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/whitebit_perp_20261228.jsonl.zst) |
| [whitebit](../exchanges/whitebit.md) | spot |  | 2026-12-28 03:15 | 179,506 | 67 MB | [9.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/whitebit_spot_20261228.jsonl.zst) |
