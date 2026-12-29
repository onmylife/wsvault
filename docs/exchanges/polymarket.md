# Polymarket

아카이브와 옵션에서 쓰는 거래소 이름: `polymarket` · 예측 시장 · `market_type`은 `spot`

## 지원 범위

'정규화 미변환'의 뜻은 [거래소 목록](index.md)에 있습니다. 원본은 모두 무손실로 저장됩니다.

| 메시지 (`event_type`) | Canonical 레코드 (`read`) |
|---|---|
| `last_trade_price` | trade |
| `book`, 구독 직후 오는 `book` 배열 | orderbook (스냅샷) |
| `price_change` | orderbook (업데이트) |
| `best_bid_ask` | bbo (수량은 `null`) |
| `new_market`, `market_resolved`, `tick_size_change` | 정규화 미변환 (원본 무손실 저장) |

## 필드 매핑

**공통**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `asset_id` (결과 토큰 번호) | symbol / raw_symbol |
| `timestamp` (ms) | event_ts_us |

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `size` | price (한 주당 USDC) / base_qty (주 수) |
| `side`: BUY / SELL | side 1 / -1 |
| 체결 번호 없음: `{event_ts_us}_0` | trade_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks`의 `price`, `size` | 호가 레벨 |
| `price_changes[]`의 `price`, `size`, `side` (`size` 0은 그 가격 삭제) | 호가 레벨 |
| `seq` | seq_start, seq_end |

**bbo**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `best_bid` / `best_ask` | bid_px / ask_px |

## 수집할 때 알아둘 점

- 내장 수집기는 전체 시장을 받지 않습니다. 열린 시장이 4만 개가 넘습니다(2026-12-27). 연결할 때마다 24시간 거래량이 많은 시장 목록을 읽어, 앞에서부터 시장마다 토큰 2개씩, 모두 12개까지 받습니다.
- 그래서 다시 연결하면 받는 시장이 달라질 수 있습니다. 두 수집기를 함께 돌려도 고른 시장이 서로 다를 수 있습니다. 정해진 시장을 계속 받으려면 설정 `credentials`의 `asset_ids`에 토큰 번호를 적으세요.
- 구독 요청은 연결 하나에 한 번이며, 토큰 번호를 모두 담아 보냅니다.
- 20초마다 글자 `PING`을 보냅니다. 120초 동안 자료가 없으면 다시 연결합니다.
- 접속하는 곳에 따라 HTTP 451로 거절됩니다. 이때는 그곳에서 받을 수 없습니다.
- 호가는 `book`이 전체, `price_change`가 바뀐 가격입니다. 변경분을 솎아 내면 호가를 다시 만들 수 없습니다.

## 알려진 한계

- `symbol`은 긴 숫자로 된 결과 토큰 번호입니다. 시장의 질문과 결과 이름은 체결·호가 메시지에 없습니다. 수집기가 함께 저장하는 시장 목록에서 찾으세요. 한 시장의 두 결과는 토큰이 서로 다릅니다.
- 체결 번호를 만들 때 시각만 쓰므로, 같은 토큰에서 같은 밀리초에 난 체결은 `trade_id`가 같습니다. 이 번호만으로 중복을 지우지 마세요.
- 한 `price_change`에 두 결과 토큰의 변경이 함께 들어 있습니다. 토큰별로 나눠 적용하세요.
- `side`가 테이커 쪽이라는 것은 직전 최우선 호가와 비교해 확인했습니다(458건 모두 일치).
- 호가 배열은 최우선 가격이 먼저가 아닐 수 있습니다. 표본의 `bids`는 가장 낮은 가격부터였습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 11% | 4.9% | 100% | 4.8% | 1.9% | 1.0% | 1.0% | 11배 작음 |
| 호가창 | 64.3 MB | 11% | 4.8% | 100% | 4.7% | 1.8% | 1.0% | 1.0% | 11배 작음 |
| 최우선 호가 | 1.97 MB | 12% | 5.0% | 100% | 4.7% | 1.4% | 0.88% | 0.88% | 13배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 7.65 | 0.10 | 126 | 0.05 | 258 |
| Parquet zstd | 3.29 | 0.14 | 125 | 0.06 | 257 |
| WSVault 레벨 1 | 67.1 | 0.84 | 147 | 1.5 | 172 |
| WSVault 레벨 2 | 3.21 | 1.3 | 125 | 1.4 | 174 |
| WSVault 레벨 3 | 1.26 | 5.9 | 194 | 1.3 | 135 |
| WSVault 레벨 4 | 0.69 | 30.6 | 276 | 1.4 | 167 |
| WSVault 레벨 5 | 0.69 | 24.9 | 277 | 1.3 | 167 |
<!-- /size-table -->

## 예제

```sh
wsvault read --summary polymarket_spot_20261228T000000Z_live_run-1-1.jsonl
wsvault read polymarket_spot_20261228T000000Z_live_run-1-1.jsonl -t trade --limit 5
```
