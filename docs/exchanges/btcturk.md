# BtcTurk

`btcturk` · `spot` · BTCTRY → BTC-TRY · BTCUSDT → BTC-USDT

| 채널 | 레코드 | 원본 필드 |
|---|---|---|
| `421 / 422` | `trade` | I → trade_id, P → price, A → base_qty, D → event_ts_us, S → side |
| `402` | `ticker` | LA, B/BA, A/AA, O/H/L, V |
| `431` | `orderbook` | BO/AO → bids/asks, P/A → price/qty_base |

숫자 코드와 객체의 type을 대조합니다. 421은 체결 이력, 422는 실시간 체결입니다. S=0은 매수, 1은 매도입니다. 431은 가격별 BTC 잔량 스냅샷입니다. 티커의 D는 가격 변화량이므로 시각으로 읽지 않습니다. 티커·호가는 수신 시각을 씁니다. 100과 991은 제어 메시지입니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797476496662,"us":1797476496662035,"v":"btcturk","c":"btc","m":[422,{"D":"1797476496480","I":"100163842129585570","A":"0.0750567300","P":"2292998.0000000000","PS":"BTCTRY","S":0,"channel":"trade","event":"BTCTRY","type":422}]}
```

```json
{"record_type":"trade","exchange":"btcturk","market_type":"spot","symbol":"BTC-TRY","raw_symbol":"BTCTRY","recv_ts_ns":1797476496662035000,"event_ts_us":1797476496480000,"recv_seq":4,"sub_idx":0,"trade_id":"100163842129585570","price":"2292998.0000000000","base_qty":"0.0750567300","quote_qty":"172104.93177654","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797476400525,"us":1797476400525623,"v":"btcturk","c":"btc","m":[431,{"CS":3737429,"PS":"BTCUSDT","AO":[{"A":"0.00279202","P":"44776"},{"A":"0.02995696","P":"44777"}],"BO":[{"A":"2.42463697","P":"44758"},{"A":"0.11592983","P":"44757"}],"channel":"orderbook","event":"BTCUSDT","type":431}]}
```

```json
{"record_type":"orderbook","exchange":"btcturk","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797476400525623000,"event_ts_us":1797476400525623,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"bids":[["44758","2.42463697"],["44757","0.11592983"]],"asks":[["44776","0.00279202"],["44777","0.02995696"]]}
```

**현물 · ticker**

```json
{"r":1797476400144,"us":1797476400144031,"v":"btcturk","c":"btc","m":[402,{"B":"44757","A":"44776","BA":"0.11592983","AA":"0.00279202","PS":"BTCUSDT","H":"45332","L":"42542","LA":"44825","O":"44839","V":"30.40822514","AV":"43483.441258780000","D":"-63","DP":"-0.03","DS":"USDT","NS":"BTC","PId":19,"channel":"ticker","event":"BTCUSDT","type":402}]}
```

```json
{"record_type":"ticker","exchange":"btcturk","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797476400144031000,"event_ts_us":1797476400144031,"recv_seq":1,"sub_idx":0,"last_px":"44825","bid_px":"44757","bid_qty":"0.11592983","ask_px":"44776","ask_qty":"0.00279202","open_24h":"44839","high_24h":"45332","low_24h":"42542","vol_24h_base":"30.40822514","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 내장 수집기는 거래 중인 모든 종목의 체결을 받습니다. 호가와 시세는 `BTCTRY`와 `BTCUSDT`만 받습니다.
- 구독 수 한도는 확인하지 못했습니다. 수집기는 체결을 연결 하나에 200종목까지 넣습니다. 2026-12-29에 393종목을 이렇게 받았습니다. 요청은 체결·호가 0.05초, 시세 0.15초 간격입니다.
- 60초 동안 자료가 없으면 수집기가 연결을 다시 엽니다. 거래가 드문 종목의 연결은 거래소가 핑에 답하는 동안 30분까지 기다립니다.
- `431`은 매번 호가 전체입니다. 호가 순번 `CS`는 레코드에 옮기지 않으므로, 필요하면 `read --raw`로 읽으세요.
- `421`은 지난 체결 목록입니다. 다시 구독하면 이미 받은 체결이 또 올 수 있으며, 레코드에는 `is_snapshot`을 표시합니다.

[표준 스키마](../spec/canonical.md) · 변환되지 않은 행도 `read --raw`로 확인할 수 있습니다.

```sh
wsvault read --summary btcturk_spot_20261218T030000Z.jsonl
wsvault read btcturk_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 15% | 2.5% | 100% | 2.4% | 1.1% | 0.94% | 0.91% | 16배 작음 |
| 호가창 | 91.9 MB | 13% | 1.7% | 100% | 1.7% | 0.75% | 0.63% | 0.63% | 21배 작음 |
| 체결 | 2.44 MB | 24% | 13% | 100% | 12% | 5.8% | 4.9% | 4.9% | 4.9배 작음 |
| 티커 | 5.64 MB | 13% | 6.4% | 100% | 6.4% | 1.9% | 1.5% | 1.5% | 8.1배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 14.6 | 0.09 | 121 | 0.04 | 341 |
| Parquet zstd | 2.51 | 0.08 | 126 | 0.04 | 290 |
| WSVault 레벨 1 | 100.0 | 0.70 | 280 | 0.49 | 205 |
| WSVault 레벨 2 | 2.42 | 1.3 | 190 | 0.70 | 220 |
| WSVault 레벨 3 | 1.14 | 3.5 | 348 | 0.66 | 339 |
| WSVault 레벨 4 | 0.94 | 9.8 | 404 | 0.66 | 328 |
| WSVault 레벨 5 | 0.91 | 34.3 | 424 | 0.72 | 331 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->
