# MAX

아카이브와 옵션에서 쓰는 거래소 이름: `max` · 시장: 현물(`btctwd`, `btcusdt` → `BTC-TWD`, `BTC-USDT` 등)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `book` `snapshot` / `update` | orderbook (스냅샷 / 업데이트) |
| `trade` | trade (`snapshot`은 최근 체결, `is_snapshot`) |
| `ticker` | ticker |
| `kline` | candle |
| `subscribed` | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 10:00 UTC): 49,366행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"c","e","M",..,"T"}`: `c` 채널, `e` `snapshot`/`update`, `M` 시장, `T` ms.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `v` / `T` | price / base_qty / event_ts_us |
| `tr`: up → buy, down → sell (테이커) | side |
| 체결 ID 없음: `<T>_<메시지 안 순번>` | trade_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `fi` / `li` | seq_start / seq_end |
| `b` / `a` (수량 0은 그 가격 삭제) | 호가 레벨 |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `tk`: `C`, `O`, `H`, `L`, `v` | last_px, open_24h, high_24h, low_24h, vol_24h_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `k`: `ST` / `R` / `O`, `H`, `L`, `C` / `v` / `qv` / `x` | open_ts_us / interval / open, high, low, close / vol_base / turnover_quote / is_closed |

## 알려진 한계

- `tr`이 테이커 쪽이라는 것은 체결 직후 업데이트에서 잔량이 줄어든 쪽으로 확인했습니다(up → 매도호가 감소 849건, 매수호가 감소 0건; down → 매수호가 663건, 매도호가 0건). 1분 캔들 거래량은 그 분의 체결 합계와 같습니다(327분 중 248분).
- 체결 ID가 없어 `trade_id`는 `<T>_<순번>`이며, 같은 밀리초의 다른 메시지와 겹칠 수 있습니다. 티커에는 최우선 호가와 거래대금이 없어 `null`입니다. `rpi` 표시는 옮기지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 내장 수집기는 거래 중인 모든 종목의 체결을 받습니다. 호가(`depth` 20), 시세, 1분봉은 `btctwd`와 `btcusdt`만 받습니다.
- 구독 수 한도는 거래소 문서에서 찾지 못했습니다. 수집기는 연결 하나에 100종목, 요청 하나에 50종목까지 넣습니다. 2026-12-29에 94종목을 이렇게 받았습니다.
- 60초 동안 자료가 없으면 수집기가 연결을 다시 엽니다. 거래가 드문 종목의 연결은 거래소가 핑에 답하는 동안 30분까지 기다립니다.
- 호가는 구독 직후 한 번만 전체를 주고 그 뒤에는 바뀐 가격만 줍니다. 줄을 솎아 내면 호가를 다시 만들 수 없습니다.
- 체결 채널은 구독할 때마다 최근 체결 목록(`snapshot`)을 먼저 보냅니다. 다시 연결하면 이미 받은 체결이 또 올 수 있습니다.
- 체결 번호가 없으므로, 한 메시지 안에 시각·가격·수량이 같은 체결이 둘 있어도 하나로 합치지 마세요.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 62.4 MB | 23% | 14% | 100% | 15% | 5.3% | 3.0% | 3.0% | 7.6배 작음 |
| 호가창 | 58.5 MB | 23% | 14% | 100% | 15% | 4.9% | 2.9% | 2.9% | 7.7배 작음 |
| 체결 | 1.30 MB | 26% | 17% | 100% | 16% | 9.1% | 6.4% | 6.4% | 4.1배 작음 |
| 티커 | 2.03 MB | 14% | 7.9% | 100% | 6.9% | 2.1% | 1.3% | 1.3% | 11배 작음 |

현물 모든 채널 62.4 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 14.2 | 0.14 | 150 | 0.05 | 297 |
| Parquet zstd | 8.68 | 0.23 | 149 | 0.08 | 279 |
| WSVault 레벨 1 | 62.4 | 0.64 | 256 | 0.80 | 191 |
| WSVault 레벨 2 | 9.20 | 1.3 | 194 | 1.0 | 189 |
| WSVault 레벨 3 | 3.30 | 4.6 | 368 | 1.6 | 291 |
| WSVault 레벨 4 | 1.87 | 37.6 | 383 | 1.4 | 259 |
| WSVault 레벨 5 | 1.87 | 38.0 | 389 | 1.1 | 259 |
<!-- /size-table -->

## 예제

```sh
wsvault pack max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o max.wsvault
wsvault read --summary max.wsvault
wsvault read max.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("max.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('max.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
