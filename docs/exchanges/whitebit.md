# WhiteBIT

아카이브와 옵션에서 쓰는 거래소 이름: `whitebit` · 시장: 현물, 무기한(`_PERP`, USDT 정산)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades_update` | trade |
| `market_update` (period 86400) | ticker |
| `bookTicker_update` | bbo |
| `depth_update` | orderbook (전체 재전송이면 스냅샷) |
| `candles_update` | 정규화 미변환 (원본 무손실 저장) · 행에 간격 정보 없음 |
| 응답 | 정규화 미변환 (원본 무손실 저장) |

## 수집 파일과 봉투(envelope)

- 파일 이름: `whitebit_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- JSON-RPC `{"method":"…_update","params":[..]}`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `amount` / `type` / `id` / `time` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `last`, `open`, `high`, `low`, `volume`, `deal` | ticker 필드 |

**bbo**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[time, msg time, market, update id, bid, bid qty, ask, ask qty]` | bbo 필드 |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `update_id` / `past_update_id` | seq_start, seq_end / seq_prev |

## 알려진 한계

- 캔들은 정규화 미변환입니다(행에 간격 정보 없음, 원본 무손실 저장).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://wss.whitebit.com/ws`입니다.

| 채널 | 종목 |
|---|---|
| `trades`, `market` | 거래 중인 현물과 무기한 전부. `XAU_PERP`처럼 코인이 아닌 무기한도 있습니다 |
| `bookTicker` | 모든 시장. 빈 목록으로 구독하면 연결 하나로 다 받습니다 |
| `depth` (50단계) | BTC_USDT, BTC_PERP |

- `trades_subscribe`는 요청 하나에 시장을 100개까지 받습니다. 같은 연결에서 다시 보내면 앞의 구독에 더해지지 않고 **바뀝니다**. 그래서 연결마다 한 번만 보내고, 100개가 넘으면 연결을 늘립니다.
- `depth_subscribe`는 요청 하나에 시장 하나입니다. 마지막 값을 `true`로 보내야 앞의 구독에 더해집니다.
- 수집기는 BTC_USDT와 BTC_PERP의 `bookTicker`를 모두 남기고, 나머지 시장은 1분에 하나로 줄입니다. `market`은 모든 시장을 10초에 하나로 줄입니다.
- 봉은 행에 간격이 없어 묻지 않습니다.
- 호가는 처음 한 번만 전체이고 그 뒤는 변경분입니다. `past_update_id`는 확인한 모든 행에서 바로 앞 행의 `update_id`와 같았습니다(2026-12-28). 다르면 빠진 행이 있는 것입니다.
- `bookTicker` 한 연결에 현물과 무기한이 섞여 옵니다. 이름이 `_PERP`로 끝나면 무기한입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 32% | 18% | 100% | 18% | 14% | 4.8% | 4.8% | 6.6배 작음 |
| 현물 호가창 | 38.5 MB | 35% | 20% | 100% | 19% | 19% | 5.4% | 5.4% | 6.5배 작음 |
| 현물 체결 | 4.27 MB | 22% | 13% | 100% | 12% | 5.9% | 3.7% | 3.7% | 5.9배 작음 |
| 현물 티커 | 2.74 MB | 29% | 13% | 100% | 12% | 8.3% | 4.2% | 4.2% | 6.9배 작음 |
| 현물 최우선 호가 | 21.6 MB | 22% | 13% | 100% | 12% | 8.6% | 3.7% | 3.7% | 6.1배 작음 |
| **선물 모든 채널** | 67.1 MB | 25% | 15% | 100% | 14% | 9.6% | 3.7% | 3.7% | 6.8배 작음 |
| 선물 호가창 | 19.3 MB | 28% | 16% | 100% | 15% | 12% | 4.0% | 4.0% | 6.9배 작음 |
| 선물 체결 | 30.4 MB | 20% | 12% | 100% | 12% | 5.7% | 3.3% | 3.3% | 6.2배 작음 |
| 선물 티커 | 5.85 MB | 28% | 12% | 100% | 11% | 7.4% | 3.3% | 3.3% | 8.7배 작음 |
| 선물 최우선 호가 | 11.5 MB | 22% | 13% | 100% | 13% | 7.8% | 3.7% | 3.7% | 5.8배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 21.2 | 0.28 | 126 | 0.08 | 329 |
| Parquet zstd | 12.4 | 0.42 | 122 | 0.12 | 265 |
| WSVault 레벨 1 | 67.1 | 1.4 | 158 | 1.6 | 140 |
| WSVault 레벨 2 | 11.8 | 2.8 | 115 | 1.7 | 159 |
| WSVault 레벨 3 | 9.08 | 13.9 | 299 | 1.7 | 142 |
| WSVault 레벨 4 | 3.21 | 89.2 | 544 | 1.7 | 270 |
| WSVault 레벨 5 | 3.21 | 92.2 | 552 | 1.6 | 270 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 16.8 | 0.19 | 173 | 0.06 | 340 |
| Parquet zstd | 10.0 | 0.28 | 173 | 0.09 | 299 |
| WSVault 레벨 1 | 67.1 | 1.1 | 147 | 1.2 | 172 |
| WSVault 레벨 2 | 9.60 | 1.4 | 123 | 1.2 | 254 |
| WSVault 레벨 3 | 6.41 | 9.8 | 266 | 1.4 | 134 |
| WSVault 레벨 4 | 2.46 | 51.3 | 429 | 1.4 | 239 |
| WSVault 레벨 5 | 2.46 | 50.3 | 431 | 1.4 | 240 |
<!-- /size-table -->

## 예제

```sh
wsvault pack whitebit_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o whitebit.wsvault
wsvault read --summary whitebit.wsvault
wsvault read whitebit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("whitebit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('whitebit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
