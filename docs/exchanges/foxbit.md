# Foxbit

`foxbit` · `spot` · btcbrl → BTC-BRL · ethbrl → ETH-BRL

| 채널 | 레코드 | 원본 필드 |
|---|---|---|
| `SubscribeTrades / TradeDataUpdateEvent` | `trade` | [0] trade_id, [2] base_qty, [3] price, [6] event_ts_us, [8] side |
| `SubscribeLevel1 / Level1UpdateEvent` | `ticker` | LastTradedPx, LastTradedQty, BestBid, BestOffer, Rolling24HrVolume |
| `SubscribeLevel2 / Level2UpdateEvent` | `orderbook` | [0] seq, [2] event_ts_us, [3] action, [6] price, [8] qty_base, [9] side |

n으로 채널을 구분하고 o 문자열을 JSON으로 읽습니다. 메시지에는 종목 이름이 없고 번호(InstrumentId)만 있습니다. 이름은 거래소의 공개 목록(2026-12-29)에서 가져오며, 목록에 없는 번호는 숫자 그대로 둡니다. 배열 인덱스는 0부터 셉니다. 체결 [8]은 0 매수, 1 매도입니다. 호가 [9]는 0 매수호가, 1 매도호가입니다. 구독 응답은 스냅샷으로 묶고 변경은 원래 순서대로 내보냅니다. 삭제는 action=2와 수량 0을 확인합니다. 세션 고저는 24시간 값으로 쓰지 않습니다.

## 수집할 때 알아둘 점

- 내장 수집기는 거래 중인 모든 종목의 체결을 받습니다. 시세와 호가(20단계)는 비트코인(번호 1)만 받습니다.
- 구독할 때 종목을 번호로 적습니다. 번호와 이름은 `GetInstruments` 목록에 함께 있습니다. 원본 파일만으로는 이름을 알 수 없으니 이 목록도 보관하세요.
- 구독 수 한도는 거래소 문서에서 찾지 못했습니다. 2026-12-29에 133종목을 연결 하나로 요청했고 거절은 없었습니다. 요청은 0.25초 간격으로 보냅니다.
- 90초 동안 자료가 없으면 수집기가 연결을 다시 엽니다.
- 체결을 구독하면 종목마다 지난 체결을 50개까지 먼저 받습니다. 다시 연결하면 같은 체결이 또 올 수 있으며, 레코드에는 `is_snapshot`을 표시합니다.
- 호가는 구독할 때 한 번만 전체를 주고 그 뒤에는 바뀐 가격만 줍니다. 전체 호가의 [0]은 순번이 아니라 목록 안의 위치라서 `seq_start`·`seq_end`를 `null`로 둡니다.

[표준 스키마](../spec/canonical.md) · 변환되지 않은 행도 `read --raw`로 확인할 수 있습니다.

```sh
wsvault read --summary foxbit_spot_20261218T030000Z.jsonl
wsvault read foxbit_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 22% | 13% | 100% | 14% | 14% | 7.5% | 7.4% | 2.9배 작음 |
| 호가창 | 56.2 MB | 23% | 15% | 100% | 16% | 16% | 6.0% | 5.9% | 3.8배 작음 |
| 티커 | 9.90 MB | 11% | 4.5% | 100% | 4.4% | 4.4% | 2.2% | 2.2% | 4.9배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 14.5 | 0.21 | 155 | 0.08 | 298 |
| Parquet zstd | 8.88 | 0.41 | 156 | 0.11 | 293 |
| WSVault 레벨 1 | 67.1 | 0.86 | 150 | 1.1 | 172 |
| WSVault 레벨 2 | 9.61 | 1.8 | 121 | 1.2 | 254 |
| WSVault 레벨 3 | 9.61 | 4.8 | 307 | 1.2 | 254 |
| WSVault 레벨 4 | 5.01 | 81.1 | 315 | 1.6 | 231 |
| WSVault 레벨 5 | 4.94 | 189.1 | 393 | 1.4 | 231 |
<!-- /size-table -->
