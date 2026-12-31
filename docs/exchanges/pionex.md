# Pionex

아카이브와 옵션에서 쓰는 거래소 이름: `pionex` · 시장: 현물 · 심볼: `BTC_USDT` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `TRADE` | trade | `tradeId` / `price` / `size` / `side` / `timestamp` → trade_id / price / base_qty / side / event_ts_us |
| `DEPTH` | orderbook (스냅샷, 20단계) | `bids` / `asks` / `timestamp` → bids / asks / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798359722292,"us":1798359722292948,"v":"pionex","c":"spot1","m":{"topic":"TRADE","symbol":"1INCH_USDT","data":[{"symbol":"1INCH_USDT","tradeId":"200000000012508323","price":"0.0509","size":"0.1874","side":"SELL","timestamp":1798359722226}],"timestamp":1798359722237}}
```

```json
{"record_type":"trade","exchange":"pionex","market_type":"spot","symbol":"1INCH-USDT","raw_symbol":"1INCH_USDT","recv_ts_ns":1798359722292948000,"event_ts_us":1798359722226000,"recv_seq":2,"sub_idx":0,"trade_id":"200000000012508323","price":"0.0509","base_qty":"0.1874","quote_qty":"0.00953866","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798359729618,"us":1798359729618287,"v":"pionex","c":"spot7","m":{"topic":"DEPTH","symbol":"WIF_USDT","data":{"bids":[["0.1128","30333.08"],["0.1127","27887.07"],"… 18 more"],"asks":[["0.1129","10.88"],["0.1130","10338.24"],"… 18 more"]},"timestamp":1798359729540}}
```

```json
{"record_type":"orderbook","exchange":"pionex","market_type":"spot","symbol":"WIF-USDT","raw_symbol":"WIF_USDT","recv_ts_ns":1798359729618287000,"event_ts_us":1798359729540000,"recv_seq":6,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[["0.1128","30333.08"],["0.1127","27887.07"],"… 18 more"],"asks":[["0.1129","10.88"],["0.1130","10338.24"],"… 18 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다. 소켓 9개에 담기는 450종목까지입니다.
- 소켓 하나에 50종목, 두 채널씩 싣습니다. 문서상 한 주소에서 연결은 10개까지입니다. 연결당 채널 한도도 있지만(`SUBSCRIBED_TOPICS_EXCEED_LIMIT`) 숫자는 공개되어 있지 않습니다.
- 서버의 `{"op":"PING"}`에 `{"op":"PONG","timestamp":밀리초}`로 답합니다. 75초 동안 조용하면 다시 연결합니다.
- 접속하는 곳에 따라 451로 막힐 수 있습니다(2026-12-27, 한 곳에서 확인).
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 체결은 줄이지 않습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 38% | 14% | 100% | 14% | 4.7% | 4.1% | 4.0% | 9.3배 작음 |
| 호가창 | 74.9 MB | 40% | 14% | 100% | 14% | 5.2% | 4.5% | 4.5% | 9.0배 작음 |
| 체결 | 25.1 MB | 22% | 12% | 100% | 12% | 2.9% | 2.2% | 2.2% | 9.8배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 38.4 | 0.28 | 124 | 0.10 | 373 |
| Parquet zstd | 14.0 | 0.33 | 125 | 0.10 | 348 |
| WSVault 레벨 1 | 100 | 1.1 | 290 | 0.49 | 204 |
| WSVault 레벨 2 | 14.0 | 2.4 | 210 | 0.75 | 227 |
| WSVault 레벨 3 | 4.67 | 6.1 | 530 | 0.83 | 420 |
| WSVault 레벨 4 | 4.11 | 12.2 | 422 | 0.77 | 307 |
| WSVault 레벨 5 | 4.01 | 42.8 | 399 | 0.66 | 309 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary pionex_spot_20261228T030000Z.jsonl
wsvault read pionex_spot_20261228T030000Z.jsonl --limit 5
```
