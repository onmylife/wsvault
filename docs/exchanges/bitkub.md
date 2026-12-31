# Bitkub

`bitkub` · `THB_BTC → BTC-THB`

Bitkub `depthchanged`(pairing_id 1)는 수신 시각 기준 BTC-THB 양면 스냅샷입니다. 피드는 매수 내림차순, 매도 오름차순으로 각 100단계를 제공합니다. `price`는 BTC당 THB 가격, `base_volume`은 BTC 수량, `quote_volume`은 THB 금액입니다. 원본 순서를 유지하며 단면 목록과 가격 중복 목록은 계속 제외합니다.

## 채널과 원본 필드

- `market.trade.* → trade`
- `txn / rat / amt / ts`
- `market.ticker.* → ticker`
- `last / highestBid / lowestAsk / open / high24hr / low24hr / baseVolume / quoteVolume`
- `depthchanged → orderbook (snapshot)`
- `data.bids / data.asks: price / base_volume`

bid와 sid는 주문 식별자라 방향은 미상(0)입니다. 티커에는 수신 시각을 씁니다. tradeschanged의 반복 내역과 가격이 중복되는 제한 목록, 단면 bidschanged·askschanged는 변환하지 않습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797476421139,"us":1797476421139055,"v":"bitkub","c":"tr_tk","m":{"stream":"market.trade.thb_btc","sym":"THB_BTC","txn":"6b2350457cc461f2394e60dfm8a2qe","rat":1518556.22,"amt":0.00019706,"bid":"6b235045ca440abce4245d3em8a2qe","sid":"6b235042dda4a574bc94af53m8a2qe","ts":1797476421069}}
```

```json
{"record_type":"trade","exchange":"bitkub","market_type":"spot","symbol":"BTC-THB","raw_symbol":"THB_BTC","recv_ts_ns":1797476421139055000,"event_ts_us":1797476421069000,"recv_seq":4,"sub_idx":0,"trade_id":"6b2350457cc461f2394e60dfm8a2qe","price":"1518556.22","base_qty":"0.00019706","quote_qty":"299.2466887132","side":0,"is_snapshot":false}
```

**현물 · ticker**

```json
{"r":1797476400288,"us":1797476400288539,"v":"bitkub","c":"tr_tk","m":{"stream":"market.ticker.thb_btc","id":1,"last":1520069,"lowestAsk":1518556.23,"lowestAskSize":0.05550964,"highestBid":1517848.96,"highestBidSize":0.0655816,"change":-3476.84,"percentChange":-0.23,"baseVolume":227.89642957,"quoteVolume":338745913.09,"isFrozen":0,"high24hr":1538000,"low24hr":1445110,"open":1523545.84,"close":1520069}}
```

```json
{"record_type":"ticker","exchange":"bitkub","market_type":"spot","symbol":"BTC-THB","raw_symbol":"thb_btc","recv_ts_ns":1797476400288539000,"event_ts_us":1797476400288539,"recv_seq":0,"sub_idx":0,"last_px":"1520069","bid_px":"1517848.96","bid_qty":"0.0655816","ask_px":"1518556.23","ask_qty":"0.05550964","open_24h":"1523545.84","high_24h":"1538000","low_24h":"1445110","vol_24h_base":"227.89642957","turnover_24h_quote":"338745913.09","window_type":"rolling_24h"}
```

**현물 · orderbook**

```json
{"r":1797725938397,"us":1797725938397821,"v":"bitkub","c":"ob","m":{"data":{"bids":[{"price":1600064.89,"base_volume":0.06020736,"quote_volume":96335.69},{"price":1599264.96,"base_volume":1.4439724,"quote_volume":2309294.47}],"asks":[{"price":1600287.85,"base_volume":0.06067876,"quote_volume":97103.49},{"price":1600287.86,"base_volume":0.0062051,"quote_volume":9929.95}]},"event":"depthchanged","pairing_id":1}}
```

```json
{"record_type":"orderbook","exchange":"bitkub","market_type":"spot","symbol":"BTC-THB","raw_symbol":"THB_BTC","recv_ts_ns":1797725938397821000,"event_ts_us":1797725938397821,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"depth_limit":100,"bids":[["1600064.89","0.06020736"],["1599264.96","1.4439724"]],"asks":[["1600287.85","0.06067876"],["1600287.86","0.0062051"]]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 체결과 시세는 구독 메시지를 보내지 않고 주소에 종목을 적습니다. 내장 수집기는 거래 중인 모든 종목의 체결을 받고, 주소 하나에 120종목까지 적습니다. 2026-12-29에는 357종목이었고 거절은 없었습니다.
- 시세와 호가는 `THB_BTC`만 받으며 연결을 따로 엽니다.
- 자주 끊기는 거래소입니다. 대부분은 자료가 끊겨 수집기가 다시 연결한 경우입니다. 수집기는 호가 10초, 시세 12초 동안 자료가 없으면 다시 연결합니다. 체결은 120초이며, 거래소가 핑에 답하는 동안은 30분까지 기다립니다. 거래소가 종료 신호 없이 연결을 끊기도 합니다.
- 핑은 6초마다 보냅니다.
- 한 프레임에 메시지 여러 개가 줄바꿈으로 이어져 올 수 있습니다. 메시지마다 한 줄로 나눠 저장하세요.
- `depthchanged`는 매번 호가 전체입니다.

수량 단위는 각 종목의 기초 코인입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary bitkub_spot_20261218T030000Z.jsonl
wsvault read bitkub_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 18% | 5.2% | 100% | 4.8% | 2.4% | 1.6% | 1.6% | 12배 작음 |
| 호가창 | 38.7 MB | 10% | 1.1% | 100% | 1.1% | 0.74% | 0.59% | 0.59% | 17배 작음 |
| 체결 | 34.7 MB | 17% | 9.6% | 100% | 9.5% | 4.1% | 2.7% | 2.7% | 6.3배 작음 |
| 티커 | 5.91 MB | 9.6% | 4.7% | 100% | 4.8% | 1.6% | 1.3% | 1.3% | 7.3배 작음 |
| 변환하지 않는 메시지 | 20.7 MB | 9.4% | 2.3% | 100% | 2.2% | 1.7% | 1.3% | 1.3% | 7.3배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 18.5 | 0.15 | 143 | 0.06 | 337 |
| Parquet zstd | 5.16 | 0.19 | 142 | 0.07 | 339 |
| WSVault 레벨 1 | 100.0 | 1.0 | 148 | 0.61 | 172 |
| WSVault 레벨 2 | 4.77 | 1.6 | 143 | 0.67 | 218 |
| WSVault 레벨 3 | 2.38 | 5.8 | 345 | 0.70 | 315 |
| WSVault 레벨 4 | 1.56 | 63.4 | 545 | 0.67 | 271 |
| WSVault 레벨 5 | 1.56 | 55.0 | 533 | 0.70 | 271 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->
