# BitoPro

`bitopro` · `BTC_TWD → BTC-TWD, BTC_USDT → BTC-USDT`

## 채널과 원본 필드

- `ORDER_BOOK → orderbook (snapshot)`
- `pair / limit / timestamp / bids / asks`
- `price / amount → price / qty_base`
- `TRADE → trade`
- `data[]: timestamp / price / amount / isBuyer`
- `TICKER → ticker`
- `lastPrice / volume24hr / timestamp`

호가의 단계 수는 `limit`에 있습니다. 누계 total에는 반올림 차이가 있어 각 가격의 amount만 씁니다. `isBuyer`가 true면 매수, false면 매도입니다. 티커의 고가·저가 칸에는 마지막 가격이 다시 들어 있어 `null`로 둡니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · orderbook**

```json
{"r":1797476400329,"us":1797476400329650,"v":"bitopro","c":"btc","m":{"event":"ORDER_BOOK","timestamp":1797476400322,"datetime":"2026-12-17T11:00:00.322Z","eventID":"c0d6a8a7-3744-4a6e-8076-1ce336b2c946","pair":"BTC_TWD","limit":20,"scale":0,"bids":[{"price":"1482069","amount":"0.3546","count":1,"total":"0.3546"},{"price":"1481325","amount":"0.0045","count":1,"total":"0.3591"}],"asks":[{"price":"1483616","amount":"0.0825","count":1,"total":"0.0825"},{"price":"1488197","amount":"0.0194","count":1,"total":"0.1019"}]}}
```

```json
{"record_type":"orderbook","exchange":"bitopro","market_type":"spot","symbol":"BTC-TWD","raw_symbol":"BTC_TWD","recv_ts_ns":1797476400329650000,"event_ts_us":1797476400322000,"recv_seq":1,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[["1482069","0.3546"],["1481325","0.0045"]],"asks":[["1483616","0.0825"],["1488197","0.0194"]]}
```

**현물 · trade**

```json
{"r":1798506670332,"us":1798506670332446,"v":"bitopro","c":"trades","m":{"event":"TRADE","timestamp":1798506670315,"datetime":"2026-12-29T09:11:10.315Z","eventID":"26357e06-cc85-43fa-8cf9-2a439b40f5bf","pair":"APE_TWD","data":[{"timestamp":1798506670,"price":"1.59","amount":"3.3297","isBuyer":true},{"timestamp":1798506670,"price":"1.59","amount":"2.8526","isBuyer":true},"… 98 more"]}}
```

```json
{"record_type":"trade","exchange":"bitopro","market_type":"spot","symbol":"APE-TWD","raw_symbol":"APE_TWD","recv_ts_ns":1798506670332446000,"event_ts_us":1798506670000000,"recv_seq":0,"sub_idx":0,"trade_id":"1798506670_5","price":"1.59","base_qty":"3.3297","quote_qty":"5.294223","side":1,"is_snapshot":false}
```

**현물 · ticker**

```json
{"r":1798506051913,"us":1798506051913229,"v":"bitopro","c":"tickers","m":{"event":"TICKER","timestamp":1798506051906,"datetime":"2026-12-29T09:00:51.906Z","eventID":"206b685d-690d-4081-9725-d73e7b4c6ba1","pair":"TON_USDT","lastPrice":"0.7231","lastPriceUSD":"0.7245","lastPriceTWD":"23","isBuyer":false,"priceChange24hr":"0","volume24hr":"0.0000","volume24hrUSD":"0.0000","volume24hrTWD":"0","high24hr":"0.7231","low24hr":"0.7231"}}
```

```json
{"record_type":"ticker","exchange":"bitopro","market_type":"spot","symbol":"TON-USDT","raw_symbol":"TON_USDT","recv_ts_ns":1798506051913229000,"event_ts_us":1798506051906000,"recv_seq":1,"sub_idx":0,"last_px":"0.7231","vol_24h_base":"0.0000","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 구독 메시지가 없습니다. 받을 종목을 주소에 적습니다.
- **한 주소에는 한 종류만 넣으세요.** 호가·체결·시세를 한 주소에 함께 적으면 오류 없이 호가만 옵니다(2026-12-29 확인). 내장 수집기는 `order-books`, `trades`, `tickers`를 각각 따로 연결합니다. 이 날짜 전에 내장 수집기로 모은 파일에는 체결과 시세가 없습니다.
- 내장 수집기는 점검 중이 아닌 모든 종목의 체결과 시세를 받습니다. 호가는 `btc_twd`와 `btc_usdt`의 20단계만 받습니다.
- 2026-12-29에 35종목을 주소 하나에 적어 요청했고 거절은 없었습니다.
- 75초 동안 자료가 없으면 수집기가 연결을 다시 엽니다. 체결과 시세 연결은 거래소가 핑에 답하는 동안 30분까지 기다립니다.
- 호가는 매번 전체를 보냅니다.

## 자료를 읽을 때 주의할 점

- `TRADE` 메시지는 새 체결 하나가 아니라 **최근 체결 목록 전체**입니다. 최신 체결이 먼저 옵니다. 원본의 줄을 그대로 세면 같은 체결을 여러 번 세게 됩니다. `read`는 체결마다 한 번만 냅니다.
- 파일의 첫 목록에 든 지난 체결에는 `is_snapshot`을 표시합니다.
- 체결 번호가 없고 시각은 초 단위입니다. `trade_id`는 `{초}_{같은 초의 순번}`으로 만든 값입니다.

수량 단위는 각 종목의 기초 코인입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary bitopro_spot_20261218T030000Z.jsonl
wsvault read bitopro_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 16% | 5.2% | 100% | 4.9% | 2.1% | 1.5% | 1.4% | 11배 작음 |
| 호가창 | 86.4 MB | 15% | 5.0% | 100% | 4.8% | 1.8% | 1.3% | 1.3% | 12배 작음 |
| 체결 | 10.9 MB | 14% | 1.7% | 100% | 1.7% | 0.97% | 0.78% | 0.78% | 18배 작음 |
| 티커 | 2.48 MB | 28% | 13% | 100% | 13% | 8.2% | 6.9% | 6.9% | 4.1배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 16.5 | 0.10 | 120 | 0.04 | 377 |
| Parquet zstd | 5.24 | 0.12 | 116 | 0.06 | 374 |
| WSVault 레벨 1 | 100.0 | 0.82 | 278 | 0.45 | 204 |
| WSVault 레벨 2 | 4.91 | 1.1 | 223 | 0.49 | 223 |
| WSVault 레벨 3 | 2.08 | 3.8 | 387 | 0.67 | 344 |
| WSVault 레벨 4 | 1.48 | 17.1 | 382 | 0.70 | 361 |
| WSVault 레벨 5 | 1.45 | 75.8 | 409 | 0.83 | 361 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->
