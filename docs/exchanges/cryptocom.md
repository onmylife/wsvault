# Crypto.com

아카이브와 옵션에서 쓰는 거래소 이름: `cryptocom` · 시장: 현물, 무기한(`-PERP`)

## 지원 범위

| 채널 | Canonical 레코드 |
|---|---|
| `trade` | trade |
| `ticker` | ticker (무기한은 미결제약정 추가) |
| `book` | orderbook (스냅샷) |
| `candlestick` | candle |
| `mark`, `index`, `funding`, `estimatedfunding` | derivative |
| heartbeats, replies without `result.channel` | 미지원 |

파서가 알지만 대응하는 Canonical 레코드가 없는 행은 `read --summary`에서 `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계됩니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: `cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"id","method":"subscribe","result":{"channel","instrument_name","data"}}`. `id`가 1이면 최근 이력을 담은 구독 응답(`is_snapshot`), -1이면 푸시입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` / `s` / `d` / `t` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `a`, `b` `bs`, `k` `ks`, `h`, `l`, `v`, `vv` | last_px, 매수 호가, 매도 호가, 고가, 저가, vol_24h_base, turnover_24h_quote |
| `oi` | open_interest_base |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` / `u` | 호가 레벨 / seq |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `v` | 채널에 따라 mark_px / index_px / funding_rate / next_funding_rate |

## 알려진 한계

- 티커는 시가를 보내지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o cryptocom.wsvault
wsvault read --summary cryptocom.wsvault
wsvault read cryptocom.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("cryptocom.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('cryptocom.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
