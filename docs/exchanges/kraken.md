# Kraken

아카이브와 옵션에서 쓰는 거래소 이름: `kraken` · 시장: 현물(v2), 선형 멀티 담보 무기한(`PF_`)

## 지원 범위

| 채널 | Canonical 레코드 |
|---|---|
| spot `trade` | trade |
| spot `ticker` | ticker |
| 현물 `book` | orderbook (스냅샷 / 업데이트, checksum 포함) |
| spot `ohlc` | candle |
| futures `trade`, `trade_snapshot` | trade |
| futures `book_snapshot` / `book` | orderbook |
| 선물 `ticker` | ticker + derivative + 미결제약정 |
| `heartbeat`, `status`, `event` and `method` replies | 미지원 |
| futures other than `PF_` | 미지원 |

파서가 알지만 대응하는 Canonical 레코드가 없는 행은 `read --summary`에서 `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계됩니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: `kraken_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 현물 v2는 `{"channel","type","data":[..]}`, 선물은 `{"feed","product_id",..}`입니다. `XBT`는 `BTC`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `qty` / `side` | price / base_qty / side |
| `trade_id` (spot) / `uid` (futures) | trade_id |
| 선물 `type` = `fill` | is_liquidation false |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `last`, `bid` `bid_qty`, `ask` `ask_qty`, `high`, `low`, `volume` | ticker 필드, open_24h = last − change |
| futures `volumeQuote` | turnover_24h_quote |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `markPrice` / `index` | mark_px / index_px |
| `relative_funding_rate` / `relative_funding_rate_prediction` | funding_rate / next_funding_rate |
| `next_funding_rate_time` | next_funding_ts_us |
| `openInterest` | open_interest_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `interval` / `interval_begin` / OHLC / `volume` / `trades` | interval_sec / open_ts_us / OHLC / vol_base / trade_count |

## 알려진 한계

- 선물 `funding_rate`(계약당 USD 금액)는 쓰지 않고 상대 비율을 씁니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack kraken_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o kraken.wsvault
wsvault read --summary kraken.wsvault
wsvault read kraken.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("kraken.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('kraken.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
