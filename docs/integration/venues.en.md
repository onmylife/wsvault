# Venues and access

The 74 parsers include Kraken Futures under Kraken. A separate row describes that service. Implemented means a parser exists. Channel labels include logical parser names. Check the linked documentation before sending subscription messages.

Unverified or — indicates unknown access. Public access does not grant redistribution rights. Account and contract tiers require registration or a separate agreement. Only field names are listed.

| Venue | Category | Parser | Public | Free key | Paid key |
|---|---|---|---|---|---|
| [Upbit](../exchanges/upbit.md) | cex_spot | implemented | trade (ty), sid, ticker, orderbook, candle.1s, candle.1m · documented | — · unverified | — · unverified |
| [Bithumb](../exchanges/bithumb.md) | cex_spot | implemented | trade (stream trade), sid, ticker (stream ticker), orderbook (stream orderbook) · documented | — · unverified | — · unverified |
| [Binance](../exchanges/binance.md) | cex_spot | implemented | @aggTrade, @trade, a (aggTrade) / t (trade), @bookTicker, !miniTicker@arr, @depthN (partial book), @depth (diff), !markPrice@arr, @markPrice, @forceOrder, @kline_* · documented | USER_DATA · account · BINANCE_API_KEY, BINANCE_API_SECRET | — · unverified |
| [Coinone](../exchanges/coinone.md) | cex_spot | implemented | TRADE, id, TICKER, ORDERBOOK · documented | — · unverified | — · unverified |
| [Korbit](../exchanges/korbit.md) | cex_spot | implemented | trade, tradeId, ticker, orderbook · documented | — · unverified | — · unverified |
| [MEXC](../exchanges/mexc.md) | cex_spot | implemented | spot@public.aggre.deals.v3.api.pb (protobuf 314), field 5, —, spot@public.miniTicker(s) (309 / 310), spot@public.limit.depth.v3.api.pb@SYM@N (303) · documented | — · unverified | — · unverified |
| [Hyperliquid](../exchanges/hyperliquid.md) | dex_perp | implemented | trades, tid, bbo, l2Book, l2Book_REF, activeAssetCtx (perp), candle · documented | — · unverified | — · unverified |
| [OKX](../exchanges/okx.md) | cex_spot | implemented | trades, tradeId / ts, bbo-tbt, tickers, books5, books, books-l2-tbt, books50-l2-tbt, Inverse books, mark-price, index-tickers, funding-rate, open-interest, liquidation-orders, candle* · documented | orders, account · account · OKX_API_KEY, OKX_API_SECRET, OKX_PASSPHRASE | books50-l2-tbt, books-l2-tbt · VIP eligibility · OKX_API_KEY, OKX_API_SECRET, OKX_PASSPHRASE |
| [Bybit](../exchanges/bybit.md) | cex_spot | implemented | publicTrade, i / T, orderbook.1, tickers, orderbook.N (N &gt; 1), Inverse books, allLiquidation, kline.* · documented | order, execution, wallet · account · BYBIT_API_KEY, BYBIT_API_SECRET | — · unverified |
| [Bitget](../exchanges/bitget.md) | cex_spot | implemented | derivative, trade, books1, ticker, lastPr, bidPr bidSz, askPr askSz, open24h, high24h, low24h, books5, books15, books, candle* · documented | — · unverified | — · unverified |
| [Gate](../exchanges/gate.md) | cex_spot | implemented | spot.trades, futures.trades, id / create_time_ms, *.book_ticker, spot.tickers, futures.tickers, spot last, highest_bid, lowest_ask, high_24h, low_24h, base_volume, quote_volume, spot.order_book, futures.order_book, *.order_book_update, futures.public_liquidates, *.candlesticks · documented | spot.orders · account · GATE_API_KEY, GATE_API_SECRET | — · unverified |
| [Coinbase](../exchanges/coinbase.md) | cex_spot | implemented | Exchange feed match, last_match, Advanced Trade market_trades, Exchange feed ticker, Advanced Trade ticker, ticker_batch, price, last_size, best_bid _size, best_ask _size, Exchange feed snapshot / l2update, Advanced Trade l2_data, Advanced Trade candles · documented | user · account · CDP_API_KEY, CDP_PRIVATE_KEY | — · unverified |
| [Kraken](../exchanges/kraken.md) | cex_spot | implemented | derivative, spot trade, futures trade, trade_snapshot, trade_id (spot) / uid (futures), spot ticker, futures ticker, spot last, bid bid_qty, ask ask_qty, high, low, volume, spot book, futures book_snapshot / book, spot ohlc · documented | — · unverified | — · unverified |
| [KuCoin](../exchanges/kucoin.md) | cex_spot | implemented | /market/match, /contractMarket/execution, /market/ticker, /contractMarket/tickerV2, /market/snapshot, /contractMarket/snapshot, spot lastTradedPrice, buy, sell, open, high, low, vol, volValue, perp lastPrice, price24HoursBefore, highPrice, lowPrice, volume, turnover, /spotMarket/level2Depth5, 50, /contractMarket/level2Depth5, 50, /market/level2, /contractMarket/level2, /contract/instrument (mark.index.price, funding.rate), /market/candles, /contractMarket/limitCandle · documented | — · unverified | — · unverified |
| [HTX](../exchanges/htx.md) | cex_spot | implemented | market.*.trade.detail, market.*.bbo, market.*.ticker (spot), market.*.detail, lastPrice or close, bid, ask, open, high, low, market.*.depth.*, market.*.mbp.refresh.N, market.*.mark_price.*, market.*.index.*, notify funding_rate, liquidation_orders, market.*.kline.* · documented | — · unverified | — · unverified |
| [Bitfinex](../exchanges/bitfinex.md) | cex_spot | implemented | trades (te, snapshots), [ID, MTS, AMOUNT, PRICE], ticker, [BID, BID_SIZE, ASK, ASK_SIZE, CHANGE, _, LAST, VOLUME, HIGH, LOW], book, status deriv:*, status liq:global, candles · documented | — · unverified | — · unverified |
| [Bitstamp](../exchanges/bitstamp.md) | cex_spot | implemented | live_trades_* trade, order_book_* data, diff_order_book_* data · documented | — · unverified | — · unverified |
| [Crypto.com](../exchanges/cryptocom.md) | cex_spot | implemented | trade, ticker, book, mark, index, funding, estimatedfunding, candlestick · documented | — · unverified | — · unverified |
| [Deribit](../exchanges/deribit.md) | cex_perp | implemented | trades.INST.* (perps), quote.INST, ticker.INST.*, last_price, best_bid_price, best_ask_price (amounts on linear only), book.INST.* (linear), Inverse books, deribit_price_index.*, chart.trades.INST.N · documented | — · unverified | — · unverified |
| [BingX](../exchanges/bingx.md) | cex_spot | implemented | SYM@trade, SYM@bookTicker, SYM@ticker, c, L, B b, A a, o, h, l, v, q, SYM@depthN, SYM@markPrice, SYM@kline_*, perp [{o,h,l,c,v,T}], spot K{t,o,h,l,c,v,q,n} · documented | — · unverified | — · unverified |
| [dYdX v4](../exchanges/dydx.md) | dex_perp | implemented | v4_trades, v4_orderbook, v4_markets, v4_candles, startedAt / resolution / OHLC / baseTokenVolume / usdVolume / trades · documented | — · unverified | — · unverified |
| [Gemini](../exchanges/gemini.md) | cex_spot | implemented | trade, l2_updates, candles_*_updates, changes [MTS, OPEN, HIGH, LOW, CLOSE, VOLUME] · documented | — · unverified | — · unverified |
| [Phemex](../exchanges/phemex.md) | cex_spot | implemented | spot trades, perp trades_p, spot_market24h, perp_market24h_pack_p, lastRp, bidRp, askRp, openRp, highRp, lowRp, volumeRq, turnoverRv, spot book, perp orderbook_p, tick_p (.M&lt;SYM&gt;), markRp, indexRp, fundingRateRr, predFundingRateRr, spot kline, perp kline_p, [ts, interval, lastClose, open, high, low, close, volume, turnover] · documented | — · unverified | — · unverified |
| [WhiteBIT](../exchanges/whitebit.md) | cex_spot | implemented | trades_update, bookTicker_update, [time, msg time, market, update id, bid, bid qty, ask, ask qty], market_update (period 86400), last, open, high, low, volume, deal, depth_update · documented | — · unverified | — · unverified |
| [Backpack](../exchanges/backpack.md) | cex_spot | implemented | trade.&lt;symbol&gt;, bookTicker.&lt;symbol&gt;, depth.200ms.&lt;symbol&gt;, markPrice.&lt;symbol&gt;, openInterest.&lt;symbol&gt;, kline.1m.&lt;symbol&gt; · documented | — · unverified | — · unverified |
| [Bitso](../exchanges/bitso.md) | cex_spot | implemented | diff-orders, trades · documented | — · unverified | — · unverified |
| [Bitvavo](../exchanges/bitvavo.md) | cex_spot | implemented | trade, ticker24h, last, bid/bidSize, ask/askSize, open, high, low, book, candle · documented | — · unverified | — · unverified |
| [Coincheck](../exchanges/coincheck.md) | cex_spot | implemented | trade arrays [[..], ..], [&quot;btc_jpy&quot;,{&quot;bids&quot;,&quot;asks&quot;,&quot;last_update_at&quot;}] · documented | — · unverified | — · unverified |
| [Independent Reserve](../exchanges/indepres.md) | cex_spot | implemented | OrderCreated/Changed/Canceled, ticker-* Trade, TradeGuid / Price / Volume · documented | — · unverified | — · unverified |
| [Indodax](../exchanges/indodax.md) | cex_spot | implemented | market:trade-activity-&lt;pair&gt;, market:order-book-&lt;pair&gt; · documented | — · unverified | — · unverified |
| [MAX](../exchanges/max.md) | cex_spot | implemented | trade, no trade id: &lt;T&gt;_&lt;index in the message&gt;, ticker, book snapshot / update, kline · documented | — · unverified | — · unverified |
| [Tokocrypto](../exchanges/tokocrypto.md) | cex_spot | implemented | &lt;symbol&gt;@aggTrade, a / p / q / T, &lt;symbol&gt;@miniTicker, &lt;symbol&gt;@depth20@1000ms · documented | — · unverified | — · unverified |
| [bitFlyer](../exchanges/bitflyer.md) | cex_spot | implemented | lightning_executions_*, lightning_ticker_*, lightning_board_snapshot_*, lightning_board_* · documented | — · unverified | — · unverified |
| [GMO Coin](../exchanges/gmocoin.md) | cex_spot | implemented | trades, ticker, orderbooks · documented | — · unverified | — · unverified |
| [bitbank](../exchanges/bitbank.md) | cex_spot | implemented | transactions_*, ticker_*, depth_whole_*, depth_diff_* · documented | — · unverified | — · unverified |
| [BitoPro](../exchanges/bitopro.md) | cex_spot | implemented | ORDER_BOOK, TRADE, TICKER · documented | — · unverified | — · unverified |
| [Bitkub](../exchanges/bitkub.md) | cex_spot | implemented | market.trade.*, market.ticker.*, depthchanged · documented | — · unverified | — · unverified |
| [BTC Markets](../exchanges/btcmarkets.md) | cex_spot | implemented | trade, tick, orderbookUpdate · documented | — · unverified | — · unverified |
| [CoinDCX](../exchanges/coindcx.md) | cex_spot | implemented | new-trade, depth-snapshot, depth-update · documented | — · unverified | — · unverified |
| [BtcTurk](../exchanges/btcturk.md) | cex_spot | implemented | 421 / 422, 402, 431 · documented | — · unverified | — · unverified |
| [Foxbit](../exchanges/foxbit.md) | cex_spot | implemented | SubscribeTrades / TradeDataUpdateEvent, SubscribeLevel1 / Level1UpdateEvent, SubscribeLevel2 / Level2UpdateEvent · documented | — · unverified | — · unverified |
| [BloFin](../exchanges/blofin.md) | cex_perp | implemented | trades, tickers, books5, funding-rate, candle1m · documented | — · unverified | — · unverified |
| [Lighter](../exchanges/lighter.md) | dex_perp | implemented | trade, order_book, market_stats · documented | — · unverified | — · unverified |
| [Polymarket](../exchanges/polymarket.md) | prediction | implemented | book, last_trade_price · documented | user orders, user trades · account · API_KEY, SECRET, PASSPHRASE | — · unverified |
| [Chainlink Data Streams](https://docs.chain.link/data-streams/reference/overview) | oracle | cataloged | — · unverified | — · unverified | reports · contract · CHAINLINK_API_KEY, CHAINLINK_API_SECRET |
| [Chainlink On-chain](https://docs.chain.link/data-feeds) | oracle | cataloged | latestRoundData · documented | — · unverified | — · unverified |
| [Pyth](https://docs.pyth.network/) | oracle | cataloged | Hermes SSE · unverified | — · unverified | Pyth Pro licensed feeds · contract · PYTH_API_KEY |
| [RedStone](https://docs.redstone.finance/) | oracle | cataloged | Data packages · unverified | — · unverified | — · unverified |
| [BitMEX](https://www.bitmex.com/app/wsAPI) | cex_perp | cataloged | trade, orderBookL2 · documented | — · unverified | — · unverified |
| [Kraken Futures](https://docs.kraken.com/api/docs/futures-api/websocket/book/) | cex_perp | implemented | book, trade · unverified | open_orders_verbose · account · KRAKEN_FUTURES_API_KEY, KRAKEN_FUTURES_API_SECRET | — · unverified |
| [Kalshi](https://docs.kalshi.com/) | prediction | cataloged | — · unverified | orderbook_delta · account · API_KEY_ID, PRIVATE_KEY | — · unverified |
| [Drift](https://docs.drift.trade/) | dex_perp | cataloged | orderbook · unverified | — · unverified | — · unverified |
| [MEXC Futures](https://mexcdevelop.github.io/apidocs/contract_v1_en/) | cex_perp | cataloged | sub.deal, sub.depth, sub.ticker · documented | — · unverified | — · unverified |
| [CoinEx](../exchanges/coinex.md) | cex_spot | implemented | deals, depth · documented | — · unverified | — · unverified |
| [Orderly](../exchanges/orderly.md) | dex_perp | implemented | trade, orderbook · documented | — · unverified | — · unverified |
| [BitMart](../exchanges/bitmart.md) | cex_spot | implemented | spot/trade, spot/depth5, spot/ticker · documented | — · unverified | — · unverified |
| [Poloniex](../exchanges/poloniex.md) | cex_spot | implemented | trades, book, ticker · documented | — · unverified | — · unverified |
| [LBank](../exchanges/lbank.md) | cex_spot | implemented | trade, depth, tick · documented | — · unverified | — · unverified |
| [Aster](../exchanges/aster.md) | dex_perp | implemented | aggTrade, depth20@500ms, markPrice@1s · documented | — · unverified | — · unverified |
| [Coins.ph](../exchanges/coinsph.md) | cex_spot | implemented | trade, depth20@100ms · documented | — · unverified | — · unverified |
| [Toobit](../exchanges/toobit.md) | cex_spot | implemented | trade, depth · documented | — · unverified | — · unverified |
| [DigiFinex](../exchanges/digifinex.md) | cex_spot | implemented | trades, depth, ticker · documented | — · unverified | — · unverified |
| [Pionex](../exchanges/pionex.md) | cex_spot | implemented | TRADE, DEPTH · documented | — · unverified | — · unverified |
| [WEEX](../exchanges/weex.md) | cex_perp | implemented | trades, depth, ticker · documented | — · unverified | — · unverified |
| [Bitunix](../exchanges/bitunix.md) | cex_perp | implemented | trade, depth_book15, ticker · documented | — · unverified | — · unverified |
| [HashKey Global](../exchanges/hashkey.md) | cex_spot | implemented | trade, depth · documented | — · unverified | — · unverified |
| [Bitrue](../exchanges/bitrue.md) | cex_spot | implemented | trade_ticker, depth_step0 · documented | — · unverified | — · unverified |
| [NDAX](../exchanges/ndax.md) | cex_spot | implemented | SubscribeTrades, SubscribeLevel2 · documented | — · unverified | — · unverified |
| [edgeX](../exchanges/edgex.md) | dex_perp | implemented | trades, depth, ticker.all.1s, fundingRate.all · documented | — · unverified | — · unverified |
| [Bullish](../exchanges/bullish.md) | cex_spot | implemented | anonymousTrades, l2Orderbook, tick · documented | — · unverified | — · unverified |
| [Extended](../exchanges/extended.md) | dex_perp | implemented | publicTrades, orderbooks, funding, prices/mark, prices/index · documented | — · unverified | — · unverified |
| [GRVT](../exchanges/grvt.md) | dex_perp | implemented | v1.trade, v1.book.d, v1.ticker.d · documented | — · unverified | — · unverified |
| [Pacifica](../exchanges/pacifica.md) | dex_perp | implemented | trades, book, prices · documented | — · unverified | — · unverified |
| [ApeX Omni](../exchanges/apex.md) | dex_perp | implemented | recentlyTrade, orderBook200, instrumentInfo · documented | — · unverified | — · unverified |
| [BTSE](../exchanges/btse.md) | cex_spot | implemented | tradeHistoryApi, update · documented | — · unverified | — · unverified |
| [Coinstore](../exchanges/coinstore.md) | cex_spot | implemented | trade, depth, ticker · documented | — · unverified | — · unverified |
| [Hotcoin](../exchanges/hotcoin.md) | cex_spot | implemented | trade.detail, trade.depth · documented | — · unverified | — · unverified |
| [Binance.US](../exchanges/binanceus.md) | cex_spot | implemented | trade, depth20 · documented | — · unverified | — · unverified |
| [BitTrade](../exchanges/bittrade.md) | cex_spot | implemented | trade.detail, depth.step0, bbo · documented | — · unverified | — · unverified |
| [WazirX](../exchanges/wazirx.md) | cex_spot | implemented | trades, depth · documented | — · unverified | — · unverified |
| [One Trading](../exchanges/onetrading.md) | cex_spot | implemented | PRICE_TICKS, ORDER_BOOK, BOOK_TICKER · documented | — · unverified | — · unverified |
| [Aevo](../exchanges/aevo.md) | dex_perp | implemented | trades, orderbook-100ms, book-ticker · documented | — · unverified | — · unverified |
| [Zaif](../exchanges/zaif.md) | cex_spot | implemented | stream · documented | — · unverified | — · unverified |

Account tiers refer to the authenticated account only. VIP eligibility is not guaranteed by purchasing a subscription.

- [Binance](https://developers.binance.com/en/docs/products/spot/rest-api)
- [OKX](https://www.okx.com/docs-v5/trick_en/)
- [Bybit](https://bybit-exchange.github.io/docs/v5/ws/connect)
- [Gate](https://www.gate.com/docs/developers/apiv4/ws/)
- [Coinbase](https://docs.cdp.coinbase.com/coinbase-app/advanced-trade-apis/guides/websocket)
- [Pyth](https://docs.pyth.network/pro/use-prices-on-blockchain)
- [Kraken Futures](https://docs.kraken.com/exchange/api-reference/futures-websocket/open_orders_verbose)

## Web backfill

Unknown start means no universal launch date was established for all instruments. Sample dates identify tested downloads. Planned products list reference pages or future routes and cannot start jobs.

| Venue | Market | Type | Period | Start | Sample | Status | License | URL |
|---|---|---|---|---|---|---|---|---|
| Upbit | spot | candle_1m | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/minutes/1?market={symbol}` |
| Upbit | spot | candle_3m | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/minutes/3?market={symbol}` |
| Upbit | spot | candle_5m | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/minutes/5?market={symbol}` |
| Upbit | spot | candle_15m | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/minutes/15?market={symbol}` |
| Upbit | spot | candle_30m | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/minutes/30?market={symbol}` |
| Upbit | spot | candle_1h | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/minutes/60?market={symbol}` |
| Upbit | spot | candle_4h | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/minutes/240?market={symbol}` |
| Upbit | spot | candle_1d | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/days?market={symbol}` |
| Upbit | spot | candle_1w | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/weeks?market={symbol}` |
| Upbit | spot | candle_1M | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/months?market={symbol}` |
| Upbit | spot | candle_1y | rest | 2017-09-25 | 2026-12-20 | enabled | exchange-tos | `https://api.upbit.com/v1/candles/years?market={symbol}` |
| Bithumb | spot | candle_1m | rest | 2013-12-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bithumb.com/v1/candles/minutes/1?market={symbol}` |
| Bithumb | spot | candle_3m | rest | 2013-12-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bithumb.com/v1/candles/minutes/3?market={symbol}` |
| Bithumb | spot | candle_5m | rest | 2013-12-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bithumb.com/v1/candles/minutes/5?market={symbol}` |
| Bithumb | spot | candle_15m | rest | 2013-12-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bithumb.com/v1/candles/minutes/15?market={symbol}` |
| Bithumb | spot | candle_30m | rest | 2013-12-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bithumb.com/v1/candles/minutes/30?market={symbol}` |
| Bithumb | spot | candle_1h | rest | 2013-12-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bithumb.com/v1/candles/minutes/60?market={symbol}` |
| Bithumb | spot | candle_4h | rest | 2013-12-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bithumb.com/v1/candles/minutes/240?market={symbol}` |
| Bithumb | spot | candle_1d | rest | 2013-12-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bithumb.com/v1/candles/days?market={symbol}` |
| Bithumb | spot | candle_1w | rest | 2013-12-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bithumb.com/v1/candles/weeks?market={symbol}` |
| Bithumb | spot | candle_1M | rest | 2013-12-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bithumb.com/v1/candles/months?market={symbol}` |
| Binance | spot | trade | day | unknown | 2023-01-18 | enabled | binance-nc | `https://data.binance.vision/data/spot/daily/trades/{symbol}/{symbol}-trades-{date}.zip` |
| Binance | perp | trade | day | unknown | — | enabled | binance-nc | `https://data.binance.vision/data/futures/um/daily/trades/{symbol}/{symbol}-trades-{date}.zip` |
| Binance | spot | candle_1m | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/spot/monthly/klines/{symbol}/1m/{symbol}-1m-{ym_dash}.zip` |
| Binance | spot | candle_5m | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/spot/monthly/klines/{symbol}/5m/{symbol}-5m-{ym_dash}.zip` |
| Binance | spot | candle_15m | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/spot/monthly/klines/{symbol}/15m/{symbol}-15m-{ym_dash}.zip` |
| Binance | spot | candle_1h | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/spot/monthly/klines/{symbol}/1h/{symbol}-1h-{ym_dash}.zip` |
| Binance | spot | candle_4h | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/spot/monthly/klines/{symbol}/4h/{symbol}-4h-{ym_dash}.zip` |
| Binance | spot | candle_1d | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/spot/monthly/klines/{symbol}/1d/{symbol}-1d-{ym_dash}.zip` |
| Binance | spot | candle_1w | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/spot/monthly/klines/{symbol}/1w/{symbol}-1w-{ym_dash}.zip` |
| Binance | spot | candle_1M | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/spot/monthly/klines/{symbol}/1M/{symbol}-1M-{ym_dash}.zip` |
| Binance | perp | candle_1m | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/futures/um/monthly/klines/{symbol}/1m/{symbol}-1m-{ym_dash}.zip` |
| Binance | perp | candle_5m | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/futures/um/monthly/klines/{symbol}/5m/{symbol}-5m-{ym_dash}.zip` |
| Binance | perp | candle_15m | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/futures/um/monthly/klines/{symbol}/15m/{symbol}-15m-{ym_dash}.zip` |
| Binance | perp | candle_1h | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/futures/um/monthly/klines/{symbol}/1h/{symbol}-1h-{ym_dash}.zip` |
| Binance | perp | candle_4h | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/futures/um/monthly/klines/{symbol}/4h/{symbol}-4h-{ym_dash}.zip` |
| Binance | perp | candle_1d | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/futures/um/monthly/klines/{symbol}/1d/{symbol}-1d-{ym_dash}.zip` |
| Binance | perp | candle_1w | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/futures/um/monthly/klines/{symbol}/1w/{symbol}-1w-{ym_dash}.zip` |
| Binance | perp | candle_1M | month | unknown | 2025-09-01 | enabled | binance-nc | `https://data.binance.vision/data/futures/um/monthly/klines/{symbol}/1M/{symbol}-1M-{ym_dash}.zip` |
| Coinone | spot | candle_1m | rest | 2014-08-01 | 2026-12-20 | enabled | exchange-tos | `https://api.coinone.co.kr/public/v2/chart/KRW/{symbol}?interval=1m` |
| Coinone | spot | candle_3m | rest | 2014-08-01 | 2026-12-20 | enabled | exchange-tos | `https://api.coinone.co.kr/public/v2/chart/KRW/{symbol}?interval=3m` |
| Coinone | spot | candle_5m | rest | 2014-08-01 | 2026-12-20 | enabled | exchange-tos | `https://api.coinone.co.kr/public/v2/chart/KRW/{symbol}?interval=5m` |
| Coinone | spot | candle_15m | rest | 2014-08-01 | 2026-12-20 | enabled | exchange-tos | `https://api.coinone.co.kr/public/v2/chart/KRW/{symbol}?interval=15m` |
| Coinone | spot | candle_30m | rest | 2014-08-01 | 2026-12-20 | enabled | exchange-tos | `https://api.coinone.co.kr/public/v2/chart/KRW/{symbol}?interval=30m` |
| Coinone | spot | candle_1h | rest | 2014-08-01 | 2026-12-20 | enabled | exchange-tos | `https://api.coinone.co.kr/public/v2/chart/KRW/{symbol}?interval=1h` |
| Coinone | spot | candle_4h | rest | 2014-08-01 | 2026-12-20 | enabled | exchange-tos | `https://api.coinone.co.kr/public/v2/chart/KRW/{symbol}?interval=4h` |
| Coinone | spot | candle_1d | rest | 2014-08-01 | 2026-12-20 | enabled | exchange-tos | `https://api.coinone.co.kr/public/v2/chart/KRW/{symbol}?interval=1d` |
| Coinone | spot | candle_1w | rest | 2014-08-01 | 2026-12-20 | enabled | exchange-tos | `https://api.coinone.co.kr/public/v2/chart/KRW/{symbol}?interval=1w` |
| Coinone | spot | candle_1M | rest | 2014-08-01 | 2026-12-20 | enabled | exchange-tos | `https://api.coinone.co.kr/public/v2/chart/KRW/{symbol}?interval=1mon` |
| Korbit | spot | candle_1m | rest | 2018-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.korbit.co.kr/v2/candles?symbol={symbol}&interval=1` |
| Korbit | spot | candle_5m | rest | 2018-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.korbit.co.kr/v2/candles?symbol={symbol}&interval=5` |
| Korbit | spot | candle_15m | rest | 2018-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.korbit.co.kr/v2/candles?symbol={symbol}&interval=15` |
| Korbit | spot | candle_30m | rest | 2018-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.korbit.co.kr/v2/candles?symbol={symbol}&interval=30` |
| Korbit | spot | candle_1h | rest | 2018-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.korbit.co.kr/v2/candles?symbol={symbol}&interval=60` |
| Korbit | spot | candle_4h | rest | 2018-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.korbit.co.kr/v2/candles?symbol={symbol}&interval=240` |
| Korbit | spot | candle_1d | rest | 2018-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.korbit.co.kr/v2/candles?symbol={symbol}&interval=1D` |
| Korbit | spot | candle_1w | rest | 2018-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.korbit.co.kr/v2/candles?symbol={symbol}&interval=1W` |
| MEXC | spot | candle_1m | rest | 2019-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.mexc.com/api/v3/klines?symbol={symbol}&interval=1m` |
| MEXC | spot | candle_5m | rest | 2019-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.mexc.com/api/v3/klines?symbol={symbol}&interval=5m` |
| MEXC | spot | candle_15m | rest | 2019-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.mexc.com/api/v3/klines?symbol={symbol}&interval=15m` |
| MEXC | spot | candle_30m | rest | 2019-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.mexc.com/api/v3/klines?symbol={symbol}&interval=30m` |
| MEXC | spot | candle_1h | rest | 2019-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.mexc.com/api/v3/klines?symbol={symbol}&interval=60m` |
| MEXC | spot | candle_4h | rest | 2019-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.mexc.com/api/v3/klines?symbol={symbol}&interval=4h` |
| MEXC | spot | candle_1d | rest | 2019-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.mexc.com/api/v3/klines?symbol={symbol}&interval=1d` |
| MEXC | spot | candle_1w | rest | 2019-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.mexc.com/api/v3/klines?symbol={symbol}&interval=1W` |
| MEXC | spot | candle_1M | rest | 2019-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.mexc.com/api/v3/klines?symbol={symbol}&interval=1M` |
| MEXC | perp | candle_1m | rest | 2019-01-01 | — | enabled | exchange-tos | `https://contract.mexc.com/api/v1/contract/kline/{symbol}?interval={interval}&start={start}&end={end}` |
| MEXC | perp | candle_5m | rest | 2019-01-01 | — | enabled | exchange-tos | `https://contract.mexc.com/api/v1/contract/kline/{symbol}?interval={interval}&start={start}&end={end}` |
| MEXC | perp | candle_15m | rest | 2019-01-01 | — | enabled | exchange-tos | `https://contract.mexc.com/api/v1/contract/kline/{symbol}?interval={interval}&start={start}&end={end}` |
| MEXC | perp | candle_30m | rest | 2019-01-01 | — | enabled | exchange-tos | `https://contract.mexc.com/api/v1/contract/kline/{symbol}?interval={interval}&start={start}&end={end}` |
| MEXC | perp | candle_1h | rest | 2019-01-01 | — | enabled | exchange-tos | `https://contract.mexc.com/api/v1/contract/kline/{symbol}?interval={interval}&start={start}&end={end}` |
| MEXC | perp | candle_4h | rest | 2019-01-01 | — | enabled | exchange-tos | `https://contract.mexc.com/api/v1/contract/kline/{symbol}?interval={interval}&start={start}&end={end}` |
| MEXC | perp | candle_1d | rest | 2019-01-01 | — | enabled | exchange-tos | `https://contract.mexc.com/api/v1/contract/kline/{symbol}?interval={interval}&start={start}&end={end}` |
| MEXC | perp | candle_1w | rest | 2019-01-01 | — | enabled | exchange-tos | `https://contract.mexc.com/api/v1/contract/kline/{symbol}?interval={interval}&start={start}&end={end}` |
| MEXC | perp | candle_1M | rest | 2019-01-01 | — | enabled | exchange-tos | `https://contract.mexc.com/api/v1/contract/kline/{symbol}?interval={interval}&start={start}&end={end}` |
| Hyperliquid | perp | candle_1m | rest | 2023-06-01 | — | enabled | hyperliquid-public-rest | `https://api.hyperliquid.xyz/info` |
| Hyperliquid | perp | candle_3m | rest | 2023-06-01 | — | enabled | hyperliquid-public-rest | `https://api.hyperliquid.xyz/info` |
| Hyperliquid | perp | candle_5m | rest | 2023-06-01 | — | enabled | hyperliquid-public-rest | `https://api.hyperliquid.xyz/info` |
| Hyperliquid | perp | candle_15m | rest | 2023-06-01 | — | enabled | hyperliquid-public-rest | `https://api.hyperliquid.xyz/info` |
| Hyperliquid | perp | candle_30m | rest | 2023-06-01 | — | enabled | hyperliquid-public-rest | `https://api.hyperliquid.xyz/info` |
| Hyperliquid | perp | candle_1h | rest | 2023-06-01 | — | enabled | hyperliquid-public-rest | `https://api.hyperliquid.xyz/info` |
| Hyperliquid | perp | candle_4h | rest | 2023-06-01 | — | enabled | hyperliquid-public-rest | `https://api.hyperliquid.xyz/info` |
| Hyperliquid | perp | candle_1d | rest | 2023-06-01 | — | enabled | hyperliquid-public-rest | `https://api.hyperliquid.xyz/info` |
| Hyperliquid | perp | candle_1w | rest | 2023-06-01 | — | enabled | hyperliquid-public-rest | `https://api.hyperliquid.xyz/info` |
| Hyperliquid | perp | candle_1M | rest | 2023-06-01 | — | enabled | hyperliquid-public-rest | `https://api.hyperliquid.xyz/info` |
| OKX | spot | orderbook | day | unknown | 2026-12-10 | enabled | exchange-tos | `https://static.okx.com/cdn/okx/match/orderbook/L2/400lv/daily/{ymd}/{symbol}-L2orderbook-400lv-{date}.tar.gz` |
| OKX | perp | orderbook | day | unknown | 2026-12-10 | enabled | exchange-tos | `https://static.okx.com/cdn/okx/match/orderbook/L2/400lv/daily/{ymd}/{symbol}-L2orderbook-400lv-{date}.tar.gz` |
| OKX | spot | candle_1m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=1m` |
| OKX | spot | candle_3m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=3m` |
| OKX | spot | candle_5m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=5m` |
| OKX | spot | candle_15m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=15m` |
| OKX | spot | candle_30m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=30m` |
| OKX | spot | candle_1h | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=1H` |
| OKX | spot | candle_4h | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=4H` |
| OKX | spot | candle_1d | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=1Dutc` |
| OKX | spot | candle_1w | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=1Wutc` |
| OKX | spot | candle_1M | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=1Mutc` |
| OKX | perp | candle_1m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=1m` |
| OKX | perp | candle_3m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=3m` |
| OKX | perp | candle_5m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=5m` |
| OKX | perp | candle_15m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=15m` |
| OKX | perp | candle_30m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=30m` |
| OKX | perp | candle_1h | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=1H` |
| OKX | perp | candle_4h | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=4H` |
| OKX | perp | candle_1d | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=1Dutc` |
| OKX | perp | candle_1w | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=1Wutc` |
| OKX | perp | candle_1M | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://www.okx.com/api/v5/market/history-candles?instId={symbol}&bar=1Mutc` |
| Bybit | perp | orderbook | day | unknown | 2026-12-10 | enabled | exchange-tos | `https://quote-saver.bycsi.com/orderbook/linear/{symbol}/{date}_{symbol}_ob200.data.zip` |
| Bybit | perp | trade | day | unknown | 2023-01-18 | enabled | exchange-tos | `https://public.bybit.com/trading/{symbol}/{symbol}{date}.csv.gz` |
| Bybit | spot | orderbook | day | unknown | 2026-12-10 | enabled | exchange-tos | `https://quote-saver.bycsi.com/orderbook/spot/{symbol}/{date}_{symbol}_ob200.data.zip` |
| Bybit | spot | trade | day | unknown | 2026-12-10 | enabled | exchange-tos | `https://public.bybit.com/spot/{symbol}/{symbol}_{date}.csv.gz` |
| Bybit | spot | candle_1m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=spot&symbol={symbol}&interval=1` |
| Bybit | spot | candle_3m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=spot&symbol={symbol}&interval=3` |
| Bybit | spot | candle_5m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=spot&symbol={symbol}&interval=5` |
| Bybit | spot | candle_15m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=spot&symbol={symbol}&interval=15` |
| Bybit | spot | candle_30m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=spot&symbol={symbol}&interval=30` |
| Bybit | spot | candle_1h | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=spot&symbol={symbol}&interval=60` |
| Bybit | spot | candle_4h | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=spot&symbol={symbol}&interval=240` |
| Bybit | spot | candle_1d | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=spot&symbol={symbol}&interval=D` |
| Bybit | spot | candle_1w | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=spot&symbol={symbol}&interval=W` |
| Bybit | spot | candle_1M | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=spot&symbol={symbol}&interval=M` |
| Bybit | perp | candle_1m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval=1` |
| Bybit | perp | candle_3m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval=3` |
| Bybit | perp | candle_5m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval=5` |
| Bybit | perp | candle_15m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval=15` |
| Bybit | perp | candle_30m | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval=30` |
| Bybit | perp | candle_1h | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval=60` |
| Bybit | perp | candle_4h | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval=240` |
| Bybit | perp | candle_1d | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval=D` |
| Bybit | perp | candle_1w | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval=W` |
| Bybit | perp | candle_1M | rest | unknown | 2026-12-20 | enabled | exchange-tos | `https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval=M` |
| Bitget | spot | trade | day | 2020-01-01 | — | enabled | exchange-tos | `https://www.bitget.com/data-download` |
| Bitget | spot | candle_1m | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/spot/market/history-candles?symbol={symbol}&granularity=1min` |
| Bitget | spot | candle_5m | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/spot/market/history-candles?symbol={symbol}&granularity=5min` |
| Bitget | spot | candle_15m | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/spot/market/history-candles?symbol={symbol}&granularity=15min` |
| Bitget | spot | candle_30m | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/spot/market/history-candles?symbol={symbol}&granularity=30min` |
| Bitget | spot | candle_1h | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/spot/market/history-candles?symbol={symbol}&granularity=1h` |
| Bitget | spot | candle_4h | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/spot/market/history-candles?symbol={symbol}&granularity=4h` |
| Bitget | spot | candle_1d | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/spot/market/history-candles?symbol={symbol}&granularity=1day` |
| Bitget | spot | candle_1w | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/spot/market/history-candles?symbol={symbol}&granularity=1week` |
| Bitget | spot | candle_1M | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/spot/market/history-candles?symbol={symbol}&granularity=1M` |
| Bitget | perp | candle_1m | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/mix/market/history-candles?symbol={symbol}&productType=USDT-FUTURES&granularity=1m` |
| Bitget | perp | candle_5m | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/mix/market/history-candles?symbol={symbol}&productType=USDT-FUTURES&granularity=5m` |
| Bitget | perp | candle_15m | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/mix/market/history-candles?symbol={symbol}&productType=USDT-FUTURES&granularity=15m` |
| Bitget | perp | candle_30m | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/mix/market/history-candles?symbol={symbol}&productType=USDT-FUTURES&granularity=30m` |
| Bitget | perp | candle_1h | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/mix/market/history-candles?symbol={symbol}&productType=USDT-FUTURES&granularity=1H` |
| Bitget | perp | candle_4h | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/mix/market/history-candles?symbol={symbol}&productType=USDT-FUTURES&granularity=4H` |
| Bitget | perp | candle_1d | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/mix/market/history-candles?symbol={symbol}&productType=USDT-FUTURES&granularity=1Dutc` |
| Bitget | perp | candle_1w | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/mix/market/history-candles?symbol={symbol}&productType=USDT-FUTURES&granularity=1Wutc` |
| Bitget | perp | candle_1M | rest | 2020-01-01 | 2026-12-20 | enabled | exchange-tos | `https://api.bitget.com/api/v2/mix/market/history-candles?symbol={symbol}&productType=USDT-FUTURES&granularity=1Mutc` |
| Gate | spot | candle | month | unknown | 2023-01-01 | enabled | exchange-tos | `https://download.gatedata.org/spot/candlesticks_1m/{ym}/{symbol}-{ym}.csv.gz` |
| Gate | spot | orderbook | hour | unknown | 2026-12-10 | enabled | exchange-tos | `https://download.gatedata.org/spot/orderbooks/{ym}/{symbol}-{ymd}{hh}.csv.gz` |
| Gate | perp | orderbook | hour | unknown | 2026-12-10 | enabled | exchange-tos | `https://download.gatedata.org/futures_usdt/orderbooks/{ym}/{symbol}-{ymd}{hh}.csv.gz` |
| Gate | spot | trade | month | unknown | 2026-11-01 | enabled | exchange-tos | `https://download.gatedata.org/spot/deals/{ym}/{symbol}-{ym}.csv.gz` |
| Gate | perp | funding | month | unknown | 2026-11-01 | enabled | exchange-tos | `https://download.gatedata.org/futures_usdt/funding_updates/{ym}/{symbol}-{ym}.csv.gz` |
| Gate | spot | candle_1m | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/spot/candlesticks?currency_pair={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | spot | candle_5m | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/spot/candlesticks?currency_pair={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | spot | candle_15m | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/spot/candlesticks?currency_pair={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | spot | candle_30m | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/spot/candlesticks?currency_pair={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | spot | candle_1h | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/spot/candlesticks?currency_pair={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | spot | candle_4h | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/spot/candlesticks?currency_pair={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | spot | candle_1d | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/spot/candlesticks?currency_pair={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | spot | candle_1w | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/spot/candlesticks?currency_pair={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | perp | candle_1m | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/futures/usdt/candlesticks?contract={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | perp | candle_5m | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/futures/usdt/candlesticks?contract={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | perp | candle_15m | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/futures/usdt/candlesticks?contract={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | perp | candle_30m | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/futures/usdt/candlesticks?contract={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | perp | candle_1h | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/futures/usdt/candlesticks?contract={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | perp | candle_4h | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/futures/usdt/candlesticks?contract={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | perp | candle_1d | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/futures/usdt/candlesticks?contract={symbol}&interval={interval}&from={start}&to={end}` |
| Gate | perp | candle_1w | rest | unknown | — | enabled | exchange-tos | `https://api.gateio.ws/api/v4/futures/usdt/candlesticks?contract={symbol}&interval={interval}&from={start}&to={end}` |
| Coinbase | spot | candle_1m | rest | 2015-07-01 | — | enabled | coinbase-public-rest | `https://api.exchange.coinbase.com/products/{symbol}/candles?granularity={granularity}&start={start}&end={end}` |
| Coinbase | spot | candle_5m | rest | 2015-07-01 | — | enabled | coinbase-public-rest | `https://api.exchange.coinbase.com/products/{symbol}/candles?granularity={granularity}&start={start}&end={end}` |
| Coinbase | spot | candle_15m | rest | 2015-07-01 | — | enabled | coinbase-public-rest | `https://api.exchange.coinbase.com/products/{symbol}/candles?granularity={granularity}&start={start}&end={end}` |
| Coinbase | spot | candle_1h | rest | 2015-07-01 | — | enabled | coinbase-public-rest | `https://api.exchange.coinbase.com/products/{symbol}/candles?granularity={granularity}&start={start}&end={end}` |
| Coinbase | spot | candle_1d | rest | 2015-07-01 | — | enabled | coinbase-public-rest | `https://api.exchange.coinbase.com/products/{symbol}/candles?granularity={granularity}&start={start}&end={end}` |
| Kraken | spot | candle_1m | rest | 2013-10-01 | — | enabled | kraken-public-rest | `https://api.kraken.com/0/public/OHLC?pair={symbol}&interval={interval}&since={since}` |
| Kraken | spot | candle_5m | rest | 2013-10-01 | — | enabled | kraken-public-rest | `https://api.kraken.com/0/public/OHLC?pair={symbol}&interval={interval}&since={since}` |
| Kraken | spot | candle_15m | rest | 2013-10-01 | — | enabled | kraken-public-rest | `https://api.kraken.com/0/public/OHLC?pair={symbol}&interval={interval}&since={since}` |
| Kraken | spot | candle_30m | rest | 2013-10-01 | — | enabled | kraken-public-rest | `https://api.kraken.com/0/public/OHLC?pair={symbol}&interval={interval}&since={since}` |
| Kraken | spot | candle_1h | rest | 2013-10-01 | — | enabled | kraken-public-rest | `https://api.kraken.com/0/public/OHLC?pair={symbol}&interval={interval}&since={since}` |
| Kraken | spot | candle_4h | rest | 2013-10-01 | — | enabled | kraken-public-rest | `https://api.kraken.com/0/public/OHLC?pair={symbol}&interval={interval}&since={since}` |
| Kraken | spot | candle_1d | rest | 2013-10-01 | — | enabled | kraken-public-rest | `https://api.kraken.com/0/public/OHLC?pair={symbol}&interval={interval}&since={since}` |
| Kraken | spot | candle_1w | rest | 2013-10-01 | — | enabled | kraken-public-rest | `https://api.kraken.com/0/public/OHLC?pair={symbol}&interval={interval}&since={since}` |
| KuCoin | spot | candle_1m | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api.kucoin.com/api/v1/market/candles?type={interval}&symbol={symbol}&startAt={start}&endAt={end}` |
| KuCoin | spot | candle_5m | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api.kucoin.com/api/v1/market/candles?type={interval}&symbol={symbol}&startAt={start}&endAt={end}` |
| KuCoin | spot | candle_15m | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api.kucoin.com/api/v1/market/candles?type={interval}&symbol={symbol}&startAt={start}&endAt={end}` |
| KuCoin | spot | candle_30m | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api.kucoin.com/api/v1/market/candles?type={interval}&symbol={symbol}&startAt={start}&endAt={end}` |
| KuCoin | spot | candle_1h | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api.kucoin.com/api/v1/market/candles?type={interval}&symbol={symbol}&startAt={start}&endAt={end}` |
| KuCoin | spot | candle_4h | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api.kucoin.com/api/v1/market/candles?type={interval}&symbol={symbol}&startAt={start}&endAt={end}` |
| KuCoin | spot | candle_1d | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api.kucoin.com/api/v1/market/candles?type={interval}&symbol={symbol}&startAt={start}&endAt={end}` |
| KuCoin | spot | candle_1w | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api.kucoin.com/api/v1/market/candles?type={interval}&symbol={symbol}&startAt={start}&endAt={end}` |
| KuCoin | perp | candle_1m | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api-futures.kucoin.com/api/v1/kline/query?symbol={symbol}&granularity={granularity}&from={start}&to={end}` |
| KuCoin | perp | candle_5m | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api-futures.kucoin.com/api/v1/kline/query?symbol={symbol}&granularity={granularity}&from={start}&to={end}` |
| KuCoin | perp | candle_15m | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api-futures.kucoin.com/api/v1/kline/query?symbol={symbol}&granularity={granularity}&from={start}&to={end}` |
| KuCoin | perp | candle_30m | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api-futures.kucoin.com/api/v1/kline/query?symbol={symbol}&granularity={granularity}&from={start}&to={end}` |
| KuCoin | perp | candle_1h | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api-futures.kucoin.com/api/v1/kline/query?symbol={symbol}&granularity={granularity}&from={start}&to={end}` |
| KuCoin | perp | candle_4h | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api-futures.kucoin.com/api/v1/kline/query?symbol={symbol}&granularity={granularity}&from={start}&to={end}` |
| KuCoin | perp | candle_1d | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api-futures.kucoin.com/api/v1/kline/query?symbol={symbol}&granularity={granularity}&from={start}&to={end}` |
| KuCoin | perp | candle_1w | rest | 2017-10-01 | — | enabled | kucoin-public-rest | `https://api-futures.kucoin.com/api/v1/kline/query?symbol={symbol}&granularity={granularity}&from={start}&to={end}` |
| HTX | spot | candle_1m | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.huobi.pro/market/history/kline?period={period}&size=2000&symbol={symbol}` |
| HTX | spot | candle_5m | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.huobi.pro/market/history/kline?period={period}&size=2000&symbol={symbol}` |
| HTX | spot | candle_15m | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.huobi.pro/market/history/kline?period={period}&size=2000&symbol={symbol}` |
| HTX | spot | candle_30m | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.huobi.pro/market/history/kline?period={period}&size=2000&symbol={symbol}` |
| HTX | spot | candle_1h | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.huobi.pro/market/history/kline?period={period}&size=2000&symbol={symbol}` |
| HTX | spot | candle_4h | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.huobi.pro/market/history/kline?period={period}&size=2000&symbol={symbol}` |
| HTX | spot | candle_1d | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.huobi.pro/market/history/kline?period={period}&size=2000&symbol={symbol}` |
| HTX | spot | candle_1w | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.huobi.pro/market/history/kline?period={period}&size=2000&symbol={symbol}` |
| HTX | spot | candle_1M | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.huobi.pro/market/history/kline?period={period}&size=2000&symbol={symbol}` |
| HTX | perp | candle_1m | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.hbdm.com/linear-swap-ex/market/history/kline?period={period}&from={start}&to={end}&contract_code={symbol}` |
| HTX | perp | candle_5m | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.hbdm.com/linear-swap-ex/market/history/kline?period={period}&from={start}&to={end}&contract_code={symbol}` |
| HTX | perp | candle_15m | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.hbdm.com/linear-swap-ex/market/history/kline?period={period}&from={start}&to={end}&contract_code={symbol}` |
| HTX | perp | candle_30m | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.hbdm.com/linear-swap-ex/market/history/kline?period={period}&from={start}&to={end}&contract_code={symbol}` |
| HTX | perp | candle_1h | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.hbdm.com/linear-swap-ex/market/history/kline?period={period}&from={start}&to={end}&contract_code={symbol}` |
| HTX | perp | candle_4h | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.hbdm.com/linear-swap-ex/market/history/kline?period={period}&from={start}&to={end}&contract_code={symbol}` |
| HTX | perp | candle_1d | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.hbdm.com/linear-swap-ex/market/history/kline?period={period}&from={start}&to={end}&contract_code={symbol}` |
| HTX | perp | candle_1w | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.hbdm.com/linear-swap-ex/market/history/kline?period={period}&from={start}&to={end}&contract_code={symbol}` |
| HTX | perp | candle_1M | rest | 2017-10-01 | — | enabled | htx-public-rest | `https://api.hbdm.com/linear-swap-ex/market/history/kline?period={period}&from={start}&to={end}&contract_code={symbol}` |
| Bitfinex | spot | candle_1m | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | spot | candle_5m | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | spot | candle_15m | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | spot | candle_30m | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | spot | candle_1h | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | spot | candle_4h | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | spot | candle_1d | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | spot | candle_1w | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | spot | candle_1M | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | perp | candle_1m | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | perp | candle_5m | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | perp | candle_15m | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | perp | candle_30m | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | perp | candle_1h | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | perp | candle_4h | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | perp | candle_1d | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | perp | candle_1w | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Bitfinex | perp | candle_1M | rest | 2013-04-01 | — | enabled | bitfinex-public-rest | `https://api-pub.bitfinex.com/v2/candles/trade:{tf}:{symbol}/hist?start={start}&end={end}&limit=1000&sort=1` |
| Deribit | perp | candle_1m | rest | 2018-08-01 | — | enabled | deribit-public-rest | `https://www.deribit.com/api/v2/public/get_tradingview_chart_data?instrument_name={symbol}&resolution={resolution}&start_timestamp={start}&end_timestamp={end}` |
| Deribit | perp | candle_3m | rest | 2018-08-01 | — | enabled | deribit-public-rest | `https://www.deribit.com/api/v2/public/get_tradingview_chart_data?instrument_name={symbol}&resolution={resolution}&start_timestamp={start}&end_timestamp={end}` |
| Deribit | perp | candle_5m | rest | 2018-08-01 | — | enabled | deribit-public-rest | `https://www.deribit.com/api/v2/public/get_tradingview_chart_data?instrument_name={symbol}&resolution={resolution}&start_timestamp={start}&end_timestamp={end}` |
| Deribit | perp | candle_15m | rest | 2018-08-01 | — | enabled | deribit-public-rest | `https://www.deribit.com/api/v2/public/get_tradingview_chart_data?instrument_name={symbol}&resolution={resolution}&start_timestamp={start}&end_timestamp={end}` |
| Deribit | perp | candle_30m | rest | 2018-08-01 | — | enabled | deribit-public-rest | `https://www.deribit.com/api/v2/public/get_tradingview_chart_data?instrument_name={symbol}&resolution={resolution}&start_timestamp={start}&end_timestamp={end}` |
| Deribit | perp | candle_1h | rest | 2018-08-01 | — | enabled | deribit-public-rest | `https://www.deribit.com/api/v2/public/get_tradingview_chart_data?instrument_name={symbol}&resolution={resolution}&start_timestamp={start}&end_timestamp={end}` |
| Deribit | perp | candle_4h | rest | 2018-08-01 | — | enabled | deribit-public-rest | `https://www.deribit.com/api/v2/public/get_tradingview_chart_data?instrument_name={symbol}&resolution={resolution}&start_timestamp={start}&end_timestamp={end}` |
| Deribit | perp | candle_1d | rest | 2018-08-01 | — | enabled | deribit-public-rest | `https://www.deribit.com/api/v2/public/get_tradingview_chart_data?instrument_name={symbol}&resolution={resolution}&start_timestamp={start}&end_timestamp={end}` |
| BingX | perp | candle_1m | rest | 2020-01-01 | — | enabled | bingx-public-rest | `https://open-api.bingx.com/openApi/swap/v3/quote/klines?symbol={symbol}&interval={interval}&startTime={start}&endTime={end}&limit=1000` |
| BingX | perp | candle_3m | rest | 2020-01-01 | — | enabled | bingx-public-rest | `https://open-api.bingx.com/openApi/swap/v3/quote/klines?symbol={symbol}&interval={interval}&startTime={start}&endTime={end}&limit=1000` |
| BingX | perp | candle_5m | rest | 2020-01-01 | — | enabled | bingx-public-rest | `https://open-api.bingx.com/openApi/swap/v3/quote/klines?symbol={symbol}&interval={interval}&startTime={start}&endTime={end}&limit=1000` |
| BingX | perp | candle_15m | rest | 2020-01-01 | — | enabled | bingx-public-rest | `https://open-api.bingx.com/openApi/swap/v3/quote/klines?symbol={symbol}&interval={interval}&startTime={start}&endTime={end}&limit=1000` |
| BingX | perp | candle_30m | rest | 2020-01-01 | — | enabled | bingx-public-rest | `https://open-api.bingx.com/openApi/swap/v3/quote/klines?symbol={symbol}&interval={interval}&startTime={start}&endTime={end}&limit=1000` |
| BingX | perp | candle_1h | rest | 2020-01-01 | — | enabled | bingx-public-rest | `https://open-api.bingx.com/openApi/swap/v3/quote/klines?symbol={symbol}&interval={interval}&startTime={start}&endTime={end}&limit=1000` |
| BingX | perp | candle_4h | rest | 2020-01-01 | — | enabled | bingx-public-rest | `https://open-api.bingx.com/openApi/swap/v3/quote/klines?symbol={symbol}&interval={interval}&startTime={start}&endTime={end}&limit=1000` |
| BingX | perp | candle_1d | rest | 2020-01-01 | — | enabled | bingx-public-rest | `https://open-api.bingx.com/openApi/swap/v3/quote/klines?symbol={symbol}&interval={interval}&startTime={start}&endTime={end}&limit=1000` |
| BingX | perp | candle_1w | rest | 2020-01-01 | — | enabled | bingx-public-rest | `https://open-api.bingx.com/openApi/swap/v3/quote/klines?symbol={symbol}&interval={interval}&startTime={start}&endTime={end}&limit=1000` |
| BingX | perp | candle_1M | rest | 2020-01-01 | — | enabled | bingx-public-rest | `https://open-api.bingx.com/openApi/swap/v3/quote/klines?symbol={symbol}&interval={interval}&startTime={start}&endTime={end}&limit=1000` |
| BitMEX | perp | trade | day | unknown | — | planned | exchange-tos | `https://public.bitmex.com/data/trade/{ymd}.csv.gz` |
| BitMEX | perp | bbo | day | unknown | — | planned | exchange-tos | `https://public.bitmex.com/data/quote/{ymd}.csv.gz` |
| LBank | spot | trade | rest | 2018-03-14 | 2026-12-30 | enabled | exchange-tos | `https://api.lbkex.com/v2/trades.do?symbol={symbol}&size=600&time={start}` |

## Provenance and policy

Official files carry official_archive separately. WSVault marks Binance archive files with a class of their own, binance-nc. Review the applicable terms before distribution.

| Venue | Source | License | Redistribution | L2 / L3 |
|---|---|---|---|---|
| Upbit | ws_live | exchange-tos | review-required | L2 orderbook |
| Bithumb | ws_live | exchange-tos | review-required | L2 orderbook (stream orderbook) |
| Binance | ws_live | exchange-tos | review-required | L2 @depthN (partial book), L2 @depth (diff) |
| Coinone | ws_live | exchange-tos | review-required | L2 ORDERBOOK |
| Korbit | ws_live | exchange-tos | review-required | L2 orderbook |
| MEXC | ws_live | exchange-tos | review-required | L2 spot@public.limit.depth.v3.api.pb@SYM@N (303) |
| Hyperliquid | ws_live | exchange-tos | review-required | L2 l2Book, l2Book_REF |
| OKX | ws_live | exchange-tos | review-required | L2 books5, L2 books, books-l2-tbt, books50-l2-tbt, L2 Inverse books |
| Bybit | ws_live | exchange-tos | review-required | L2 orderbook.N (N &gt; 1), L2 Inverse books |
| Bitget | ws_live | exchange-tos | review-required | L2 books5, books15, L2 books |
| Gate | ws_live | exchange-tos | review-required | L2 spot.order_book, futures.order_book, L2 *.order_book_update |
| Coinbase | ws_live | exchange-tos | review-required | L2 Exchange feed snapshot / l2update, L2 Advanced Trade l2_data |
| Kraken | ws_live | exchange-tos | review-required | L2 spot book, L2 futures book_snapshot / book |
| KuCoin | ws_live | exchange-tos | review-required | L2 /spotMarket/level2Depth5, 50, /contractMarket/level2Depth5, 50, L2 /market/level2, /contractMarket/level2 |
| HTX | ws_live | exchange-tos | review-required | L2 market.*.depth.*, market.*.mbp.refresh.N |
| Bitfinex | ws_live | exchange-tos | review-required | L2 book |
| Bitstamp | ws_live | exchange-tos | review-required | L2 order_book_* data, L2 diff_order_book_* data |
| Crypto.com | ws_live | exchange-tos | review-required | L2 book |
| Deribit | ws_live | exchange-tos | review-required | L2 book.INST.* (linear), L2 Inverse books |
| BingX | ws_live | exchange-tos | review-required | L2 SYM@depthN |
| dYdX v4 | ws_live | exchange-tos | review-required | L2 v4_orderbook |
| Gemini | ws_live | exchange-tos | review-required | L2 l2_updates |
| Phemex | ws_live | exchange-tos | review-required | L2 spot book, perp orderbook_p |
| WhiteBIT | ws_live | exchange-tos | review-required | L2 depth_update |
| Backpack | ws_live | exchange-tos | review-required | L2 depth.200ms.&lt;symbol&gt; |
| Bitso | ws_live | exchange-tos | review-required | L2 REST snapshot, L3 diff-orders |
| Bitvavo | ws_live | exchange-tos | review-required | L2 book |
| Coincheck | ws_live | exchange-tos | review-required | L2 [&quot;btc_jpy&quot;,{&quot;bids&quot;,&quot;asks&quot;,&quot;last_update_at&quot;}] |
| Independent Reserve | ws_live | exchange-tos | review-required | L3 OrderCreated/Changed/Canceled |
| Indodax | ws_live | exchange-tos | review-required | L2 market:order-book-&lt;pair&gt; |
| MAX | ws_live | exchange-tos | review-required | L2 book snapshot / update |
| Tokocrypto | ws_live | exchange-tos | review-required | L2 &lt;symbol&gt;@depth20@1000ms |
| bitFlyer | ws_live | exchange-tos | review-required | L2 lightning_board_snapshot_*, L2 lightning_board_* |
| GMO Coin | ws_live | exchange-tos | review-required | L2 orderbooks |
| bitbank | ws_live | exchange-tos | review-required | L2 depth_whole_*, L2 depth_diff_* |
| BitoPro | ws_live | exchange-tos | review-required | L2 ORDER_BOOK |
| Bitkub | ws_live | exchange-tos | review-required | L2 depthchanged |
| BTC Markets | ws_live | exchange-tos | review-required | L2 orderbookUpdate |
| CoinDCX | ws_live | exchange-tos | review-required | L2 depth-snapshot, L2 depth-update |
| BtcTurk | ws_live | exchange-tos | review-required | L2 431 |
| Foxbit | ws_live | exchange-tos | review-required | L2 SubscribeLevel2 / Level2UpdateEvent |
| BloFin | ws_live | exchange-tos | review-required | L2 books5 |
| Lighter | ws_live | exchange-tos | review-required | L2 order_book |
| Polymarket | ws_live | exchange-tos | review-required | L2 book |
| Chainlink Data Streams | oracle_paid | commercial-restricted | review-required | — |
| Chainlink On-chain | dex_onchain | public-onchain | review-required | — |
| Pyth | dex_onchain | commercial-restricted | review-required | — |
| RedStone | oracle_paid | commercial-restricted | review-required | — |
| BitMEX | ws_live | exchange-tos | review-required | L2 orderBookL2 |
| Kraken Futures | ws_live | exchange-tos | review-required | L2 book |
| Kalshi | ws_live | exchange-tos | review-required | L2 orderbook_delta |
| Drift | ws_live | exchange-tos | review-required | L2 orderbook |
| MEXC Futures | ws_live | exchange-tos | review-required | L2 sub.depth |
| CoinEx | ws_live | exchange-tos | review-required | L2 depth |
| Orderly | ws_live | exchange-tos | review-required | L2 orderbook |
| BitMart | ws_live | exchange-tos | review-required | L2 spot/depth5 |
| Poloniex | ws_live | exchange-tos | review-required | L2 book |
| LBank | ws_live | exchange-tos | review-required | L2 depth |
| Aster | ws_live | exchange-tos | review-required | L2 depth20@500ms |
| Coins.ph | ws_live | exchange-tos | review-required | L2 depth20@100ms |
| Toobit | ws_live | exchange-tos | review-required | L2 depth |
| DigiFinex | ws_live | exchange-tos | review-required | L2 depth |
| Pionex | ws_live | exchange-tos | review-required | L2 DEPTH |
| WEEX | ws_live | exchange-tos | review-required | L2 depth |
| Bitunix | ws_live | exchange-tos | review-required | L2 depth_book15 |
| HashKey Global | ws_live | exchange-tos | review-required | L2 depth |
| Bitrue | ws_live | exchange-tos | review-required | L2 depth_step0 |
| NDAX | ws_live | exchange-tos | review-required | L2 SubscribeLevel2 |
| edgeX | ws_live | exchange-tos | review-required | L2 depth |
| Bullish | ws_live | exchange-tos | review-required | L2 l2Orderbook |
| Extended | ws_live | exchange-tos | review-required | L2 orderbooks |
| GRVT | ws_live | exchange-tos | review-required | L2 v1.book.d |
| Pacifica | ws_live | exchange-tos | review-required | L2 book |
| ApeX Omni | ws_live | exchange-tos | review-required | L2 orderBook200 |
| BTSE | ws_live | exchange-tos | review-required | L2 update |
| Coinstore | ws_live | exchange-tos | review-required | L2 depth |
| Hotcoin | ws_live | exchange-tos | review-required | L2 trade.depth |
| Binance.US | ws_live | exchange-tos | review-required | L2 depth20 |
| BitTrade | ws_live | exchange-tos | review-required | L2 depth.step0 |
| WazirX | ws_live | exchange-tos | review-required | L2 depth |
| One Trading | ws_live | exchange-tos | review-required | L2 ORDER_BOOK, L2 BOOK_TICKER |
| Aevo | ws_live | exchange-tos | review-required | L2 orderbook-100ms, L2 book-ticker |
| Zaif | ws_live | exchange-tos | review-required | L2 stream |
