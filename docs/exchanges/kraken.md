# Kraken

아카이브와 옵션에서 쓰는 거래소 이름: `kraken` · 시장: 현물(v2), 선형 멀티 담보 무기한(`PF_`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| spot `trade` | trade |
| spot `ticker` | ticker |
| 현물 `book` | orderbook (스냅샷 / 업데이트, checksum 포함) |
| spot `ohlc` | candle |
| futures `trade`, `trade_snapshot` | trade |
| futures `book_snapshot` / `book` | orderbook |
| 선물 `ticker` | ticker + derivative + 미결제약정 |
| `heartbeat`, `status`, `event`·`method` 응답 | 정규화 미변환 (원본 무손실 저장) |
| `PF_`가 아닌 선물 | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 40,000행 중 86행 정규화 미변환: `heartbeat`.

## 수집 파일과 봉투(envelope)

- 파일 이름: `kraken_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 현물 v2는 `{"channel","type","data":[..]}`, 선물은 `{"feed","product_id",..}`입니다. `XBT`는 `BTC`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `qty` / `side` | price / base_qty / side |
| `trade_id` (spot) / `uid` (futures) | trade_id |
| 선물 `type` = `fill` | is_liquidation false |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `last`, `bid` `bid_qty`, `ask` `ask_qty`, `high`, `low`, `volume` | ticker 필드, open_24h = last − change |
| futures `volumeQuote` | turnover_24h_quote |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `markPrice` / `index` | mark_px / index_px |
| `relative_funding_rate` / `relative_funding_rate_prediction` | funding_rate / next_funding_rate |
| `next_funding_rate_time` | next_funding_ts_us |
| `openInterest` | open_interest_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `interval` / `interval_begin` / OHLC / `volume` / `trades` | interval_sec / open_ts_us / OHLC / vol_base / trade_count |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 v2 `book`: `type` `snapshot` / `update` | is_snapshot. 스냅샷의 단계 수가 depth_limit |
| 현물 v2 `bids` / `asks` `{price, qty}`, `checksum`, `timestamp` | 단계, checksum, event_ts_us |
| 선물 `book_snapshot` `bids` / `asks` `{price, qty}`, `seq`, `timestamp` | 스냅샷, seq_start = seq_end, event_ts_us |
| 선물 `book` `side`, `price`, `qty`, `seq` | 그쪽 한 단계 업데이트 |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

이 거래소는 접속 버전이 여러 개입니다. 같은 종류의 레코드를 버전마다 나란히 보입니다.

**현물 · orderbook**

```json
{"r":1798027313190,"us":1798027313190150,"v":"kraken","c":"btc","m":{"channel":"book","type":"update","data":[{"symbol":"BTC/USD","bids":[],"asks":[{"price":47170.1,"qty":0.00214815}],"checksum":64177323,"timestamp":"2026-12-23T12:01:53.045877Z"}]}}
```

```json
{"record_type":"orderbook","exchange":"kraken","market_type":"spot","symbol":"BTC-USD","raw_symbol":"BTC/USD","recv_ts_ns":1798027313190150000,"event_ts_us":1798027313045877,"recv_seq":31,"sub_idx":0,"is_snapshot":false,"checksum":64177323,"bids":[],"asks":[["47170.1","0.00214815"]]}
```

**현물 · ticker**

```json
{"r":1798027313240,"us":1798027313240908,"v":"kraken","c":"btc","m":{"channel":"ticker","type":"snapshot","data":[{"symbol":"BTC/CAD","bid":67796.2,"bid_qty":0.00042397,"ask":67811.6,"ask_qty":0.01047190,"last":67796.7,"volume":27.45714863,"vwap":66861.8,"low":64500.0,"high":71067.3,"change":2819.3,"change_pct":4.34,"trades":1995,"timestamp":"2026-12-23T12:01:49.780269Z"}]}}
```

```json
{"record_type":"ticker","exchange":"kraken","market_type":"spot","symbol":"BTC-CAD","raw_symbol":"BTC/CAD","recv_ts_ns":1798027313240908000,"event_ts_us":1798027309780269,"recv_seq":77,"sub_idx":0,"last_px":"67796.7","bid_px":"67796.2","bid_qty":"0.00042397","ask_px":"67811.6","ask_qty":"0.01047190","open_24h":"64977.4","high_24h":"71067.3","low_24h":"64500.0","vol_24h_base":"27.45714863","window_type":"rolling_24h"}
```

**무기한 · trade · 선물 v1 (2027-03-01 종료 예정)**

```json
{"r":1797432409226,"local_ts_us":1797432409226535,"m":{"product_id":"PF_ETHUSD","feed":"trade","uid":"72d32f80-5b5e-49d7-a34c-33bd91b362d0","side":"buy","type":"fill","time":1797432409064,"qty":0.053,"price":1344.4,"seq":451426}}
```

```json
{"record_type":"trade","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1797432409226535000,"event_ts_us":1797432409064000,"recv_seq":27,"sub_idx":0,"trade_id":"72d32f80-5b5e-49d7-a34c-33bd91b362d0","price":"1344.4","base_qty":"0.053","quote_qty":"71.2532","side":1,"is_snapshot":false,"is_liquidation":false}
```

**무기한 · orderbook · 선물 v1 (2027-03-01 종료 예정)**

```json
{"r":1797432408435,"local_ts_us":1797432408435231,"m":{"feed":"book","product_id":"PF_ETHUSD","side":"buy","seq":315891905,"price":1343.7,"qty":17.481,"timestamp":1797432407537}}
```

```json
{"record_type":"orderbook","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1797432408435231000,"event_ts_us":1797432407537000,"recv_seq":16,"sub_idx":0,"is_snapshot":false,"seq_start":315891905,"seq_end":315891905,"bids":[["1343.7","17.481"]],"asks":[]}
```

**무기한 · ticker · 선물 v1 (2027-03-01 종료 예정)**

```json
{"r":1797432408174,"local_ts_us":1797432408174796,"m":{"time":1797432407364,"product_id":"PF_ETHUSD","funding_rate":-0.011236377075,"funding_rate_prediction":0.000349459506000447,"relative_funding_rate":-8.210125e-6,"relative_funding_rate_prediction":2.60316666667e-7,"next_funding_rate_time":1797433200000,"leverage":"100x","premium":0.033492,"feed":"ticker","bid":1344.0,"ask":1344.1,"bid_size":0.074,"ask_size":28.356,"volume":115206.815,"dtm":0,"index":1343.6,"last":1344.4,"change":-3.2,"suspended":false,"tag":"perpetual","pair":"ETH:USD","openInterest":25126.542,"markPrice":1343.56703029349,"maturityTime":0,"post_only":false,"volumeQuote":159524565.6003,"open":1388.9,"high":1422.2,"low":1331.6}}
```

```json
{"record_type":"ticker","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1797432408174796000,"event_ts_us":1797432407364000,"recv_seq":10,"sub_idx":0,"last_px":"1344.4","bid_px":"1344.0","bid_qty":"0.074","ask_px":"1344.1","ask_qty":"28.356","open_24h":"1388.9","high_24h":"1422.2","low_24h":"1331.6","vol_24h_base":"115206.815","turnover_24h_quote":"159524565.6003","window_type":"rolling_24h"}
```

**무기한 · derivative · 선물 v1 (2027-03-01 종료 예정)**

```json
{"r":1797432408174,"local_ts_us":1797432408174796,"m":{"time":1797432407364,"product_id":"PF_ETHUSD","funding_rate":-0.011236377075,"funding_rate_prediction":0.000349459506000447,"relative_funding_rate":-8.210125e-6,"relative_funding_rate_prediction":2.60316666667e-7,"next_funding_rate_time":1797433200000,"leverage":"100x","premium":0.033492,"feed":"ticker","bid":1344.0,"ask":1344.1,"bid_size":0.074,"ask_size":28.356,"volume":115206.815,"dtm":0,"index":1343.6,"last":1344.4,"change":-3.2,"suspended":false,"tag":"perpetual","pair":"ETH:USD","openInterest":25126.542,"markPrice":1343.56703029349,"maturityTime":0,"post_only":false,"volumeQuote":159524565.6003,"open":1388.9,"high":1422.2,"low":1331.6}}
```

```json
{"record_type":"derivative","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1797432408174796000,"event_ts_us":1797432407364000,"recv_seq":10,"sub_idx":0,"sub_event":"mark_funding","mark_px":"1343.56703029349","index_px":"1343.6","funding_rate":"-0.000008210125","next_funding_rate":"0.000000260316666667","next_funding_ts_us":1797433200000000}
```

**무기한 · trade · 선물, 통합 소켓**

```json
{"r":1798569692524,"us":1798569692524137,"v":"kraken","c":"futures","m":{"channel":"trade","type":"update","data":[{"symbol":"PF_ETHUSD","side":"buy","price":1529.9,"qty":0.884,"ord_type":"limit","trade_id":79806141,"timestamp":"2026-12-29T18:41:32.492402997Z"}]}}
```

```json
{"record_type":"trade","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1798569692524137000,"event_ts_us":1798569692492402,"recv_seq":27,"sub_idx":0,"trade_id":"79806141","price":"1529.9","base_qty":"0.884","quote_qty":"1352.4316","side":1,"is_snapshot":false}
```

**무기한 · orderbook · 선물, 통합 소켓**

```json
{"r":1798569674227,"us":1798569674227137,"v":"kraken","c":"futures","m":{"channel":"book","type":"update","data":[{"symbol":"PF_ETHUSD","checksum":707667748,"timestamp":"2026-12-29T18:41:14.192960977Z","bids":[],"asks":[{"price":1530.0,"qty":6.574}]}]}}
```

```json
{"record_type":"orderbook","exchange":"kraken","market_type":"perp","symbol":"ETH-USD","raw_symbol":"PF_ETHUSD","recv_ts_ns":1798569674227137000,"event_ts_us":1798569674192960,"recv_seq":13,"sub_idx":0,"is_snapshot":false,"checksum":707667748,"bids":[],"asks":[["1530.0","6.574"]]}
```

**무기한 · ticker · 선물, 통합 소켓**

```json
{"r":1798569677057,"us":1798569677057137,"v":"kraken","c":"futures","m":{"channel":"ticker","type":"update","data":[{"symbol":"PF_XBTUSD","timestamp":"2026-12-29T18:41:17.000087184Z","volume":6214.6705,"volume_quote":301336788.009500026702880859,"suspended":false,"bid":47783,"ask":47784,"last":47778,"low":47735,"high":49253,"open":48470,"mark":47779.54948374539,"premium":0.007576,"bid_qty":0.0893,"ask_qty":0.0841,"vwap":48487.9750277186859706,"change":-692,"change_pct":-1.4300,"open_interest":2789.45670000000,"funding_rate":0.178808618509432667,"funding_rate_prediction":-0.323852684633484056,"relative_funding_rate":0.000003725004166667,"relative_funding_rate_prediction":-0.000006770683333333,"trades":174819,"next_funding_rate_time":"2026-12-29T19:00:00.000000000Z"}]}}
```

```json
{"record_type":"ticker","exchange":"kraken","market_type":"perp","symbol":"BTC-USD","raw_symbol":"PF_XBTUSD","recv_ts_ns":1798569677057137000,"event_ts_us":1798569677000087,"recv_seq":24,"sub_idx":0,"last_px":"47778","bid_px":"47783","bid_qty":"0.0893","ask_px":"47784","ask_qty":"0.0841","open_24h":"48470","high_24h":"49253","low_24h":"47735","vol_24h_base":"6214.6705","turnover_24h_quote":"301336788.009500026702880859","window_type":"rolling_24h"}
```

**무기한 · derivative · 선물, 통합 소켓**

```json
{"r":1798569677057,"us":1798569677057137,"v":"kraken","c":"futures","m":{"channel":"ticker","type":"update","data":[{"symbol":"PF_XBTUSD","timestamp":"2026-12-29T18:41:17.000087184Z","volume":6214.6705,"volume_quote":301336788.009500026702880859,"suspended":false,"bid":47783,"ask":47784,"last":47778,"low":47735,"high":49253,"open":48470,"mark":47779.54948374539,"premium":0.007576,"bid_qty":0.0893,"ask_qty":0.0841,"vwap":48487.9750277186859706,"change":-692,"change_pct":-1.4300,"open_interest":2789.45670000000,"funding_rate":0.178808618509432667,"funding_rate_prediction":-0.323852684633484056,"relative_funding_rate":0.000003725004166667,"relative_funding_rate_prediction":-0.000006770683333333,"trades":174819,"next_funding_rate_time":"2026-12-29T19:00:00.000000000Z"}]}}
```

```json
{"record_type":"derivative","exchange":"kraken","market_type":"perp","symbol":"BTC-USD","raw_symbol":"PF_XBTUSD","recv_ts_ns":1798569677057137000,"event_ts_us":1798569677000087,"recv_seq":24,"sub_idx":0,"sub_event":"mark_funding","mark_px":"47779.54948374539","funding_rate":"0.000003725004166667","next_funding_rate":"-0.000006770683333333","next_funding_ts_us":1798570800000000}
```

**현물 · trade**

```json
{"r":1797432407697,"local_ts_us":1797432407697645,"m":{"channel":"trade","type":"update","data":[{"symbol":"ETH/USD","side":"sell","price":1343.78,"qty":0.04660589,"ord_type":"limit","trade_id":71037301,"timestamp":"2026-12-16T14:46:47.429999Z"}]}}
```

```json
{"record_type":"trade","exchange":"kraken","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH/USD","recv_ts_ns":1797432407697645000,"event_ts_us":1797432407429999,"recv_seq":13,"sub_idx":0,"trade_id":"71037301","price":"1343.78","base_qty":"0.04660589","quote_qty":"62.6280628642","side":-1,"is_snapshot":false}
```

**현물 · candle**

```json
{"r":1797432407697,"local_ts_us":1797432407697701,"m":{"channel":"ohlc","type":"update","timestamp":"2026-12-16T14:46:47.429999556Z","data":[{"symbol":"ETH/USD","open":1341.86,"high":1343.78,"low":1341.86,"close":1343.78,"trades":12,"volume":24.18006705,"vwap":1343.43,"interval_begin":"2026-12-16T14:46:00.000000000Z","interval":1,"timestamp":"2026-12-16T14:47:00.000000Z"}]}}
```

```json
{"record_type":"candle","exchange":"kraken","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH/USD","recv_ts_ns":1797432407697701000,"event_ts_us":1797432407429999,"recv_seq":15,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1341.86","high":"1343.78","low":"1341.86","close":"1343.78","vol_base":"24.18006705","trade_count":12}
```
<!-- /samples -->

## 알려진 한계

- 선물 `funding_rate`(계약당 USD 금액)는 쓰지 않고 상대 비율을 씁니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 현물 주소는 `wss://ws.kraken.com/v2`, 선물 주소는 `wss://futures.kraken.com/ws/v1`입니다.
- 거래소는 지금의 선물 주소를 2027-03-01에 닫는다고 알렸습니다. 내장 수집기는 아직 이 주소를 씁니다.
- 내장 수집기는 거래 중인 모든 현물과 `PF_` 무기한의 `trade`, 모든 `PF_`의 `ticker`를 구독합니다.
- 현물 호가창은 25단계이며 BTC의 USD·EUR·GBP·CAD·CHF 마켓과 ETH/USD, SOL/USD, XRP/USD만 받습니다. 현물 티커와 1분봉은 BTC만 받습니다. 선물 호가창은 `PF_XBTUSD`만 받습니다.
- 현물은 연결당 200개, 선물은 연결당 100개를 넣습니다.
- 문서에 적힌 제한: 현물 접속은 주소당 10분에 약 150번, 선물은 연결 100개와 초당 요청 100번.
- 현물 연결을 유지하려면 `{"method":"ping"}`을 보냅니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 마켓 목록에는 `XBT`, `XDG`로 적혀 있지만 v2 연결에서는 `BTC`, `DOGE`를 써야 합니다.
- 현물 호가창의 체크섬은 위에서 10단계까지의 CRC32입니다. 스냅샷부터 이어 읽으면 모두 맞았습니다(1,544,904행). 중간부터 읽으면 확인할 수 없습니다.
- 봉 메시지의 `timestamp`는 봉이 끝나는 시각입니다. 시작 시각은 `interval_begin`입니다.

## 과거 자료

- 받을 수 있는 봉은 현물뿐입니다: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주.
- 늘 최신 720개만 줍니다. 1분봉이면 12시간입니다. 끝 시각은 지정할 수 없어 더 오래된 봉은 이 방법으로 받을 수 없습니다.
- 마지막 봉은 아직 끝나지 않은 봉입니다.
- 봉의 종목 이름은 실시간 수신과 다릅니다. 오래된 종목은 코인과 통화 앞에 글자가 하나씩 붙고 (`XXBTZUSD`, `XETHXXBT`), 나머지는 붙여 씁니다 (`XBTUSDT`, `ADAUSD`). 비트코인은 `XBT`, 도지코인은 `XDG` 입니다. 0.8.0 개발판부터 모두 `BTC-USD`, `BTC-USDT` 같은 이름으로 읽고 찾습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 19% | 11% | 100% | 10% | 5.4% | 3.7% | 3.7% | 5.0배 작음 |
| 현물 호가창 | 99.2 MB | 18% | 10% | 100% | 10% | 5.3% | 3.8% | 3.8% | 4.9배 작음 |
| **선물 (통합 API) 모든 채널** | 67.1 MB | 17% | 9.7% | 100% | 9.4% | 5.6% | 3.7% | 3.6% | 4.5배 작음 |
| 선물 (통합 API) 호가창 | 60.2 MB | 15% | 8.7% | 100% | 8.9% | 5.6% | 3.5% | 3.5% | 4.4배 작음 |
| 선물 (통합 API) 티커 | 5.21 MB | 33% | 8.4% | 100% | 7.0% | 3.0% | 2.7% | 2.7% | 12배 작음 |
| **선물 모든 채널** | 100.0 MB | 18% | 9.8% | 100% | 9.8% | 2.9% | 2.3% | 2.3% | 7.8배 작음 |
| 선물 호가창 | 90.5 MB | 16% | 9.2% | 100% | 9.3% | 2.9% | 2.2% | 2.2% | 7.2배 작음 |
| 선물 티커 | 9.19 MB | 23% | 7.3% | 100% | 5.9% | 2.5% | 2.1% | 2.1% | 11배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 18.6 | 0.15 | 140 | 0.06 | 293 |
| Parquet zstd | 10.5 | 0.25 | 126 | 0.10 | 259 |
| WSVault 레벨 1 | 100 | 0.83 | 222 | 0.54 | 202 |
| WSVault 레벨 2 | 10.3 | 1.5 | 170 | 0.61 | 223 |
| WSVault 레벨 3 | 5.35 | 1.6 | 233 | 0.37 | 99 |
| WSVault 레벨 4 | 3.73 | 55.6 | 278 | 0.61 | 200 |
| WSVault 레벨 5 | 3.73 | 63.5 | 283 | 0.61 | 199 |

선물 (통합 API) 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 11.3 | 0.09 | 148 | 0.04 | 254 |
| Parquet zstd | 6.49 | 0.17 | 131 | 0.05 | 261 |
| WSVault 레벨 1 | 67.1 | 0.81 | 285 | 0.33 | 171 |
| WSVault 레벨 2 | 6.32 | 1.1 | 194 | 0.39 | 256 |
| WSVault 레벨 3 | 3.73 | 1.8 | 287 | 0.31 | 158 |
| WSVault 레벨 4 | 2.49 | 11.8 | 280 | 0.47 | 190 |
| WSVault 레벨 5 | 2.45 | 54.2 | 337 | 0.42 | 182 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 17.8 | 0.21 | 153 | 0.08 | 310 |
| Parquet zstd | 9.79 | 0.34 | 147 | 0.12 | 304 |
| WSVault 레벨 1 | 100 | 0.88 | 224 | 0.67 | 172 |
| WSVault 레벨 2 | 9.79 | 1.9 | 116 | 1.00 | 254 |
| WSVault 레벨 3 | 2.93 | 3.4 | 271 | 0.70 | 257 |
| WSVault 레벨 4 | 2.27 | 18.3 | 330 | 0.67 | 220 |
| WSVault 레벨 5 | 2.27 | 16.2 | 333 | 0.40 | 220 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack kraken_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o kraken.wsvault
wsvault read --summary kraken.wsvault
wsvault read kraken.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("kraken.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('kraken.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
