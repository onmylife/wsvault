# NDAX

아카이브와 옵션에서 쓰는 거래소 이름: `ndax` · 시장: 현물 · 심볼: `1` → `BTC-CAD`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `SubscribeTrades`, `TradeDataUpdateEvent` | trade | `[0]` / `[1]` / `[2]` / `[3]` / `[6]` / `[8]` → trade_id / symbol / base_qty / price / event_ts_us / side |
| `SubscribeLevel2`, `Level2UpdateEvent` | orderbook (스냅샷, 업데이트) | `[0]` / `[2]` / `[3]` / `[6]` / `[7]` / `[8]` / `[9]` → seq / event_ts_us / action / price / symbol / qty / side |

[Foxbit](foxbit.md)과 같은 시스템(AlphaPoint)을 씁니다. `n`으로 채널을 가리고 `o`의 글자를 JSON으로 읽습니다. 자리는 0부터 셉니다. 체결 `[8]`은 0이 매수, 1이 매도입니다. 호가 `[9]`는 0이 매수 호가, 1이 매도 호가입니다.

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798455609175,"us":1798455609175883,"v":"ndax","c":"spot","m":{"m":3,"i":1018748,"n":"TradeDataUpdateEvent","o":"[[1434227,77,103.28,0.06734,26665385028,26665391532,1798455608937,0,1,0,0]]"}}
```

```json
{"record_type":"trade","exchange":"ndax","market_type":"spot","symbol":"DOGE-CAD","raw_symbol":"DOGECAD","recv_ts_ns":1798455609175883000,"event_ts_us":1798455608937000,"recv_seq":14,"sub_idx":0,"trade_id":"1434227","price":"0.06734","base_qty":"103.28","quote_qty":"6.9548752","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798455602554,"us":1798455602554565,"v":"ndax","c":"spot","m":{"m":3,"i":1017960,"n":"Level2UpdateEvent","o":"[[1742,0,1798455591377,2,1.4252,0,1.4516,80,0,1]]"}}
```

```json
{"record_type":"orderbook","exchange":"ndax","market_type":"spot","symbol":"USDT-CAD","raw_symbol":"USDTCAD","recv_ts_ns":1798455602554565000,"event_ts_us":1798455591377000,"recv_seq":11,"sub_idx":0,"is_snapshot":false,"seq_start":1742,"seq_end":1742,"bids":[],"asks":[["1.4516","0"]]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다. 2026-12-27에 90종목이었습니다.
- 모든 종목을 소켓 하나로 받습니다. 요청 하나에 한 종목을 적고 0.1초에 하나씩 보냅니다. 문서에는 한도가 없습니다.
- 25초마다 `Ping` 요청을 보냅니다. 75초 동안 조용하면 다시 연결합니다.
- 호가(10단계)는 처음 한 번 전체가 오고 그 뒤로 바뀐 값만 옵니다. 양이 적어 전 종목을 줄이지 않고 모두 남깁니다. 원문이 하루 약 2.4 GB입니다(2026-12-27).

## 알려진 한계

- 행에는 종목 이름이 없고 번호만 있습니다. 이름은 2026-12-28의 공개 목록(`GetInstruments`)에서 가져왔습니다. 그 뒤에 상장한 종목은 `symbol`이 번호로 남습니다.
- 구독 응답에는 지난 체결 10건이 함께 옵니다. 다시 연결할 때마다 되풀이될 수 있고 `is_snapshot`이 `true`입니다.
- 호가 삭제(action 2)는 수량이 0일 때만 받아들입니다. 다른 모양은 `rows_unknown`으로 셉니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 33% | 18% | 100% | 18% | 16% | 9.7% | 9.7% | 3.4배 작음 |
| 호가창 | 100.0 MB | 33% | 18% | 100% | 18% | 16% | 9.7% | 9.7% | 3.4배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 32.7 | 0.25 | 126 | 0.09 | 361 |
| Parquet zstd | 17.8 | 0.43 | 127 | 0.16 | 336 |
| WSVault 레벨 1 | 100 | 1.0 | 148 | 0.58 | 140 |
| WSVault 레벨 2 | 17.8 | 2.5 | 141 | 0.63 | 176 |
| WSVault 레벨 3 | 16.3 | 4.6 | 360 | 0.67 | 283 |
| WSVault 레벨 4 | 9.75 | 143.8 | 379 | 1.00 | 339 |
| WSVault 레벨 5 | 9.73 | 214.3 | 385 | 1.1 | 339 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary ndax_spot_20261228T030000Z.jsonl
wsvault read ndax_spot_20261228T030000Z.jsonl --limit 5
```
