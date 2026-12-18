# BingX

아카이브와 옵션에서 쓰는 거래소 이름: `bingx` · 시장: 현물, USDT-M 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `SYM@trade` | trade |
| `SYM@bookTicker` | bbo |
| `SYM@depthN` | orderbook (스냅샷) |
| `SYM@ticker` | ticker |
| `SYM@markPrice` | derivative |
| `SYM@kline_*` | candle |
| `SYM@lastPrice`, `ping`, 응답 | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bingx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기는 gzip을 푼 JSON `{"code","dataType":"SYM@kind","data"}`을 저장합니다. 시장은 파일 이름에서 정해집니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` / `t` / `T` | price / base_qty / trade_id / event_ts_us |
| `m` (매수자가 메이커) | 무기한은 side, 현물은 0 |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c`, `L`, `B` `b`, `A` `a`, `o`, `h`, `l`, `v`, `q` | ticker 필드 |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 무기한 `[{o,h,l,c,v,T}]`, 현물 `K{t,o,h,l,c,v,q,n}` | candle 필드 |

**bbo** (`SYM@bookTicker`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `b` / `B`, `a` / `A` | bid / ask |
| `u` | update_id |
| `T`, else `E` | event_ts_us |

**orderbook** (`SYM@depthN`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` `[price, qty]` | 스냅샷, depth_limit N |
| `ts`, else `timestamp` | event_ts_us |

**derivative** (`SYM@markPrice`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` | mark_px |
| `E` | event_ts_us |

## 알려진 한계

- 현물 체결 방향: 현물에서 `m`의 의미를 데이터로 확정할 수 없어 `side`는 0입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack bingx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o bingx.wsvault
wsvault read --summary bingx.wsvault
wsvault read bingx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bingx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bingx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
