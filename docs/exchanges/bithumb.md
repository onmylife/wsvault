# Bithumb

아카이브와 옵션에서 쓰는 거래소 이름: `bithumb` · 시장: 현물 (KRW, BTC 마켓)

## 지원 범위

| 채널 | Canonical 레코드 |
|---|---|
| `trade` (`ty`) | trade |
| `ticker` | ticker |
| `orderbook` | orderbook (스냅샷) |
| 수집기 최우선 호가 행 | bbo |

파서가 알지만 대응하는 Canonical 레코드가 없는 행은 `read --summary`에서 `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계됩니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bithumb_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 업비트와 같은 페이로드 형태(`ty`, `cd`, …)이며 수집기 봉투에 담겨 있습니다.
- 심볼은 `KRW-BTC`로 들어와 `BTC-KRW`가 됩니다.

## 필드 매핑

**trade, ticker, orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 업비트와 동일 | [업비트](upbit.md) 페이지 참고 |

## 알려진 한계

- 티커의 하루는 00:00 KST(15:00 UTC)에 시작하며, 그날 첫 틱은 `op` = `lp` = 0을 보냅니다. 0인 가격은 `null`로 기록합니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack bithumb_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst -o bithumb.wsvault
wsvault read --summary bithumb.wsvault
wsvault read bithumb.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bithumb.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bithumb.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
