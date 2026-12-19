# Coincheck

아카이브와 옵션에서 쓰는 거래소 이름: `coincheck` · 시장: 현물(`btc_jpy` → `BTC-JPY`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `["btc_jpy",{"bids","asks","last_update_at"}]` | orderbook (업데이트) |
| 체결 배열 `[[..], ..]` | trade |

A1 실측(2026-12-18 10:00 UTC): 11,170행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `coincheck_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 호가창은 `[페어, {..}]`, 체결은 배열의 배열입니다(한 메시지 안에서 최신 체결이 먼저).

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[시각(초), ID, 페어, 가격, 수량, 테이커 쪽, 테이커 주문 ID, 메이커 주문 ID, ..]` | event_ts_us, trade_id, raw_symbol, price, base_qty, side |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` (수량 `"0"`은 그 가격 삭제) | 호가 레벨 |
| `last_update_at` (초) | event_ts_us |

## 알려진 한계

- 체결 방향은 체결 직후 업데이트에서 잔량이 줄어든 쪽으로 확인했습니다(buy → 매도호가 감소 5,121건, 매수호가 감소 112건).
- 시각은 초 단위입니다. 호가창 스냅샷과 시퀀스 번호가 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack coincheck_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o coincheck.wsvault
wsvault read --summary coincheck.wsvault
wsvault read coincheck.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coincheck.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coincheck.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
