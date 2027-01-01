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

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->
