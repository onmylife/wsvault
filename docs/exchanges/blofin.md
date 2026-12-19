# BloFin

`blofin` · `perp` · BTC-USDT

| 채널 | 레코드 | 원본 필드 |
|---|---|---|
| `trades` | `trade` | tradeId, price, size → raw_contracts, side, ts |
| `books5` | `orderbook` | bids/asks, depth_limit=5 |
| `tickers` | `ticker` | last, lastSize, bidPrice/bidSize, askPrice/askSize, volCurrency24h |
| `funding-rate` | `derivative` | fundingRate, fundingTime → next_funding_ts_us |
| `candle1m` | `candle` | [0] open_ts_us, [1–4] OHLC, [6] vol_base, [7] turnover_quote, [8] is_closed |

BTC-USDT 무기한만 지원합니다. 캔들 계약량과 BTC 거래량으로 1계약당 0.001 BTC를 확인했습니다. 체결·호가·티커 잔량에 같은 단위를 적용하고 체결에는 원계약 수도 보존합니다. 다른 상품으로 배수를 확장하지 않습니다. 구독 확인과 pong은 건너뜁니다.

[표준 스키마](../spec/canonical.md) · 변환되지 않은 행도 `read --raw`로 확인할 수 있습니다.

```sh
wsvault read --summary blofin_perp_20261218T030000Z.jsonl
wsvault read blofin_perp_20261218T030000Z.jsonl --limit 5
```
