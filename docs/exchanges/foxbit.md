# Foxbit

`foxbit` · `spot` · btcbrl → BTC-BRL · ethbrl → ETH-BRL

| 채널 | 레코드 | 원본 필드 |
|---|---|---|
| `SubscribeTrades / TradeDataUpdateEvent` | `trade` | [0] trade_id, [2] base_qty, [3] price, [6] event_ts_us, [8] side |
| `SubscribeLevel1 / Level1UpdateEvent` | `ticker` | LastTradedPx, LastTradedQty, BestBid, BestOffer, Rolling24HrVolume |
| `SubscribeLevel2 / Level2UpdateEvent` | `orderbook` | [0] seq, [2] event_ts_us, [3] action, [6] price, [8] qty_base, [9] side |

n으로 채널을 구분하고 o 문자열을 JSON으로 읽습니다. 메시지에는 종목 이름이 없고 번호(InstrumentId)만 있습니다. 이름은 거래소의 공개 목록(2026-12-29)에서 가져오며, 목록에 없는 번호는 숫자 그대로 둡니다. 배열 인덱스는 0부터 셉니다. 체결 [8]은 0 매수, 1 매도입니다. 호가 [9]는 0 매수호가, 1 매도호가입니다. 구독 응답은 스냅샷으로 묶고 변경은 원래 순서대로 내보냅니다. 삭제는 action=2와 수량 0을 확인합니다. 세션 고저는 24시간 값으로 쓰지 않습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797477061806,"us":1797477061806460,"v":"foxbit","c":"btc","m":{"m":3,"i":1817262,"n":"TradeDataUpdateEvent","o":"[[49806905,1,\"0.0019587\",\"258206.0\",15641091072,15641091217,1797477061487,2,1,false,0]]"}}
```

```json
{"record_type":"trade","exchange":"foxbit","market_type":"spot","symbol":"BTC-BRL","raw_symbol":"btcbrl","recv_ts_ns":1797477061806460000,"event_ts_us":1797477061487000,"recv_seq":5,"sub_idx":0,"trade_id":"49806905","price":"258206.0","base_qty":"0.0019587","quote_qty":"505.7480922","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797476400007,"us":1797476400007183,"v":"foxbit","c":"btc","m":{"m":3,"i":1817104,"n":"Level2UpdateEvent","o":"[[69543459,0,1797476399917,2,258223,0,258417,1,0,1]]"}}
```

```json
{"record_type":"orderbook","exchange":"foxbit","market_type":"spot","symbol":"BTC-BRL","raw_symbol":"btcbrl","recv_ts_ns":1797476400007183000,"event_ts_us":1797476399917000,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"seq_start":69543459,"seq_end":69543459,"bids":[],"asks":[["258417","0"]]}
```

**현물 · ticker**

```json
{"r":1797476402763,"us":1797476402763357,"v":"foxbit","c":"btc","m":{"m":3,"i":1817130,"n":"Level1UpdateEvent","o":"{\"OMSId\":1,\"InstrumentId\":1,\"MarketId\":\"btcbrl\",\"BestBid\":258206,\"BestOffer\":258222,\"LastTradedPx\":2… (476 characters)"}}
```

```json
{"record_type":"ticker","exchange":"foxbit","market_type":"spot","symbol":"BTC-BRL","raw_symbol":"btcbrl","recv_ts_ns":1797476402763357000,"event_ts_us":1797476403000000,"recv_seq":4,"sub_idx":0,"last_px":"258223","last_qty":"0.00076576","bid_px":"258206","ask_px":"258222","vol_24h_base":"128.08797156","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 내장 수집기는 거래 중인 모든 종목의 체결을 받습니다. 시세와 호가(20단계)는 비트코인(번호 1)만 받습니다.
- 구독할 때 종목을 번호로 적습니다. 번호와 이름은 `GetInstruments` 목록에 함께 있습니다. 원본 파일만으로는 이름을 알 수 없으니 이 목록도 보관하세요.
- 구독 수 한도는 거래소 문서에서 찾지 못했습니다. 2026-12-29에 133종목을 연결 하나로 요청했고 거절은 없었습니다. 요청은 0.25초 간격으로 보냅니다.
- 90초 동안 자료가 없으면 수집기가 연결을 다시 엽니다.
- 체결을 구독하면 종목마다 지난 체결을 50개까지 먼저 받습니다. 다시 연결하면 같은 체결이 또 올 수 있으며, 레코드에는 `is_snapshot`을 표시합니다.
- 호가는 구독할 때 한 번만 전체를 주고 그 뒤에는 바뀐 가격만 줍니다. 전체 호가의 [0]은 순번이 아니라 목록 안의 위치라서 `seq_start`·`seq_end`를 `null`로 둡니다.

[표준 스키마](../spec/canonical.md) · 변환되지 않은 행도 `read --raw`로 확인할 수 있습니다.

```sh
wsvault read --summary foxbit_spot_20261218T030000Z.jsonl
wsvault read foxbit_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 22% | 13% | 100% | 14% | 9.9% | 5.7% | 5.6% | 3.8배 작음 |
| 호가창 | 84.3 MB | 23% | 15% | 100% | 16% | 11% | 6.0% | 5.9% | 3.8배 작음 |
| 체결 | 2.16 MB | 29% | 19% | 100% | 17% | 14% | 8.9% | 8.9% | 3.3배 작음 |
| 티커 | 13.4 MB | 11% | 4.8% | 100% | 4.7% | 3.1% | 1.9% | 1.9% | 5.9배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 21.7 | 0.20 | 155 | 0.08 | 305 |
| Parquet zstd | 13.4 | 0.35 | 156 | 0.12 | 299 |
| WSVault 레벨 1 | 100 | 0.92 | 181 | 0.63 | 141 |
| WSVault 레벨 2 | 14.5 | 1.8 | 153 | 0.75 | 176 |
| WSVault 레벨 3 | 9.91 | 5.7 | 313 | 0.95 | 270 |
| WSVault 레벨 4 | 5.72 | 58.6 | 374 | 1.1 | 270 |
| WSVault 레벨 5 | 5.64 | 139.7 | 456 | 1.00 | 270 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->
