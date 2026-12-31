# Bitvavo

아카이브와 옵션에서 쓰는 거래소 이름: `bitvavo` · 시장: 현물(`BTC-EUR`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade` | trade |
| `book` | orderbook (업데이트) |
| `ticker24h` | ticker |
| `candle` | candle |
| `subscribed` | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 10:00 UTC): 43,028행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bitvavo_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"event",..}`, 시장은 `market`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `amount` / `id` | price / base_qty / trade_id |
| `side` (테이커 쪽) | side |
| `timestampNs` (없으면 `timestamp`) | event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `nonce` | seq_start, seq_end |
| `bids` / `asks` (수량 0은 그 가격 삭제) | 호가 레벨 |
| `timestamp` (ns) | event_ts_us |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `last`, `bid`/`bidSize`, `ask`/`askSize`, `open`, `high`, `low` | ticker 필드 |
| `volume` / `volumeQuote` | vol_24h_base / turnover_24h_quote |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `interval` | interval |
| `[시작 시각, 시가, 고가, 저가, 종가, 거래량]` | open_ts_us, open, high, low, close, vol_base |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797440289853,"us":1797440289853056,"v":"bitvavo","c":"btc","m":{"event":"trade","id":"00000000-0000-0431-0000-000003be1f27","amount":"0.00014256","price":"40097","timestamp":1797440289728,"market":"BTC-EUR","side":"buy","timestampNs":1797440289728652532}}
```

```json
{"record_type":"trade","exchange":"bitvavo","market_type":"spot","symbol":"BTC-EUR","raw_symbol":"BTC-EUR","recv_ts_ns":1797440289853056000,"event_ts_us":1797440289728652,"recv_seq":8,"sub_idx":0,"trade_id":"00000000-0000-0431-0000-000003be1f27","price":"40097","base_qty":"0.00014256","quote_qty":"5.71622832","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797440286617,"us":1797440286617193,"v":"bitvavo","c":"btc","m":{"event":"book","market":"BTC-EUR","nonce":485910450,"bids":[["40090.00","0"],["39945.00","0"],"… 5 more"],"asks":[["40090.00","0.35867800"],["40091.00","0.70831845"],"… 4 more"],"timestamp":1797440286496105187}}
```

```json
{"record_type":"orderbook","exchange":"bitvavo","market_type":"spot","symbol":"BTC-EUR","raw_symbol":"BTC-EUR","recv_ts_ns":1797440286617193000,"event_ts_us":1797440286496105,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"seq_start":485910450,"seq_end":485910450,"bids":[["40090.00","0"],["40089.00","0.49351140"],"… 5 more"],"asks":[["40090.00","0.35867800"],["40091.00","0.70831845"],"… 4 more"]}
```

**현물 · ticker**

```json
{"r":1797440287072,"us":1797440287072722,"v":"bitvavo","c":"btc","m":{"event":"ticker24h","data":[{"market":"BTC-EUR","timestamp":1797440283520,"open":"41784","high":"42525","low":"39822","last":"40093","bid":"40084","bidSize":"0.32427241","ask":"40085","askSize":"0.98830122","volume":"1932.82783315","volumeQuote":"79369035.46"}]}}
```

```json
{"record_type":"ticker","exchange":"bitvavo","market_type":"spot","symbol":"BTC-EUR","raw_symbol":"BTC-EUR","recv_ts_ns":1797440287072722000,"event_ts_us":1797440283520000,"recv_seq":4,"sub_idx":0,"last_px":"40093","bid_px":"40084","bid_qty":"0.32427241","ask_px":"40085","ask_qty":"0.98830122","open_24h":"41784","high_24h":"42525","low_24h":"39822","vol_24h_base":"1932.82783315","turnover_24h_quote":"79369035.46","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797440287075,"us":1797440287075713,"v":"bitvavo","c":"btc","m":{"event":"candle","market":"BTC-EUR","interval":"1m","candle":[[1797440280000,"40086","40093","40086","40091","0.16235121"]]}}
```

```json
{"record_type":"candle","exchange":"bitvavo","market_type":"spot","symbol":"BTC-EUR","raw_symbol":"BTC-EUR","recv_ts_ns":1797440287075713000,"event_ts_us":1797440287075713,"recv_seq":5,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797440280000000,"open":"40086","high":"40093","low":"40086","close":"40091","vol_base":"0.16235121"}
```
<!-- /samples -->

## 알려진 한계

- `side`가 테이커 쪽이라는 것은 같은 시각 연속 체결의 가격 방향으로 확인했습니다(2,827건 중 6건만 반대). 1분 캔들 거래량은 그 분의 체결 합계와 같습니다(361분 중 335분).
- 수집한 `book` 행은 업데이트뿐이라 스냅샷이 없습니다. 캔들의 마감 여부는 행에 없어 `null`입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws.bitvavo.com/v2/`입니다.

| 채널 | 종목 |
|---|---|
| `trades` | 거래 중인 시장 전부(423개, 연결 6개, 2026-12-28) |
| `book` | BTC-EUR, ETH-EUR, SOL-EUR, XRP-EUR |
| `ticker24h`, 1분 `candles` | BTC-EUR |

- 문서에 연결과 구독의 한도가 적혀 있지 않습니다. 수집기는 연결 하나에 100시장, 요청 하나에 50시장을 넣고, 요청을 0.2초 간격으로 보냅니다.
- `book`은 변경분만 보냅니다. 처음에 호가창 전체를 주지 않으므로, 이 채널만으로는 호가창 전체를 만들 수 없습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 33% | 19% | 100% | 19% | 9.9% | 8.3% | 8.2% | 4.0배 작음 |
| 호가창 | 90.1 MB | 34% | 20% | 100% | 20% | 10% | 8.6% | 8.6% | 3.9배 작음 |
| 체결 | 8.15 MB | 22% | 13% | 100% | 13% | 7.3% | 5.2% | 5.2% | 4.2배 작음 |
| 티커 | 1.65 MB | 9.7% | 6.2% | 100% | 6.0% | 2.4% | 1.8% | 1.8% | 5.3배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 33.2 | 0.20 | 152 | 0.06 | 309 |
| Parquet zstd | 19.3 | 0.33 | 151 | 0.10 | 279 |
| WSVault 레벨 1 | 100 | 0.72 | 227 | 0.45 | 204 |
| WSVault 레벨 2 | 19.1 | 1.7 | 242 | 0.57 | 222 |
| WSVault 레벨 3 | 9.92 | 6.8 | 461 | 0.88 | 424 |
| WSVault 레벨 4 | 8.29 | 19.2 | 359 | 1.0 | 299 |
| WSVault 레벨 5 | 8.22 | 30.3 | 364 | 1.2 | 289 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack bitvavo_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o bitvavo.wsvault
wsvault read --summary bitvavo.wsvault
wsvault read bitvavo.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitvavo.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitvavo.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
