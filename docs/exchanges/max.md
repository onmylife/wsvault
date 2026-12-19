# MAX

아카이브와 옵션에서 쓰는 거래소 이름: `max` · 시장: 현물(`btctwd`, `btcusdt` → `BTC-TWD`, `BTC-USDT`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `book` `snapshot` / `update` | orderbook (스냅샷 / 업데이트) |
| `trade` | trade (`snapshot`은 최근 체결, `is_snapshot`) |
| `ticker` | ticker |
| `kline` | candle |
| `subscribed` | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 10:00 UTC): 49,366행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"c","e","M",..,"T"}`: `c` 채널, `e` `snapshot`/`update`, `M` 시장, `T` ms.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `v` / `T` | price / base_qty / event_ts_us |
| `tr`: up → buy, down → sell (테이커) | side |
| 체결 ID 없음: `<T>_<메시지 안 순번>` | trade_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `fi` / `li` | seq_start / seq_end |
| `b` / `a` (수량 0은 그 가격 삭제) | 호가 레벨 |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `tk`: `C`, `O`, `H`, `L`, `v` | last_px, open_24h, high_24h, low_24h, vol_24h_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `k`: `ST` / `R` / `O`, `H`, `L`, `C` / `v` / `qv` / `x` | open_ts_us / interval / open, high, low, close / vol_base / turnover_quote / is_closed |

## 알려진 한계

- `tr`이 테이커 쪽이라는 것은 체결 직후 업데이트에서 잔량이 줄어든 쪽으로 확인했습니다(up → 매도호가 감소 849건, 매수호가 감소 0건; down → 매수호가 663건, 매도호가 0건). 1분 캔들 거래량은 그 분의 체결 합계와 같습니다(327분 중 248분).
- 체결 ID가 없어 `trade_id`는 `<T>_<순번>`이며, 같은 밀리초의 다른 메시지와 겹칠 수 있습니다. 티커에는 최우선 호가와 거래대금이 없어 `null`입니다. `rpi` 표시는 옮기지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o max.wsvault
wsvault read --summary max.wsvault
wsvault read max.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("max.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('max.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
