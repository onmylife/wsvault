# Bitso

아카이브와 옵션에서 쓰는 거래소 이름: `bitso` · 시장: 현물(`btc_mxn`, `btc_usd`, `btc_usdt`, `btc_ars`, `btc_usds` → `BTC-MXN` 등)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades` | trade |
| REST 호가 스냅샷 `{"success":true,"payload":{..}}` (수집기가 접속할 때 기록) | orderbook (스냅샷) |
| `diff-orders`: 주문 하나하나의 변화(주문 ID, 남은 수량) | 정규화 미변환 (원본 무손실 저장) · 가격대별 수량이 아니며, 이미 있던 주문의 남은 수량을 알 수 없어 호가창에 적용할 수 없음 |
| `orders`: 상위 20개 주문 | 정규화 미변환 (원본 무손실 저장) |
| `ka`(연결 유지), 구독 응답 | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 10:00 UTC): 240,094행 중 체결 74행이 레코드, `diff-orders` 239,840행과 `ka` 180행은 정규화 미변환.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bitso_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"type","book","payload"}`. REST 스냅샷은 `payload`에 `sequence`, `updated_at`, `bids`/`asks`(`{"book","price","amount"}`)가 있습니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `r` / `a` / `i` | price / base_qty / trade_id |
| `t` (테이커 쪽: 0 buy, 1 sell) | side |
| `x` (ms) | event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `amount` | 호가 레벨 |
| `sequence` | seq_start, seq_end |
| `updated_at` | event_ts_us |

## 알려진 한계

- `t`가 테이커 쪽이라는 것은 체결의 메이커 주문 ID(`mo`)를 `diff-orders`에서 찾아 확인했습니다: 메이커 주문은 146건 모두 `t`의 반대 쪽입니다. `a`는 기초자산 수량입니다(`v` = `a` × `r`).
- 호가창은 접속 때의 REST 스냅샷뿐이며, 이후 변화(`diff-orders`)는 주문 단위라 변환하지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack bitso_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o bitso.wsvault
wsvault read --summary bitso.wsvault
wsvault read bitso.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitso.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitso.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
