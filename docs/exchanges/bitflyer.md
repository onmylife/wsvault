# bitFlyer

`bitflyer` · `BTC_JPY, FX_BTC_JPY → BTC-JPY`

## 채널과 원본 필드

- `lightning_executions_* → trade`
- `id / price / size / side / exec_date`
- `lightning_board_snapshot_* → orderbook (snapshot)`
- `lightning_board_* → orderbook (delta)`
- `lightning_ticker_* → ticker`
- `ltp / best_bid / best_ask / volume_by_product`

JSON-RPC의 `params.message`를 읽습니다. `FX_` 상품을 레버리지 시장 구분값 `perp`로 분리합니다. 체결 배열 순서를 유지하고 BUY는 매수, SELL은 매도입니다. 호가에는 수신 시각을 씁니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797476403953,"us":1797476403953606,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_executions_FX_BTC_JPY","message":[{"id":2660288257,"side":"SELL","price":7244217.0,"size":0.01,"exec_date":"2026-12-17T03:00:03.9106285Z"}]}}}
```

```json
{"record_type":"trade","exchange":"bitflyer","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"FX_BTC_JPY","recv_ts_ns":1797476403953606000,"event_ts_us":1797476403910628,"recv_seq":5,"sub_idx":0,"trade_id":"2660288257","price":"7244217.0","base_qty":"0.01","quote_qty":"72442.17","side":-1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1797476400223,"us":1797476400223407,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_board_FX_BTC_JPY","message":{"mid_price":7244602.0,"bids":[],"asks":[{"price":7429403.0,"size":0.0}]}}}}
```

```json
{"record_type":"orderbook","exchange":"bitflyer","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"FX_BTC_JPY","recv_ts_ns":1797476400223407000,"event_ts_us":1797476400223407,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"bids":[],"asks":[["7429403.0","0.0"]]}
```

**무기한 · ticker**

```json
{"r":1797476400223,"us":1797476400223382,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_ticker_FX_BTC_JPY","message":{"product_code":"FX_BTC_JPY","state":"RUNNING","timestamp":"2026-12-17T03:00:00.002075Z","tick_id":1893198,"best_bid":7243880.0,"best_ask":7245325.0,"best_bid_size":0.01,"best_ask_size":0.01,"total_bid_depth":96.53526771,"total_ask_depth":42.85590587,"market_bid_size":0.0,"market_ask_size":0.0,"ltp":7244918.0,"volume":2541.07115585,"volume_by_product":2541.07115585,"preopen_end":null,"circuit_break_end":null}}}}
```

```json
{"record_type":"ticker","exchange":"bitflyer","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"FX_BTC_JPY","recv_ts_ns":1797476400223382000,"event_ts_us":1797476400002075,"recv_seq":2,"sub_idx":0,"last_px":"7244918.0","bid_px":"7243880.0","bid_qty":"0.01","ask_px":"7245325.0","ask_qty":"0.01","vol_24h_base":"2541.07115585","window_type":"rolling_24h"}
```

**현물 · trade**

```json
{"r":1797476408755,"us":1797476408755412,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_executions_BTC_JPY","message":[{"id":2660283242,"side":"BUY","price":7250515.0,"size":0.00138182,"exec_date":"2026-12-17T03:00:08.621087Z"}]}}}
```

```json
{"record_type":"trade","exchange":"bitflyer","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476408755412000,"event_ts_us":1797476408621087,"recv_seq":7,"sub_idx":0,"trade_id":"2660283242","price":"7250515.0","base_qty":"0.00138182","quote_qty":"10018.9066373","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797476400223,"us":1797476400223328,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_board_BTC_JPY","message":{"mid_price":7249253.0,"bids":[{"price":7245717.0,"size":0.0}],"asks":[]}}}}
```

```json
{"record_type":"orderbook","exchange":"bitflyer","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476400223328000,"event_ts_us":1797476400223328,"recv_seq":1,"sub_idx":0,"is_snapshot":false,"bids":[["7245717.0","0.0"]],"asks":[]}
```

**현물 · ticker**

```json
{"r":1797476400179,"us":1797476400179734,"v":"bitflyer","c":"btc","m":{"jsonrpc":"2.0","method":"channelMessage","params":{"channel":"lightning_ticker_BTC_JPY","message":{"product_code":"BTC_JPY","state":"RUNNING","timestamp":"2026-12-17T02:59:59.979341Z","tick_id":9199476,"best_bid":7247913.0,"best_ask":7250593.0,"best_bid_size":0.07200949,"best_ask_size":0.002069,"total_bid_depth":167.45251293,"total_ask_depth":124.42691705,"market_bid_size":0.0,"market_ask_size":0.0,"ltp":7250249.0,"volume":528.9505256,"volume_by_product":528.9505256,"preopen_end":null,"circuit_break_end":null}}}}
```

```json
{"record_type":"ticker","exchange":"bitflyer","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476400179734000,"event_ts_us":1797476399979341,"recv_seq":0,"sub_idx":0,"last_px":"7250249.0","bid_px":"7247913.0","bid_qty":"0.07200949","ask_px":"7250593.0","ask_qty":"0.002069","vol_24h_base":"528.9505256","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 내장 수집기는 목록에 있는 모든 상품의 체결을 받습니다. 호가와 시세는 `BTC_JPY`와 `FX_BTC_JPY`만 받습니다.
- 구독 수 한도는 거래소 문서에서 찾지 못했습니다. 2026-12-29에 9종목을 연결 하나로 요청했고 거절은 없었습니다. 요청은 0.15초 간격으로 보냅니다.
- 60초 동안 자료가 없으면 수집기가 연결을 다시 엽니다.
- `board_snapshot`은 호가 전체이며, 표본(2026-12-25)에서 약 0.3초마다 300단계씩 왔습니다. `board`는 바뀐 가격만입니다. 수량 0은 삭제입니다.
- 호가 메시지에는 거래소 시각과 순번이 없습니다. 빠진 변경분을 번호로 찾을 수 없으므로 다음 스냅샷에서 호가를 다시 맞추세요.
- `BTC_JPY`와 `FX_BTC_JPY`는 `symbol`이 모두 `BTC-JPY`입니다. `market_type`이나 `raw_symbol`까지 보고 나누세요.

수량 단위는 각 종목의 기초 코인입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary bitflyer_spot_20261218T030000Z.jsonl
wsvault read bitflyer_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 24% | 6.5% | 100% | 6.3% | 3.1% | 2.6% | 2.5% | 9.2배 작음 |
| 호가창 | 84.4 MB | 23% | 5.8% | 100% | 5.6% | 2.7% | 2.3% | 2.3% | 10배 작음 |
| 체결 | 2.97 MB | 17% | 10% | 100% | 9.8% | 6.5% | 4.4% | 4.4% | 3.8배 작음 |
| 티커 | 12.7 MB | 17% | 9.1% | 100% | 9.1% | 4.9% | 3.8% | 3.8% | 4.5배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 23.7 | 0.19 | 122 | 0.06 | 312 |
| Parquet zstd | 6.55 | 0.19 | 122 | 0.07 | 248 |
| WSVault 레벨 1 | 100 | 0.92 | 255 | 0.58 | 204 |
| WSVault 레벨 2 | 6.33 | 1.7 | 172 | 0.63 | 222 |
| WSVault 레벨 3 | 3.05 | 6.6 | 413 | 0.79 | 387 |
| WSVault 레벨 4 | 2.57 | 15.3 | 389 | 0.98 | 250 |
| WSVault 레벨 5 | 2.50 | 77.0 | 401 | 0.79 | 242 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->
