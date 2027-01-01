# 벤치마크

이 페이지와 거래소 페이지의 크기·속도 표는 모두 예약 작업이 [기준 자료](samples.md)로 재서 스스로 고칩니다. 사람이 손으로 적은
측정값은 가이드에 없습니다. 아직 재지 않은 칸은 `–`로 나오고, 작업이 돌면서 채워집니다.

## 무엇을 고르나 {#parquet}

같은 줄을 Parquet과 WSVault 레벨 1~5로 저장해 비교합니다. Parquet과 WSVault 모두 받은 원문 줄을 바이트까지 똑같이 되돌릴 수 있게
저장하고, 되돌려서 확인합니다.

| 이럴 때 | 고를 것 | 까닭 |
|---|---|---|
| 오래 보관한다 | 레벨 4 (기본값) | 크기와 시간의 균형이 가장 좋습니다 |
| 수집하면서 바로 압축한다 | 레벨 3 | 레벨 4보다 CPU를 훨씬 적게 쓰면서 크기 대부분을 줄입니다 |
| 받아서 묶기만 하고 압축은 나중에 한다 | 레벨 1, 2 | 레벨 1은 압축하지 않고, 레벨 2는 줄을 그대로 zstd로 압축합니다 |
| 거의 꺼내 보지 않고, 크기가 전부다 | 레벨 5 | 가장 작지만 쓰기와 읽기가 모두 아주 느립니다. 종목 하나만 읽어도 블록 전체를 풀어야 합니다 |
| 같은 자료를 분석 도구로 여러 번 읽는다 | Parquet | 압축도 읽기도 Parquet이 훨씬 빠르고, 많은 도구가 바로 읽습니다 |

원본은 WSVault로 보관하고, 자주 보는 기간만 `read`로 꺼내 Parquet으로 만들어 두고 쓰면 둘의 장점을 함께 얻습니다. 각 방식이 실제로
얼마나 작고 빠른지는 아래 표에 있습니다.

## 지금 버전으로 잰 값 {#auto}

<!-- bench-auto: written by scripts/bench/auto.py -->
### 한눈에 {#medians}

기준 자료 94개 가운데 3개를 잰 값의 중앙값입니다. 줄마다 잰 자료 수가 다르면 서로 견줄 때 그 점을 감안하세요. 압축은 스레드 2개, 읽기는 하나로 했고, 속도는 CPU 1초에 처리한 원본의 MB입니다. Parquet과 zstd는 크기만 잽니다.

| 방식 | 잰 자료 수 | 원본 대비 크기 | 압축 속도 | 전체 읽기 속도 | 압축 메모리 (MB) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 1 | 34.5% | – | – | – | – |
| Parquet zstd | 1 | 11.0% | – | – | – | – |
| zstd -19 | 1 | 5.3% | – | – | – | – |
| WSVault 레벨 1 | 3 | 100.0% | 76 | 150 | 266 | 137 |
| WSVault 레벨 2 | 3 | 13.6% | 29 | 110 | 191 | 251 |
| WSVault 레벨 3 | 3 | 5.1% | 6.5 | 82 | 538 | 302 |
| WSVault 레벨 4 | 3 | 3.7% | 1.7 | 77 | 530 | 406 |
| WSVault 레벨 5 | 1 | 1.7% | 2.1 | 89 | 625 | 574 |

### 거래소별 {#by-exchange}

자료 하나를 통째로 저장한 크기(원본 대비)입니다. `–`는 아직 재지 않은 칸이고 예약 작업이 채웁니다. 거래소 이름을 누르면 속도와 잰 버전이 있는 표가 나옵니다.

| 자료 | 원본 MB | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [Aevo](../exchanges/aevo.md#measured) · 옵션 · 2027-01-01 | 44.9 | – | – | – | – | – | – | – | – |
| [Aevo](../exchanges/aevo.md#measured) · 선물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [ApeX Omni](../exchanges/apex.md#measured) · 선물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Aster](../exchanges/aster.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Backpack](../exchanges/backpack.md#measured) · 현물 · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [Backpack](../exchanges/backpack.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Binance](../exchanges/binance.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | 100% | 14% | 5.1% | 3.7% | – | – |
| [Binance](../exchanges/binance.md#measured) · 선물 · 2026-12-29 | 99.9 | – | – | – | – | – | – | – | – |
| [Binance.US](../exchanges/binanceus.md#measured) · 현물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [BingX](../exchanges/bingx.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [bitbank](../exchanges/bitbank.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitfinex](../exchanges/bitfinex.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitfinex](../exchanges/bitfinex.md#measured) · 현물 · named · 2026-12-30 | 45.3 | – | – | – | – | – | – | – | – |
| [Bitfinex](../exchanges/bitfinex.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitfinex](../exchanges/bitfinex.md#measured) · 선물 · named · 2026-12-30 | 11.8 | – | – | – | – | – | – | – | – |
| [bitFlyer](../exchanges/bitflyer.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitget](../exchanges/bitget.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitget](../exchanges/bitget.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bithumb](../exchanges/bithumb.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitkub](../exchanges/bitkub.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [BitMart](../exchanges/bitmart.md#measured) · 현물 · 2026-12-27 | 13.5 | – | – | – | – | – | – | – | – |
| [BitoPro](../exchanges/bitopro.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitrue](../exchanges/bitrue.md#measured) · 현물 · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitso](../exchanges/bitso.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitstamp](../exchanges/bitstamp.md#measured) · 현물 · 2026-12-22 | 100.0 | – | – | – | – | – | – | – | – |
| [BitTrade](../exchanges/bittrade.md#measured) · 현물 · 2026-12-31 | 52.2 | – | – | – | – | – | – | – | – |
| [Bitunix](../exchanges/bitunix.md#measured) · 선물 · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [Bitvavo](../exchanges/bitvavo.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [BloFin](../exchanges/blofin.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [BTC Markets](../exchanges/btcmarkets.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [BtcTurk](../exchanges/btcturk.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [BTSE](../exchanges/btse.md#measured) · 현물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [BTSE](../exchanges/btse.md#measured) · 선물 · 2027-01-01 | 59.2 | – | – | – | – | – | – | – | – |
| [Bullish](../exchanges/bullish.md#measured) · 현물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Bullish](../exchanges/bullish.md#measured) · 선물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Bybit](../exchanges/bybit.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Bybit](../exchanges/bybit.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Coinbase](../exchanges/coinbase.md#measured) · 현물 · exchange · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Coincheck](../exchanges/coincheck.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [CoinDCX](../exchanges/coindcx.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Coinone](../exchanges/coinone.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Coins.ph](../exchanges/coinsph.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Coinstore](../exchanges/coinstore.md#measured) · 현물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Crypto.com](../exchanges/cryptocom.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Crypto.com](../exchanges/cryptocom.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Deribit](../exchanges/deribit.md#measured) · 선물 · 2026-12-23 | 100.0 | – | – | – | – | – | – | – | – |
| [DigiFinex](../exchanges/digifinex.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [dYdX v4](../exchanges/dydx.md#measured) · 선물 · 2026-12-30 | 62.0 | – | – | – | – | – | – | – | – |
| [edgeX](../exchanges/edgex.md#measured) · 선물 · 2026-12-31 | 99.9 | – | – | – | – | – | – | – | – |
| [Extended](../exchanges/extended.md#measured) · 선물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Foxbit](../exchanges/foxbit.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Gate](../exchanges/gate.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Gate](../exchanges/gate.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Gemini](../exchanges/gemini.md#measured) · 현물 · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [GMO Coin](../exchanges/gmocoin.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [GRVT](../exchanges/grvt.md#measured) · 선물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [HashKey Global](../exchanges/hashkey.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Hotcoin](../exchanges/hotcoin.md#measured) · 현물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [HTX](../exchanges/htx.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [HTX](../exchanges/htx.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Hyperliquid](../exchanges/hyperliquid.md#measured) · 현물 · 2026-12-23 | 100.0 | – | – | – | – | – | – | – | – |
| [Hyperliquid](../exchanges/hyperliquid.md#measured) · 선물 · 2026-12-28 | 66.9 | – | – | – | – | – | – | – | – |
| [Independent Reserve](../exchanges/indepres.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Indodax](../exchanges/indodax.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Korbit](../exchanges/korbit.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Kraken](../exchanges/kraken.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Kraken](../exchanges/kraken.md#measured) · 선물 · unified · 2026-12-30 | 68.3 | – | – | – | – | – | – | – | – |
| [Kraken](../exchanges/kraken.md#measured) · 선물 · v1 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [KuCoin](../exchanges/kucoin.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [KuCoin](../exchanges/kucoin.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [LBank](../exchanges/lbank.md#measured) · 현물 · v3 · 2026-12-30 | 65.6 | – | – | 100% | 24% | 11% | 8.9% | – | – |
| [Lighter](../exchanges/lighter.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [MAX](../exchanges/max.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [MEXC](../exchanges/mexc.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [MEXC](../exchanges/mexc.md#measured) · 선물 · 2026-12-29 | 67.0 | – | – | – | – | – | – | – | – |
| [NDAX](../exchanges/ndax.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [OKX](../exchanges/okx.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [OKX](../exchanges/okx.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [One Trading](../exchanges/onetrading.md#measured) · 현물 · 2026-12-31 | 4.45 | – | – | – | – | – | – | – | – |
| [One Trading](../exchanges/onetrading.md#measured) · 선물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Orderly](../exchanges/orderly.md#measured) · 선물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Pacifica](../exchanges/pacifica.md#measured) · 선물 · 2026-12-31 | 100.0 | – | – | – | – | – | – | – | – |
| [Phemex](../exchanges/phemex.md#measured) · 현물 · 2026-12-27 | 100.0 | – | – | – | – | – | – | – | – |
| [Phemex](../exchanges/phemex.md#measured) · 선물 · 2026-12-27 | 100.0 | – | – | – | – | – | – | – | – |
| [Pionex](../exchanges/pionex.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Poloniex](../exchanges/poloniex.md#measured) · 현물 · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [Polymarket](../exchanges/polymarket.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Tokocrypto](../exchanges/tokocrypto.md#measured) · 현물 · 2026-12-29 | 100.0 | – | – | – | – | – | – | – | – |
| [Toobit](../exchanges/toobit.md#measured) · 현물 · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [Upbit](../exchanges/upbit.md#measured) · 현물 · 2026-12-29 | 100.0 | 34% | 11% | 100% | 10% | 2.0% | 1.7% | 1.7% | 20배 |
| [WazirX](../exchanges/wazirx.md#measured) · 현물 · 2026-12-31 | 98.1 | – | – | – | – | – | – | – | – |
| [WEEX](../exchanges/weex.md#measured) · 선물 · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [WhiteBIT](../exchanges/whitebit.md#measured) · 현물 · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
| [WhiteBIT](../exchanges/whitebit.md#measured) · 선물 · 2026-12-28 | 100.0 | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 어떻게 최신으로 유지하나 {#how}

프로그램이나 기준 자료가 바뀔 때 사람이 전체를 다시 재지 않습니다. 예약 작업이 한 시간에 한 번, 정해진 시간만큼만 잽니다.

- **무엇을 재나:** [기준 자료](samples.md) 파일 하나를 통째로 레벨 1~5로 압축하고, 다시 읽어 SHA-256이 원본과 같은지 확인합니다. 같지
  않으면 실패로 기록하고 표에는 넣지 않습니다. 모든 자료를 모든 레벨로 잽니다.
- **순서:** 한 번도 재지 않은 것이 먼저, 그다음은 잰 지 가장 오래된 것부터입니다. 레벨 1~4를 모두 마친 뒤에 레벨 5를 잽니다. 레벨 5는
  압축이 아주 느려서 한 번 실행에 한두 개씩, 여러 날에 걸쳐 채워집니다. 그동안 새로 잴 레벨 1~4가 생기면 그것을 먼저 잽니다.
- **언제 다시 재나:** 자료가 새로 생기거나 바뀌면(`samples.json`의 SHA-256이 달라지면) 그 자료의 모든 레벨을 다시 잽니다. 프로그램이
  바뀌면 그 자료를 다르게 압축하게 된 레벨만 다시 잽니다. 이것은 아카이브에 적힌 인코더 기록(`inspect`의 `recipe_status`)으로 먼저 보고,
  그것으로 알 수 없으면 자료의 앞 8 MiB를 압축해 크기가 달라졌는지 봅니다. 달라지지 않았으면 앞서 잰 값이 그대로 남습니다.
- **Parquet과 zstd:** 같은 줄을 Parquet(snappy, zstd 3)과 zstd -19로 저장한 크기입니다. 자료의 내용에만 달려 있으므로 자료가 바뀔 때
  한 번만 잽니다. Parquet은 pyarrow로 쓰고, 받은 시각은 정수, 나머지 봉투와 메시지는 글자 칸으로 넣습니다. 압축 방식만 정하고 나머지는
  기본값입니다. 두 Parquet 파일에서 원래 줄이 그대로 나오는지 확인합니다. 시간과 메모리는 재지 않습니다.
- **"잰 버전 (빌드 날짜)"의 뜻:** 그 줄의 값을 잰 프로그램의 버전과 그 프로그램을 빌드한 날입니다. 같은 버전 이름으로 빌드가 여러 번
  나올 수 있어 날짜로 구별합니다. 그 뒤 빌드에서 그 자료의 압축 결과가 달라지지 않았으면 줄은 그대로 남습니다. 그래서 한 표에 버전이 다른
  줄이 함께 있을 수 있고, 크기는 모두 지금 프로그램에도 맞습니다. 속도와 메모리는 잰 때의 값입니다.
- **재는 방법:** 압축은 스레드 2개(`-j 2`), 읽기는 `read --raw` 스레드 1개입니다. 속도는 CPU 1초에 처리한 원본의 MB이고, 메모리는 가장
  많이 쓴 순간의 값입니다. 파일을 읽고 쓰는 시간이 들어 있습니다. 다른 작업도 함께 도는 PC에서 재므로 속도는 대략의 값입니다.
- **중지와 다시 시작:** [통합 허브](../integration/hub.md)의 "압축 측정" 화면에서 작업을 중지할 수 있습니다. 재던 것 하나를 마치고 멈추며,
  다시 시작을 누를 때까지 멈춰 있습니다. 같은 화면에서 자료를 골라 다시 재게 하거나, 전부를 오래된 순으로 다시 재게 할 수 있습니다.
- **잰 값 전체:** [`benchmarks.json`](https://github.com/onmylife/wsvault/blob/main/docs/reference/benchmarks.json)에 자료와 레벨마다 크기, 압축·읽기에 걸린 시간과 CPU 시간, 메모리, 줄 수, 잰 버전과
  빌드 날짜, 잰 때(UTC)가 있고, 자료마다 Parquet과 zstd 크기가 있습니다.
- 프로그램을 고친 뒤 빠르게 확인하려면 저장소의 `scripts/bench/auto.py guard`를 씁니다. 성격이 다른 자료 12개의 앞 8 MiB를 레벨 3, 4로
  압축해, 전보다 커진 것과 되읽기가 틀린 것을 알려 줍니다.

## 알아 둘 점

- **스레드는 레벨 3부터 효과가 큽니다.** 레벨 1, 2는 스레드를 늘려도 거의 그대로입니다. 블록을 압축한 뒤 파일 목차를 만드는 단계가 스레드
  하나로 돌기 때문입니다.
- **스레드를 늘리면 메모리도 늘어납니다.** 메모리가 적은 장비에서는 `-j`를 낮추세요.
- 블록은 최대 128 MB라서, 블록 수보다 많은 스레드를 줘도 더 빨라지지 않습니다.
- 기준 자료는 블록이 한두 개입니다. 그래서 "체결만", "한 종목만" 읽어도 전체를 읽을 때와 시간이 비슷합니다. 큰 아카이브에서는 필요 없는
  블록을 건너뛰어 빨라집니다. [자료 찾고 읽기](../guide/reading.md)를 보세요.
- 파일 정보만 보는 `inspect`는 파일 끝의 카탈로그만 읽으므로 아카이브가 커져도 시간이 늘지 않습니다.
- 아카이브의 레벨을 바꿀 때 `pack --fast`는 레벨 3에서 올릴 때만 전체 재인코딩과 같은 크기를 냅니다. 레벨 1, 2에서 올릴 때는 전체
  재인코딩을 쓰세요. [압축 레벨](../guide/compression-levels.md)에 설명이 있습니다.
- 실시간 수집은 시장 상황에 따라 내용이 달라집니다. 다른 날의 자료로 재면 비율이 조금 달라집니다.

## 이 페이지에서 뺀 것

예전에는 사람이 한 번 재서 적은 표가 있었습니다. 다시 재지 않으면 낡기 때문에 모두 뺐고, 자동으로 재는 표만 남겼습니다. 뺀 것은 1시간
파일 다섯 개를 gzip · xz와 견준 표, 자료 종류(호가창, 체결 등)별 크기, 스레드 수별 CPU와 메모리, Parquet의 쓰기·읽기 시간과 메모리,
`--fast` 재압축 시간입니다. 예전 값은 저장소의 변경 기록에 남아 있습니다.
