# Bitso

아카이브와 옵션에서 쓰는 거래소 이름: `bitso` · 시장: 현물(`btc_mxn`, `btc_usd`, `btc_usdt`, `btc_ars`, `btc_usds`, `usd_mxn` → `BTC-MXN` 등)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades` | trade |
| REST 호가 스냅샷 `{"success":true,"payload":{..}}` (수집기가 접속할 때 기록) | orderbook (스냅샷) |
| `diff-orders`: 주문 하나하나의 변화(주문 ID, 남은 수량) | 정규화 미변환 (원본 무손실 저장) · 가격대별 수량이 아니며, 이미 있던 주문의 남은 수량을 알 수 없어 호가창에 적용할 수 없음 |
| `orders`: 상위 20개 주문 | 정규화 미변환 (원본 무손실 저장) |
| `ka`(연결 유지), 구독 응답 | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 10:00 UTC): 240,094행 중 체결 74행이 레코드, `diff-orders` 239,840행과 `ka` 180행은 정규화 미변환.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bitso_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"type","book","payload"}`. REST 스냅샷은 `payload`에 `sequence`, `updated_at`, `bids`/`asks`(`{"book","price","amount"}`)가 있습니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `r` / `a` / `i` | price / base_qty / trade_id |
| `t` (테이커 쪽: 0 buy, 1 sell) | side |
| `x` (ms) | event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `amount` | 호가 레벨 |
| `sequence` | seq_start, seq_end |
| `updated_at` | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797440352103,"us":1797440352103762,"v":"bitso","c":"btc","m":{"payload":[{"a":"0.00017504","i":205988693,"mo":"OuQRrueejIvKDu5Z","r":"42837","t":0,"to":"KlkQR2mAvzNs234j","v":"7.49818848","x":1797440351928}],"sent":1797440352000,"book":"btc_usd","type":"trades"}}
```

```json
{"record_type":"trade","exchange":"bitso","market_type":"spot","symbol":"BTC-USD","raw_symbol":"btc_usd","recv_ts_ns":1797440352103762000,"event_ts_us":1797440351928000,"recv_seq":44,"sub_idx":0,"trade_id":"205988693","price":"42837","base_qty":"0.00017504","quote_qty":"7.49818848","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797440286861,"us":1797440286861119,"v":"bitso","c":"rest_snap","m":{"payload":{"updated_at":"2026-12-16T16:58:06+00:00","sequence":"237185108","bids":[{"book":"btc_usds","price":"42683","amount":"0.01167289"},{"book":"btc_usds","price":"42617","amount":"0.01688917"},"… 25 more"],"asks":[{"book":"btc_usds","price":"42999","amount":"0.02856917"},{"book":"btc_usds","price":"43000","amount":"0.01688917"},"… 40 more"]},"success":true}}
```

```json
{"record_type":"orderbook","exchange":"bitso","market_type":"spot","symbol":"BTC-USDS","raw_symbol":"btc_usds","recv_ts_ns":1797440286861119000,"event_ts_us":1797440286000000,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"seq_start":237185108,"seq_end":237185108,"bids":[["42683","0.01167289"],["42617","0.01688917"],"… 25 more"],"asks":[["42999","0.02856917"],["43000","0.01688917"],"… 40 more"]}
```
<!-- /samples -->

## 알려진 한계

- `t`가 테이커 쪽이라는 것은 체결의 메이커 주문 ID(`mo`)를 `diff-orders`에서 찾아 확인했습니다: 메이커 주문은 146건 모두 `t`의 반대 쪽입니다. `a`는 기초자산 수량입니다(`v` = `a` × `r`).
- 호가창은 접속 때의 REST 스냅샷뿐이며, 이후 변화(`diff-orders`)는 주문 단위라 변환하지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws.bitso.com`입니다.
- 내장 수집기는 모든 시장의 `trades`를 받습니다. 50개를 연결 하나에서 물었고 거절은 없었습니다(2026-12-29). 문서에서 한도를 찾지 못했습니다. 구독 요청은 0.12초 간격으로 보냅니다.
- `diff-orders`는 비트코인 시장(`btc_*`)만 묻습니다. 연결할 때마다 이 시장들의 호가창 전체를 `https://api.bitso.com/v3/order_book/?book=…`에서 한 번 받아 함께 적습니다.
- `orders`는 묻지 않습니다. 연결 유지 행(`ka`)은 이제 저장하지 않습니다. 옛 파일에는 남아 있습니다.
- 거의 모든 행이 `diff-orders`입니다. 레코드 수가 행 수보다 훨씬 적은 것은 정상입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 23% | 13% | 100% | 14% | 5.1% | 4.4% | 4.3% | 5.3배 작음 |
| 변환하지 않는 메시지 | 99.3 MB | 23% | 13% | 100% | 14% | 5.0% | 4.3% | 4.2% | 5.3배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 23.1 | 0.20 | 164 | 0.07 | 320 |
| Parquet zstd | 13.3 | 0.33 | 163 | 0.10 | 304 |
| WSVault 레벨 1 | 100 | 0.83 | 139 | 0.57 | 139 |
| WSVault 레벨 2 | 13.7 | 1.2 | 160 | 0.54 | 174 |
| WSVault 레벨 3 | 5.07 | 6.7 | 269 | 0.79 | 247 |
| WSVault 레벨 4 | 4.37 | 10.6 | 242 | 0.66 | 167 |
| WSVault 레벨 5 | 4.30 | 36.7 | 240 | 0.77 | 167 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack bitso_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o bitso.wsvault
wsvault read --summary bitso.wsvault
wsvault read bitso.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitso.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitso.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
