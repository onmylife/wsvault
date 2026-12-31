# Bitstamp

아카이브와 옵션에서 쓰는 거래소 이름: `bitstamp` · 시장: 현물

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `live_trades_*` `trade` | trade |
| `order_book_*` `data` | orderbook (스냅샷) |
| `diff_order_book_*` `data` | orderbook (업데이트) |
| `bts:*` 이벤트(구독 응답 등) | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bitstamp_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"event","channel","data"}`. 심볼은 채널 이름의 접미사(`btcusd`)입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price_str` / `amount_str` / `id` | price / base_qty / trade_id |
| `type` (0 buy, 1 sell) | side |
| `microtimestamp` | event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` | 호가 레벨 |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797432422362,"local_ts_us":1797432422362986,"m":{"data":{"id":704076819,"timestamp":"1797432422","amount":0.074402,"amount_str":"0.074402","price":1344.4,"price_str":"1344.40","type":0,"microtimestamp":"1797432422214000","buy_order_id":2083215145193475,"sell_order_id":2083215143776256},"channel":"live_trades_ethusd","event":"trade"}}
```

```json
{"record_type":"trade","exchange":"bitstamp","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ethusd","recv_ts_ns":1797432422362986000,"event_ts_us":1797432422214000,"recv_seq":23,"sub_idx":0,"trade_id":"704076819","price":"1344.40","base_qty":"0.074402","quote_qty":"100.0260488","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797432408245,"local_ts_us":1797432408245337,"m":{"data":{"timestamp":"1797432408","microtimestamp":"1797432408102535","bids":[["1343.92","22.518940"],["1343.83","0.074408"],"… 7 more"],"asks":[["1344.10","0.000000"],["1344.25","44.063812"],"… 14 more"]},"channel":"diff_order_book_ethusd","event":"data"}}
```

```json
{"record_type":"orderbook","exchange":"bitstamp","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ethusd","recv_ts_ns":1797432408245337000,"event_ts_us":1797432408102535,"recv_seq":13,"sub_idx":0,"is_snapshot":false,"bids":[["1343.92","22.518940"],["1343.83","0.074408"],"… 7 more"],"asks":[["1344.10","0.000000"],["1344.25","44.063812"],"… 14 more"]}
```
<!-- /samples -->

## 알려진 한계

- 시퀀스 번호가 없습니다.
- 파운드 종목은 `BTCGBP`처럼 줄표 없이 나옵니다. 읽는 쪽의 통화 목록에 GBP가 없기 때문입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws.bitstamp.net`입니다.
- 내장 수집기는 거래 중인 모든 종목의 `live_trades_*`를 받습니다(252개, 연결 3개, 2026-12-28). `diff_order_book_*`는 btcusd, btceur, btcgbp만 묻습니다. `order_book_*`는 읽을 수 있지만 묻지 않습니다.
- 문서에 구독 한도가 적혀 있지 않습니다. 수집기는 연결 하나에 90종목을 넣고, 구독 요청을 0.15초 간격으로 보냅니다.
- `diff_order_book_*`는 변경분만 보냅니다. 처음에 호가창 전체를 주지 않고 시퀀스도 없으므로, 이 채널만으로는 호가창 전체를 만들 수 없고 빠진 행도 알 수 없습니다.

## 과거 자료

- BTC/USD 일봉: `/api/v2/ohlc/btcusd/?step=86400&limit=1000`. 한 번에 1,000개를 줍니다.
- 문서의 요청 한도는 1초에 400번, 10분에 10,000번입니다.
- 다른 종목과 다른 간격의 봉은 WSVault가 내려받지 않습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 32% | 18% | 100% | 19% | 7.7% | 6.7% | 6.7% | 4.7배 작음 |
| 호가창 | 96.2 MB | 32% | 19% | 100% | 19% | 7.8% | 6.8% | 6.8% | 4.7배 작음 |
| 체결 | 3.84 MB | 22% | 13% | 100% | 13% | 4.6% | 3.6% | 3.6% | 6.1배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 31.8 | 0.24 | 124 | 0.10 | 336 |
| Parquet zstd | 18.4 | 0.41 | 125 | 0.14 | 335 |
| WSVault 레벨 1 | 100 | 0.83 | 267 | 0.46 | 203 |
| WSVault 레벨 2 | 18.6 | 1.8 | 213 | 0.57 | 221 |
| WSVault 레벨 3 | 7.70 | 7.0 | 513 | 0.92 | 475 |
| WSVault 레벨 4 | 6.71 | 13.3 | 370 | 0.95 | 297 |
| WSVault 레벨 5 | 6.71 | 14.6 | 370 | 1.1 | 297 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack bitstamp_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitstamp.wsvault
wsvault read --summary bitstamp.wsvault
wsvault read bitstamp.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitstamp.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitstamp.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
