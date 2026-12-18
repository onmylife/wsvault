# Hyperliquid

아카이브와 옵션에서 쓰는 거래소 이름: `hyperliquid` · 시장: 무기한(USDC), 현물 페어(`PURR/USDC`, `@107`)

## 지원 범위

| 채널 | Canonical 레코드 |
|---|---|
| `trades` | trade |
| `bbo` | bbo |
| `l2Book`, `l2Book_REF` | orderbook (스냅샷) |
| `candle` | candle |
| `activeAssetCtx` (무기한) | derivative (mark_funding, open_interest) |
| `l2Book_AGG*`, `subscriptionResponse`, `pong` | 미지원 |

파서가 알지만 대응하는 Canonical 레코드가 없는 행은 `read --summary`에서 `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계됩니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: `hyperliquid_perp_20261217T000000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기 봉투 `{"r","us","m":{"channel","data"}}` 또는 레코더 행 `{"stream","ts_utc","raw"}`.
- 무기한 코인(`BTC`)은 `BTC-USDC`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `px` / `sz` | price / base_qty |
| `side` (`B` / `A`) | side 1 / -1 |
| `tid` | trade_id |
| `time` | event_ts_us |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `ctx.markPx` / `oraclePx` / `funding` | mark_px / index_px / funding_rate |
| `ctx.openInterest` | open_interest_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `t` / `o h l c` / `v` / `n` | open_ts_us / OHLC / vol_base / trade_count |

## 알려진 한계

- 24시간 컨텍스트 필드(`prevDayPx`, `dayBaseVlm`, `dayNtlVlm`)는 집계 구간을 데이터로 확정할 수 없어 매핑하지 않습니다.
- 캔들에는 마감 여부 플래그가 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack hyperliquid_perp_20261217T000000Z_raw_run-1-1.jsonl.zst -o hyperliquid.wsvault
wsvault read --summary hyperliquid.wsvault
wsvault read hyperliquid.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("hyperliquid.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('hyperliquid.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
