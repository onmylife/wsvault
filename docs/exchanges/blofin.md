# BloFin

`blofin` · `perp` · 체결과 펀딩은 모든 계약, 나머지는 BTC-USDT

| 채널 | 레코드 | 원본 필드 |
|---|---|---|
| `trades` | `trade` | tradeId, price, size → raw_contracts, side, ts |
| `books5` | `orderbook` | bids/asks, depth_limit=5 |
| `tickers` | `ticker` | last, lastSize, bidPrice/bidSize, askPrice/askSize, volCurrency24h |
| `funding-rate` | `derivative` | fundingRate, fundingTime → next_funding_ts_us |
| `candle1m` | `candle` | [0] open_ts_us, [1–4] OHLC, [6] vol_base, [7] turnover_quote, [8] is_closed |

`trades`와 `funding-rate`는 모든 계약을 읽습니다. `books5`, `tickers`, `candle1m`은 BTC-USDT만 읽습니다. BTC-USDT는 1계약이 0.001 BTC입니다. 캔들의 계약 수와 BTC 거래량을 견주어 확인했습니다. 체결·호가·티커 잔량에 이 값을 곱합니다. 다른 계약은 1계약의 크기를 확인하지 않아, 체결의 `base_qty`를 `null`로 두고 계약 수를 `raw_contracts`에 적습니다. 구독 확인과 pong은 건너뜁니다.

[표준 스키마](../spec/canonical.md) · 변환되지 않은 행도 `read --raw`로 확인할 수 있습니다.

```sh
wsvault read --summary blofin_perp_20261218T030000Z.jsonl
wsvault read blofin_perp_20261218T030000Z.jsonl --limit 5
```

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"t":1797476402191025,"v":"blofin","s":"swap","p":"{\"arg\":{\"channel\":\"trades\",\"instId\":\"BTC-USDT\"},\"data\":[{\"instId\":\"BTC-USDT\",\"tradeId\":\"54051558873\"… (166 characters)"}
```

```json
{"record_type":"trade","exchange":"blofin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797476402191025000,"event_ts_us":1797476402170000,"recv_seq":3,"sub_idx":0,"trade_id":"54051558873","price":"44755.1","base_qty":"0.003","quote_qty":"134.2653","side":1,"is_snapshot":false,"raw_contracts":"3"}
```

**무기한 · orderbook**

```json
{"t":1797476400194402,"v":"blofin","s":"swap","p":"{\"arg\":{\"channel\":\"books5\",\"instId\":\"BTC-USDT\"},\"action\":\"snapshot\",\"data\":{\"asks\":[[\"44754.8\",\"2346… (285 characters)"}
```

```json
{"record_type":"orderbook","exchange":"blofin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797476400194402000,"event_ts_us":1797476399874000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"bids":[["44754.7","3.272"],["44754.6","0.004"],"… 3 more"],"asks":[["44754.8","2.346"],["44754.9","0.262"],"… 3 more"]}
```

**무기한 · ticker**

```json
{"t":1797476400354946,"v":"blofin","s":"swap","p":"{\"arg\":{\"channel\":\"tickers\",\"instId\":\"BTC-USDT\"},\"data\":[{\"askPrice\":\"44754.8\",\"askSize\":\"2346\",\"bid… (322 characters)"}
```

```json
{"record_type":"ticker","exchange":"blofin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797476400354946000,"event_ts_us":1797476398529000,"recv_seq":1,"sub_idx":0,"last_px":"44754.7","last_qty":"0.0004","bid_px":"44754.7","bid_qty":"4.075","ask_px":"44754.8","ask_qty":"2.346","open_24h":"44816.3","high_24h":"45372.8","low_24h":"42487.6","vol_24h_base":"10880.6253","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"t":1797476417173267,"v":"blofin","s":"swap","p":"{\"arg\":{\"channel\":\"funding-rate\",\"instId\":\"BTC-USDT\"},\"data\":[{\"instId\":\"BTC-USDT\",\"fundingRate\":\"-0.000020511828067245386\",\"fundingTime\":\"1797494400000\"}]}"}
```

```json
{"record_type":"derivative","exchange":"blofin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797476417173267000,"event_ts_us":1797476417173267,"recv_seq":5,"sub_idx":0,"sub_event":"mark_funding","funding_rate":"-0.000020511828067245386","next_funding_ts_us":1797494400000000}
```

**무기한 · candle**

```json
{"t":1797476400617020,"v":"blofin","s":"swap","p":"{\"arg\":{\"channel\":\"candle1m\",\"instId\":\"BTC-USDT\"},\"data\":[[\"1797476340000\",\"44752.6\",\"44754.7\",\"44747.9\",\"44754.7\",\"205.2\",\"0.2052\",\"9182.34955\",\"0\"]]}"}
```

```json
{"record_type":"candle","exchange":"blofin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797476400617020000,"event_ts_us":1797476400617020,"recv_seq":2,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797476340000000,"open":"44752.6","high":"44754.7","low":"44747.9","close":"44754.7","vol_base":"0.2052","turnover_quote":"9182.34955","is_closed":false}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 주소는 `wss://openapi.blofin.com/ws/public`입니다. 20초마다 글자 `ping`을 보내면 `pong`이 옵니다.
- 내장 수집기는 거래 중인 모든 계약의 `trades`를 받습니다(515개, 연결 5개, 2026-12-29). `books5`, `tickers`, `funding-rate`, `candle1m`은 BTC-USDT만 묻습니다.
- 문서에서 연결과 구독의 한도를 찾지 못했습니다. 수집기는 연결 하나에 130종목, 요청 하나에 50종목을 넣습니다. 이 값은 저희가 정한 것입니다.
- 어떤 나라에서는 연결하면 HTTP 451(이 지역에서는 쓸 수 없음)이 옵니다. 다시 시도해도 풀리지 않습니다.
- `books5`는 변경분이 아니라 매번 다섯 단계 전체입니다.
- `fundingTime`은 지난 지급 시각이 아니라 다음 지급 시각입니다.
- 1분봉이 그 분의 체결과 맞은 비율은 98.5%였습니다(2026-12-24).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 17% | 9.2% | 100% | 8.3% | 2.8% | 2.4% | 2.4% | 7.1배 작음 |
| 호가창 | 44.6 MB | 12% | 5.6% | 100% | 5.4% | 2.1% | 1.7% | 1.7% | 6.8배 작음 |
| 체결 | 43.0 MB | 21% | 12% | 100% | 10% | 3.3% | 2.9% | 2.9% | 7.2배 작음 |
| 티커 | 9.65 MB | 11% | 5.3% | 100% | 5.0% | 2.0% | 1.7% | 1.7% | 6.8배 작음 |
| 캔들 | 2.65 MB | 13% | 6.9% | 100% | 6.0% | 2.5% | 2.0% | 2.0% | 6.5배 작음 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 16.8 | 0.12 | 128 | 0.05 | 354 |
| Parquet zstd | 9.24 | 0.19 | 130 | 0.08 | 348 |
| WSVault 레벨 1 | 100 | 0.72 | 271 | 0.45 | 204 |
| WSVault 레벨 2 | 8.30 | 1.5 | 210 | 0.46 | 224 |
| WSVault 레벨 3 | 2.82 | 6.9 | 380 | 0.86 | 360 |
| WSVault 레벨 4 | 2.37 | 44.8 | 404 | 0.70 | 359 |
| WSVault 레벨 5 | 2.37 | 51.2 | 384 | 0.72 | 360 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->
