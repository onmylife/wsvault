# KuCoin

아카이브와 옵션에서 쓰는 거래소 이름: `kucoin` · 시장: 현물, USDT-M 무기한

## 지원 범위

| 채널 | Canonical 레코드 |
|---|---|
| `/market/match`, `/contractMarket/execution` | trade |
| `/market/ticker`, `/contractMarket/tickerV2` | bbo |
| `/spotMarket/level2Depth5`, `50`, `/contractMarket/level2Depth5`, `50` | orderbook (스냅샷) |
| `/market/level2`, `/contractMarket/level2` | orderbook (업데이트) |
| `/market/snapshot`, `/contractMarket/snapshot` | ticker |
| `/contract/instrument` (`mark.index.price`, `funding.rate`) | derivative |
| `/market/candles`, `/contractMarket/limitCandle` | candle |
| `welcome`, `ack`, `pong` | 미지원 |

파서가 알지만 대응하는 Canonical 레코드가 없는 행은 `read --summary`에서 `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계됩니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: `kucoin_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"topic","type":"message","subject","data"}`. `/contract…` 토픽은 무기한입니다. `XBTUSDTM`은 `BTC-USDT`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `size` / `side` / `tradeId` | price / base_qty (무기한: raw_contracts, × 계약 크기) / side / trade_id |

**bbo**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bestBid` / `bestBidPrice`, `bestBidSize`, `bestAsk…`, `sequence` | bid / ask / update_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks`, `changes`, `change` ("price,side,size") | 호가 레벨 |
| `sequence`, `sequenceStart` / `sequenceEnd` | seq_start / seq_end |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `lastTradedPrice`, `buy`, `sell`, `open`, `high`, `low`, `vol`, `volValue` | ticker 필드 |
| 무기한 `lastPrice`, `price24HoursBefore`, `highPrice`, `lowPrice`, `volume`, `turnover` | ticker 필드 |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `[t, o, c, h, l, volume, turnover]` | OHLC, vol_base, turnover_quote |
| perp `[t, o, c, h, l, turnover, lots]` | vol_base = lots × size |

## 알려진 한계

- 사용하는 계약 크기: `XBTUSDTM` 0.001, `ETHUSDTM` 0.01.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack kucoin_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o kucoin.wsvault
wsvault read --summary kucoin.wsvault
wsvault read kucoin.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("kucoin.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('kucoin.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
