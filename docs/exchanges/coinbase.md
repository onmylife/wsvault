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

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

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

## 수집할 때 알아둘 점

- 주소는 `wss://ws-feed.exchange.coinbase.com`(Exchange 피드)입니다. 내장 수집기는 거래 중인 모든 상품의 `matches`와 `ticker_batch`를 구독합니다. `ticker_batch`는 값이 바뀌었을 때 5초마다 최우선 호가를 줍니다.
- 호가창 `level2_batch`(스냅샷 뒤 변경분)는 BTC-USD, BTC-EUR, BTC-GBP, BTC-USDT, ETH-USD, SOL-USD, XRP-USD만 받습니다. `ticker`는 이 가운데 BTC 네 개만 받습니다.
- 연결 하나에 상품 100개, 구독 요청 하나에 50개를 넣습니다. 모두 7개쯤의 연결을 씁니다.
- 문서에 적힌 제한: 요청은 주소당 초당 8번, 메시지는 초당 100개, 같은 상품과 채널의 구독은 10개.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 체결의 `side`는 먼저 걸려 있던 주문의 방향입니다. 시장가로 거래한 쪽은 그 반대이며 레코드의 `side`는 뒤집어 넣습니다.
- 호가 변경분 한 메시지에 매수와 매도가 섞여 옵니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 5분, 15분, 1시간, 일. 30분, 4시간, 주, 월봉은 없습니다.
- wsvault는 한 번에 봉 290개 길이의 기간을 요청합니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 32% | 18% | 100% | 18% | 12% | 8.1% | 8.0% | 4.0배 작음 |
| 호가창 | 47.4 MB | 32% | 18% | 100% | 18% | 11% | 8.5% | 8.5% | 3.7배 작음 |
| 체결 | 11.1 MB | 31% | 18% | 100% | 18% | 14% | 10% | 10% | 3.0배 작음 |
| 티커 | 8.58 MB | 25% | 13% | 100% | 12% | 7.3% | 3.6% | 3.6% | 6.8배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 21.6 | 0.25 | 128 | 0.08 | 276 |
| Parquet zstd | 12.2 | 0.47 | 128 | 0.15 | 307 |
| WSVault 레벨 1 | 67.1 | 1.0 | 250 | 1.6 | 204 |
| WSVault 레벨 2 | 12.1 | 2.5 | 182 | 1.9 | 221 |
| WSVault 레벨 3 | 7.72 | 13.0 | 375 | 2.3 | 330 |
| WSVault 레벨 4 | 5.46 | 36.1 | 416 | 1.8 | 285 |
| WSVault 레벨 5 | 5.39 | 166.4 | 454 | 1.9 | 286 |
<!-- /size-table -->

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
