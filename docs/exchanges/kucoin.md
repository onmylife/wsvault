# KuCoin

아카이브와 옵션에서 쓰는 거래소 이름: `kucoin` · 시장: 현물, USDT-M 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `/market/match`, `/contractMarket/execution` | trade |
| `/market/ticker`, `/contractMarket/tickerV2` | bbo |
| `/spotMarket/level2Depth5`, `50`, `/contractMarket/level2Depth5`, `50` | orderbook (스냅샷) |
| `/market/level2`, `/contractMarket/level2` | orderbook (업데이트) |
| `/market/snapshot`, `/contractMarket/snapshot` | ticker |
| `/contract/instrument` (`mark.index.price`, `funding.rate`) | derivative |
| `/market/candles`, `/contractMarket/limitCandle` | candle |
| `welcome`, `ack`, `pong` | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 80,000행 중 169행 정규화 미변환: `pong`.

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

**derivative** (`/contract/instrument`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| subject `mark.index.price`: `markPrice` / `indexPrice` | mark_px / index_px |
| subject `funding.rate`: `fundingRate` | funding_rate |
| `timestamp` | event_ts_us |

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
