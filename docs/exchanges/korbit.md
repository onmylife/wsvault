# Korbit

아카이브와 옵션에서 쓰는 거래소 이름: `korbit` · 시장: 현물 (KRW)

## 지원 범위

| 채널 | Canonical 레코드 |
|---|---|
| `trade` | trade |
| `ticker` | ticker |
| `orderbook` | orderbook (스냅샷) |
| 수집기 최우선 호가 행 | bbo |

파서가 알지만 대응하는 Canonical 레코드가 없는 행은 `read --summary`에서 `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계됩니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: `korbit_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 페이로드 `{"type":..,"symbol":"btc_krw","data":..}`. `btc_krw`는 `BTC-KRW`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `qty` | price / base_qty |
| `isBuyerTaker` | side 1 / -1 |
| `tradeId` | trade_id |
| `snapshot` | is_snapshot |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `close` / `open` / `high` / `low` | last_px / open_24h / high_24h / low_24h |
| `bestBidPrice` / `bestAskPrice` | bid_px / ask_px |
| `volume` / `quoteVolume` | vol_24h_base / turnover_24h_quote |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids[]` / `asks[]` `price`, `qty` | 호가 레벨 |

## 알려진 한계

- 호가창에 시퀀스 번호가 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack korbit_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst -o korbit.wsvault
wsvault read --summary korbit.wsvault
wsvault read korbit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("korbit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('korbit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
