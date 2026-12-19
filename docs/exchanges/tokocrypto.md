# Tokocrypto

아카이브와 옵션에서 쓰는 거래소 이름: `tokocrypto` · 시장: 현물(`btcidr`, `btcusdt` → `BTC-IDR`, `BTC-USDT`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `<symbol>@aggTrade` | trade |
| `<symbol>@depth20@1000ms` | orderbook (스냅샷, 20단계) |
| `<symbol>@miniTicker` | ticker |

A1 실측(2026-12-18 10:00 UTC): 68,208행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `tokocrypto_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 바이낸스식 결합 스트림 `{"stream","data"}`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `a` / `p` / `q` / `T` | trade_id / price / base_qty / event_ts_us |
| `m` (매수자가 메이커): true → sell, false → buy | side |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastUpdateId` | seq_start, seq_end |
| `bids` / `asks` | 호가 레벨 |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c`, `o`, `h`, `l` / `v` / `q` | last_px, open_24h, high_24h, low_24h / vol_24h_base / turnover_24h_quote |

## 알려진 한계

- `m`이 체결 방향을 정한다는 것은 직전 1초 호가와의 비교로 확인했습니다(약 91%가 맞는 쪽, 나머지는 1초 사이의 호가 변화). 티커의 `q` / `v`는 가격 근처여서 `v`가 기초자산 수량입니다.
- 호가창 행에는 거래소 시각이 없습니다(수신 시각을 씀).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack tokocrypto_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o tokocrypto.wsvault
wsvault read --summary tokocrypto.wsvault
wsvault read tokocrypto.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("tokocrypto.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('tokocrypto.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```

호가와 체결 모두 `raw_symbol`은 BTCIDR처럼 대문자로, `symbol`은 BTC-IDR처럼 기록합니다.
