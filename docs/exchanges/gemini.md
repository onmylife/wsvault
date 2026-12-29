# Gemini

아카이브와 옵션에서 쓰는 거래소 이름: `gemini` · 시장: 현물

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `l2_updates` | orderbook (심볼별 첫 행은 호가창 전체)과 그 안의 최근 체결 |
| `trade` | trade |
| `candles_*_updates` | candle |
| `heartbeat` | 정규화 미변환 (원본 무손실 저장) |

## 수집 파일과 봉투(envelope)

- 파일 이름: `gemini_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- Market data v2 행 `{"type",..}`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `quantity` / `side` / `tid` / `timestamp` | price / base_qty / side / trade_id / event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `changes` `[side, price, quantity]` | 호가 레벨 |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `changes` `[MTS, OPEN, HIGH, LOW, CLOSE, VOLUME]` | candle 필드 |

## 알려진 한계

- 호가창 행에는 거래소 시각도 시퀀스도 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://api.gemini.com/v2/marketdata`입니다. 거래소는 이 주소의 문서를 옛것으로 분류합니다. 언제 닫히는지는 확인 안 됨.
- 내장 수집기는 모든 현물 종목의 `l2`와 `candles_1m`을 묻습니다. 이름에 `perp`가 든 종목은 뺍니다. 종목 이름은 대문자로 물어야 합니다.
- 거래소는 한 종목을 1분에 한 번 넘게 요청하지 말라고 권합니다. 연결 수의 한도는 적혀 있지 않습니다. 수집기는 연결 하나에 100종목을 맡기고, 채널마다 요청 하나로 한꺼번에 묻습니다.
- 체결은 따로 구독할 수 없고 `l2`에 함께 옵니다. 그래서 모든 종목의 `l2`를 묻되, 호가 변경분은 btcusd만 남기고 나머지 종목은 버립니다. 체결은 모두 남깁니다.

데이터에서 조심할 점:

- 종목별 첫 `l2_updates`에는 호가창 전체와 최근 체결이 함께 있습니다. 그 체결은 `is_snapshot`이 참이며, 다시 연결할 때마다 또 옵니다. `trade_id`로 중복을 지우십시오.
- 그 뒤의 호가는 변경분입니다. 시퀀스가 없어 빠진 행이 있는지 알 수 없습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 15% | 8.7% | 100% | 8.8% | 2.8% | 2.0% | 2.0% | 7.5배 작음 |
| 호가창 | 66.2 MB | 15% | 8.6% | 100% | 8.7% | 2.7% | 2.0% | 2.0% | 7.5배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 10.0 | 0.12 | 153 | 0.05 | 337 |
| Parquet zstd | 5.83 | 0.19 | 152 | 0.08 | 253 |
| WSVault 레벨 1 | 67.1 | 0.62 | 258 | 0.61 | 204 |
| WSVault 레벨 2 | 5.90 | 1.1 | 172 | 0.58 | 224 |
| WSVault 레벨 3 | 1.89 | 4.3 | 492 | 1.1 | 366 |
| WSVault 레벨 4 | 1.33 | 22.8 | 472 | 0.62 | 225 |
| WSVault 레벨 5 | 1.33 | 22.0 | 470 | 0.80 | 225 |
<!-- /size-table -->

## 예제

```sh
wsvault pack gemini_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o gemini.wsvault
wsvault read --summary gemini.wsvault
wsvault read gemini.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("gemini.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('gemini.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
