# Phemex

아카이브와 옵션에서 쓰는 거래소 이름: `phemex` · 시장: 현물(스케일된 정수), USDT 무기한(실수 값, `_p` 채널), 코인 담보 무기한(24시간 값만)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| 현물 `trades`, 무기한 `trades_p` | trade |
| 현물 `book`, 무기한 `orderbook_p` | orderbook |
| 현물 `kline`, 무기한 `kline_p` | candle |
| `spot_market24h` (USDT 종목) | ticker |
| `perp_market24h_pack_p` | ticker + derivative |
| `market24h` (코인 담보 무기한) | ticker + derivative |
| 코인 담보 무기한의 `trades`, `book` | 정규화 미변환 (원본 무손실 저장) · 행에 스케일 없음 |
| `tick_p` (`.M<SYM>`) | derivative (마크 가격) |
| `result` / `error` 응답 | 정규화 미변환 (원본 무손실 저장) |

## 수집 파일과 봉투(envelope)

- 파일 이름: `phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 현물 값은 스케일된 정수(`Ep`, `Ev`)이며, 스케일은 행(`priceScale`, `qtyScale`, `valueScale`)이나 알려진 심볼 표에서 가져옵니다.
- 24시간 팩은 필드 이름 14개를 연결한 뒤 한 번만 보냅니다. 연결 도중에 시작한 파일에는 이름이 없습니다. 이때 행의 값이 14개이면 알려진 순서로 읽습니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[ts_ns, side, price, qty]` | event_ts_us, side, price, base_qty, trade_id는 `{ts_ns}_{i}` (거래소가 보내지 않음) |

**ticker와 derivative (팩)**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastRp`, `bidRp`, `askRp`, `openRp`, `highRp`, `lowRp`, `volumeRq`, `turnoverRv` | ticker 필드 |
| `markRp`, `indexRp`, `fundingRateRr`, `predFundingRateRr` | derivative 필드 |

**ticker와 derivative (`market24h`)**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `close`, `open`, `high`, `low` | ticker 가격(10,000으로 나눔) |
| `volume` / `turnover` | turnover_24h_quote (USD) / vol_24h_base (100,000,000으로 나눔) |
| `markPrice` / `indexPrice` | mark_px / index_px (10,000으로 나눔) |
| `fundingRate` / `predFundingRate` | funding_rate / next_funding_rate (100,000,000으로 나눔) |
| `openInterest` | open_interest_quote (USD) |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[ts, interval, lastClose, open, high, low, close, volume, turnover]` | candle 필드 |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `book` `bids` / `asks` `[priceEp, qtyEv]` | `priceScale` / `qtyScale`로 나눈 단계 |
| 무기한 `orderbook_p` `bids` / `asks` `[price, qty]` | 단계(실제 값) |
| `type` `snapshot` / `incremental`, `depth` | is_snapshot, depth_limit(스냅샷) |
| `sequence` | seq_start = seq_end |
| `timestamp` | event_ts_us |

## 알려진 한계

- 현물 체결·호가·봉은 스케일이 행에 있거나 알려진 심볼(`sBTCUSDT`)일 때만 변환합니다. 나머지는 원본만 남습니다.
- `spot_market24h`는 USDT 종목의 가격과 거래대금을 읽습니다(가격은 소수 8자리, 1,019개 시장에서 확인, 2026-12-28). 거래량의 자릿수는 코인마다 달라 `sBTCUSDT`가 아니면 `null`입니다. USDT가 아닌 종목은 변환하지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws.phemex.com`입니다. 옛 주소 `wss://phemex.com/ws`는 HTTP 410(없어짐)으로 답합니다(2026-12-27 확인).
- 15초마다 `server.ping`을 보냅니다.
- 문서의 한도는 연결 5개, 연결마다 구독 20개, 구독 하나에 종목 하나입니다. 그래서 무기한 311개의 체결을 모두 받을 수는 없습니다.

| 연결 | 내장 수집기가 묻는 것 |
|---|---|
| 현물 | sBTCUSDT의 체결, 호가, 1분봉. 모든 현물의 `spot_market24h` |
| 무기한 | BTCUSDT의 체결, 호가, 1분봉, 마크 가격. BTCUSD의 체결과 호가. 모든 USDT 무기한의 24시간 팩. 코인 담보 계약 8개의 `market24h` |

- 모든 현물의 `spot_market24h`는 1초에 84행쯤 옵니다(2026-12-28). 따로 정하지 않으면 모두 남깁니다. [`ticker_s`](../integration/hub.md#thinning)를 10으로 두면 종목마다 10초에 한 행만 남깁니다.
- 호가는 처음 한 번만 전체이고 그 뒤는 변경분입니다.

데이터에서 조심할 점:

- 체결 번호가 없습니다. `trade_id`는 시각과 메시지 안의 순서로 만든 값입니다. 한 메시지에 똑같은 체결이 둘 있으면 둘 다 진짜입니다.
- 체결과 호가의 시각은 나노초입니다.
- 코인 담보 계약에서는 `volume`이 USD 금액이고 `turnover`가 코인 수량입니다. 이름과 반대로 보이기 쉽습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 26% | 12% | 100% | 12% | 7.5% | 5.2% | 5.1% | 4.9배 작음 |
| 현물 호가창 | 16.3 MB | 23% | 15% | 100% | 14% | 12% | 6.4% | 6.4% | 3.6배 작음 |
| 현물 티커 | 42.8 MB | 24% | 10% | 100% | 11% | 4.9% | 4.1% | 4.1% | 6.0배 작음 |
| 현물 변환하지 않는 메시지 | 6.43 MB | 19% | 10% | 100% | 10% | 10% | 6.0% | 6.0% | 3.1배 작음 |
| **선물 모든 채널** | 67.1 MB | 34% | 15% | 100% | 15% | 10% | 7.2% | 7.0% | 4.7배 작음 |
| 선물 호가창 | 26.3 MB | 27% | 17% | 100% | 17% | 7.0% | 6.2% | 6.2% | 4.3배 작음 |
| 선물 티커 | 29.2 MB | 33% | 12% | 100% | 12% | 12% | 6.6% | 6.6% | 5.0배 작음 |
| 선물 변환하지 않는 메시지 | 10.8 MB | 25% | 16% | 100% | 16% | 13% | 6.5% | 6.5% | 3.8배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 17.2 | 0.24 | 137 | 0.09 | 376 |
| Parquet zstd | 8.00 | 0.30 | 138 | 0.11 | 328 |
| WSVault 레벨 1 | 67.1 | 1.1 | 310 | 0.70 | 204 |
| WSVault 레벨 2 | 8.12 | 2.5 | 220 | 0.81 | 225 |
| WSVault 레벨 3 | 5.07 | 7.6 | 442 | 0.95 | 351 |
| WSVault 레벨 4 | 3.52 | 42.8 | 479 | 1.1 | 252 |
| WSVault 레벨 5 | 3.45 | 124.9 | 494 | 1.1 | 252 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 22.9 | 0.23 | 126 | 0.07 | 332 |
| Parquet zstd | 10.3 | 0.32 | 128 | 0.11 | 311 |
| WSVault 레벨 1 | 67.1 | 1.2 | 233 | 1.2 | 203 |
| WSVault 레벨 2 | 10.3 | 2.2 | 169 | 1.3 | 218 |
| WSVault 레벨 3 | 7.00 | 11.9 | 458 | 1.7 | 333 |
| WSVault 레벨 4 | 4.83 | 58.9 | 505 | 2.0 | 305 |
| WSVault 레벨 5 | 4.72 | 168.2 | 537 | 1.9 | 308 |
<!-- /size-table -->

## 예제

```sh
wsvault pack phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o phemex.wsvault
wsvault read --summary phemex.wsvault
wsvault read phemex.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("phemex.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('phemex.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
