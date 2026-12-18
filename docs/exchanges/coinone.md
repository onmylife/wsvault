# Coinone

아카이브와 옵션에서 쓰는 거래소 이름: `coinone` · 시장: 현물 (KRW)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `TRADE` | trade |
| `TICKER` | ticker |
| `ORDERBOOK` | orderbook (스냅샷) |
| 수집기 최우선 호가 행 | bbo |
| 구독 응답, pong | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `coinone_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기 봉투 안의 페이로드 `{"channel":..,"data":{..}}`. 심볼은 `target_currency`-`quote_currency`입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `qty` | price / base_qty |
| `is_seller_maker` | true면 side 1, false면 -1 |
| `id` | trade_id |
| `timestamp` | event_ts_us |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `last` / `first` / `high` / `low` | last_px / open_24h / high_24h / low_24h |
| `bid_best_price` `_qty`, `ask_best_price` `_qty` | bid / ask |
| `target_volume` / `quote_volume` | vol_24h_base / turnover_24h_quote |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids[]` / `asks[]` `price`, `qty` | 호가 레벨 |
| `id` | seq_start / seq_end |

**bbo** (수집기 최우선 호가 행)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c` | symbol / raw_symbol |
| `b` / `bs` | bid_px / bid_qty (가격이나 수량이 0이면 그쪽 `null`) |
| `a` / `as` | ask_px / ask_qty (같음) |
| (계산) | mid_px / spread, 양쪽이 있을 때 |
| `t` | event_ts_us |
| — | update_id `null` |

## 알려진 한계

- 수집기의 최우선 호가 행에는 대상 통화(`BTC`)만 있어 기준 통화는 KRW로 봅니다.
- 호가창에는 메시지 `id` 외에 시퀀스 번호가 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack coinone_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o coinone.wsvault
wsvault read --summary coinone.wsvault
wsvault read coinone.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coinone.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coinone.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
