# Charts and history

Past data can be downloaded from 19 exchanges: candles (charts) from 18, four of which also give files such as trades or order books, and only trades from LBank. Live collection is under [Exchanges](../exchanges/index.md).

| Exchange | Markets | Candles | Other files | Daily candles stored at |
|---|---|---|---|---:|
| [Upbit](upbit.md) | spot | `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M`, `1y` | — | 7.1% |
| [Bithumb](bithumb.md) | spot | `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | — | 9.2% |
| [Coinone](coinone.md) | spot | `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | — | 10.2% |
| [Korbit](korbit.md) | spot | `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | — | 12.0% |
| [Binance](binance.md) | spot, perpetual futures | `1m`, `5m`, `15m`, `1h`, `4h`, `1d`, `1w`, `1M` | trades | 52.5% (zip) |
| [BingX](bingx.md) | perpetual futures | `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | — | 11.9% |
| [Bitfinex](bitfinex.md) | spot, perpetual futures | `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | — | 24.6% |
| [Bitget](bitget.md) | spot, perpetual futures | `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | — | 17.6% |
| [Bybit](bybit.md) | spot, perpetual futures | `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | order book, trades | 20.4% |
| [Gate](gate.md) | spot, perpetual futures | `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | order book, trades, funding rate, mark price | 18.8% |
| [HTX](htx.md) | spot, perpetual futures | `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | — | 16.3% |
| [KuCoin](kucoin.md) | spot, perpetual futures | `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | — | 22.8% |
| [OKX](okx.md) | spot, perpetual futures | `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | order book | 18.8% |
| [LBank](lbank.md) | spot | — | trades | — |
| [MEXC](mexc.md) | spot, perpetual futures | `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | — | 17.8% |
| [Deribit](deribit.md) | perpetual futures | `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d` | — | 28.2% |
| [Coinbase](coinbase.md) | spot | `1m`, `5m`, `15m`, `1h`, `1d` | — | 19.0% |
| [Kraken](kraken.md) | spot | `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | — | 14.7% |
| [Hyperliquid](hyperliquid.md) | perpetual futures | `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | — | 11.3% |

- Korean and US stocks are collected by asking every day, not as files or downloaded candles: see [Stocks (Namuh Securities)](namuh.md).
- The ratio is the stored size at level 4 over the size received, for the daily candles of every symbol. Only for Binance the received files are already zipped.
- Binance 1-minute candles: 109.73 GB of zips are kept in 34.12 GB (spot 28.5%, perpetual 37.6%).
- Daily candles shrink least and 1-minute candles most.
- BitMEX has files to download, but wsvault does not have them switched on yet.
- For an exchange that is not in the table there is no download of past data. What little some of them offer is under "History" on their exchange page.
- When fewer candles came than the period has room for, the count and the first and last time are shown: the symbol was not listed yet, there were no trades, or the exchange no longer keeps them.
- The first trading day of each symbol is known beforehand, so candle downloads do not ask an exchange for the time before a listing. See [listing periods](#listing-periods).
- A refusal (429 or 418) stops the download at once. The pause between requests is kept for each exchange.
- The time of a candle record is when the candle begins. The hour at which a day begins differs between exchanges: see each page.

## Listing periods {#listing-periods}

wsvault comes with a table of the first day each symbol has candles for and, if trading ended, the last one. Candle downloads go by it and do not ask for days outside. Files of trades and order books do not use it, because for some symbols they begin months before the candles.

```bash
# Show the table
wsvault library periods upbit --symbol BTC

# Ask the exchange for the first day of new symbols, and which symbols ended
wsvault library periods upbit --refresh
```

- The first day is that of the oldest candle the exchange really gives, not the date in its market list. The two can differ: OKX lists `CRV-USDT` since 2021-01-22, but has candles from 2020-08-15. The stock tokens of Bitget opened in 2026 and come with the candles of their shares, some from 2007.
- A symbol that is not in the table is asked for the whole period you want.
- Candles that are requested page by page are asked from 31 days before the first day. If an older candle comes, the table is corrected and you are told.
- Days after the last check are asked even for a symbol that ended, because it may be listed again.
- What is learned is kept in the library's catalog. The hub console shows the table under "Find data → Market data → Listing periods", by exchange and symbol.
- `--refresh --again` asks for every symbol again. That takes more than an hour for exchanges with many symbols.
