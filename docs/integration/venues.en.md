# Venues and access

The 43 parsers include Kraken Futures under Kraken. A separate row describes that service. Implemented means a parser exists. Channel labels include logical parser names. Check the linked documentation before sending subscription messages.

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
| [BitoPro](../exchanges/bitopro.md) | cex_spot | implemented | ORDER_BOOK · documented | — · unverified | — · unverified |
| [Bitkub](../exchanges/bitkub.md) | cex_spot | implemented | market.trade.*, market.ticker.*, depthchanged · documented | — · unverified | — · unverified |
| [BTC Markets](../exchanges/btcmarkets.md) | cex_spot | implemented | trade, tick, orderbookUpdate · documented | — · unverified | — · unverified |
| [CoinDCX](../exchanges/coindcx.md) | cex_spot | implemented | new-trade, depth-snapshot, depth-update · documented | — · unverified | — · unverified |
| [BtcTurk](../exchanges/btcturk.md) | cex_spot | implemented | 421 / 422, 402, 431 · documented | — · unverified | — · unverified |
| [Foxbit](../exchanges/foxbit.md) | cex_spot | implemented | SubscribeTrades / TradeDataUpdateEvent, SubscribeLevel1 / Level1UpdateEvent, SubscribeLevel2 / Level2UpdateEvent · documented | — · unverified | — · unverified |
| [BloFin](../exchanges/blofin.md) | cex_perp | implemented | trades, tickers, books5, funding-rate, candle1m · documented | — · unverified | — · unverified |
| [Lighter](../exchanges/lighter.md) | dex_perp | implemented | trade, order_book, market_stats · documented | — · unverified | — · unverified |
| [Polymarket](https://docs.polymarket.com/api-reference/wss/market) | prediction | cataloged | book, last_trade_price · documented | user orders, user trades · account · API_KEY, SECRET, PASSPHRASE | — · unverified |
| [Chainlink Data Streams](https://docs.chain.link/data-streams/reference/overview) | oracle | cataloged | — · unverified | — · unverified | reports · contract · CHAINLINK_API_KEY, CHAINLINK_API_SECRET |
| [Chainlink On-chain](https://docs.chain.link/data-feeds) | oracle | cataloged | latestRoundData · documented | — · unverified | — · unverified |
| [Pyth](https://docs.pyth.network/) | oracle | cataloged | Hermes SSE · unverified | — · unverified | Pyth Pro licensed feeds · contract · PYTH_API_KEY |
| [RedStone](https://docs.redstone.finance/) | oracle | cataloged | Data packages · unverified | — · unverified | — · unverified |
| [BitMEX](https://www.bitmex.com/app/wsAPI) | cex_perp | cataloged | trade, orderBookL2 · documented | — · unverified | — · unverified |
| [Kraken Futures](https://docs.kraken.com/api/docs/futures-api/websocket/book/) | cex_perp | implemented | book, trade · unverified | open_orders_verbose · account · KRAKEN_FUTURES_API_KEY, KRAKEN_FUTURES_API_SECRET | — · unverified |
| [Kalshi](https://docs.kalshi.com/) | prediction | cataloged | — · unverified | orderbook_delta · account · API_KEY_ID, PRIVATE_KEY | — · unverified |
| [Drift](https://docs.drift.trade/) | dex_perp | cataloged | orderbook · unverified | — · unverified | — · unverified |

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
| Binance | spot | trade | day | unknown | 2023-01-18 | enabled | binance-nc | `https://data.binance.vision/data/spot/daily/trades/{symbol}/{symbol}-trades-{date}.zip` |
| Binance | perp | trade | day | unknown | — | enabled | binance-nc | `https://data.binance.vision/data/futures/um/daily/trades/{symbol}/{symbol}-trades-{date}.zip` |
| Hyperliquid | perp | orderbook | day | unknown | — | planned | exchange-tos | `https://hyperliquid.gitbook.io/hyperliquid-docs/historical-data` |
| OKX | spot | orderbook | day | unknown | 2022-12-31 | enabled | exchange-tos | `https://static.okx.com/cdn/okx/match/orderbook/L2/400lv/daily/{ymd}/{symbol}-L2orderbook-400lv-{date}.tar.gz` |
| Bybit | perp | orderbook | day | unknown | — | enabled | exchange-tos | `https://quote-saver.bycsi.com/orderbook/linear/{symbol}/{date}_{symbol}_ob500.data.zip` |
| Bybit | perp | trade | day | unknown | 2023-01-18 | enabled | exchange-tos | `https://public.bybit.com/trading/{symbol}/{symbol}{date}.csv.gz` |
| Bitget | spot | trade | day | unknown | — | planned | exchange-tos | `https://www.bitget.com/data-download` |
| Gate | spot | candle | month | unknown | 2023-01-01 | enabled | exchange-tos | `https://download.gatedata.org/spot/candlesticks_1m/{ym}/{symbol}-{ym}.csv.gz` |
| BitMEX | perp | trade | day | unknown | — | planned | exchange-tos | `https://public.bitmex.com/data/trade/{ymd}.csv.gz` |

## Provenance and policy

Official files carry official_archive separately. Binance archive files receive the internal binance-nc restriction. Review the applicable terms before distribution.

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
