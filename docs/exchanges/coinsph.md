# Coins.ph

아카이브와 옵션에서 쓰는 거래소 이름: `coinsph` · 시장: 현물 · 심볼: `BTCPHP` → `BTC-PHP`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `@trade` | trade | `t` / `p` / `q` / `m` / `T` → trade_id / price / base_qty / side / event_ts_us |
| `@depth20@100ms` | orderbook (스냅샷, 20단계) | `bids` / `asks` / `lastUpdateId` / `E` → bids / asks / seq_start, seq_end / event_ts_us |

메시지 모양은 [바이낸스](binance.md) 현물과 비슷합니다. `m`이 true면 side는 -1입니다.

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798359631089,"us":1798359631089085,"v":"coinsph","c":"spot","m":{"e":"trade","E":1798359627143,"s":"ADAPHP","t":2379207426681038337,"p":"8.14","q":"11.7","b":2379207426681038336,"a":2379207426664261120,"T":1798359627028,"m":false,"M":false}}
```

```json
{"record_type":"trade","exchange":"coinsph","market_type":"spot","symbol":"ADA-PHP","raw_symbol":"ADAPHP","recv_ts_ns":1798359631089085000,"event_ts_us":1798359627028000,"recv_seq":5,"sub_idx":0,"trade_id":"2379207426681038337","price":"8.14","base_qty":"11.7","quote_qty":"95.238","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798359631089,"us":1798359631089081,"v":"coinsph","c":"spot","m":{"s":"AAVEUSDT","e":"depth","E":1798359629183,"lastUpdateId":232068756717,"bids":[["95.34","1.3242"],["95.31","1.4992"],"… 18 more"],"asks":[["95.52","1.2673"],["95.55","1.3610"],"… 18 more"]}}
```

```json
{"record_type":"orderbook","exchange":"coinsph","market_type":"spot","symbol":"AAVE-USDT","raw_symbol":"AAVEUSDT","recv_ts_ns":1798359631089081000,"event_ts_us":1798359629183000,"recv_seq":4,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":232068756717,"seq_end":232068756717,"bids":[["95.34","1.3242"],["95.31","1.4992"],"… 18 more"],"asks":[["95.52","1.2673"],["95.55","1.3610"],"… 18 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다.
- 소켓 하나에 400종목까지, 두 채널씩 싣습니다. 문서상 한도는 연결당 1,024개입니다.
- 종목 목록의 거래 상태는 문서에는 대문자로 적혀 있지만 실제로는 소문자(`trading`)로 옵니다.
- 25초마다 핑을 보내고, 75초 동안 조용하면 다시 연결합니다.
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT와 BTC-PHP 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 체결은 줄이지 않습니다.
- 전 종목을 줄이지 않고 받으면 원문이 하루 약 3 GB입니다(2026-12-27, 90초 동안 잰 값을 하루로 늘림).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 35% | 13% | 100% | 12% | 5.5% | 4.6% | 4.6% | 7.5배 작음 |
| 호가창 | 94.4 MB | 34% | 12% | 100% | 12% | 5.4% | 4.4% | 4.4% | 7.8배 작음 |
| 체결 | 5.62 MB | 31% | 19% | 100% | 18% | 6.1% | 4.9% | 4.9% | 6.3배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 34.7 | 0.24 | 119 | 0.08 | 343 |
| Parquet zstd | 12.9 | 0.35 | 119 | 0.11 | 324 |
| WSVault 레벨 1 | 100 | 1.2 | 248 | 0.58 | 205 |
| WSVault 레벨 2 | 12.5 | 2.4 | 153 | 0.72 | 227 |
| WSVault 레벨 3 | 5.49 | 5.1 | 354 | 0.92 | 329 |
| WSVault 레벨 4 | 4.63 | 15.9 | 487 | 0.67 | 334 |
| WSVault 레벨 5 | 4.57 | 53.3 | 491 | 0.91 | 334 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary coinsph_spot_20261228T030000Z.jsonl
wsvault read coinsph_spot_20261228T030000Z.jsonl --limit 5
```
