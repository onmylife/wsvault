# Exchanges

Every exchange can be archived: `pack`, `unpack` and `verify` are lossless for any line-based
JSON. **Normalized** exchanges also have a parser, so `read` gives
[Canonical schema](../spec/canonical.md) records and the catalog lists their symbols and record
kinds. **Archive-only** exchanges are packed and restored the same way; `read --raw` gives their
rows and the catalog their rows, times and coverage (`parser_version: 0`).

!!! note "Nothing is left out of an archive"
    On every exchange page, "not normalized" means only that `read` makes no canonical record of
    those rows. `pack` stores every original message 100% losslessly, and `unpack` and `read --raw`
    restore it byte for byte.

## Normalized (74)

The same 74 exchanges are listed three ways: [by kind](#by-kind) · [by country or region](#by-country) · [A to Z](#a-z). The list on the left follows the groups by kind.

### By kind { #by-kind }

T trade · B bbo · K ticker · O orderbook · D derivative · C candle · ¹ option trades only, as `option_trade` · ² downloaded historical candles only

#### Korea (4)

| Exchange | Markets | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Upbit](upbit.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓ |
| [Bithumb](bithumb.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓² |
| [Coinone](coinone.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓² |
| [Korbit](korbit.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓² |

#### Global · spot and derivatives (16)

| Exchange | Markets | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Backpack](backpack.md) | spot, perp | ✓ | ✓ | | ✓ | ✓ | ✓ |
| [Binance](binance.md) | spot, perp, futures | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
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

#### Global · spot (11)

| Exchange | Markets | T | B | K | O | D | C |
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

#### Global · derivatives (4)

| Exchange | Markets | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Bitunix](bitunix.md) | perp | ✓ |  | ✓ | ✓ |  |  |
| [BloFin](blofin.md) | perp | ✓ |  | ✓ | ✓ | ✓ | ✓ |
| [Deribit](deribit.md) | perp, option¹ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [WEEX](weex.md) | perp | ✓ |  | ✓ | ✓ | ✓ |  |

#### National and regional (27)

| Exchange | Markets | T | B | K | O | D | C |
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

#### On-chain (11)

| Exchange | Markets | T | B | K | O | D | C |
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

#### Prediction markets (1)

| Exchange | Markets | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Polymarket](polymarket.md) | spot | ✓ | ✓ |  | ✓ |  |  |

A ✓ means some channel of the exchange gives that record, not that every market does; each page lists the channels, the
field mapping and the known limits.

### By country or region { #by-country }

An exchange that trades mainly in a country's own currency is listed under that country. One that offers the same service across countries is Global, and one that runs on a chain is On-chain.

| Country or region | Exchanges |
|---|---|
| Korea | [Upbit](upbit.md) · [Bithumb](bithumb.md) · [Coinone](coinone.md) · [Korbit](korbit.md) |
| Japan | [bitbank](bitbank.md) · [bitFlyer](bitflyer.md) · [BitTrade](bittrade.md) · [Coincheck](coincheck.md) · [GMO Coin](gmocoin.md) · [Zaif](zaif.md) |
| Taiwan | [BitoPro](bitopro.md) · [MAX](max.md) |
| Indonesia | [Indodax](indodax.md) · [Tokocrypto](tokocrypto.md) |
| Thailand | [Bitkub](bitkub.md) |
| Philippines | [Coins.ph](coinsph.md) |
| India | [CoinDCX](coindcx.md) · [WazirX](wazirx.md) |
| Australia | [BTC Markets](btcmarkets.md) · [Independent Reserve](indepres.md) |
| Türkiye | [BtcTurk](btcturk.md) |
| Europe | [Bitstamp](bitstamp.md) · [Bitvavo](bitvavo.md) · [One Trading](onetrading.md) |
| United States | [Binance.US](binanceus.md) · [Coinbase](coinbase.md) · [Gemini](gemini.md) · [Kraken](kraken.md) |
| Canada | [NDAX](ndax.md) |
| Mexico | [Bitso](bitso.md) |
| Brazil | [Foxbit](foxbit.md) |
| Global | [Backpack](backpack.md) · [Binance](binance.md) · [BingX](bingx.md) · [Bitfinex](bitfinex.md) · [Bitget](bitget.md) · [BitMart](bitmart.md) · [Bitrue](bitrue.md) · [Bitunix](bitunix.md) · [BloFin](blofin.md) · [BTSE](btse.md) · [Bullish](bullish.md) · [Bybit](bybit.md) · [CoinEx](coinex.md) · [Coinstore](coinstore.md) · [Crypto.com](cryptocom.md) · [Deribit](deribit.md) · [DigiFinex](digifinex.md) · [Gate](gate.md) · [HashKey](hashkey.md) · [Hotcoin](hotcoin.md) · [HTX](htx.md) · [KuCoin](kucoin.md) · [LBank](lbank.md) · [MEXC](mexc.md) · [OKX](okx.md) · [Phemex](phemex.md) · [Pionex](pionex.md) · [Poloniex](poloniex.md) · [Toobit](toobit.md) · [WEEX](weex.md) · [WhiteBIT](whitebit.md) |
| On-chain | [Aevo](aevo.md) · [ApeX Omni](apex.md) · [Aster](aster.md) · [dYdX v4](dydx.md) · [edgeX](edgex.md) · [Extended](extended.md) · [GRVT](grvt.md) · [Hyperliquid](hyperliquid.md) · [Lighter](lighter.md) · [Orderly](orderly.md) · [Pacifica](pacifica.md) · [Polymarket](polymarket.md) |

### A to Z { #a-z }

| | Exchanges |
|---|---|
| **A** | [Aevo](aevo.md) · [ApeX Omni](apex.md) · [Aster](aster.md) |
| **B** | [Backpack](backpack.md) · [Binance](binance.md) · [Binance.US](binanceus.md) · [BingX](bingx.md) · [bitbank](bitbank.md) · [Bitfinex](bitfinex.md) · [bitFlyer](bitflyer.md) · [Bitget](bitget.md) · [Bithumb](bithumb.md) · [Bitkub](bitkub.md) · [BitMart](bitmart.md) · [BitoPro](bitopro.md) · [Bitrue](bitrue.md) · [Bitso](bitso.md) · [Bitstamp](bitstamp.md) · [BitTrade](bittrade.md) · [Bitunix](bitunix.md) · [Bitvavo](bitvavo.md) · [BloFin](blofin.md) · [BTC Markets](btcmarkets.md) · [BtcTurk](btcturk.md) · [BTSE](btse.md) · [Bullish](bullish.md) · [Bybit](bybit.md) |
| **C** | [Coinbase](coinbase.md) · [Coincheck](coincheck.md) · [CoinDCX](coindcx.md) · [CoinEx](coinex.md) · [Coinone](coinone.md) · [Coins.ph](coinsph.md) · [Coinstore](coinstore.md) · [Crypto.com](cryptocom.md) |
| **D** | [Deribit](deribit.md) · [DigiFinex](digifinex.md) · [dYdX v4](dydx.md) |
| **E** | [edgeX](edgex.md) · [Extended](extended.md) |
| **F** | [Foxbit](foxbit.md) |
| **G** | [Gate](gate.md) · [Gemini](gemini.md) · [GMO Coin](gmocoin.md) · [GRVT](grvt.md) |
| **H** | [HashKey](hashkey.md) · [Hotcoin](hotcoin.md) · [HTX](htx.md) · [Hyperliquid](hyperliquid.md) |
| **I** | [Independent Reserve](indepres.md) · [Indodax](indodax.md) |
| **K** | [Korbit](korbit.md) · [Kraken](kraken.md) · [KuCoin](kucoin.md) |
| **L** | [LBank](lbank.md) · [Lighter](lighter.md) |
| **M** | [MAX](max.md) · [MEXC](mexc.md) |
| **N** | [NDAX](ndax.md) |
| **O** | [OKX](okx.md) · [One Trading](onetrading.md) · [Orderly](orderly.md) |
| **P** | [Pacifica](pacifica.md) · [Phemex](phemex.md) · [Pionex](pionex.md) · [Poloniex](poloniex.md) · [Polymarket](polymarket.md) |
| **T** | [Tokocrypto](tokocrypto.md) · [Toobit](toobit.md) |
| **U** | [Upbit](upbit.md) |
| **W** | [WazirX](wazirx.md) · [WEEX](weex.md) · [WhiteBIT](whitebit.md) |
| **Z** | [Zaif](zaif.md) |

## Archive-only (0)

All 59 listed exchanges have parsers. Channel coverage varies by exchange.

Collect them with the [Collector spec](../guide/collector-spec.md) file names and envelope, and
their archives will be read as normalized once a parser is added — without re-packing for the
records, and with `pack ARCHIVE -o NEW` (no `-l`) to refresh the catalog.

## Coverage notes

- **Options:** Deribit option trades are [`option_trade`](../spec/canonical.md#option_trade)
  records, never `trade`. Option tickers and books, and other exchanges' options, are not normalized (raw rows kept losslessly).
- **The 16 exchanges added in 0.8.0** (Aster, BitMart, Bitrue, Bitunix, CoinEx, Coins.ph, DigiFinex, HashKey, LBank, NDAX, Orderly, Pionex, Poloniex, Polymarket, Toobit, WEEX) leave empty what was not confirmed. Where the taker side or the
  quantity is missing is in the [schema](../spec/canonical.md#new-venues).
- MEXC futures quantities are contract counts (`raw_contracts`, `qty_contracts`); the size of a contract is not in the message.
- What can be downloaded from where is in [Finding and reading data](../guide/reading.md).
- Inverse books retain contracts or USD sizes. See the [schema](../spec/canonical.md).
- Exchanges whose rows carry the market (OKX, Bybit, Bitget, Gate, KuCoin) can share one file
  across markets (`deriv` in the file name); each record has its own `market_type`.
