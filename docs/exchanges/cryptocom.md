# Crypto.com

아카이브와 옵션에서 쓰는 거래소 이름: `cryptocom` · 시장: 현물, 무기한(`-PERP`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade` | trade |
| `ticker` | ticker (무기한은 미결제약정 추가) |
| `book` | orderbook (스냅샷) |
| `candlestick` | candle |
| `mark`, `index`, `funding`, `estimatedfunding` | derivative |
| 하트비트, `result.channel`이 없는 응답 | 정규화 미변환 (원본 무손실 저장) |

## 수집 파일과 봉투(envelope)

- 파일 이름: `cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"id","method":"subscribe","result":{"channel","instrument_name","data"}}`. `id`가 1이면 최근 이력을 담은 구독 응답(`is_snapshot`), -1이면 푸시입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` / `s` / `d` / `t` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `a`, `b` `bs`, `k` `ks`, `h`, `l`, `v`, `vv` | last_px, 매수 호가, 매도 호가, 고가, 저가, vol_24h_base, turnover_24h_quote |
| `oi` | open_interest_base |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` / `u` | 호가 레벨 / seq |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `v` | 채널에 따라 mark_px / index_px / funding_rate / next_funding_rate |

**candle** (`candlestick`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `interval` | interval / interval_sec |
| `t` | open_ts_us |
| `o` / `h` / `l` / `c` | open / high / low / close |
| `v` | vol_base |
| `ut` | event_ts_us |

## 알려진 한계

- 티커는 시가를 보내지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://stream.crypto.com/exchange/v1/market`입니다. 연결한 뒤 1초 기다렸다가 첫 요청을 보냅니다. 요청 한도는 1초에 100번입니다.
- 거래소가 `public/heartbeat`를 보내면 같은 `id`로 `public/respond-heartbeat`를 답해야 합니다.

| 시장 | 내장 수집기가 묻는 채널 |
|---|---|
| 거래 중인 현물 전부(516개) | `trade`, `book` 50단계, `ticker`, 1분 `candlestick` |
| 무기한 전부(408개) | 위의 네 가지와 `mark`, `funding` |

- 만기가 있는 선물은 받지 않습니다. `index`와 `estimatedfunding`은 읽을 수 있지만 묻지 않습니다.
- 연결 하나가 채널 400개까지 받고 그 이상은 거절했습니다(오류 40107 `EXCEED_MAX_SUBSCRIPTIONS`, 2026-12-27). 문서에는 이 수가 없습니다. 수집기는 연결 하나에 360개를 넣습니다.
- `book` 50단계는 500ms마다 오는 전체 호가창입니다. 앞 행이 없어도 읽을 수 있으므로, 수집기는 BTC_USDT와 BTCUSD-PERP만 모두 남기고 나머지는 1분에 하나로 줄입니다. `ticker`는 모든 종목을 10초에 하나만 남깁니다.
- 거래소가 연결을 하나씩 끊는 일이 가끔 있습니다. 다시 연결하면 됩니다.

데이터에서 조심할 점:

- 구독 응답에는 지난 체결이 들어 있습니다. 다시 연결할 때마다 또 오므로 `trade_id`로 중복을 지우십시오.
- 호가의 검사값 `cs`는 레코드에 옮기지 않습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 39% | 8.1% | 100% | 7.2% | 6.2% | 1.7% | 1.7% | 22배 작음 |
| 현물 호가창 | 61.5 MB | 40% | 6.9% | 100% | 6.1% | 6.1% | 1.6% | 1.6% | 25배 작음 |
| 현물 체결 | 1.24 MB | 18% | 10% | 100% | 9.4% | 4.1% | 3.6% | 3.6% | 4.9배 작음 |
| 현물 티커 | 3.24 MB | 31% | 11% | 100% | 11% | 5.0% | 2.7% | 2.7% | 12배 작음 |
| 현물 캔들 | 1.12 MB | 17% | 9.4% | 100% | 8.8% | 5.1% | 2.7% | 2.7% | 6.1배 작음 |
| **선물 모든 채널** | 67.1 MB | 24% | 8.1% | 100% | 7.4% | 3.6% | 1.2% | 1.2% | 19배 작음 |
| 선물 호가창 | 26.7 MB | 30% | 6.6% | 100% | 6.2% | 6.2% | 1.6% | 1.6% | 19배 작음 |
| 선물 티커 | 2.81 MB | 31% | 10% | 100% | 9.4% | 4.7% | 2.3% | 2.3% | 13배 작음 |
| 선물 펀딩·미결제약정 | 36.1 MB | 14% | 7.0% | 100% | 6.3% | 1.8% | 0.77% | 0.77% | 19배 작음 |
| 선물 캔들 | 1.06 MB | 16% | 8.5% | 100% | 7.7% | 4.3% | 2.2% | 2.2% | 7.5배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 26.1 | 0.23 | 120 | 0.06 | 333 |
| Parquet zstd | 5.41 | 0.17 | 121 | 0.06 | 339 |
| WSVault 레벨 1 | 67.1 | 0.84 | 154 | 1.7 | 140 |
| WSVault 레벨 2 | 4.81 | 2.2 | 127 | 1.8 | 138 |
| WSVault 레벨 3 | 4.18 | 7.8 | 229 | 1.9 | 234 |
| WSVault 레벨 4 | 1.16 | 16.9 | 495 | 2.5 | 407 |
| WSVault 레벨 5 | 1.14 | 43.0 | 486 | 2.1 | 404 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 15.9 | 0.19 | 128 | 0.07 | 340 |
| Parquet zstd | 5.45 | 0.23 | 124 | 0.08 | 330 |
| WSVault 레벨 1 | 67.1 | 1.1 | 229 | 1.6 | 204 |
| WSVault 레벨 2 | 4.99 | 1.9 | 210 | 1.6 | 223 |
| WSVault 레벨 3 | 2.44 | 9.4 | 459 | 2.1 | 381 |
| WSVault 레벨 4 | 0.83 | 35.6 | 375 | 1.8 | 301 |
| WSVault 레벨 5 | 0.83 | 33.6 | 372 | 1.6 | 301 |
<!-- /size-table -->

## 예제

```sh
wsvault pack cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o cryptocom.wsvault
wsvault read --summary cryptocom.wsvault
wsvault read cryptocom.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("cryptocom.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('cryptocom.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
