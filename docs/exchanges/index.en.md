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

## Normalized (67)

T trade · B bbo · K ticker · O orderbook · D derivative · C candle · ¹ option trades only, as `option_trade` · ² downloaded historical candles only

| Exchange | Markets | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Upbit](upbit.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓ |
| [Bithumb](bithumb.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓² |
| [Binance](binance.md) | spot, perp, futures | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Coinone](coinone.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓² |
| [Korbit](korbit.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓² |
| [MEXC](mexc.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓² |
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
| [BitoPro](bitopro.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Bitkub](bitkub.md) | spot | ✓ | | ✓ | ✓ |  |  |
| [BTC Markets](btcmarkets.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [CoinDCX](coindcx.md) | spot | ✓ |  |  | ✓ |  |  |
| [BtcTurk](btcturk.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Foxbit](foxbit.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [BloFin](blofin.md) | perp | ✓ |  | ✓ | ✓ | ✓ | ✓ |
| [Lighter](lighter.md) | perp | ✓ |  |  | ✓ | ✓ |  |
| [Aster](aster.md) | perp | ✓ |  |  | ✓ | ✓ |  |
| [BitMart](bitmart.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Bitrue](bitrue.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Bitunix](bitunix.md) | perp | ✓ |  | ✓ | ✓ |  |  |
| [CoinEx](coinex.md) | spot, perp | ✓ |  |  | ✓ |  |  |
| [Coins.ph](coinsph.md) | spot | ✓ |  |  | ✓ |  |  |
| [DigiFinex](digifinex.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [HashKey](hashkey.md) | spot | ✓ |  |  | ✓ |  |  |
| [LBank](lbank.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [NDAX](ndax.md) | spot | ✓ |  |  | ✓ |  |  |
| [Orderly](orderly.md) | perp | ✓ |  |  | ✓ |  |  |
| [Pionex](pionex.md) | spot | ✓ |  |  | ✓ |  |  |
| [Poloniex](poloniex.md) | spot | ✓ |  | ✓ | ✓ |  |  |
| [Polymarket](polymarket.md) | spot | ✓ | ✓ |  | ✓ |  |  |
| [Toobit](toobit.md) | spot | ✓ |  |  | ✓ |  |  |
| [WEEX](weex.md) | perp | ✓ |  | ✓ | ✓ | ✓ |  |
| [edgeX](edgex.md) | perp | ✓ |  | ✓ | ✓ | ✓ |  |
| [Bullish](bullish.md) | spot, perp | ✓ |  | ✓ | ✓ | ✓ |  |
| [Extended](extended.md) | perp, spot | ✓ |  |  | ✓ | ✓ |  |
| [GRVT](grvt.md) | perp | ✓ |  | ✓ | ✓ | ✓ |  |
| [Pacifica](pacifica.md) | perp | ✓ |  |  | ✓ | ✓ |  |
| [ApeX Omni](apex.md) | perp | ✓ |  | ✓ | ✓ | ✓ |  |
| [BTSE](btse.md) | spot, perp | ✓ |  |  | ✓ |  |  |
| [Coinstore](coinstore.md) | spot | ✓ |  | ✓ | ✓ |  |  |

A ✓ means some channel of the exchange gives that record, not that every market does; each page lists the channels, the
field mapping and the known limits.

## Archive-only (0)

All 59 listed exchanges have parsers. Channel coverage varies by exchange.

Collect them with the [Collector spec](../guide/collector-spec.md) file names and envelope, and
their archives will be read as normalized once a parser is added — without re-packing for the
records, and with `pack ARCHIVE -o NEW` (no `-l`) to refresh the catalog.

## Coverage notes

- **Options:** Deribit option trades are [`option_trade`](../spec/canonical.md#option_trade)
  records, never `trade`. Option tickers and books, and other exchanges' options, are not normalized (raw rows kept losslessly).
- **The 16 exchanges added in 0.8.0** (Aster to WEEX) leave empty what was not confirmed. Where the taker side or the
  quantity is missing is in the [schema](../spec/canonical.md#new-venues).
- WebSocket rows of MEXC futures are not normalized (raw rows kept losslessly).
- What can be downloaded from where is in [Finding and reading data](../guide/reading.md).
- Inverse books retain contracts or USD sizes. See the [schema](../spec/canonical.md).
- Exchanges whose rows carry the market (OKX, Bybit, Bitget, Gate, KuCoin) can share one file
  across markets (`deriv` in the file name); each record has its own `market_type`.
