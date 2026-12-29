# bitbank

`bitbank` · `btc_jpy → BTC-JPY`

## 채널과 원본 필드

- `transactions_* → trade`
- `transaction_id / price / amount / side / executed_at`
- `depth_whole_* → orderbook (snapshot, sequenceId)`
- `depth_diff_* → orderbook (delta, b / a / s / t)`
- `ticker_* → ticker`
- `last / buy / sell / open / high / low / vol`
- `candlestick_*` → 변환하지 않음 (원본 보존)

Socket.IO `42`의 room_name과 message.data를 읽습니다. 매수·매도는 테이커 기준이며 차분 호가의 수량 0은 삭제입니다.

## 수집할 때 알아둘 점

- 내장 수집기는 거래 중인 모든 종목의 체결을 받습니다. 호가(`depth_whole`, `depth_diff`)·시세·봉은 `btc_jpy`만 받습니다.
- 구독 수 한도는 거래소 문서에서 찾지 못했습니다. 2026-12-29에 62종목을 연결 하나로 요청했고 거절은 없었습니다.
- Socket.IO 방식입니다. 서버가 `0`을 보내면 `40`으로 답하고, `40`을 받은 뒤에 `join-room`을 보냅니다. 서버의 `2`에는 `3`으로 답해야 합니다.
- 90초 동안 자료가 없으면 수집기가 연결을 다시 엽니다.
- `depth_whole`은 호가 전체, `depth_diff`는 바뀐 가격만입니다. 둘을 잇는 번호는 `sequenceId`와 `s`이며, 레코드에서는 둘 다 `seq_start`·`seq_end`입니다.

수량 단위는 각 종목의 기초 코인입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary bitbank_spot_20261218T030000Z.jsonl
wsvault read bitbank_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 51.4 MB | 24% | 12% | 100% | 11% | 7.7% | 5.6% | 5.6% | 4.3배 작음 |
| 호가창 | 42.7 MB | 25% | 12% | 100% | 12% | 8.2% | 6.1% | 6.1% | 4.0배 작음 |
| 체결 | 2.07 MB | 17% | 10.0% | 100% | 9.3% | 8.1% | 5.3% | 5.3% | 3.2배 작음 |
| 티커 | 6.57 MB | 11% | 5.4% | 100% | 5.5% | 3.6% | 2.0% | 2.0% | 5.6배 작음 |

현물 모든 채널 51.4 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 12.3 | 0.10 | 109 | 0.04 | 270 |
| Parquet zstd | 5.98 | 0.17 | 107 | 0.06 | 265 |
| WSVault 레벨 1 | 51.4 | 0.72 | 180 | 0.50 | 160 |
| WSVault 레벨 2 | 5.80 | 1.5 | 121 | 0.64 | 176 |
| WSVault 레벨 3 | 3.97 | 6.0 | 382 | 1.1 | 358 |
| WSVault 레벨 4 | 2.89 | 66.5 | 447 | 1.2 | 359 |
| WSVault 레벨 5 | 2.89 | 70.8 | 445 | 1.3 | 326 |
<!-- /size-table -->
