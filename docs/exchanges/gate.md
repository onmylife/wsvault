# Gate

아카이브와 옵션에서 쓰는 거래소 이름: `gate` · 시장: 현물, USDT 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `spot.trades`, `futures.trades` | trade |
| `*.book_ticker` | bbo |
| `spot.order_book`, `futures.order_book` | orderbook (스냅샷) |
| `*.order_book_update` | orderbook (업데이트, `full`이면 스냅샷) |
| `spot.tickers` | ticker |
| `futures.tickers` | ticker + derivative + 미결제약정 |
| `*.candlesticks` | candle |
| `futures.public_liquidates` | derivative (liquidation) |
| `subscribe` 응답, `*.pong` | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `gate_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"time","time_ms","channel","event","result"}`. `event`가 `update` / `all`인 행만 데이터를 담습니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| spot `amount` | base_qty |
| 선물 `size` (부호 있는 계약 수) | 부호로 side, raw_contracts, base_qty = abs(size) × 계약 크기 |
| `id` / `create_time_ms` | trade_id / event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` 또는 `b` / `a` | 호가 레벨 (선물은 × 계약 크기) |
| `U` / `u` / `lastUpdateId` / `id` | seq_start / seq_end |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `last`, `highest_bid`, `lowest_ask`, `high_24h`, `low_24h`, `base_volume`, `quote_volume` | ticker 필드 |
| futures `volume_24h_base` / `volume_24h_quote` | vol_24h_base / turnover_24h_quote |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `mark_price` / `index_price` / `funding_rate` / `funding_rate_indicative` | mark_funding 필드 |
| `funding_interval` / `funding_next_apply` | funding_interval_sec / next_funding_ts_us |
| `total_size` | open_interest_base (× 계약 크기) |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| spot `a` / `v` | vol_base / turnover_quote |
| futures `v` / `a` | vol_base (× size) / turnover_quote |
| `w` | is_closed |

**bbo** (`*.book_ticker`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `s` | symbol |
| `b` / `B`, `a` / `A` | bid / ask. 선물 수량은 계약 수 × 확인된 계약 크기 |
| `u` | update_id |
| `t` (ms) | event_ts_us |

## 알려진 한계

- 사용하는 계약 크기: `BTC_USDT` 0.0001, `ETH_USDT` 0.01. 1계약 미만 선물 체결은 size 0으로 들어오므로 수량이 null입니다.
- 현물 티커는 시가를 보내지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack gate_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o gate.wsvault
wsvault read --summary gate.wsvault
wsvault read gate.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("gate.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('gate.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
