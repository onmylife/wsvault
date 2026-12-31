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

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797442231699,"us":1797442231699232,"v":"backpack","c":"btc","m":{"data":{"E":1797442231694058,"T":1797442231693000,"a":"88015480654","b":"88015480182","e":"trade","m":true,"p":"42866.3","q":"0.00002","s":"BTC_USDC_PERP","t":101539015},"stream":"trade.BTC_USDC_PERP"}}
```

```json
{"record_type":"trade","exchange":"backpack","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC_USDC_PERP","recv_ts_ns":1797442231699232000,"event_ts_us":1797442231693000,"recv_seq":15,"sub_idx":0,"trade_id":"101539015","price":"42866.3","base_qty":"0.00002","quote_qty":"0.857326","side":-1,"is_snapshot":false}
```

**무기한 · bbo**

```json
{"r":1797442219124,"us":1797442219124659,"v":"backpack","c":"btc","m":{"data":{"A":"0.21770","B":"0.15747","E":1797442219044375,"T":1797442219044151,"a":"42844.2","b":"42844.1","e":"bookTicker","s":"BTC_USDC_PERP","u":8974232096},"stream":"bookTicker.BTC_USDC_PERP"}}
```

```json
{"record_type":"bbo","exchange":"backpack","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC_USDC_PERP","recv_ts_ns":1797442219124659000,"event_ts_us":1797442219044151,"recv_seq":0,"sub_idx":0,"bid_px":"42844.1","bid_qty":"0.15747","ask_px":"42844.2","ask_qty":"0.21770","mid_px":"42844.15","spread":"0.1","update_id":8974232096}
```

**무기한 · orderbook**

```json
{"r":1797442219125,"us":1797442219125388,"v":"backpack","c":"btc","m":{"data":{"E":1797442219073634,"T":1797442219061359,"U":8974232073,"a":[["42844.2","0.21770"],["42845.8","0.02661"],"… 2 more"],"b":[["41558.8","0.00490"],["42839.5","0.00000"],"… 5 more"],"e":"depth","s":"BTC_USDC_PERP","u":8974232100},"stream":"depth.200ms.BTC_USDC_PERP"}}
```

```json
{"record_type":"orderbook","exchange":"backpack","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC_USDC_PERP","recv_ts_ns":1797442219125388000,"event_ts_us":1797442219061359,"recv_seq":2,"sub_idx":0,"is_snapshot":false,"seq_start":8974232073,"seq_end":8974232100,"bids":[["42840.5","0.04933"],["42840.4","0.01750"],"… 5 more"],"asks":[["42844.2","0.21770"],["42845.8","0.02661"],"… 2 more"]}
```

**무기한 · derivative**

```json
{"r":1797442277067,"us":1797442277067441,"v":"backpack","c":"btc","m":{"data":{"E":1797442277062503,"e":"openInterest","o":"187.99058000000000000000000000","s":"BTC_USDC_PERP"},"stream":"openInterest.BTC_USDC_PERP"}}
```

```json
{"record_type":"derivative","exchange":"backpack","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC_USDC_PERP","recv_ts_ns":1797442277067441000,"event_ts_us":1797442277062503,"recv_seq":28,"sub_idx":0,"sub_event":"open_interest","open_interest_base":"187.99058000000000000000000000"}
```

**무기한 · candle**

```json
{"r":1797442260364,"us":1797442260364458,"v":"backpack","c":"btc","m":{"data":{"E":1797442260358779,"e":"kline","s":"BTC_USDC_PERP","T":"2026-12-16T17:31:00","X":true,"c":"42838.3","h":"42875.0","l":"42838.3","n":3,"o":"42866.3","t":"2026-12-16T17:30:00","v":"0.00524"},"stream":"kline.1m.BTC_USDC_PERP"}}
```

```json
{"record_type":"candle","exchange":"backpack","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC_USDC_PERP","recv_ts_ns":1797442260364458000,"event_ts_us":1797442260358779,"recv_seq":27,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797442200000000,"open":"42866.3","high":"42875.0","low":"42838.3","close":"42838.3","vol_base":"0.00524","trade_count":3,"is_closed":true}
```

**현물 · trade**

```json
{"r":1797442246599,"us":1797442246599711,"v":"backpack","c":"btc","m":{"data":{"E":1797442246595040,"T":1797442246593000,"a":"88015521773","b":"88015518515","e":"trade","m":true,"p":"42868.6","q":"0.00311","s":"BTC_USDC","t":14500922},"stream":"trade.BTC_USDC"}}
```

```json
{"record_type":"trade","exchange":"backpack","market_type":"spot","symbol":"BTC-USDC","raw_symbol":"BTC_USDC","recv_ts_ns":1797442246599711000,"event_ts_us":1797442246593000,"recv_seq":24,"sub_idx":0,"trade_id":"14500922","price":"42868.6","base_qty":"0.00311","quote_qty":"133.321346","side":-1,"is_snapshot":false}
```

**현물 · bbo**

```json
{"r":1797442219125,"us":1797442219125349,"v":"backpack","c":"btc","m":{"data":{"A":"0.37535","B":"0.01772","E":1797442219054705,"T":1797442219054467,"a":"42854.8","b":"42854.7","e":"bookTicker","s":"BTC_USDC","u":4909456629},"stream":"bookTicker.BTC_USDC"}}
```

```json
{"record_type":"bbo","exchange":"backpack","market_type":"spot","symbol":"BTC-USDC","raw_symbol":"BTC_USDC","recv_ts_ns":1797442219125349000,"event_ts_us":1797442219054467,"recv_seq":1,"sub_idx":0,"bid_px":"42854.7","bid_qty":"0.01772","ask_px":"42854.8","ask_qty":"0.37535","mid_px":"42854.75","spread":"0.1","update_id":4909456629}
```

**현물 · orderbook**

```json
{"r":1797442219125,"us":1797442219125413,"v":"backpack","c":"btc","m":{"data":{"E":1797442219073742,"T":1797442219065446,"U":4909456619,"a":[["42856.5","0.00000"],["42857.9","0.00341"],"… 9 more"],"b":[["42842.7","0.00000"],["42854.7","0.01772"]],"e":"depth","s":"BTC_USDC","u":4909456633},"stream":"depth.200ms.BTC_USDC"}}
```

```json
{"record_type":"orderbook","exchange":"backpack","market_type":"spot","symbol":"BTC-USDC","raw_symbol":"BTC_USDC","recv_ts_ns":1797442219125413000,"event_ts_us":1797442219065446,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"seq_start":4909456619,"seq_end":4909456633,"bids":[["42854.7","0.01772"],["42842.7","0.00000"]],"asks":[["42856.5","0.00000"],["42857.9","0.00341"],"… 9 more"]}
```

**현물 · candle**

```json
{"r":1797590520973,"us":1797590520973224,"v":"backpack","c":"spot","m":{"data":{"E":1797590520968227,"e":"kline","s":"BTC_USDC","T":"2026-12-18T10:42:00","X":true,"c":null,"h":null,"l":null,"n":0,"o":null,"t":"2026-12-18T10:41:00","v":null},"stream":"kline.1m.BTC_USDC"}}
```

```json
{"record_type":"candle","exchange":"backpack","market_type":"spot","symbol":"BTC-USDC","raw_symbol":"BTC_USDC","recv_ts_ns":1797590520973224000,"event_ts_us":1797590520968227,"recv_seq":36,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797590460000000,"trade_count":0,"is_closed":true}
```
<!-- /samples -->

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

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 28% | 16% | 100% | 16% | 5.5% | 4.7% | 4.5% | 6.0배 작음 |
| 현물 호가창 | 68.8 MB | 30% | 18% | 100% | 17% | 6.3% | 5.3% | 5.3% | 5.7배 작음 |
| 현물 체결 | 3.27 MB | 29% | 17% | 100% | 15% | 5.3% | 4.4% | 4.4% | 6.6배 작음 |
| 현물 최우선 호가 | 25.8 MB | 18% | 10% | 100% | 11% | 3.1% | 2.7% | 2.7% | 6.8배 작음 |
| 현물 캔들 | 2.17 MB | 13% | 7.2% | 100% | 6.2% | 1.7% | 1.4% | 1.4% | 9.4배 작음 |
| **선물 모든 채널** | 100.0 MB | 27% | 15% | 100% | 15% | 5.6% | 4.8% | 4.7% | 5.7배 작음 |
| 선물 호가창 | 49.2 MB | 32% | 19% | 100% | 19% | 7.4% | 6.2% | 6.2% | 5.2배 작음 |
| 선물 체결 | 4.66 MB | 26% | 15% | 100% | 14% | 5.1% | 4.1% | 4.1% | 6.3배 작음 |
| 선물 최우선 호가 | 43.3 MB | 17% | 9.6% | 100% | 9.8% | 3.0% | 2.6% | 2.6% | 6.6배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 28.1 | 0.21 | 163 | 0.06 | 314 |
| Parquet zstd | 16.1 | 0.31 | 164 | 0.12 | 270 |
| WSVault 레벨 1 | 100 | 0.75 | 261 | 0.42 | 202 |
| WSVault 레벨 2 | 15.8 | 1.6 | 206 | 0.57 | 218 |
| WSVault 레벨 3 | 5.54 | 6.1 | 510 | 0.72 | 428 |
| WSVault 레벨 4 | 4.66 | 16.2 | 396 | 0.67 | 282 |
| WSVault 레벨 5 | 4.48 | 67.4 | 402 | 0.61 | 281 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 27.2 | 0.21 | 125 | 0.07 | 315 |
| Parquet zstd | 15.4 | 0.33 | 139 | 0.11 | 309 |
| WSVault 레벨 1 | 100 | 0.83 | 250 | 0.57 | 202 |
| WSVault 레벨 2 | 15.2 | 1.4 | 186 | 0.58 | 218 |
| WSVault 레벨 3 | 5.60 | 7.2 | 425 | 0.79 | 391 |
| WSVault 레벨 4 | 4.80 | 25.2 | 354 | 1.1 | 276 |
| WSVault 레벨 5 | 4.68 | 100.0 | 358 | 0.75 | 288 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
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
