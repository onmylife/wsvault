# Bitstamp

아카이브와 옵션에서 쓰는 거래소 이름: `bitstamp` · 시장: 현물

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `live_trades_*` `trade` | trade |
| `order_book_*` `data` | orderbook (스냅샷) |
| `diff_order_book_*` `data` | orderbook (업데이트) |
| `bts:*` 이벤트(구독 응답 등) | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bitstamp_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"event","channel","data"}`. 심볼은 채널 이름의 접미사(`btcusd`)입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price_str` / `amount_str` / `id` | price / base_qty / trade_id |
| `type` (0 buy, 1 sell) | side |
| `microtimestamp` | event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` | 호가 레벨 |

## 알려진 한계

- 시퀀스 번호가 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack bitstamp_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitstamp.wsvault
wsvault read --summary bitstamp.wsvault
wsvault read bitstamp.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitstamp.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitstamp.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
