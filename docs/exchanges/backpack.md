# Backpack

아카이브와 옵션에서 쓰는 거래소 이름: `backpack` · 시장: 현물(`BTC_USDC`), 무기한(`BTC_USDC_PERP`, USDC 정산). 한 연결에 둘 다 담기며 시장은 심볼의 `_PERP`로 정합니다.

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade.<symbol>` | trade |
| `bookTicker.<symbol>` | bbo |
| `depth.200ms.<symbol>` | orderbook (업데이트) |
| `markPrice.<symbol>` | derivative (`mark_funding`) |
| `openInterest.<symbol>` | derivative (`open_interest`) |
| `kline.1m.<symbol>` | candle |

실측(2026-12-18 10:00 UTC): 무기한 파일 142,959행, 현물 파일 70,978행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `backpack_perp_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"stream":"<채널>.<심볼>","data":{"e",..}}`. 시각은 µs입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` / `t` | price / base_qty / trade_id |
| `m` (매수자가 메이커): true → sell, false → buy | side |
| `T` | event_ts_us |

**bbo**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `b`, `B`, `a`, `A` / `u` | bid_px, bid_qty, ask_px, ask_qty / update_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `U` / `u` | seq_start / seq_end |
| `b` / `a` (수량 0은 그 가격 삭제) | 호가 레벨 |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `markPrice`: `p` / `i` / `f` / `n` | mark_px / index_px / funding_rate / next_funding_ts_us |
| `openInterest`: `o` | open_interest_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 스트림의 `1m` | interval |
| `t` (ISO, UTC) | open_ts_us |
| `o`, `h`, `l`, `c` / `v` / `n` / `X` | open, high, low, close / vol_base / trade_count / is_closed |

## 알려진 한계

- `m`이 체결 방향을 정한다는 것은 직전 최우선 호가와의 비교로 확인했습니다(현물·무기한 2시간, 2,265건 중 반대 쪽 9건). 1분 캔들의 `v`·`n`은 그 분의 체결 합계·건수와 같습니다(마감된 717분 중 715분).
- 미결제약정 `o`는 기초자산 수량입니다(BTC 무기한이 197 안팎: USD 금액일 수 없음).
- 펀딩 주기와 캔들 거래대금은 행에 없어 `null`입니다. 거래가 없던 분의 캔들은 가격이 `null`이고 `trade_count` 0입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws.backpack.exchange`입니다.
- 내장 수집기가 묻는 것:

| 채널 | 종목 |
|---|---|
| `trade` | 주문을 받는 시장 전부(무기한 88개, 현물 51개, 연결 4개, 2026-12-29) |
| `depth.200ms` | BTC, ETH, SOL의 현물과 무기한 |
| `bookTicker`, `kline.1m` | BTC의 현물과 무기한 |
| `markPrice`, `openInterest` | BTC 무기한 |

- 문서에서 연결과 구독의 한도를 찾지 못했습니다. 수집기는 연결 하나에 110종목, 요청 하나에 50개를 넣습니다. 이 값은 저희가 정한 것입니다.
- `depth`는 변경분만 보냅니다. 처음에 호가창 전체를 주지 않으므로, 이 채널만으로는 호가창 전체를 만들 수 없습니다.
- 1분봉은 그 분의 체결과 모두 맞았습니다(2026-12-24 표본).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 29% | 16% | 100% | 16% | 6.7% | 4.8% | 4.7% | 6.0배 작음 |
| 현물 호가창 | 45.4 MB | 31% | 18% | 100% | 18% | 7.9% | 5.4% | 5.4% | 5.7배 작음 |
| 현물 체결 | 1.93 MB | 29% | 17% | 100% | 15% | 5.4% | 4.6% | 4.6% | 6.3배 작음 |
| 현물 최우선 호가 | 18.7 MB | 18% | 10% | 100% | 11% | 3.2% | 2.7% | 2.7% | 6.6배 작음 |
| 현물 캔들 | 1.05 MB | 13% | 7.5% | 100% | 6.5% | 1.9% | 1.6% | 1.6% | 8.4배 작음 |
| **선물 모든 채널** | 67.1 MB | 28% | 16% | 100% | 15% | 6.6% | 4.8% | 4.6% | 5.8배 작음 |
| 선물 호가창 | 33.2 MB | 33% | 19% | 100% | 19% | 9.0% | 6.4% | 6.4% | 5.2배 작음 |
| 선물 체결 | 5.05 MB | 23% | 13% | 100% | 12% | 4.0% | 3.4% | 3.4% | 6.7배 작음 |
| 선물 최우선 호가 | 27.1 MB | 17% | 9.8% | 100% | 10.0% | 3.0% | 2.6% | 2.6% | 6.6배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 19.4 | 0.23 | 125 | 0.07 | 307 |
| Parquet zstd | 11.0 | 0.36 | 124 | 0.12 | 276 |
| WSVault 레벨 1 | 67.1 | 0.80 | 252 | 0.56 | 203 |
| WSVault 레벨 2 | 10.8 | 1.9 | 153 | 0.67 | 218 |
| WSVault 레벨 3 | 4.51 | 6.9 | 331 | 1.4 | 246 |
| WSVault 레벨 4 | 3.23 | 16.7 | 401 | 1.1 | 288 |
| WSVault 레벨 5 | 3.12 | 45.7 | 391 | 0.88 | 307 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 18.7 | 0.18 | 144 | 0.06 | 317 |
| Parquet zstd | 10.5 | 0.30 | 128 | 0.09 | 306 |
| WSVault 레벨 1 | 67.1 | 0.73 | 215 | 0.48 | 202 |
| WSVault 레벨 2 | 10.3 | 1.6 | 153 | 0.56 | 218 |
| WSVault 레벨 3 | 4.43 | 5.5 | 319 | 1.1 | 307 |
| WSVault 레벨 4 | 3.19 | 19.2 | 357 | 0.95 | 279 |
| WSVault 레벨 5 | 3.11 | 96.8 | 329 | 0.77 | 294 |
<!-- /size-table -->

## 예제

```sh
wsvault pack backpack_perp_20261218T100000Z_raw_run-1-1.jsonl.zst -o backpack.wsvault
wsvault read --summary backpack.wsvault
wsvault read backpack.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("backpack.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('backpack.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
