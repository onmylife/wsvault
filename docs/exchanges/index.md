# 거래소

모든 거래소를 보관할 수 있습니다. 줄 단위 JSON이면 무엇이든 `pack`, `unpack`, `verify`가 무손실로 처리합니다.
**정규화** 거래소에는 파서도 있어서 `read`가 [Canonical 스키마](../spec/canonical.md) 레코드를 내고, 카탈로그에
심볼과 레코드 종류가 담깁니다. **보관 전용** 거래소도 똑같이 압축·복원되며, `read --raw`로 행을 읽을 수 있고
카탈로그에는 행 수, 시각, 커버리지가 담깁니다(`parser_version: 0`).

!!! note "아카이브에서 빠지는 행은 없습니다"
    각 거래소 페이지의 '정규화 미변환'은 `read`가 그 행으로 표준 레코드를 만들지 않는다는 뜻일 뿐입니다. `pack`은
    모든 원본 메시지를 100% 무손실로 저장하고, `unpack`과 `read --raw`가 바이트 단위로 그대로 복원합니다.

## 정규화 (74)

같은 74곳을 세 가지로 나눠 싣습니다: [종류별](#by-kind) · [국가·지역별](#by-country) · [알파벳순](#a-z). 왼쪽 목록은 종류별 묶음을 따릅니다.

### 종류별 { #by-kind }

T trade · B bbo · K ticker · O orderbook · D derivative · C candle · ¹ 옵션은 체결만, `option_trade`로 · ² 내려받은 과거 캔들만

#### 한국 (4)

| 거래소 | 시장 | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [업비트 Upbit](upbit.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓ |
| [빗썸 Bithumb](bithumb.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓² |
| [코인원 Coinone](coinone.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓² |
| [코빗 Korbit](korbit.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓² |

#### 글로벌 · 현물과 선물 (16)

| 거래소 | 시장 | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Backpack](backpack.md) | spot, perp | ✓ | ✓ | | ✓ | ✓ | ✓ |
| [바이낸스 Binance](binance.md) | spot, perp, futures | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [BingX](bingx.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Bitfinex](bitfinex.md) | spot, perp | ✓ | | ✓ | ✓ | ✓ | ✓ |
| [Bitget](bitget.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [BTSE](btse.md) | spot, perp | ✓ |  |  | ✓ |  |  |
| [Bullish](bullish.md) | spot, perp | ✓ |  | ✓ | ✓ | ✓ |  |
| [Bybit](bybit.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [CoinEx](coinex.md) | spot, perp | ✓ |  |  | ✓ |  |  |
| [Crypto.com](cryptocom.md) | spot, perp | ✓ | | ✓ | ✓ | ✓ | ✓ |
| [Gate](gate.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [HTX](htx.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [KuCoin](kucoin.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [OKX](okx.md) | spot, perp, futures | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Phemex](phemex.md) | spot, perp | ✓ | | ✓ | ✓ | ✓ | ✓ |
| [WhiteBIT](whitebit.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | | |

#### 글로벌 · 현물 (11)

| 거래소 | 시장 | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [BitMart](bitmart.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Bitrue](bitrue.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Coinstore](coinstore.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [DigiFinex](digifinex.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [HashKey](hashkey.md) | spot | ✓ |  |  | ✓ |  |  |
| [Hotcoin](hotcoin.md) | spot | ✓ |  |  | ✓ |  |  |
| [LBank](lbank.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [MEXC](mexc.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓² |
| [Pionex](pionex.md) | spot | ✓ |  |  | ✓ |  |  |
| [Poloniex](poloniex.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Toobit](toobit.md) | spot | ✓ |  |  | ✓ |  |  |

#### 글로벌 · 선물과 옵션 (4)

| 거래소 | 시장 | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Bitunix](bitunix.md) | perp | ✓ |  | ✓ | ✓ |  |  |
| [BloFin](blofin.md) | perp | ✓ |  | ✓ | ✓ | ✓ | ✓ |
| [Deribit](deribit.md) | perp, option¹ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [WEEX](weex.md) | perp | ✓ |  | ✓ | ✓ | ✓ |  |

#### 국가·지역 거래소 (27)

| 거래소 | 시장 | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Binance.US](binanceus.md) | spot | ✓ |  |  | ✓ |  |  |
| [bitbank](bitbank.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [bitFlyer](bitflyer.md) | spot, perp | ✓ |  | ✓ | ✓ |  |  |
| [Bitkub](bitkub.md) | spot | ✓ | | ✓ | ✓ |  |  |
| [BitoPro](bitopro.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Bitso](bitso.md) | spot | ✓ | | | ✓ | | |
| [Bitstamp](bitstamp.md) | spot | ✓ | | | ✓ | | |
| [BitTrade](bittrade.md) | spot | ✓ | ✓ |  | ✓ |  |  |
| [Bitvavo](bitvavo.md) | spot | ✓ | | ✓ | ✓ | | ✓ |
| [BTC Markets](btcmarkets.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [BtcTurk](btcturk.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Coinbase](coinbase.md) | spot | ✓ | | ✓ | ✓ | | ✓ |
| [Coincheck](coincheck.md) | spot | ✓ | | | ✓ | | |
| [CoinDCX](coindcx.md) | spot | ✓ |  |  | ✓ |  |  |
| [Coins.ph](coinsph.md) | spot | ✓ |  |  | ✓ |  |  |
| [Foxbit](foxbit.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Gemini](gemini.md) | spot | ✓ | | | ✓ | | ✓ |
| [GMO Coin](gmocoin.md) | spot, perp | ✓ |  | ✓ | ✓ |  |  |
| [Independent Reserve](indepres.md) | spot | ✓ | | | | | |
| [Indodax](indodax.md) | spot | ✓ | | | ✓ | | |
| [Kraken](kraken.md) | spot, perp | ✓ | | ✓ | ✓ | ✓ | ✓ |
| [MAX](max.md) | spot | ✓ | | ✓ | ✓ | | ✓ |
| [NDAX](ndax.md) | spot | ✓ |  |  | ✓ |  |  |
| [One Trading](onetrading.md) | spot, futures | ✓ | ✓ |  | ✓ |  |  |
| [Tokocrypto](tokocrypto.md) | spot | ✓ | | ✓ | ✓ | | |
| [WazirX](wazirx.md) | spot | ✓ | ✓ |  |  |  |  |
| [Zaif](zaif.md) | spot | ✓ | ✓ |  |  |  |  |

#### 온체인 (탈중앙) (11)

| 거래소 | 시장 | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Aevo](aevo.md) | perp, option | ✓ | ✓ |  | ✓ |  |  |
| [ApeX Omni](apex.md) | perp | ✓ |  | ✓ | ✓ | ✓ |  |
| [Aster](aster.md) | perp | ✓ |  |  | ✓ | ✓ |  |
| [dYdX v4](dydx.md) | perp | ✓ | | | ✓ | ✓ | ✓ |
| [edgeX](edgex.md) | perp | ✓ |  | ✓ | ✓ | ✓ |  |
| [Extended](extended.md) | perp, spot | ✓ |  |  | ✓ | ✓ |  |
| [GRVT](grvt.md) | perp | ✓ |  | ✓ | ✓ | ✓ |  |
| [Hyperliquid](hyperliquid.md) | perp, spot | ✓ | ✓ | | ✓ | ✓ | ✓ |
| [Lighter](lighter.md) | perp | ✓ |  |  | ✓ | ✓ |  |
| [Orderly](orderly.md) | perp | ✓ |  |  | ✓ |  |  |
| [Pacifica](pacifica.md) | perp | ✓ |  |  | ✓ | ✓ |  |

#### 예측 시장 (1)

| 거래소 | 시장 | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Polymarket](polymarket.md) | spot | ✓ | ✓ |  | ✓ |  |  |

✓는 그 거래소의 어떤 채널이 해당 레코드를 만든다는 뜻입니다. 모든 시장에서 된다는 뜻은 아닙니다. 거래소별 페이지에 채널, 필드 매핑, 알려진
한계가 있습니다.

### 국가·지역별 { #by-country }

주로 그 나라 통화로 거래하는 거래소를 그 나라에 넣었습니다. 여러 나라에 같은 서비스를 하는 곳은 글로벌, 체인 위에서 도는 곳은 온체인입니다.

| 국가·지역 | 거래소 |
|---|---|
| 한국 | [업비트 Upbit](upbit.md) · [빗썸 Bithumb](bithumb.md) · [코인원 Coinone](coinone.md) · [코빗 Korbit](korbit.md) |
| 일본 | [bitbank](bitbank.md) · [bitFlyer](bitflyer.md) · [BitTrade](bittrade.md) · [Coincheck](coincheck.md) · [GMO Coin](gmocoin.md) · [Zaif](zaif.md) |
| 대만 | [BitoPro](bitopro.md) · [MAX](max.md) |
| 인도네시아 | [Indodax](indodax.md) · [Tokocrypto](tokocrypto.md) |
| 태국 | [Bitkub](bitkub.md) |
| 필리핀 | [Coins.ph](coinsph.md) |
| 인도 | [CoinDCX](coindcx.md) · [WazirX](wazirx.md) |
| 호주 | [BTC Markets](btcmarkets.md) · [Independent Reserve](indepres.md) |
| 튀르키예 | [BtcTurk](btcturk.md) |
| 유럽 | [Bitstamp](bitstamp.md) · [Bitvavo](bitvavo.md) · [One Trading](onetrading.md) |
| 미국 | [Binance.US](binanceus.md) · [Coinbase](coinbase.md) · [Gemini](gemini.md) · [Kraken](kraken.md) |
| 캐나다 | [NDAX](ndax.md) |
| 멕시코 | [Bitso](bitso.md) |
| 브라질 | [Foxbit](foxbit.md) |
| 글로벌 | [Backpack](backpack.md) · [바이낸스 Binance](binance.md) · [BingX](bingx.md) · [Bitfinex](bitfinex.md) · [Bitget](bitget.md) · [BitMart](bitmart.md) · [Bitrue](bitrue.md) · [Bitunix](bitunix.md) · [BloFin](blofin.md) · [BTSE](btse.md) · [Bullish](bullish.md) · [Bybit](bybit.md) · [CoinEx](coinex.md) · [Coinstore](coinstore.md) · [Crypto.com](cryptocom.md) · [Deribit](deribit.md) · [DigiFinex](digifinex.md) · [Gate](gate.md) · [HashKey](hashkey.md) · [Hotcoin](hotcoin.md) · [HTX](htx.md) · [KuCoin](kucoin.md) · [LBank](lbank.md) · [MEXC](mexc.md) · [OKX](okx.md) · [Phemex](phemex.md) · [Pionex](pionex.md) · [Poloniex](poloniex.md) · [Toobit](toobit.md) · [WEEX](weex.md) · [WhiteBIT](whitebit.md) |
| 온체인 | [Aevo](aevo.md) · [ApeX Omni](apex.md) · [Aster](aster.md) · [dYdX v4](dydx.md) · [edgeX](edgex.md) · [Extended](extended.md) · [GRVT](grvt.md) · [Hyperliquid](hyperliquid.md) · [Lighter](lighter.md) · [Orderly](orderly.md) · [Pacifica](pacifica.md) · [Polymarket](polymarket.md) |

### 알파벳순 { #a-z }

영문 이름 순서입니다.

| | 거래소 |
|---|---|
| **A** | [Aevo](aevo.md) · [ApeX Omni](apex.md) · [Aster](aster.md) |
| **B** | [Backpack](backpack.md) · [바이낸스 Binance](binance.md) · [Binance.US](binanceus.md) · [BingX](bingx.md) · [bitbank](bitbank.md) · [Bitfinex](bitfinex.md) · [bitFlyer](bitflyer.md) · [Bitget](bitget.md) · [빗썸 Bithumb](bithumb.md) · [Bitkub](bitkub.md) · [BitMart](bitmart.md) · [BitoPro](bitopro.md) · [Bitrue](bitrue.md) · [Bitso](bitso.md) · [Bitstamp](bitstamp.md) · [BitTrade](bittrade.md) · [Bitunix](bitunix.md) · [Bitvavo](bitvavo.md) · [BloFin](blofin.md) · [BTC Markets](btcmarkets.md) · [BtcTurk](btcturk.md) · [BTSE](btse.md) · [Bullish](bullish.md) · [Bybit](bybit.md) |
| **C** | [Coinbase](coinbase.md) · [Coincheck](coincheck.md) · [CoinDCX](coindcx.md) · [CoinEx](coinex.md) · [코인원 Coinone](coinone.md) · [Coins.ph](coinsph.md) · [Coinstore](coinstore.md) · [Crypto.com](cryptocom.md) |
| **D** | [Deribit](deribit.md) · [DigiFinex](digifinex.md) · [dYdX v4](dydx.md) |
| **E** | [edgeX](edgex.md) · [Extended](extended.md) |
| **F** | [Foxbit](foxbit.md) |
| **G** | [Gate](gate.md) · [Gemini](gemini.md) · [GMO Coin](gmocoin.md) · [GRVT](grvt.md) |
| **H** | [HashKey](hashkey.md) · [Hotcoin](hotcoin.md) · [HTX](htx.md) · [Hyperliquid](hyperliquid.md) |
| **I** | [Independent Reserve](indepres.md) · [Indodax](indodax.md) |
| **K** | [코빗 Korbit](korbit.md) · [Kraken](kraken.md) · [KuCoin](kucoin.md) |
| **L** | [LBank](lbank.md) · [Lighter](lighter.md) |
| **M** | [MAX](max.md) · [MEXC](mexc.md) |
| **N** | [NDAX](ndax.md) |
| **O** | [OKX](okx.md) · [One Trading](onetrading.md) · [Orderly](orderly.md) |
| **P** | [Pacifica](pacifica.md) · [Phemex](phemex.md) · [Pionex](pionex.md) · [Poloniex](poloniex.md) · [Polymarket](polymarket.md) |
| **T** | [Tokocrypto](tokocrypto.md) · [Toobit](toobit.md) |
| **U** | [업비트 Upbit](upbit.md) |
| **W** | [WazirX](wazirx.md) · [WEEX](weex.md) · [WhiteBIT](whitebit.md) |
| **Z** | [Zaif](zaif.md) |

## 보관 전용 (0)

목록의 59곳 모두 파서가 있습니다. 거래소별 지원 채널은 위 표를 참고하세요.

[수집기 규격](../guide/collector-spec.md)의 파일 이름과 봉투로 수집해 두면, 파서가 추가되는 순간 그 아카이브를
정규화 거래소처럼 읽을 수 있습니다. 레코드를 읽는 데는 다시 압축할 필요가 없고, 카탈로그를 갱신하려면
`pack ARCHIVE -o NEW`(`-l` 없이)를 실행합니다.

## 지원 범위 참고

- **옵션:** Deribit 옵션 체결은 `trade`가 아닌 [`option_trade`](../spec/canonical.md#option_trade) 레코드입니다.
  옵션 티커·호가창과 다른 거래소의 옵션은 정규화 미변환입니다(원본 무손실 저장).
- **0.8.0에 더한 16곳**(Aster, BitMart, Bitrue, Bitunix, CoinEx, Coins.ph, DigiFinex, HashKey, LBank, NDAX, Orderly, Pionex, Poloniex, Polymarket, Toobit, WEEX)은 확인하지 못한 값을 비워 둡니다. 체결 방향이나 수량이 없는 곳은
  [스키마](../spec/canonical.md#new-venues)에 있습니다.
- MEXC 선물의 수량은 계약 수입니다(`raw_contracts`, `qty_contracts`). 계약 하나의 크기는 메시지에 없습니다.
- 어디서 무엇을 내려받을 수 있는지는 [자료 찾고 읽기](../guide/reading.md)에 있습니다.
- 인버스 호가는 원계약 수 또는 USD 수량을 보존합니다. [스키마](../spec/canonical.md) 참고.
- 행에 시장이 드러나는 거래소(OKX, Bybit, Bitget, Gate, KuCoin)는 여러 시장을 한 파일에 담을 수 있으며(파일
  이름에 `deriv`), 레코드마다 자기 `market_type`을 가집니다.
