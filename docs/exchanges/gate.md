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

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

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
| `bids` / `asks` 또는 `b` / `a` | 호가 레벨 (선물은 × 계약 크기, 크기를 모르면 계약 수 `qty_contracts`) |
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

- 확인된 계약 크기: `BTC_USDT` 0.0001, `ETH_USDT` 0.01.
- 그 밖의 계약은 크기를 추측하지 않습니다. 체결은 `raw_contracts`만 있고, 호가창은 계약 수로 주며, 미결제약정과 청산 수량은 null입니다. `futures.book_ticker`와 `futures.candlesticks`는 레코드를 만들지 않습니다(`rows_bad`로 집계). 원본은 모두 남습니다.
- 1계약 미만 선물 체결은 size 0으로 들어오므로 수량이 null입니다.
- 현물 티커는 시가를 보내지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 현물 주소는 `wss://api.gateio.ws/ws/v4/`, 선물 주소는 `wss://fx-ws.gateio.ws/v4/ws/usdt`입니다. 내장 수집기는 모든 현물과 USDT 무기한의 체결을 구독합니다.
- 호가창 변경분(`order_book_update`)은 BTC·ETH·SOL·XRP_USDT만 받습니다. 나머지 현물은 20단계 스냅샷 `spot.order_book`을 받아 심볼마다 1분에 한 번만 저장합니다. 나머지 선물의 호가창은 받지 않습니다.
- 모든 계약의 전체 호가창을 요청하면 선물 서버가 연결을 닫습니다(2026-12-28).
- 티커와 봉은 BTC만 받습니다. 청산은 `futures.public_liquidates`에 `!all`을 넣어 전체를 받습니다.
- 선물은 연결당 100개씩 0.15초 간격, 현물은 연결당 200개씩 0.05초 간격으로 구독합니다. 문서에서 구독 수 제한은 찾지 못했습니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 선물 호가의 단계는 배열이 아니라 `{"p","s"}` 객체입니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주. wsvault는 한 번에 봉 900개 길이의 기간을 요청합니다. 요청 간격이 0.5초보다 짧으면 연결이 끊깁니다.
- `download.gatedata.org`에서 파일로도 받습니다: 현물 1분봉, 현물 체결, 선물 펀딩비는 한 달 파일, 현물·선물 호가창은 한 시간 파일입니다.
- 내려받은 현물 체결의 방향은 1이 매수, 2가 매도입니다. 2026-11-30 자료의 19건을 `/api/v4/spot/trades`의 `side`와 체결 번호로 맞춰 모두 같은 것을 확인했습니다. 현물 호가창 파일은 반대로 1이 매도 호가, 2가 매수 호가입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 35% | 22% | 100% | 22% | 5.2% | 3.7% | 3.7% | 9.4배 작음 |
| 현물 호가창 | 45.7 MB | 41% | 26% | 100% | 26% | 5.7% | 4.1% | 4.1% | 9.9배 작음 |
| 현물 체결 | 20.9 MB | 19% | 11% | 100% | 10% | 4.0% | 2.8% | 2.8% | 6.9배 작음 |
| **선물 모든 채널** | 67.1 MB | 20% | 11% | 100% | 11% | 3.9% | 2.3% | 2.3% | 8.5배 작음 |
| 선물 호가창 | 26.2 MB | 23% | 14% | 100% | 14% | 5.2% | 3.5% | 3.5% | 6.8배 작음 |
| 선물 체결 | 39.7 MB | 15% | 8.2% | 100% | 7.9% | 3.1% | 1.4% | 1.4% | 10배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 23.5 | 0.19 | 124 | 0.06 | 339 |
| Parquet zstd | 14.7 | 0.27 | 126 | 0.08 | 308 |
| WSVault 레벨 1 | 67.1 | 0.97 | 236 | 0.45 | 204 |
| WSVault 레벨 2 | 14.6 | 2.0 | 172 | 0.56 | 223 |
| WSVault 레벨 3 | 3.49 | 5.7 | 341 | 0.97 | 330 |
| WSVault 레벨 4 | 2.50 | 23.3 | 362 | 1.2 | 281 |
| WSVault 레벨 5 | 2.47 | 79.1 | 392 | 1.1 | 281 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 13.2 | 0.17 | 164 | 0.06 | 307 |
| Parquet zstd | 7.39 | 0.27 | 162 | 0.08 | 288 |
| WSVault 레벨 1 | 67.1 | 0.72 | 274 | 0.83 | 204 |
| WSVault 레벨 2 | 7.15 | 1.3 | 209 | 0.88 | 225 |
| WSVault 레벨 3 | 2.64 | 4.9 | 402 | 1.1 | 336 |
| WSVault 레벨 4 | 1.56 | 11.9 | 364 | 1.3 | 251 |
| WSVault 레벨 5 | 1.54 | 21.8 | 362 | 1.1 | 235 |
<!-- /size-table -->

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
