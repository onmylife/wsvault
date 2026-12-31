# Tokocrypto

아카이브와 옵션에서 쓰는 거래소 이름: `tokocrypto` · 시장: 현물(`btcidr`, `btcusdt` → `BTC-IDR`, `BTC-USDT` 등)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `<symbol>@aggTrade` | trade |
| `<symbol>@depth20@1000ms` | orderbook (스냅샷, 20단계) |
| `<symbol>@miniTicker` | ticker |

실측(2026-12-18 10:00 UTC): 68,208행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `tokocrypto_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 바이낸스식 결합 스트림 `{"stream","data"}`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `a` / `p` / `q` / `T` | trade_id / price / base_qty / event_ts_us |
| `m` (매수자가 메이커): true → sell, false → buy | side |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastUpdateId` | seq_start, seq_end |
| `bids` / `asks` | 호가 레벨 |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c`, `o`, `h`, `l` / `v` / `q` | last_px, open_24h, high_24h, low_24h / vol_24h_base / turnover_24h_quote |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797638400000,"us":1797638400000000,"v":"tokocrypto","c":"btc","m":{"stream":"btcidr@aggTrade","data":{"s":"BTCIDR","a":8,"p":"10","q":"2","m":false,"T":1797638400000}}}
```

```json
{"record_type":"trade","exchange":"tokocrypto","market_type":"spot","symbol":"BTC-IDR","raw_symbol":"BTCIDR","recv_ts_ns":1797638400000000000,"event_ts_us":1797638400000000,"recv_seq":19,"sub_idx":0,"trade_id":"8","price":"10","base_qty":"2","quote_qty":"20","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797638400000,"us":1797638400000000,"v":"tokocrypto","c":"btc","m":{"stream":"btcidr@depth20@1000ms","data":{"lastUpdateId":7,"bids":[["10","2"]],"asks":[]}}}
```

```json
{"record_type":"orderbook","exchange":"tokocrypto","market_type":"spot","symbol":"BTC-IDR","raw_symbol":"BTCIDR","recv_ts_ns":1797638400000000000,"event_ts_us":1797638400000000,"recv_seq":18,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":7,"seq_end":7,"bids":[["10","2"]],"asks":[]}
```

**현물 · ticker**

```json
{"r":1797443029465,"us":1797443029465543,"v":"tokocrypto","c":"btc","m":{"stream":"btcidr@miniTicker","data":{"e":"24hrMiniTicker","E":1797443029460,"s":"BTCIDR","c":"793649713.00","o":"830806237.00","h":"843871726.00","l":"786931533.00","v":"13.54048000","q":"10905119432.44"}}}
```

```json
{"record_type":"ticker","exchange":"tokocrypto","market_type":"spot","symbol":"BTC-IDR","raw_symbol":"BTCIDR","recv_ts_ns":1797443029465543000,"event_ts_us":1797443029460000,"recv_seq":12,"sub_idx":0,"last_px":"793649713.00","open_24h":"830806237.00","high_24h":"843871726.00","low_24h":"786931533.00","vol_24h_base":"13.54048000","turnover_24h_quote":"10905119432.44","window_type":"rolling_24h"}
```
<!-- /samples -->

## 알려진 한계

- `m`이 체결 방향을 정한다는 것은 직전 1초 호가와의 비교로 확인했습니다(약 91%가 맞는 쪽, 나머지는 1초 사이의 호가 변화). 티커의 `q` / `v`는 가격 근처여서 `v`가 기초자산 수량입니다.
- 호가창 행에는 거래소 시각이 없습니다(수신 시각을 씀).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 구독 메시지를 보내지 않고, 받을 스트림을 주소에 적습니다.
- 내장 수집기는 루피아(IDR) 종목과 Tokocrypto 자체 종목의 체결을 모두 받습니다. 거래소 목록의 나머지 종목은 바이낸스의 시장이라 받지 않으며, `btcusdt`만 예외입니다. 호가와 시세는 `btcidr`와 `btcusdt`만 받습니다.
- 스트림 수 한도는 거래소 문서에서 찾지 못했습니다. 2026-12-29에 46종목을 주소 하나에 적어 요청했고 거절은 없었습니다.
- 75초 동안 자료가 없으면 수집기가 연결을 다시 엽니다.
- 호가는 1초마다 위 20단계 전체를 보냅니다. 메시지마다 완전한 호가라 앞 메시지 없이 읽을 수 있습니다. 종목 이름은 `stream`에만 있습니다.
- 목록의 종목 표기는 `BTC_IDR`, 스트림의 표기는 `btcidr`입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 17% | 8.2% | 100% | 8.6% | 2.8% | 2.3% | 2.3% | 7.3배 작음 |
| 호가창 | 40.7 MB | 16% | 7.2% | 100% | 7.1% | 3.8% | 3.1% | 3.1% | 5.2배 작음 |
| 체결 | 54.1 MB | 16% | 8.4% | 100% | 8.7% | 1.8% | 1.5% | 1.4% | 11배 작음 |
| 티커 | 5.22 MB | 21% | 12% | 100% | 12% | 5.1% | 4.1% | 4.1% | 5.2배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 16.9 | 0.12 | 123 | 0.06 | 336 |
| Parquet zstd | 8.24 | 0.20 | 126 | 0.08 | 334 |
| WSVault 레벨 1 | 100 | 0.72 | 280 | 0.49 | 203 |
| WSVault 레벨 2 | 8.57 | 1.5 | 215 | 0.54 | 223 |
| WSVault 레벨 3 | 2.78 | 4.5 | 322 | 0.95 | 290 |
| WSVault 레벨 4 | 2.32 | 16.0 | 347 | 0.92 | 299 |
| WSVault 레벨 5 | 2.28 | 67.7 | 324 | 0.86 | 259 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack tokocrypto_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o tokocrypto.wsvault
wsvault read --summary tokocrypto.wsvault
wsvault read tokocrypto.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("tokocrypto.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('tokocrypto.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```

호가와 체결 모두 `raw_symbol`은 BTCIDR처럼 대문자로, `symbol`은 BTC-IDR처럼 기록합니다.
