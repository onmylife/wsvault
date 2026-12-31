# Coincheck

아카이브와 옵션에서 쓰는 거래소 이름: `coincheck` · 시장: 현물(`btc_jpy` → `BTC-JPY` 등)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `["btc_jpy",{"bids","asks","last_update_at"}]` | orderbook (업데이트) |
| 체결 배열 `[[..], ..]` | trade |

실측(2026-12-18 10:00 UTC): 11,170행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `coincheck_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 호가창은 `[페어, {..}]`, 체결은 배열의 배열입니다(한 메시지 안에서 최신 체결이 먼저).

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[시각(초), ID, 페어, 가격, 수량, 테이커 쪽, 테이커 주문 ID, 메이커 주문 ID, ..]` | event_ts_us, trade_id, raw_symbol, price, base_qty, side |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` (수량 `"0"`은 그 가격 삭제) | 호가 레벨 |
| `last_update_at` (초) | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797440289894,"us":1797440289894945,"v":"coincheck","c":"btc","m":[["1797440289","314139956","btc_jpy","6946862.0","0.01","buy","9534598007","9534597976",null]]}
```

```json
{"record_type":"trade","exchange":"coincheck","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"btc_jpy","recv_ts_ns":1797440289894945000,"event_ts_us":1797440289000000,"recv_seq":5,"sub_idx":0,"trade_id":"314139956","price":"6946862.0","base_qty":"0.01","quote_qty":"69468.62","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797440286167,"us":1797440286167375,"v":"coincheck","c":"btc","m":["btc_jpy",{"bids":[["6943353.0","0"],["6941802.0","0"],"… 2 more"],"asks":[["6945766.0","0"],["6947522.0","0"],["6973878.0","0"]],"last_update_at":"1797440286"}]}
```

```json
{"record_type":"orderbook","exchange":"coincheck","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"btc_jpy","recv_ts_ns":1797440286167375000,"event_ts_us":1797440286000000,"recv_seq":1,"sub_idx":0,"is_snapshot":false,"bids":[["6943353.0","0"],["6942670.0","0.001"],"… 2 more"],"asks":[["6945766.0","0"],["6947522.0","0"],["6973878.0","0"]]}
```
<!-- /samples -->

## 알려진 한계

- 체결 방향은 체결 직후 업데이트에서 잔량이 줄어든 쪽으로 확인했습니다(buy → 매도호가 감소 5,121건, 매수호가 감소 112건).
- 시각은 초 단위입니다. 호가창 스냅샷과 시퀀스 번호가 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 내장 수집기는 거래 가능한 모든 종목의 체결을 받습니다. 호가는 `btc_jpy`만 받습니다.
- 구독 수 한도는 거래소 문서에서 찾지 못했습니다. 2026-12-29에 20종목을 연결 하나로 요청했고 거절은 없었습니다. 요청은 0.2초 간격으로 보냅니다.
- 60초 동안 자료가 없으면 수집기가 연결을 다시 엽니다.
- 호가 채널은 바뀐 가격만 보냅니다. 시작할 때 전체 호가를 주지 않으므로, 연결 직후에는 아직 바뀌지 않은 가격을 알 수 없습니다. 줄을 솎아 내면 호가를 다시 만들 수 없습니다.
- 한 메시지에 체결이 여러 개면 최신 것이 먼저입니다. 시간 순서가 필요하면 다시 정렬하세요.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 29% | 19% | 100% | 19% | 9.0% | 7.9% | 7.6% | 3.7배 작음 |
| 호가창 | 95.5 MB | 29% | 19% | 100% | 18% | 9.1% | 7.7% | 7.7% | 3.8배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 29.2 | 0.25 | 86 | 0.09 | 186 |
| Parquet zstd | 18.8 | 0.46 | 86 | 0.17 | 177 |
| WSVault 레벨 1 | 100 | 1.7 | 91 | 0.74 | 79 |
| WSVault 레벨 2 | 18.5 | 3.2 | 80 | 0.70 | 73 |
| WSVault 레벨 3 | 8.98 | 10.0 | 203 | 1.5 | 178 |
| WSVault 레벨 4 | 7.88 | 33.4 | 209 | 1.3 | 118 |
| WSVault 레벨 5 | 7.60 | 159.7 | 191 | 1.0 | 118 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack coincheck_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o coincheck.wsvault
wsvault read --summary coincheck.wsvault
wsvault read coincheck.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coincheck.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coincheck.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
