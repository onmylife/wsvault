# BTC Markets

`btcmarkets` · `BTC-AUD → BTC-AUD`

## 채널과 원본 필드

- `trade → trade`
- `tradeId / price / volume / side / timestamp`
- `orderbookUpdate → orderbook`
- `snapshot / snapshotId / checksum`
- `tick → ticker`
- `lastPrice / bestBid / bestAsk / high24h / low24h / volume24h / volumeQte24h`

Bid는 매수, Ask는 매도입니다. snapshot이 참일 때만 스냅샷입니다. 그 외에는 가격별 잔량 변경으로 읽습니다. heartbeat는 건너뜁니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798113600330,"us":1798113600330622,"v":"btcmarkets","c":"btc","m":{"marketId":"BTC-AUD","timestamp":"2026-12-24T12:00:00.265Z","tradeId":7010126692,"price":"74130.6","volume":"0.00093678","messageType":"trade","side":"Bid"}}
```

```json
{"record_type":"trade","exchange":"btcmarkets","market_type":"spot","symbol":"BTC-AUD","raw_symbol":"BTC-AUD","recv_ts_ns":1798113600330622000,"event_ts_us":1798113600265000,"recv_seq":72,"sub_idx":0,"trade_id":"7010126692","price":"74130.6","base_qty":"0.00093678","quote_qty":"69.444063468","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798113600161,"us":1798113600161810,"v":"btcmarkets","c":"btc","m":{"marketId":"BTC-AUD","timestamp":"2026-12-24T12:00:00.100Z","snapshotId":1798113600100000,"bids":[["73948","0",0]],"asks":[],"messageType":"orderbookUpdate","checksum":"100126317"}}
```

```json
{"record_type":"orderbook","exchange":"btcmarkets","market_type":"spot","symbol":"BTC-AUD","raw_symbol":"BTC-AUD","recv_ts_ns":1798113600161810000,"event_ts_us":1798113600100000,"recv_seq":31,"sub_idx":0,"is_snapshot":false,"seq_start":1798113600100000,"seq_end":1798113600100000,"checksum":100126317,"bids":[["73948","0"]],"asks":[]}
```

**현물 · ticker**

```json
{"r":1798113600333,"us":1798113600333070,"v":"btcmarkets","c":"btc","m":{"marketId":"BTC-AUD","timestamp":"2026-12-24T12:00:00.266Z","bestBid":"74085","bestAsk":"74130.6","lastPrice":"74130.6","volume24h":"10.03474227","volumeQte24h":"735619.6081223","price24h":"1478.61","pricePct24h":"2.04","messageType":"tick","low24h":"71131.56","high24h":"74213","snapshotId":1798113600265000}}
```

```json
{"record_type":"ticker","exchange":"btcmarkets","market_type":"spot","symbol":"BTC-AUD","raw_symbol":"BTC-AUD","recv_ts_ns":1798113600333070000,"event_ts_us":1798113600266000,"recv_seq":74,"sub_idx":0,"last_px":"74130.6","bid_px":"74085","ask_px":"74130.6","high_24h":"74213","low_24h":"71131.56","vol_24h_base":"10.03474227","turnover_24h_quote":"735619.6081223","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 내장 수집기는 거래 중인 모든 종목의 체결을 받습니다. 호가는 `BTC-AUD`, `ETH-AUD`, `SOL-AUD`, `XRP-AUD`, 시세는 `BTC-AUD`만 받습니다.
- 구독 수 한도는 찾지 못했습니다. 수집기는 연결 하나에 60종목까지 넣습니다. 2026-12-29에 49종목을 이렇게 받았습니다.
- 첫 요청은 `subscribe`, 같은 연결에 채널을 더할 때는 `addSubscription`입니다. `heartbeat` 채널도 함께 구독합니다.
- 45초 동안 자료가 없으면 수집기가 연결을 다시 엽니다. 거래가 드문 종목의 연결은 거래소가 핑에 답하는 동안 30분까지 기다립니다.
- 호가는 처음 한 번만 전체를 주고 그 뒤에는 바뀐 가격만 줍니다. 줄을 솎아 내면 호가를 다시 만들 수 없습니다.
- `checksum`은 위 10단계 호가의 CRC32입니다. 스냅샷부터 이어진 구간에서는 계산한 값이 모두 맞았으므로, 빠진 변경분이 있는지 확인하는 데 쓸 수 있습니다.

수량 단위는 각 종목의 기초 코인입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary btcmarkets_spot_20261218T030000Z.jsonl
wsvault read btcmarkets_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 18% | 10% | 100% | 10% | 5.3% | 3.6% | 3.6% | 4.9배 작음 |
| 호가창 | 91.4 MB | 18% | 10% | 100% | 11% | 5.8% | 3.8% | 3.8% | 4.6배 작음 |
| 티커 | 8.14 MB | 12% | 6.2% | 100% | 6.0% | 2.9% | 1.8% | 1.8% | 6.9배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 17.8 | 0.23 | 164 | 0.09 | 292 |
| Parquet zstd | 10.1 | 0.36 | 163 | 0.12 | 251 |
| WSVault 레벨 1 | 100 | 1.1 | 224 | 0.72 | 205 |
| WSVault 레벨 2 | 10.5 | 1.7 | 170 | 0.88 | 226 |
| WSVault 레벨 3 | 5.32 | 7.2 | 384 | 0.91 | 329 |
| WSVault 레벨 4 | 3.62 | 111.1 | 424 | 0.83 | 215 |
| WSVault 레벨 5 | 3.62 | 111.9 | 427 | 0.79 | 215 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->
