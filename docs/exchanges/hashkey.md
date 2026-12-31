# HashKey Global

아카이브와 옵션에서 쓰는 거래소 이름: `hashkey` · 시장: 현물 · 심볼: `BTCUSDT` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `trade` | trade | `v` / `p` / `q` / `m` / `t` → trade_id / price / base_qty / side / event_ts_us |
| `depth` | orderbook (스냅샷) | `b` / `a` / `t` → bids / asks / event_ts_us |

`m`이 true면 매수자가 메이커이고 side는 -1입니다. 실제 호가와 견주어 확인했습니다.

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798359647293,"us":1798359647293292,"v":"hashkey","c":"spot","m":{"symbol":"GRAMUSD","symbolName":"GRAMUSD","topic":"trade","params":{"realtimeInterval":"24h","binary":"false"},"data":[{"v":"4679240134597831985","t":1798359647027,"p":"0.722","q":"13.87","m":true}],"f":false,"sendTime":1798359647271,"channelId":"0e282afffedcc9ed-00000001-0004cebc-0b9511446226dc41-026fb788","site":"hk","shared":false}}
```

```json
{"record_type":"trade","exchange":"hashkey","market_type":"spot","symbol":"GRAM-USD","raw_symbol":"GRAMUSD","recv_ts_ns":1798359647293292000,"event_ts_us":1798359647027000,"recv_seq":6,"sub_idx":0,"trade_id":"4679240134597831985","price":"0.722","base_qty":"13.87","quote_qty":"10.01414","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798359642062,"us":1798359642062123,"v":"hashkey","c":"spot","m":{"symbol":"APTHKD","symbolName":"APTHKD","topic":"depth","params":{"realtimeInterval":"24h","binary":"false"},"data":[{"e":301,"s":"APTHKD","t":1798359630197,"v":"0_18","b":[["2.69","143"],["2.67","214"],"… 21 more"],"a":[["2.7","143"],["2.72","214"],"… 21 more"],"o":0}],"f":true,"sendTime":1798359642040,"channelId":"0e282afffedcc9ed-00000001-0004cebc-0b9511446226dc41-026fb788","site":"hk","shared":false}}
```

```json
{"record_type":"orderbook","exchange":"hashkey","market_type":"spot","symbol":"APT-HKD","raw_symbol":"APTHKD","recv_ts_ns":1798359642062123000,"event_ts_us":1798359630197000,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"bids":[["2.69","143"],["2.67","214"],"… 21 more"],"asks":[["2.7","143"],["2.72","214"],"… 21 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다. 현물만 받습니다. 같은 목록의 무기한 계약(`BTCUSDT-PERPETUAL`)은 받지 않습니다.
- 소켓 하나에 150종목까지, 두 채널씩 싣고 요청 하나에 한 종목을 적습니다. 문서에는 한도가 없으며, 이 숫자는 내장 수집기가 정한 값입니다.
- 20초마다 `{"ping":밀리초}`를 보냅니다. 75초 동안 조용하면 다시 연결합니다.
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 체결은 줄이지 않습니다.
- 전 종목을 줄이지 않고 받으면 원문이 하루 약 3 GB입니다(2026-12-27, 90초 동안 잰 값을 하루로 늘림).

## 알려진 한계

- `f`가 `true`인 첫 메시지의 체결은 구독 전의 지난 체결입니다. 다시 연결할 때마다 되풀이될 수 있고 `is_snapshot`이 `true`입니다.
- 끝 화폐로 `FDUSD`, `USDT`, `USDC`, `HKD`, `USD`를 알아봅니다(`BTCHKD` → `BTC-HKD`).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 26% | 4.8% | 100% | 4.5% | 1.9% | 1.4% | 1.4% | 18배 작음 |
| 호가창 | 99.7 MB | 26% | 4.8% | 100% | 4.5% | 1.9% | 1.4% | 1.4% | 18배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 26.3 | 0.14 | 125 | 0.05 | 261 |
| Parquet zstd | 4.77 | 0.11 | 124 | 0.04 | 238 |
| WSVault 레벨 1 | 100 | 0.58 | 215 | 0.45 | 201 |
| WSVault 레벨 2 | 4.52 | 1.3 | 167 | 0.40 | 218 |
| WSVault 레벨 3 | 1.91 | 6.2 | 686 | 0.79 | 492 |
| WSVault 레벨 4 | 1.43 | 91.2 | 430 | 0.82 | 351 |
| WSVault 레벨 5 | 1.43 | 89.1 | 426 | 0.79 | 351 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary hashkey_spot_20261228T030000Z.jsonl
wsvault read hashkey_spot_20261228T030000Z.jsonl --limit 5
```
