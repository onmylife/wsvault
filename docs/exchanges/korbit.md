# Korbit

아카이브와 옵션에서 쓰는 거래소 이름: `korbit` · 시장: 현물 (KRW)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade` | trade |
| `ticker` | ticker |
| `orderbook` | orderbook (스냅샷) |
| 수집기 최우선 호가 행 | bbo |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `korbit_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 페이로드 `{"type":..,"symbol":"btc_krw","data":..}`. `btc_krw`는 `BTC-KRW`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `qty` | price / base_qty |
| `isBuyerTaker` | side 1 / -1 |
| `tradeId` | trade_id |
| `snapshot` | is_snapshot |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `close` / `open` / `high` / `low` | last_px / open_24h / high_24h / low_24h |
| `bestBidPrice` / `bestAskPrice` | bid_px / ask_px |
| `volume` / `quoteVolume` | vol_24h_base / turnover_24h_quote |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids[]` / `asks[]` `price`, `qty` | 호가 레벨 |

**bbo** (수집기 최우선 호가 행)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c` | symbol / raw_symbol |
| `b` / `bs` | bid_px / bid_qty (가격이나 수량이 0이면 그쪽 `null`) |
| `a` / `as` | ask_px / ask_qty (같음) |
| (계산) | mid_px / spread, 양쪽이 있을 때 |
| `t` | event_ts_us |
| — | update_id `null` |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · orderbook**

```json
{"r":1797300000211,"m":{"symbol":"qtum_krw","timestamp":1797300000188,"type":"orderbook","data":{"timestamp":1797300000157,"asks":[{"price":"736.5","qty":"140.52972449"},{"price":"791","qty":"12.64222503"},"… 28 more"],"bids":[{"price":"712.5","qty":"119.88694215"},{"price":"708.4","qty":"12.7649106"},"… 28 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"korbit","market_type":"spot","symbol":"QTUM-KRW","raw_symbol":"qtum_krw","recv_ts_ns":1797300000211000000,"event_ts_us":1797300000157000,"recv_seq":6,"sub_idx":0,"is_snapshot":true,"depth_limit":30,"bids":[["712.5","119.88694215"],["708.4","12.7649106"],"… 28 more"],"asks":[["736.5","140.52972449"],["791","12.64222503"],"… 28 more"]}
```

**현물 · trade**

```json
{"r":1798531995733,"us":1798531995733534,"v":"korbit","c":"trade+orderbook+ticker","m":{"symbol":"cfg_krw","timestamp":1798531995709,"type":"trade","data":[{"timestamp":1798531995700,"price":"80.92","qty":"787","isBuyerTaker":true,"tradeId":299019}]}}
```

```json
{"record_type":"trade","exchange":"korbit","market_type":"spot","symbol":"CFG-KRW","raw_symbol":"cfg_krw","recv_ts_ns":1798531995733534000,"event_ts_us":1798531995700000,"recv_seq":1,"sub_idx":0,"trade_id":"299019","price":"80.92","base_qty":"787","quote_qty":"63684.04","side":1,"is_snapshot":false}
```

**현물 · ticker**

```json
{"r":1798531791170,"us":1798531791170531,"v":"korbit","c":"trade+orderbook+ticker","m":{"symbol":"rare_krw","timestamp":1798531791146,"type":"ticker","data":{"open":"15","high":"15","low":"15","close":"15","prevClose":"15","priceChange":"0","priceChangePercent":"0","volume":"0","quoteVolume":"0","bestAskPrice":"23.7","bestBidPrice":"15","lastTradedAt":1798264736850}}}
```

```json
{"record_type":"ticker","exchange":"korbit","market_type":"spot","symbol":"RARE-KRW","raw_symbol":"rare_krw","recv_ts_ns":1798531791170531000,"event_ts_us":1798531791146000,"recv_seq":0,"sub_idx":0,"last_px":"15","bid_px":"15","ask_px":"23.7","open_24h":"15","high_24h":"15","low_24h":"15","vol_24h_base":"0","turnover_24h_quote":"0","window_type":"rolling_24h"}
```
<!-- /samples -->

## 알려진 한계

- 호가창에 시퀀스 번호가 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws-api.korbit.co.kr/v2/public`입니다. 내장 수집기는 연결 하나로 상태가 `launched`인 모든 마켓의 `trade`, `orderbook`, `ticker`를 구독합니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 구독 직후 오는 묶음에는 `snapshot: true`가 붙습니다. 체결 레코드의 `is_snapshot`으로 구별하세요. 이미 받은 체결이 다시 들어 있을 수 있습니다.

## 과거 자료

내려받을 수 있는 봉과 과거 파일은 [코빗 차트와 과거 자료](../history/korbit.md)에 따로 정리했습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault pack korbit_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst -o korbit.wsvault
wsvault read --summary korbit.wsvault
wsvault read korbit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("korbit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('korbit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
