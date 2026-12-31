# Aster

아카이브와 옵션에서 쓰는 거래소 이름: `aster` · 시장: 무기한 · 심볼: `BTCUSDT` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `@aggTrade` | trade | `a` / `p` / `q` / `m` / `T` → trade_id / price / base_qty / side / event_ts_us |
| `@depth20@500ms` | orderbook (스냅샷, 20단계) | `b` / `a` / `U` / `u` / `pu` → bids / asks / seq_start / seq_end / seq_prev |
| `@markPrice@1s` | derivative (mark_funding) | `p` / `i` / `r` / `T` → mark_px / index_px / funding_rate / next_funding_ts_us |
| `!forceOrder@arr` | derivative (liquidation) | `o.S` / `o.ap` (`o.p`) / `o.z` (`o.q`) → liq_side / liq_px / liq_base_qty |

메시지 모양은 [바이낸스](binance.md) 선물과 같습니다. `m`이 true면 side는 -1입니다. 청산 주문 `SELL`은 롱 청산(`liq_side` 1), `BUY`는 숏 청산(-1)입니다.

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798428017335,"us":1798428017335288,"v":"aster","c":"perp7","m":{"e":"aggTrade","E":1798428017285,"a":38412,"s":"REDUSDT","p":"0.0778500","q":"65","f":44713,"l":44713,"T":1798428017100,"m":true}}
```

```json
{"record_type":"trade","exchange":"aster","market_type":"perp","symbol":"RED-USDT","raw_symbol":"REDUSDT","recv_ts_ns":1798428017335288000,"event_ts_us":1798428017100000,"recv_seq":4,"sub_idx":0,"trade_id":"38412","price":"0.0778500","base_qty":"65","quote_qty":"5.06025","side":-1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1798428017094,"us":1798428017094721,"v":"aster","c":"perp2","m":{"e":"depthUpdate","E":1798428017084,"T":1798428017000,"s":"BCHUSDT","U":731333275141,"u":731333282200,"pu":731333273109,"b":[["183.36","0.030"],["183.31","5.455"],"… 18 more"],"a":[["183.41","5.452"],["183.42","8.033"],"… 18 more"]}}
```

```json
{"record_type":"orderbook","exchange":"aster","market_type":"perp","symbol":"BCH-USDT","raw_symbol":"BCHUSDT","recv_ts_ns":1798428017094721000,"event_ts_us":1798428017000000,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":731333275141,"seq_end":731333282200,"seq_prev":731333273109,"bids":[["183.36","0.030"],["183.31","5.455"],"… 18 more"],"asks":[["183.41","5.452"],["183.42","8.033"],"… 18 more"]}
```

**무기한 · derivative**

```json
{"r":1798428017025,"us":1798428017025998,"v":"aster","c":"perp4","m":{"e":"markPriceUpdate","E":1798428017001,"s":"GENIUSUSDT","p":"0.19541906","P":"0.19640518","i":"0.19544250","r":"0.00005000","T":1798430400000}}
```

```json
{"record_type":"derivative","exchange":"aster","market_type":"perp","symbol":"GENIUS-USDT","raw_symbol":"GENIUSUSDT","recv_ts_ns":1798428017025998000,"event_ts_us":1798428017001000,"recv_seq":0,"sub_idx":0,"sub_event":"mark_funding","mark_px":"0.19541906","index_px":"0.19544250","funding_rate":"0.00005000","next_funding_ts_us":1798430400000000}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다.
- 소켓 하나에 60종목, 세 채널씩 싣고 전체 청산 채널을 더해 181개를 구독합니다. 문서상 한도는 연결당 200개, 초당 요청 10번입니다. 요청은 0.25초에 하나씩 보냅니다.
- 25초마다 핑을 보내고, 75초 동안 조용하면 다시 연결합니다.
- UTC 18시와 21시에 여러 거래소와 같은 초에 연결이 끊긴 날이 이틀 이어졌습니다(2026-12-29 기록). 대개 1~2초 안에 돌아왔습니다.
- 다시 연결하는 순간 체결 몇 건이 빠질 수 있습니다. 한 시간을 견주었을 때 1,330건 중 6건이었습니다.
- 청산은 드뭅니다. 90초 시험에서는 한 건도 오지 않았습니다(2026-12-27).
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 체결은 줄이지 않습니다. 마크 가격도 줄이지 않습니다.
- 전 종목을 줄이지 않고 받으면 원문이 하루 약 82 GB입니다(2026-12-27, 90초 동안 잰 값을 하루로 늘림).

## 알려진 한계

- `depthUpdate`는 20단계 전체 호가로 읽습니다. 수량 0인 단계가 있거나 20단계를 넘는 행은 변경분 채널이므로 `rows_unknown`으로 셉니다.
- 끝 화폐로 `USDT`, `USDC`, `USD1`, `U`를 알아봅니다(`BTCU` → `BTC-U`).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 29% | 10% | 100% | 9.7% | 2.9% | 2.1% | 2.1% | 14배 작음 |
| 호가창 | 24.4 MB | 32% | 12% | 100% | 12% | 3.8% | 3.0% | 3.0% | 11배 작음 |
| 펀딩·미결제약정 | 74.2 MB | 25% | 8.4% | 100% | 8.2% | 2.1% | 1.6% | 1.6% | 15배 작음 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 28.9 | 0.20 | 139 | 0.07 | 285 |
| Parquet zstd | 10.0 | 0.23 | 138 | 0.10 | 280 |
| WSVault 레벨 1 | 100 | 0.92 | 151 | 0.58 | 138 |
| WSVault 레벨 2 | 9.67 | 1.6 | 125 | 0.58 | 172 |
| WSVault 레벨 3 | 2.87 | 5.6 | 317 | 0.61 | 281 |
| WSVault 레벨 4 | 2.05 | 24.2 | 375 | 0.57 | 283 |
| WSVault 레벨 5 | 2.05 | 24.3 | 375 | 0.54 | 283 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary aster_perp_20261228T030000Z.jsonl
wsvault read aster_perp_20261228T030000Z.jsonl --limit 5
```
