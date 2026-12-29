# bitFlyer

`bitflyer` · `BTC_JPY, FX_BTC_JPY → BTC-JPY`

## 채널과 원본 필드

- `lightning_executions_* → trade`
- `id / price / size / side / exec_date`
- `lightning_board_snapshot_* → orderbook (snapshot)`
- `lightning_board_* → orderbook (delta)`
- `lightning_ticker_* → ticker`
- `ltp / best_bid / best_ask / volume_by_product`

JSON-RPC의 `params.message`를 읽습니다. `FX_` 상품을 레버리지 시장 구분값 `perp`로 분리합니다. 체결 배열 순서를 유지하고 BUY는 매수, SELL은 매도입니다. 호가에는 수신 시각을 씁니다.

## 수집할 때 알아둘 점

- 내장 수집기는 목록에 있는 모든 상품의 체결을 받습니다. 호가와 시세는 `BTC_JPY`와 `FX_BTC_JPY`만 받습니다.
- 구독 수 한도는 거래소 문서에서 찾지 못했습니다. 2026-12-29에 9종목을 연결 하나로 요청했고 거절은 없었습니다. 요청은 0.15초 간격으로 보냅니다.
- 60초 동안 자료가 없으면 수집기가 연결을 다시 엽니다.
- `board_snapshot`은 호가 전체이며, 표본(2026-12-25)에서 약 0.3초마다 300단계씩 왔습니다. `board`는 바뀐 가격만입니다. 수량 0은 삭제입니다.
- 호가 메시지에는 거래소 시각과 순번이 없습니다. 빠진 변경분을 번호로 찾을 수 없으므로 다음 스냅샷에서 호가를 다시 맞추세요.
- `BTC_JPY`와 `FX_BTC_JPY`는 `symbol`이 모두 `BTC-JPY`입니다. `market_type`이나 `raw_symbol`까지 보고 나누세요.

수량 단위는 각 종목의 기초 코인입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary bitflyer_spot_20261218T030000Z.jsonl
wsvault read bitflyer_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 24% | 6.8% | 100% | 6.6% | 3.6% | 2.7% | 2.6% | 8.9배 작음 |
| 호가창 | 56.9 MB | 24% | 6.1% | 100% | 5.9% | 3.0% | 2.4% | 2.4% | 9.8배 작음 |
| 체결 | 1.71 MB | 17% | 10% | 100% | 9.9% | 7.2% | 4.5% | 4.5% | 3.8배 작음 |
| 티커 | 8.49 MB | 18% | 9.4% | 100% | 9.5% | 6.7% | 3.9% | 3.9% | 4.6배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 16.1 | 0.17 | 123 | 0.05 | 328 |
| Parquet zstd | 4.58 | 0.18 | 124 | 0.08 | 334 |
| WSVault 레벨 1 | 67.1 | 0.94 | 270 | 1.5 | 205 |
| WSVault 레벨 2 | 4.43 | 1.6 | 176 | 1.5 | 223 |
| WSVault 레벨 3 | 2.44 | 8.1 | 354 | 1.8 | 307 |
| WSVault 레벨 4 | 1.80 | 15.3 | 355 | 1.7 | 248 |
| WSVault 레벨 5 | 1.77 | 66.2 | 353 | 1.5 | 248 |
<!-- /size-table -->
