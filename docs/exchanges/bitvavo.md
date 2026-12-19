# Bitvavo

아카이브와 옵션에서 쓰는 거래소 이름: `bitvavo` · 시장: 현물(`BTC-EUR`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade` | trade |
| `book` | orderbook (업데이트) |
| `ticker24h` | ticker |
| `candle` | candle |
| `subscribed` | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 10:00 UTC): 43,028행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bitvavo_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"event",..}`, 시장은 `market`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `amount` / `id` | price / base_qty / trade_id |
| `side` (테이커 쪽) | side |
| `timestampNs` (없으면 `timestamp`) | event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `nonce` | seq_start, seq_end |
| `bids` / `asks` (수량 0은 그 가격 삭제) | 호가 레벨 |
| `timestamp` (ns) | event_ts_us |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `last`, `bid`/`bidSize`, `ask`/`askSize`, `open`, `high`, `low` | ticker 필드 |
| `volume` / `volumeQuote` | vol_24h_base / turnover_24h_quote |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `interval` | interval |
| `[시작 시각, 시가, 고가, 저가, 종가, 거래량]` | open_ts_us, open, high, low, close, vol_base |

## 알려진 한계

- `side`가 테이커 쪽이라는 것은 같은 시각 연속 체결의 가격 방향으로 확인했습니다(2,827건 중 6건만 반대). 1분 캔들 거래량은 그 분의 체결 합계와 같습니다(361분 중 335분).
- 수집한 `book` 행은 업데이트뿐이라 스냅샷이 없습니다. 캔들의 마감 여부는 행에 없어 `null`입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack bitvavo_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o bitvavo.wsvault
wsvault read --summary bitvavo.wsvault
wsvault read bitvavo.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitvavo.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitvavo.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
