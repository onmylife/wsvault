# Poloniex

아카이브와 옵션에서 쓰는 거래소 이름: `poloniex` · 시장: 현물 · 심볼: `BTC_USDT` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `trades` | trade | `id` / `price` / `quantity` / `takerSide` / `createTime` → trade_id / price / base_qty / side / event_ts_us |
| `book` | orderbook (스냅샷, 5단계) | `bids` / `asks` / `id` / `createTime` → bids / asks / seq_start, seq_end / event_ts_us |
| `ticker` | ticker | `close` / `open` / `high` / `low` / `quantity` / `amount` / `ts` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다.
- 소켓 하나에 200종목까지, 세 채널씩 싣고 요청 하나에 채널 하나와 100종목을 적습니다. 문서상 한도는 주소당 연결 2,000개, 연결당 초당 요청 500번입니다. 종목 수 한도는 적혀 있지 않습니다.
- 20초마다 `{"event":"ping"}`을 보냅니다. 75초 동안 조용하면 다시 연결합니다.
- `book`은 5단계 호가를 매번 통째로 보냅니다. 바뀐 값만 보내는 채널은 `book_lv2`이며 내장 수집기는 쓰지 않습니다.
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 티커는 BTC-USDT까지 모든 종목을 10초에 하나만 남깁니다. 체결은 줄이지 않습니다.
- 전 종목을 줄이지 않고 받으면 원문이 하루 약 45 GB입니다(2026-12-27, 90초 동안 잰 값을 하루로 늘림).

## 알려진 한계

- 체결의 `ts`는 보낸 시각이라 같은 체결도 연결마다 다릅니다. 두 파일을 견줄 때는 `id`나 `createTime`을 쓰세요. `event_ts_us`는 `createTime`입니다.
- `book_lv2`는 정규화 대상이 아니며 `rows_unknown`으로 셉니다(원본 보존).

## 과거 자료

- REST(`/markets/{symbol}/candles`)로 일봉을 받을 수 있습니다. 내장 출처 목록은 LTC, XRP, DOGE, DASH, XMR, XLM, ETH, ETC, ZEC의 BTC 가격 일봉을 한 번에 최대 500개씩 요청합니다. 가장 오래된 날짜는 확인 안 됨.
- 문서상 한도는 한 종목 요청이 초당 200번, 전 종목 요청이 초당 30번입니다. 캔들 요청의 한도는 따로 적혀 있지 않아 1초에 한 번만 묻습니다.
- 체결과 호가의 과거 자료를 받는 길은 확인 안 됨.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 26% | 12% | 100% | 11% | 4.0% | 2.9% | 2.8% | 9.1배 작음 |
| 호가창 | 28.5 MB | 25% | 12% | 100% | 12% | 4.1% | 3.5% | 3.5% | 7.3배 작음 |
| 체결 | 15.7 MB | 24% | 13% | 100% | 13% | 5.2% | 2.4% | 2.4% | 9.8배 작음 |
| 티커 | 22.9 MB | 22% | 6.6% | 100% | 5.3% | 1.7% | 1.1% | 1.1% | 21배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 17.6 | 0.19 | 139 | 0.06 | 332 |
| Parquet zstd | 8.36 | 0.24 | 141 | 0.08 | 312 |
| WSVault 레벨 1 | 67.1 | 0.78 | 270 | 0.53 | 204 |
| WSVault 레벨 2 | 7.43 | 1.5 | 176 | 0.61 | 226 |
| WSVault 레벨 3 | 2.68 | 5.0 | 325 | 0.88 | 278 |
| WSVault 레벨 4 | 1.93 | 19.2 | 319 | 1.0 | 259 |
| WSVault 레벨 5 | 1.91 | 75.0 | 339 | 0.88 | 261 |
<!-- /size-table -->

## 예제

```sh
wsvault read --summary poloniex_spot_20261228T030000Z.jsonl
wsvault read poloniex_spot_20261228T030000Z.jsonl --limit 5
```
