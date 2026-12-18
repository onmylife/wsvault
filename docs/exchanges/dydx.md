# dYdX v4

아카이브와 옵션에서 쓰는 거래소 이름: `dydx` · 시장: 무기한

## 지원 범위

| 채널 | Canonical 레코드 |
|---|---|
| `v4_trades` | trade |
| `v4_orderbook` | orderbook (스냅샷 / 업데이트) |
| `v4_candles` | candle |
| `v4_markets` | derivative (오라클 가격을 인덱스로, 다음 펀딩, 미결제약정) |
| `connected`, other types | 미지원 |

파서가 알지만 대응하는 Canonical 레코드가 없는 행은 `read --summary`에서 `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계됩니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: `dydx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- Indexer 행 `{"type":"subscribed"|"channel_data","channel","id","contents"}`. `subscribed` 행은 스냅샷입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `size` / `side` / `id` / `createdAt` | price / base_qty / side / trade_id / event_ts_us |
| `type` (`LIQUIDATED`) | is_liquidation |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `oraclePrice` / `nextFundingRate` / `openInterest` | index_px / next_funding_rate / open_interest_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `startedAt` / `resolution` / OHLC / `baseTokenVolume` / `usdVolume` / `trades` | candle 필드 |

## 알려진 한계

- 호가창 행에는 거래소 시각도 시퀀스도 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack dydx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o dydx.wsvault
wsvault read --summary dydx.wsvault
wsvault read dydx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("dydx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('dydx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
