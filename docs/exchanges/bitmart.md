# BitMart

아카이브와 옵션에서 쓰는 거래소 이름: `bitmart` · 시장: 현물 · 심볼: `BTC_USDT` → `BTC-USDT`

!!! warning "문을 닫은 거래소입니다"
    BitMart는 거래소 공지에 따라 2026-08-26에 거래를 끝냈습니다. 그 뒤에도 소켓은 시장을 따라 움직이는 가격을 보냈지만(2026-12-27~28 확인), 고객의 실제 거래로 볼 수 없습니다. 이 페이지는 이미 받아 둔 파일을 읽을 때 쓰세요.

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `spot/trade` | trade | `price` / `size` / `side` / `ms_t` → price / base_qty / side / event_ts_us |
| `spot/depth5` | orderbook (스냅샷, 5단계) | `bids` / `asks` / `ms_t` → bids / asks / event_ts_us |
| `spot/ticker` | ticker | `last_price` / `bid_px` / `bid_sz` / `ask_px` / `ask_sz` / `open_24h` / `high_24h` / `low_24h` / `base_volume_24h` / `quote_volume_24h` |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

## 수집할 때 알아둘 점

- 종목 목록 주소(`api-cloud.bitmart.com`)는 공개 DNS에서 찾을 수 없습니다(2026-12-27). 그래서 내장 수집기는 BTC-USDT 한 종목만 구독합니다.
- 문서상 한도는 연결당 채널 115개, 요청 하나에 20개, 주소당 연결 20개, 1분에 연결 30번입니다.
- 메시지는 압축되어 옵니다. 15초마다 글자 `ping`을 보냅니다.

## 알려진 한계

- 체결 번호를 보내지 않아 `trade_id`는 `{event_ts_us}_{메시지 안 순서}`로 만듭니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 13.5 MB | 24% | 13% | 100% | 13% | 4.9% | 4.0% | 3.7% | 5.9배 작음 |
| 호가창 | 8.26 MB | 25% | 13% | 100% | 13% | 5.1% | 4.2% | 4.2% | 5.8배 작음 |
| 체결 | 4.34 MB | 21% | 13% | 100% | 11% | 3.2% | 2.3% | 2.3% | 9.1배 작음 |

현물 모든 채널 13.5 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 3.20 | 0.04 | 79 | 0.01 | 130 |
| Parquet zstd | 1.74 | 0.06 | 77 | 0.02 | 128 |
| WSVault 레벨 1 | 13.5 | 0.25 | 75 | 0.17 | 62 |
| WSVault 레벨 2 | 1.76 | 0.47 | 60 | 0.14 | 50 |
| WSVault 레벨 3 | 0.65 | 1.1 | 96 | 0.17 | 74 |
| WSVault 레벨 4 | 0.54 | 4.0 | 117 | 0.31 | 77 |
| WSVault 레벨 5 | 0.50 | 13.7 | 113 | 0.19 | 65 |
<!-- /size-table -->

## 예제

```sh
wsvault read --summary bitmart_spot_20261228T030000Z.jsonl
wsvault read bitmart_spot_20261228T030000Z.jsonl --limit 5
```
