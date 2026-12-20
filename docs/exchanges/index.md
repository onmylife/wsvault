# 거래소

모든 거래소를 보관할 수 있습니다. 줄 단위 JSON이면 무엇이든 `pack`, `unpack`, `verify`가 무손실로 처리합니다.
**정규화** 거래소에는 파서도 있어서 `read`가 [Canonical 스키마](../spec/canonical.md) 레코드를 내고, 카탈로그에
심볼과 레코드 종류가 담깁니다. **보관 전용** 거래소도 똑같이 압축·복원되며, `read --raw`로 행을 읽을 수 있고
카탈로그에는 행 수, 시각, 커버리지가 담깁니다(`parser_version: 0`).

!!! note "아카이브에서 빠지는 행은 없습니다"
    각 거래소 페이지의 '정규화 미변환'은 `read`가 그 행으로 표준 레코드를 만들지 않는다는 뜻일 뿐입니다. `pack`은
    모든 원본 메시지를 100% 무손실로 저장하고, `unpack`과 `read --raw`가 바이트 단위로 그대로 복원합니다.

## 정규화 (43)

T trade · B bbo · K ticker · O orderbook · D derivative · C candle · ¹ 옵션은 체결만, `option_trade`로

| 거래소 | 시장 | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [업비트 Upbit](upbit.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓ |
| [빗썸 Bithumb](bithumb.md) | spot | ✓ | ✓ | ✓ | ✓ | | |
| [바이낸스 Binance](binance.md) | spot, perp, futures | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [코인원 Coinone](coinone.md) | spot | ✓ | ✓ | ✓ | ✓ | | |
| [코빗 Korbit](korbit.md) | spot | ✓ | ✓ | ✓ | ✓ | | |
| [MEXC](mexc.md) | spot | ✓ | ✓ | ✓ | ✓ | | |
| [Hyperliquid](hyperliquid.md) | perp, spot | ✓ | ✓ | | ✓ | ✓ | ✓ |
| [OKX](okx.md) | spot, perp, futures | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Bybit](bybit.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Bitget](bitget.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Gate](gate.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Coinbase](coinbase.md) | spot | ✓ | | ✓ | ✓ | | ✓ |
| [Kraken](kraken.md) | spot, perp | ✓ | | ✓ | ✓ | ✓ | ✓ |
| [KuCoin](kucoin.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [HTX](htx.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Bitfinex](bitfinex.md) | spot, perp | ✓ | | ✓ | ✓ | ✓ | ✓ |
| [Bitstamp](bitstamp.md) | spot | ✓ | | | ✓ | | |
| [Crypto.com](cryptocom.md) | spot, perp | ✓ | | ✓ | ✓ | ✓ | ✓ |
| [Deribit](deribit.md) | perp, option¹ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [BingX](bingx.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [dYdX v4](dydx.md) | perp | ✓ | | | ✓ | ✓ | ✓ |
| [Gemini](gemini.md) | spot | ✓ | | | ✓ | | ✓ |
| [Phemex](phemex.md) | spot, perp | ✓ | | ✓ | ✓ | ✓ | ✓ |
| [WhiteBIT](whitebit.md) | spot, perp | ✓ | ✓ | ✓ | ✓ | | |
| [Backpack](backpack.md) | spot, perp | ✓ | ✓ | | ✓ | ✓ | ✓ |
| [Bitso](bitso.md) | spot | ✓ | | | ✓ | | |
| [Bitvavo](bitvavo.md) | spot | ✓ | | ✓ | ✓ | | ✓ |
| [Coincheck](coincheck.md) | spot | ✓ | | | ✓ | | |
| [Independent Reserve](indepres.md) | spot | ✓ | | | | | |
| [Indodax](indodax.md) | spot | ✓ | | | ✓ | | |
| [MAX](max.md) | spot | ✓ | | ✓ | ✓ | | ✓ |
| [Tokocrypto](tokocrypto.md) | spot | ✓ | | ✓ | ✓ | | |
| [bitFlyer](bitflyer.md) | spot, perp | ✓ |  | ✓ | ✓ |  |  |
| [GMO Coin](gmocoin.md) | spot, perp | ✓ |  | ✓ | ✓ |  |  |
| [bitbank](bitbank.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [BitoPro](bitopro.md) | spot |  |  |  | ✓ |  |  |
| [Bitkub](bitkub.md) | spot | ✓ | ✓ | ✓ |  |  |  |
| [BTC Markets](btcmarkets.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [CoinDCX](coindcx.md) | spot | ✓ |  |  | ✓ |  |  |
| [BtcTurk](btcturk.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Foxbit](foxbit.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [BloFin](blofin.md) | perp | ✓ |  | ✓ | ✓ | ✓ | ✓ |
| [Lighter](lighter.md) | perp | ✓ |  |  | ✓ | ✓ |  |

✓는 그 거래소의 어떤 채널이 해당 레코드를 만든다는 뜻입니다. 거래소별 페이지에 채널, 필드 매핑, 알려진
한계가 있습니다.

## 보관 전용 (0)

목록의 43곳 모두 파서가 있습니다. 거래소별 지원 채널은 위 표를 참고하세요.

[수집기 규격](../guide/collector-spec.md)의 파일 이름과 봉투로 수집해 두면, 파서가 추가되는 순간 그 아카이브를
정규화 거래소처럼 읽을 수 있습니다. 레코드를 읽는 데는 다시 압축할 필요가 없고, 카탈로그를 갱신하려면
`pack ARCHIVE -o NEW`(`-l` 없이)를 실행합니다.

## 지원 범위 참고

- **옵션:** Deribit 옵션 체결은 `trade`가 아닌 [`option_trade`](../spec/canonical.md#option_trade) 레코드입니다.
  옵션 티커·호가창과 다른 거래소의 옵션은 정규화 미변환입니다(원본 무손실 저장).
- 인버스 호가는 원계약 수 또는 USD 수량을 보존합니다. [스키마](../spec/canonical.md) 참고.
- 행에 시장이 드러나는 거래소(OKX, Bybit, Bitget, Gate, KuCoin)는 여러 시장을 한 파일에 담을 수 있으며(파일
  이름에 `deriv`), 레코드마다 자기 `market_type`을 가집니다.
