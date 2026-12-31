# Toobit

아카이브와 옵션에서 쓰는 거래소 이름: `toobit` · 시장: 현물 · 심볼: `BTCUSDT` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `trade` | trade | `v` / `p` / `q` / `t` → trade_id / price / base_qty / event_ts_us |
| `depth` | orderbook (스냅샷) | `b` / `a` / `t` → bids / asks / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798359634491,"us":1798359634491416,"v":"toobit","c":"spot3","m":{"symbol":"O1USDT","symbolName":"O1USDT","topic":"trade","params":{"realtimeInterval":"24h","binary":"false"},"data":[{"v":"5011380485570587344","t":1798359634373,"p":"0.18362","q":"50","m":false}],"f":false,"sendTime":1798359634468}}
```

```json
{"record_type":"trade","exchange":"toobit","market_type":"spot","symbol":"O1-USDT","raw_symbol":"O1USDT","recv_ts_ns":1798359634491416000,"event_ts_us":1798359634373000,"recv_seq":4,"sub_idx":0,"trade_id":"5011380485570587344","price":"0.18362","base_qty":"50","quote_qty":"9.181","side":0,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798359637437,"us":1798359637437272,"v":"toobit","c":"spot4","m":{"symbol":"W3FUSDT","symbolName":"W3FUSDT","topic":"depth","params":{"realtimeInterval":"24h","binary":"false"},"data":[{"e":301,"s":"W3FUSDT","t":1798359514535,"v":"1798359514654_0.000000000000000001","b":[["0.48967","14.225"],["0.48512","11.364"],"… 14 more"],"a":[["0.49375","14.023"],["0.50035","15.617"],"… 13 more"],"o":0}],"f":true,"sendTime":1798359637428}}
```

```json
{"record_type":"orderbook","exchange":"toobit","market_type":"spot","symbol":"W3F-USDT","raw_symbol":"W3FUSDT","recv_ts_ns":1798359637437272000,"event_ts_us":1798359514535000,"recv_seq":7,"sub_idx":0,"is_snapshot":true,"bids":[["0.48967","14.225"],["0.48512","11.364"],"… 14 more"],"asks":[["0.49375","14.023"],["0.50035","15.617"],"… 13 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다. 현물만 받습니다. 같은 목록의 무기한 계약(`BTC-SWAP-USDT`)은 받지 않습니다.
- 소켓 하나에 150종목, 두 채널씩 싣고 요청 하나에 한 종목을 적어 0.1초에 하나씩 보냅니다. 문서에는 한도가 없으며, 이 숫자는 내장 수집기가 정한 값입니다.
- 20초마다 `{"ping":밀리초}`를 보냅니다. 75초 동안 조용하면 다시 연결합니다.
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 체결은 줄이지 않습니다.
- 전 종목을 줄이지 않고 받으면 원문이 하루 약 51 GB입니다(2026-12-27, 90초 동안 잰 값을 하루로 늘림).

## 알려진 한계

- `side`는 항상 0(모름)입니다. 문서가 `m`을 한 곳에서는 "true = 매수", 다른 곳에서는 "매수자가 메이커"라고 적어 서로 어긋납니다. 체결 58만 건에서도 `m`과 가격 사이에 관계가 없었습니다(2026-12-28 확인).
- `f`가 `true`인 첫 메시지의 체결은 구독 전의 지난 체결입니다. 다시 연결할 때마다 되풀이될 수 있고 `is_snapshot`이 `true`입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 48% | 10.0% | 100% | 9.4% | 2.5% | 2.1% | 2.0% | 23배 작음 |
| 호가창 | 94.4 MB | 49% | 9.2% | 100% | 8.9% | 2.4% | 1.9% | 1.9% | 25배 작음 |
| 체결 | 5.59 MB | 23% | 13% | 100% | 13% | 4.8% | 3.8% | 3.8% | 6.0배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 48.2 | 0.23 | 131 | 0.08 | 317 |
| Parquet zstd | 9.99 | 0.16 | 130 | 0.07 | 341 |
| WSVault 레벨 1 | 100 | 1.8 | 270 | 0.49 | 204 |
| WSVault 레벨 2 | 9.39 | 2.5 | 165 | 0.46 | 224 |
| WSVault 레벨 3 | 2.52 | 6.4 | 669 | 0.72 | 510 |
| WSVault 레벨 4 | 2.14 | 13.9 | 471 | 0.79 | 358 |
| WSVault 레벨 5 | 2.02 | 63.0 | 476 | 0.92 | 345 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary toobit_spot_20261228T030000Z.jsonl
wsvault read toobit_spot_20261228T030000Z.jsonl --limit 5
```
