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

## Normalized (32)

T trade · B bbo · K ticker · O orderbook · D derivative · C candle · ¹ option trades only, as `option_trade`

| Exchange | Markets | T | B | K | O | D | C |
|---|---|---|---|---|---|---|---|
| [Upbit](upbit.md) | spot | ✓ | ✓ | ✓ | ✓ | | ✓ |
| [Bithumb](bithumb.md) | spot | ✓ | ✓ | ✓ | ✓ | | |
| [Binance](binance.md) | spot, perp, futures | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Coinone](coinone.md) | spot | ✓ | ✓ | ✓ | ✓ | | |
| [Korbit](korbit.md) | spot | ✓ | ✓ | ✓ | ✓ | | |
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

A ✓ means some channel of the exchange gives that record; each page lists the channels, the
field mapping and the known limits.

## Archive-only (11)

| Exchange | Exchange | Exchange | Exchange |
|---|---|---|---|
| bitFlyer (`bitflyer`) | GMO Coin (`gmocoin`) | BitoPro (`bitopro`) | Bitkub (`bitkub`) |
| BTC Markets (`btcmarkets`) | BtcTurk (`btcturk`) | Foxbit (`foxbit`) | Lighter (`lighter`) |
| BloFin (`blofin`) | bitbank (`bitbank`) | CoinDCX (`coindcx`) | |

Collect them with the [Collector spec](../guide/collector-spec.md) file names and envelope, and
their archives will be read as normalized once a parser is added — without re-packing for the
records, and with `pack ARCHIVE -o NEW` (no `-l`) to refresh the catalog.

## Coverage notes

- **Options:** Deribit option trades are [`option_trade`](../spec/canonical.md#option_trade)
  records, never `trade`. Option tickers and books, and other exchanges' options, are not normalized (raw rows kept losslessly).
- **Inverse contracts** (sizes in USD) give trades with `quote_qty`; their order books are not
  normalized (raw rows kept losslessly). See [No-guess mapping](../spec/canonical.md#no-guess-mapping).
- Exchanges whose rows carry the market (OKX, Bybit, Bitget, Gate, KuCoin) can share one file
  across markets (`deriv` in the file name); each record has its own `market_type`.
