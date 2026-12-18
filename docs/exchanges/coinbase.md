# Coinbase

아카이브와 옵션에서 쓰는 거래소 이름: `coinbase` · 시장: 현물 (Exchange 피드와 Advanced Trade)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| Exchange 피드 `match`, `last_match` | trade |
| Exchange 피드 `ticker` | ticker |
| Exchange 피드 `snapshot` / `l2update` | orderbook (스냅샷 / 업데이트) |
| Advanced Trade `market_trades` | trade |
| Advanced Trade `ticker`, `ticker_batch` | ticker |
| Advanced Trade `l2_data` | orderbook |
| Advanced Trade `candles` | candle (5분) |
| `heartbeat(s)`, `subscriptions` | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `coinbase_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- Exchange 피드 행은 `{"type",..}`, Advanced Trade 행은 `{"channel","timestamp","events":[..]}`입니다. 시각은 ISO 8601이며 마이크로초까지 보존합니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `size` / `trade_id` / `time` | price / base_qty / trade_id / event_ts_us |
| `side` (메이커 주문) | side는 그 반대 (테이커) |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price`, `last_size`, `best_bid` `_size`, `best_ask` `_size` | ticker 필드 |
| `open_24h` / `high_24h` / `low_24h` / `volume_24h` | 24시간 필드 (turnover는 null) |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `changes` `[side, price, size]`, `updates[]` | 호가 레벨 |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `start` / OHLC / `volume` | open_ts_us / OHLC / vol_base |

## 알려진 한계

- 이 채널들의 호가창에는 시퀀스 번호가 없습니다.
- Advanced Trade 티커는 시가를 보내지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack coinbase_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o coinbase.wsvault
wsvault read --summary coinbase.wsvault
wsvault read coinbase.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coinbase.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coinbase.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
