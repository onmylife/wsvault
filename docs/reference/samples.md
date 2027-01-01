# 기준 자료

거래소가 보낸 실제 메시지입니다. 거래소, 시장, 접속 버전마다 파일이 하나씩 있습니다. 해석기나 압축기를 시험할 때 받아 쓸 수 있고, 가이드의 크기와 속도도 이 자료로 잽니다.

- 형식: zstd로 압축한 JSON 줄. 한 줄에 메시지 하나이며, 받은 시각과 거래소 메시지 원문이 들어 있습니다. 파일마다 앞 100 MB이며, 이름에 `.short.`가 있는 파일은 받은 양이 그보다 적습니다.
- 시장 자료만 담았습니다. 접속에 관한 메시지(살아 있다는 신호, 구독 응답, 인사)는 뺐습니다.
- 새로 받은 자료와 새 버전은 새 이름으로 더합니다. 2026-12-31에 처음의 64 MiB 파일들을 이 세트로 바꿨고, `samples.json`에 파일마다 바꾸기 전 파일이 적혀 있습니다.
- [`samples.json`](https://github.com/onmylife/wsvault/releases/download/bench-samples/samples.json)에 파일마다 기간, 크기, SHA-256이 있습니다.
- 로그인 없이 받은 공개 시세입니다. 자료에는 각 거래소의 약관이 적용됩니다.

아직 없는 것: CoinEx, Coinbase Advanced Trade.

## 파일 (96개) {#files}

| 거래소 | 시장 | 접속 | 받은 때 (UTC) | 줄 수 | 풀었을 때 | 파일 |
|---|---|---|---|---:|---:|---|
| [aevo](../exchanges/aevo.md) | option |  | 2027-01-01 02:12 | 94,970 | 45 MB | [1.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/aevo_option_20270101.jsonl.zst) |
| [aevo](../exchanges/aevo.md) | 무기한 |  | 2026-12-31 23:45 | 267,427 | 100 MB | [7.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/aevo_perp_20270101.jsonl.zst) |
| [apex](../exchanges/apex.md) | 무기한 |  | 2026-12-31 12:45 | 395,772 | 100 MB | [8.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/apex_perp_20261231.jsonl.zst) |
| [aster](../exchanges/aster.md) | 무기한 |  | 2026-12-29 10:10 | 378,288 | 100 MB | [7.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/aster_perp_20261229.100mb.jsonl.zst) |
| [backpack](../exchanges/backpack.md) | 무기한 |  | 2026-12-29 07:00 | 257,612 | 100 MB | [11.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/backpack_perp_20261229.100mb.jsonl.zst) |
| [backpack](../exchanges/backpack.md) | 현물 |  | 2026-12-28 16:29 | 247,877 | 100 MB | [12.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/backpack_spot_20261228.100mb.jsonl.zst) |
| [binance](../exchanges/binance.md) | 무기한 |  | 2026-12-29 13:40 | 249,959 | 100 MB | [8.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/binance_perp_20261229.100mb.jsonl.zst) |
| [binance](../exchanges/binance.md) | 현물 |  | 2026-12-29 07:36 | 206,906 | 100 MB | [10.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/binance_spot_20261229.100mb.jsonl.zst) |
| [binanceus](../exchanges/binanceus.md) | 현물 |  | 2026-12-31 14:55 | 162,237 | 100 MB | [6.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/binanceus_spot_20261231.jsonl.zst) |
| [bingx](../exchanges/bingx.md) | 무기한 |  | 2026-12-29 07:50 | 267,504 | 100 MB | [9.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bingx_perp_20261229.100mb.jsonl.zst) |
| [bitbank](../exchanges/bitbank.md) | 현물 |  | 2026-12-29 06:59 | 161,581 | 100 MB | [9.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitbank_spot_20261229.100mb.jsonl.zst) |
| [bitfinex](../exchanges/bitfinex.md) | 무기한 |  | 2026-12-29 07:00 | 1,183,810 | 100 MB | [9.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitfinex_perp_20261229.100mb.jsonl.zst) |
| [bitfinex](../exchanges/bitfinex.md) | 무기한 | named | 2026-12-30 07:26 | 100,627 | 12 MB | [1.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitfinex_perp_named_20261230.short.jsonl.zst) |
| [bitfinex](../exchanges/bitfinex.md) | 현물 |  | 2026-12-29 06:59 | 1,191,838 | 100 MB | [9.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitfinex_spot_20261229.100mb.jsonl.zst) |
| [bitfinex](../exchanges/bitfinex.md) | 현물 | named | 2026-12-30 07:26 | 416,369 | 45 MB | [3.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitfinex_spot_named_20261230.short.jsonl.zst) |
| [bitflyer](../exchanges/bitflyer.md) | 현물 |  | 2026-12-29 07:59 | 114,013 | 100 MB | [4.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitflyer_spot_20261229.100mb.jsonl.zst) |
| [bitget](../exchanges/bitget.md) | 무기한 |  | 2026-12-29 07:46 | 182,054 | 100 MB | [6.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitget_perp_20261229.100mb.jsonl.zst) |
| [bitget](../exchanges/bitget.md) | 현물 |  | 2026-12-29 07:37 | 165,814 | 100 MB | [6.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitget_spot_20261229.100mb.jsonl.zst) |
| [bithumb](../exchanges/bithumb.md) | 현물 |  | 2026-12-29 07:42 | 116,794 | 100 MB | [7.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bithumb_spot_20261229.100mb.jsonl.zst) |
| [bitkub](../exchanges/bitkub.md) | 현물 |  | 2026-12-29 07:42 | 174,161 | 100 MB | [3.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitkub_spot_20261229.100mb.jsonl.zst) |
| [bitmart](../exchanges/bitmart.md) | 현물 |  | 2026-12-27 10:44 | 43,450 | 13 MB | [1.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitmart_spot_20261227.short.jsonl.zst) |
| [bitopro](../exchanges/bitopro.md) | 현물 |  | 2026-12-29 01:00 | 37,088 | 100 MB | [3.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitopro_spot_20261229.100mb.jsonl.zst) |
| [bitrue](../exchanges/bitrue.md) | 현물 |  | 2026-12-28 03:20 | 105,810 | 100 MB | [27.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitrue_spot_20261228.100mb.jsonl.zst) |
| [bitso](../exchanges/bitso.md) | 현물 |  | 2026-12-29 07:00 | 345,385 | 100 MB | [11.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitso_spot_20261229.100mb.jsonl.zst) |
| [bitstamp](../exchanges/bitstamp.md) | 현물 |  | 2026-12-22 18:24 | 119,204 | 100 MB | [11.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitstamp_spot_20261222.100mb.jsonl.zst) |
| [bittrade](../exchanges/bittrade.md) | 현물 |  | 2026-12-31 15:29 | 56,540 | 52 MB | [1.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bittrade_spot_20261231.jsonl.zst) |
| [bitunix](../exchanges/bitunix.md) | 무기한 |  | 2026-12-28 03:18 | 225,398 | 100 MB | [12.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitunix_perp_20261228.100mb.jsonl.zst) |
| [bitvavo](../exchanges/bitvavo.md) | 현물 |  | 2026-12-29 07:51 | 243,065 | 100 MB | [14.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bitvavo_spot_20261229.100mb.jsonl.zst) |
| [blofin](../exchanges/blofin.md) | 무기한 |  | 2026-12-29 07:00 | 307,275 | 100 MB | [5.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/blofin_perp_20261229.100mb.jsonl.zst) |
| [btcmarkets](../exchanges/btcmarkets.md) | 현물 |  | 2026-12-29 08:10 | 372,933 | 100 MB | [8.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/btcmarkets_spot_20261229.100mb.jsonl.zst) |
| [btcturk](../exchanges/btcturk.md) | 현물 |  | 2026-12-29 07:52 | 41,519 | 100 MB | [1.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/btcturk_spot_20261229.100mb.jsonl.zst) |
| [btse](../exchanges/btse.md) | 무기한 |  | 2026-12-31 12:35 | 50,521 | 35 MB | [3.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/btse_perp_20261231.jsonl.zst) |
| [btse](../exchanges/btse.md) | 무기한 |  | 2027-01-01 02:39 | 132,548 | 59 MB | [5.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/btse_perp_20270101.jsonl.zst) |
| [btse](../exchanges/btse.md) | 현물 |  | 2026-12-31 12:35 | 90,759 | 100 MB | [8.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/btse_spot_20261231.jsonl.zst) |
| [bullish](../exchanges/bullish.md) | 무기한 |  | 2026-12-31 08:46 | 10,978 | 100 MB | [1.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bullish_perp_20261231.jsonl.zst) |
| [bullish](../exchanges/bullish.md) | 현물 |  | 2026-12-31 08:31 | 32,516 | 100 MB | [3.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bullish_spot_20261231.jsonl.zst) |
| [bybit](../exchanges/bybit.md) | 무기한 |  | 2026-12-29 08:02 | 188,749 | 100 MB | [15.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bybit_perp_20261229.100mb.jsonl.zst) |
| [bybit](../exchanges/bybit.md) | 현물 |  | 2026-12-29 07:46 | 257,995 | 100 MB | [12.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/bybit_spot_20261229.100mb.jsonl.zst) |
| [coinbase](../exchanges/coinbase.md) | 현물 | exchange | 2026-12-29 07:28 | 196,061 | 100 MB | [14.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coinbase_spot_exchange_20261229.100mb.jsonl.zst) |
| [coincheck](../exchanges/coincheck.md) | 현물 |  | 2026-12-29 07:59 | 270,854 | 100 MB | [16.2 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coincheck_spot_20261229.100mb.jsonl.zst) |
| [coindcx](../exchanges/coindcx.md) | 현물 |  | 2026-12-29 06:59 | 231,010 | 100 MB | [5.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coindcx_spot_20261229.100mb.jsonl.zst) |
| [coinone](../exchanges/coinone.md) | 현물 |  | 2026-12-29 07:43 | 86,160 | 100 MB | [4.2 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coinone_spot_20261229.100mb.jsonl.zst) |
| [coinsph](../exchanges/coinsph.md) | 현물 |  | 2026-12-29 07:42 | 120,420 | 100 MB | [10.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coinsph_spot_20261229.100mb.jsonl.zst) |
| [coinstore](../exchanges/coinstore.md) | 현물 |  | 2026-12-31 12:45 | 207,108 | 100 MB | [9.2 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/coinstore_spot_20261231.jsonl.zst) |
| [cryptocom](../exchanges/cryptocom.md) | 무기한 |  | 2026-12-29 07:51 | 249,035 | 100 MB | [4.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/cryptocom_perp_20261229.100mb.jsonl.zst) |
| [cryptocom](../exchanges/cryptocom.md) | 현물 |  | 2026-12-29 08:09 | 60,303 | 100 MB | [4.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/cryptocom_spot_20261229.100mb.jsonl.zst) |
| [deribit](../exchanges/deribit.md) | 무기한 |  | 2026-12-23 03:50 | 102,841 | 100 MB | [5.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/deribit_perp_20261223.100mb.jsonl.zst) |
| [digifinex](../exchanges/digifinex.md) | 현물 |  | 2026-12-29 06:59 | 212,513 | 100 MB | [14.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/digifinex_spot_20261229.100mb.jsonl.zst) |
| [dydx](../exchanges/dydx.md) | 무기한 |  | 2026-12-30 06:21 | 233,868 | 62 MB | [3.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/dydx_perp_20261230.short.jsonl.zst) |
| [edgex](../exchanges/edgex.md) | 무기한 |  | 2026-12-31 06:36 | 13,924 | 100 MB | [2.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/edgex_perp_20261231.jsonl.zst) |
| [extended](../exchanges/extended.md) | 무기한 |  | 2026-12-31 10:00 | 353,643 | 100 MB | [7.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/extended_perp_20261231.jsonl.zst) |
| [foxbit](../exchanges/foxbit.md) | 현물 |  | 2026-12-29 06:59 | 506,663 | 100 MB | [11.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/foxbit_spot_20261229.100mb.jsonl.zst) |
| [gate](../exchanges/gate.md) | 무기한 |  | 2026-12-29 12:14 | 296,305 | 100 MB | [7.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/gate_perp_20261229.100mb.jsonl.zst) |
| [gate](../exchanges/gate.md) | 현물 |  | 2026-12-29 07:46 | 176,222 | 100 MB | [16.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/gate_spot_20261229.100mb.jsonl.zst) |
| [gemini](../exchanges/gemini.md) | 현물 |  | 2026-12-28 23:55 | 660,512 | 100 MB | [6.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/gemini_spot_20261228.100mb.jsonl.zst) |
| [gmocoin](../exchanges/gmocoin.md) | 현물 |  | 2026-12-29 04:00 | 60,178 | 100 MB | [4.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/gmocoin_spot_20261229.100mb.jsonl.zst) |
| [grvt](../exchanges/grvt.md) | 무기한 |  | 2026-12-31 11:15 | 215,742 | 100 MB | [6.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/grvt_perp_20261231.jsonl.zst) |
| [hashkey](../exchanges/hashkey.md) | 현물 |  | 2026-12-29 07:59 | 33,530 | 100 MB | [3.2 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/hashkey_spot_20261229.100mb.jsonl.zst) |
| [hotcoin](../exchanges/hotcoin.md) | 현물 |  | 2026-12-31 14:51 | 171,382 | 100 MB | [7.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/hotcoin_spot_20261231.jsonl.zst) |
| [htx](../exchanges/htx.md) | 무기한 |  | 2026-12-29 08:11 | 31,101 | 100 MB | [2.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/htx_perp_20261229.100mb.jsonl.zst) |
| [htx](../exchanges/htx.md) | 현물 |  | 2026-12-29 12:51 | 137,480 | 100 MB | [7.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/htx_spot_20261229.100mb.jsonl.zst) |
| [hyperliquid](../exchanges/hyperliquid.md) | 무기한 |  | 2026-12-28 15:17 | 91,898 | 67 MB | [9.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/hyperliquid_perp_20261228.short.jsonl.zst) |
| [hyperliquid](../exchanges/hyperliquid.md) | 현물 |  | 2026-12-23 03:50 | 168,015 | 100 MB | [12.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/hyperliquid_spot_20261223.100mb.jsonl.zst) |
| [indepres](../exchanges/indepres.md) | 현물 |  | 2026-12-29 07:40 | 353,035 | 100 MB | [7.4 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/indepres_spot_20261229.100mb.jsonl.zst) |
| [indodax](../exchanges/indodax.md) | 현물 |  | 2026-12-29 06:59 | 21,278 | 100 MB | [2.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/indodax_spot_20261229.100mb.jsonl.zst) |
| [korbit](../exchanges/korbit.md) | 현물 |  | 2026-12-29 08:09 | 56,151 | 100 MB | [3.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/korbit_spot_20261229.100mb.jsonl.zst) |
| [kraken](../exchanges/kraken.md) | 무기한 | unified | 2026-12-30 06:21 | 248,107 | 68 MB | [4.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/kraken_perp_unified_20261230.short.jsonl.zst) |
| [kraken](../exchanges/kraken.md) | 무기한 | v1 | 2026-12-29 13:18 | 469,830 | 100 MB | [6.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/kraken_perp_v1_20261229.100mb.jsonl.zst) |
| [kraken](../exchanges/kraken.md) | 현물 |  | 2026-12-29 13:47 | 366,762 | 100 MB | [7.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/kraken_spot_20261229.100mb.jsonl.zst) |
| [kucoin](../exchanges/kucoin.md) | 무기한 |  | 2026-12-29 11:36 | 153,290 | 100 MB | [5.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/kucoin_perp_20261229.100mb.jsonl.zst) |
| [kucoin](../exchanges/kucoin.md) | 현물 |  | 2026-12-29 07:30 | 67,074 | 100 MB | [3.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/kucoin_spot_20261229.100mb.jsonl.zst) |
| [lbank](../exchanges/lbank.md) | 현물 | v2 | 2026-12-28 03:20 | 256,249 | 100 MB | [13.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/lbank_spot_v2_20261228.100mb.jsonl.zst) |
| [lbank](../exchanges/lbank.md) | 현물 | v3 | 2026-12-30 06:26 | 166,972 | 66 MB | [13.2 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/lbank_spot_v3_20261230.short.jsonl.zst) |
| [lighter](../exchanges/lighter.md) | 무기한 |  | 2026-12-29 07:34 | 39,396 | 100 MB | [10.8 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/lighter_perp_20261229.100mb.jsonl.zst) |
| [max](../exchanges/max.md) | 현물 |  | 2026-12-29 00:59 | 436,159 | 100 MB | [11.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/max_spot_20261229.100mb.jsonl.zst) |
| [mexc](../exchanges/mexc.md) | 무기한 |  | 2026-12-29 09:59 | 129,934 | 67 MB | [9.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/mexc_perp_20261229.short.jsonl.zst) |
| [mexc](../exchanges/mexc.md) | 현물 |  | 2026-12-29 07:44 | 52,985 | 100 MB | [12.1 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/mexc_spot_20261229.100mb.jsonl.zst) |
| [ndax](../exchanges/ndax.md) | 현물 |  | 2026-12-29 10:51 | 252,180 | 100 MB | [13.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/ndax_spot_20261229.100mb.jsonl.zst) |
| [okx](../exchanges/okx.md) | 무기한 |  | 2026-12-29 09:59 | 252,096 | 100 MB | [10.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/okx_perp_20261229.100mb.jsonl.zst) |
| [okx](../exchanges/okx.md) | 현물 |  | 2026-12-29 07:54 | 196,698 | 100 MB | [13.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/okx_spot_20261229.100mb.jsonl.zst) |
| [onetrading](../exchanges/onetrading.md) | futures |  | 2026-12-31 16:47 | 322,507 | 100 MB | [7.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/onetrading_futures_20261231.jsonl.zst) |
| [onetrading](../exchanges/onetrading.md) | 현물 |  | 2026-12-31 16:47 | 16,327 | 4 MB | [0.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/onetrading_spot_20261231.jsonl.zst) |
| [orderly](../exchanges/orderly.md) | 무기한 |  | 2026-12-29 03:27 | 21,073 | 100 MB | [1.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/orderly_perp_20261229.100mb.jsonl.zst) |
| [pacifica](../exchanges/pacifica.md) | 무기한 |  | 2026-12-31 12:37 | 94,188 | 100 MB | [5.7 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/pacifica_perp_20261231.jsonl.zst) |
| [phemex](../exchanges/phemex.md) | 무기한 |  | 2026-12-27 08:22 | 212,951 | 100 MB | [12.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/phemex_perp_20261227.100mb.jsonl.zst) |
| [phemex](../exchanges/phemex.md) | 현물 |  | 2026-12-27 08:22 | 310,041 | 100 MB | [11.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/phemex_spot_20261227.100mb.jsonl.zst) |
| [pionex](../exchanges/pionex.md) | 현물 |  | 2026-12-29 08:00 | 147,041 | 100 MB | [10.0 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/pionex_spot_20261229.100mb.jsonl.zst) |
| [poloniex](../exchanges/poloniex.md) | 현물 |  | 2026-12-28 22:36 | 282,889 | 100 MB | [7.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/poloniex_spot_20261228.100mb.jsonl.zst) |
| [polymarket](../exchanges/polymarket.md) | 현물 |  | 2026-12-29 06:59 | 108,559 | 100 MB | [3.6 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/polymarket_spot_20261229.100mb.jsonl.zst) |
| [tokocrypto](../exchanges/tokocrypto.md) | 현물 |  | 2026-12-29 06:59 | 236,178 | 100 MB | [6.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/tokocrypto_spot_20261229.100mb.jsonl.zst) |
| [toobit](../exchanges/toobit.md) | 현물 |  | 2026-12-28 01:36 | 28,651 | 100 MB | [7.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/toobit_spot_20261228.100mb.jsonl.zst) |
| [upbit](../exchanges/upbit.md) | 현물 |  | 2026-12-29 07:51 | 70,106 | 100 MB | [8.2 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/upbit_spot_20261229.100mb.jsonl.zst) |
| [wazirx](../exchanges/wazirx.md) | 현물 |  | 2026-12-31 16:03 | 137,814 | 98 MB | [2.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/wazirx_spot_20261231.jsonl.zst) |
| [weex](../exchanges/weex.md) | 무기한 |  | 2026-12-28 03:20 | 349,007 | 100 MB | [9.5 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/weex_perp_20261228.100mb.jsonl.zst) |
| [whitebit](../exchanges/whitebit.md) | 무기한 |  | 2026-12-28 01:36 | 327,451 | 100 MB | [10.9 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/whitebit_perp_20261228.100mb.jsonl.zst) |
| [whitebit](../exchanges/whitebit.md) | 현물 |  | 2026-12-28 03:15 | 266,784 | 100 MB | [13.3 MB](https://github.com/onmylife/wsvault/releases/download/bench-samples/whitebit_spot_20261228.100mb.jsonl.zst) |
