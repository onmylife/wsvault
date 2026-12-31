# WEEX

아카이브와 옵션에서 쓰는 거래소 이름: `weex` · 시장: 무기한 · 심볼: `cmt_btcusdt` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `trades.{symbol}` | trade | `price` / `size` / `buyerMaker` / `time` → price / base_qty / side / event_ts_us |
| `depth.{symbol}.15` | orderbook (스냅샷, 업데이트) | `depthType` / `level` / `startVersion` / `endVersion` → is_snapshot / depth_limit / seq_start / seq_end |
| `ticker.{symbol}` | ticker와 derivative (mark_funding) | `lastPrice` / `high` / `low` / `size` / `value` → last_px / high_24h / low_24h / vol_24h_base / turnover_24h_quote; `markPrice` / `indexPrice` → mark_px / index_px |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798428055187,"us":1798428055187475,"v":"weex","c":"perp10","m":{"event":"payload","channel":"trades.cmt_mmtusdt","data":[{"time":"1798428055176","price":"0.1340","size":"5","value":"0.6700","buyerMaker":true}]}}
```

```json
{"record_type":"trade","exchange":"weex","market_type":"perp","symbol":"MMT-USDT","raw_symbol":"cmt_mmtusdt","recv_ts_ns":1798428055187475000,"event_ts_us":1798428055176000,"recv_seq":1,"sub_idx":0,"trade_id":"1798428055176000_0","price":"0.1340","base_qty":"5","quote_qty":"0.67","side":-1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1798428055342,"us":1798428055342728,"v":"weex","c":"perp12","m":{"event":"payload","channel":"depth.cmt_qtumusdt.15","data":[{"startVersion":"2524936348","endVersion":"2524936354","level":15,"depthType":"CHANGED","symbol":"cmt_qtumusdt","asks":[{"price":"0.5517","size":"1336"}],"bids":[{"price":"0.5515","size":"1610"}]}]}}
```

```json
{"record_type":"orderbook","exchange":"weex","market_type":"perp","symbol":"QTUM-USDT","raw_symbol":"cmt_qtumusdt","recv_ts_ns":1798428055342728000,"event_ts_us":1798428055342728,"recv_seq":7,"sub_idx":0,"is_snapshot":false,"depth_limit":15,"seq_start":2524936348,"seq_end":2524936354,"bids":[["0.5515","1610"]],"asks":[["0.5517","1336"]]}
```

**무기한 · ticker**

```json
{"r":1798428055221,"us":1798428055221961,"v":"weex","c":"perp6","m":{"event":"payload","channel":"ticker.cmt_elsausdt","data":[{"symbol":"cmt_elsausdt","priceChange":"-0.00263","priceChangePercent":"-0.031054","trades":"59466","size":"3240790.0","value":"275763.12330","high":"0.08877","low":"0.08171","lastPrice":"0.08206","markPrice":"0.08206","indexPrice":"0.082"}]}}
```

```json
{"record_type":"ticker","exchange":"weex","market_type":"perp","symbol":"ELSA-USDT","raw_symbol":"cmt_elsausdt","recv_ts_ns":1798428055221961000,"event_ts_us":1798428055221961,"recv_seq":5,"sub_idx":0,"last_px":"0.08206","high_24h":"0.08877","low_24h":"0.08171","vol_24h_base":"3240790.0","turnover_24h_quote":"275763.12330","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1798428055221,"us":1798428055221961,"v":"weex","c":"perp6","m":{"event":"payload","channel":"ticker.cmt_elsausdt","data":[{"symbol":"cmt_elsausdt","priceChange":"-0.00263","priceChangePercent":"-0.031054","trades":"59466","size":"3240790.0","value":"275763.12330","high":"0.08877","low":"0.08171","lastPrice":"0.08206","markPrice":"0.08206","indexPrice":"0.082"}]}}
```

```json
{"record_type":"derivative","exchange":"weex","market_type":"perp","symbol":"ELSA-USDT","raw_symbol":"cmt_elsausdt","recv_ts_ns":1798428055221961000,"event_ts_us":1798428055221961,"recv_seq":5,"sub_idx":1,"sub_event":"mark_funding","mark_px":"0.08206","index_px":"0.082"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다. 코인 무기한 계약만 받고, 주식·통화·금속 계약(`TRADIFI_PERPETUAL`)은 받지 않습니다. 2026-12-27에 코인 계약은 552개, 뺀 계약은 448개였습니다.
- 소켓 하나에 33종목, 세 채널씩 99개를 구독합니다. 문서상 한도는 연결당 100개입니다.
- 한 주소에서 21번째 연결이 403으로 거절됐습니다(2026-12-27). 그래서 소켓은 18개까지만 엽니다. V2 문서에는 100개, V3 문서에는 20개로 적혀 있습니다.
- 연결은 1.2초에 하나씩 엽니다. 문서상 한도는 5분에 300번입니다. 403을 받으면 1분 이상 쉽니다.
- 연결 두 벌을 함께 둘 수 없어, 수집기를 바꿀 때 20~22초가 빕니다.
- 서버의 `{"event":"ping","time":…}`에 `{"event":"pong","time":…}`으로 답합니다. 75초 동안 조용하면 다시 연결합니다.
- 호가는 처음 한 번 전체(`SNAPSHOT`)가 오고 그 뒤로 바뀐 값(`CHANGED`)만 옵니다. 중간 행을 빼면 호가를 되살릴 수 없습니다. 그래서 따로 정하지 않으면 BTC-USDT만 호가를 구독하고, 나머지는 체결과 티커(10초에 하나)만 받습니다.
- 지금 쓰는 V2 소켓은 문서상 끝날 예정입니다. 날짜는 확인 안 됨. V2 종목 목록은 이미 503을 주므로 목록은 V3 주소에서 읽습니다.

## 알려진 한계

- 연결마다 체결이 조금씩 빠질 수 있습니다. 같은 시간을 받은 두 연결을 견주니 한쪽의 18,618건 중 40건이 다른 쪽에 없었고, 반대쪽에만 있는 것도 53건이었습니다.
- 구독 직후의 `snapshot` 체결은 지난 체결입니다. `is_snapshot`이 `true`입니다.
- 체결 번호를 보내지 않아 `trade_id`는 `{event_ts_us}_{메시지 안 순서}`로 만듭니다.
- 호가와 티커에는 거래소 시각이 없어 `event_ts_us`는 수신 시각입니다.
- 수량은 코인 단위입니다. 체결의 `value`는 가격 × 수량과 같습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 27% | 14% | 100% | 13% | 4.0% | 2.9% | 2.9% | 9.2배 작음 |
| 호가창 | 10.0 MB | 22% | 12% | 100% | 11% | 3.4% | 2.5% | 2.5% | 8.8배 작음 |
| 체결 | 66.9 MB | 24% | 12% | 100% | 12% | 3.1% | 2.1% | 2.1% | 11배 작음 |
| 티커 | 23.1 MB | 29% | 13% | 100% | 12% | 3.3% | 2.6% | 2.6% | 11배 작음 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 26.8 | 0.20 | 167 | 0.07 | 376 |
| Parquet zstd | 13.7 | 0.30 | 167 | 0.10 | 329 |
| WSVault 레벨 1 | 100 | 0.86 | 277 | 0.51 | 204 |
| WSVault 레벨 2 | 13.2 | 1.5 | 207 | 0.75 | 227 |
| WSVault 레벨 3 | 4.03 | 5.8 | 445 | 0.91 | 362 |
| WSVault 레벨 4 | 2.91 | 36.2 | 398 | 0.70 | 226 |
| WSVault 레벨 5 | 2.91 | 39.6 | 466 | 0.98 | 226 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary weex_perp_20261228T030000Z.jsonl
wsvault read weex_perp_20261228T030000Z.jsonl --limit 5
```
