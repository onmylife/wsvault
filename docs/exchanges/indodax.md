# Indodax

아카이브와 옵션에서 쓰는 거래소 이름: `indodax` · 시장: 현물(`btcidr`, `btcusdt` → `BTC-IDR`, `BTC-USDT`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `market:trade-activity-<pair>` | trade |
| `market:order-book-<pair>` | orderbook (스냅샷) |
| 연결·구독 응답(`id`) | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 10:00 UTC): 10,303행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `indodax_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- Centrifugo 형식 `{"result":{"channel","data":{"data":..,"offset"}}}`.
- 웹소켓 프레임 하나에 메시지 두 개가 공백으로 이어져 오면, 수집기는 그 프레임을 한 행(`"m":{..} {..}`)으로 남깁니다. `read`는 두 메시지를 모두 읽고 `sub_idx`를 이어 붙입니다(A1 사흘치 509,446행 중 1,762행).

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[페어, 시각(초), ID, 테이커 쪽, 가격, 호가통화 금액, 기초자산 수량]` | raw_symbol, event_ts_us, trade_id, side, price, -, base_qty |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bid` / `ask`의 `price`와 `<기초자산>_volume`(예: `btc_volume`) | 호가 레벨 |
| `offset` (채널 발행 번호) | seq_start, seq_end |

## 알려진 한계

- `quote_qty`는 가격 × 수량입니다(행의 호가통화 금액은 원 단위로 잘려 있음). 체결 방향은 같은 시각 연속 체결의 가격 방향으로 확인했습니다(473건 중 2건만 반대).
- 시각은 초 단위이고, 호가창 행에는 거래소 시각이 없습니다(수신 시각을 씀).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack indodax_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o indodax.wsvault
wsvault read --summary indodax.wsvault
wsvault read indodax.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("indodax.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('indodax.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
