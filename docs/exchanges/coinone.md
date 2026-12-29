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

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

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

## 수집할 때 알아둘 점

- 주소는 `wss://stream.coinone.co.kr`입니다. 내장 수집기는 KRW 전체 코인의 `TRADE`, `ORDERBOOK`, `TICKER`를 구독합니다.
- 연결 하나에 코인 50개(구독 150개)를 넣습니다. IP 하나에 허용되는 연결은 20개라 그보다 적게 씁니다.
- 연결이 너무 많으면 `4290`으로 거절됩니다.
- 연결을 유지하려면 `{"request_type":"PING"}`을 보냅니다. 수집기는 20초마다 보냅니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 다시 구독했을 때 `Invalid Topic`(오류 코드 160012)이 약 15분 동안 오다가 저절로 풀린 적이 한 번 있습니다(2026-12-24). 원인은 확인 안 됨.
- `is_seller_maker`가 `true`이면 매수자가 시장가로 산 체결입니다.
- 마켓 목록은 `/public/v2/markets/KRW`에서 읽습니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 3분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월. 한 번에 200개씩 옵니다.
- 문서에 적힌 제한은 1분에 1,200번입니다.
- 응답 안에 코인 이름이 없습니다. 어떤 요청의 답인지 따로 적어 두어야 합니다.
- 마지막 봉은 아직 끝나지 않은 봉입니다.
- 다시 상장된 코인은 폐지 전 봉과 상장 뒤 봉이 한 줄로 이어져 오고, 그 사이는 비어 있습니다(페이코인: 2023-04-24~2024-04-18 없음).
- 오래된 주봉 가운데 목요일에 시작하는 것이 있습니다(996개).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 23% | 7.7% | 100% | 6.4% | 1.4% | 1.2% | 1.2% | 19배 작음 |
| 호가창 | 56.4 MB | 21% | 6.1% | 100% | 5.6% | 1.3% | 1.0% | 1.0% | 21배 작음 |
| 체결 | 1.21 MB | 18% | 10% | 100% | 9.0% | 3.9% | 3.2% | 3.2% | 5.4배 작음 |
| 티커 | 9.49 MB | 29% | 7.2% | 100% | 5.0% | 1.9% | 1.3% | 1.3% | 22배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 15.6 | 0.11 | 126 | 0.05 | 341 |
| Parquet zstd | 5.18 | 0.14 | 124 | 0.06 | 329 |
| WSVault 레벨 1 | 67.1 | 0.91 | 273 | 0.70 | 205 |
| WSVault 레벨 2 | 4.30 | 2.6 | 150 | 0.72 | 223 |
| WSVault 레벨 3 | 0.97 | 4.1 | 379 | 0.67 | 334 |
| WSVault 레벨 4 | 0.80 | 12.3 | 356 | 0.97 | 329 |
| WSVault 레벨 5 | 0.79 | 39.4 | 368 | 0.83 | 226 |
<!-- /size-table -->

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
