# Gemini

아카이브와 옵션에서 쓰는 거래소 이름: `gemini` · 시장: 현물

## 지원 범위

| 채널 | Canonical 레코드 |
|---|---|
| `l2_updates` | orderbook (심볼별 첫 행은 호가창 전체)과 그 안의 최근 체결 |
| `trade` | trade |
| `candles_*_updates` | candle |
| `heartbeat` | 미지원 |

파서가 알지만 대응하는 Canonical 레코드가 없는 행은 `read --summary`에서 `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계됩니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: `gemini_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- Market data v2 행 `{"type",..}`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `quantity` / `side` / `tid` / `timestamp` | price / base_qty / side / trade_id / event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `changes` `[side, price, quantity]` | 호가 레벨 |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `changes` `[MTS, OPEN, HIGH, LOW, CLOSE, VOLUME]` | candle 필드 |

## 알려진 한계

- 호가창 행에는 거래소 시각도 시퀀스도 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack gemini_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o gemini.wsvault
wsvault read --summary gemini.wsvault
wsvault read gemini.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("gemini.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('gemini.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
