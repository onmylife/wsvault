# Independent Reserve

아카이브와 옵션에서 쓰는 거래소 이름: `indepres` · 시장: 현물(`xbt-aud`, `xbt-sgd` 등 → `BTC-AUD`, `BTC-SGD`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `ticker-*` `Trade` | trade |
| 같은 체결의 두 번째 사본(아래 참고) | 정규화 미변환 (원본 무손실 저장) |
| `orderbook-*` `NewOrder` / `OrderChanged` / `OrderCanceled` | 정규화 미변환 (원본 무손실 저장) · 주문 하나하나의 변화이며 적용할 스냅샷이 없음 |
| `Subscriptions` | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 10:00 UTC): 487,378행 중 체결 46건이 레코드, 나머지(주문 이벤트와 체결의 두 번째 사본)는 정규화 미변환.

## 수집 파일과 봉투(envelope)

- 파일 이름: `indepres_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"Channel","Nonce","Data","Time","Event"}`.
- 체결은 구독한 ticker 채널마다 한 번씩, 연달아 옵니다(구독하지 않은 `xbt-usd`, `xbt-nzd` 체결도). 직전 체결과 `TradeGuid`가 같은 사본은 건너뜁니다. A1 사흘치 2,739건이 모두 두 번, 항상 연달아 왔습니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `TradeGuid` / `Price` / `Volume` | trade_id / price / base_qty |
| `Side` (테이커 쪽) | side |
| `Pair` (채널 이름이 아님) | raw_symbol |
| `TradeDate` (현지 오프셋 포함) | event_ts_us |

## 알려진 한계

- `Side`가 테이커 쪽이라는 것은 두 주문 중 먼저 들어와 있던 쪽으로 확인했습니다(64건 중 61건).
- 호가창은 정규화하지 않습니다(주문 단위 이벤트뿐, 스냅샷 없음).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack indepres_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o indepres.wsvault
wsvault read --summary indepres.wsvault
wsvault read indepres.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("indepres.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('indepres.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
