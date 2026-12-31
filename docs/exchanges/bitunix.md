# Bitunix

아카이브와 옵션에서 쓰는 거래소 이름: `bitunix` · 시장: 무기한 · 심볼: `BTCUSDT` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `trade` | trade | `p` / `v` / `s` / `t` → price / base_qty / side / event_ts_us |
| `depth_book15` | orderbook (스냅샷, 15단계) | `b` / `a` / `ts` → bids / asks / event_ts_us |
| `ticker` | ticker | `la` / `o` / `h` / `l` / `b` / `q` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| 코인 증거금 계약(`BTCUSD` 등)의 `depth_book15` | 정규화 미변환 (원본 보존) |  |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798427890798,"us":1798427890798403,"v":"bitunix","c":"perp2","m":{"ch":"trade","symbol":"BNBUSD","ts":1798427890792,"data":[{"t":"2026-12-28T03:18:10Z","p":"460.14","v":"16.25","s":"sell"}]}}
```

```json
{"record_type":"trade","exchange":"bitunix","market_type":"perp","symbol":"BNB-USD","raw_symbol":"BNBUSD","recv_ts_ns":1798427890798403000,"event_ts_us":1798427890000000,"recv_seq":9,"sub_idx":0,"trade_id":"1798427890000000_0","price":"460.14","side":-1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1798427890482,"us":1798427890482489,"v":"bitunix","c":"perp8","m":{"ch":"depth_book15","symbol":"TRXUSDC","ts":1798427890476,"data":{"b":[["0.28515","57028"],["0.28513","51995"],"… 13 more"],"a":[["0.28527","63989"],["0.28528","39799"],"… 13 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"bitunix","market_type":"perp","symbol":"TRX-USDC","raw_symbol":"TRXUSDC","recv_ts_ns":1798427890482489000,"event_ts_us":1798427890476000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"depth_limit":15,"bids":[["0.28515","57028"],["0.28513","51995"],"… 13 more"],"asks":[["0.28527","63989"],["0.28528","39799"],"… 13 more"]}
```

**무기한 · ticker**

```json
{"r":1798427890587,"us":1798427890587904,"v":"bitunix","c":"perp6","m":{"ch":"ticker","symbol":"OKBUSDT","ts":1798427890581,"data":{"s":"OKBUSDT","o":"82.81","la":"83.3","h":"84.97","l":"82.79","b":"3981.02","q":"334188.9128","r":"0.5917159763"}}}
```

```json
{"record_type":"ticker","exchange":"bitunix","market_type":"perp","symbol":"OKB-USDT","raw_symbol":"OKBUSDT","recv_ts_ns":1798427890587904000,"event_ts_us":1798427890581000,"recv_seq":6,"sub_idx":0,"last_px":"83.3","open_24h":"82.81","high_24h":"84.97","low_24h":"82.79","vol_24h_base":"3981.02","turnover_24h_quote":"334188.9128","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다.
- 소켓 하나에 90종목, 세 채널씩 270개를 구독합니다. 문서상 한도는 연결당 300개, 초당 메시지 5개(핑 포함)입니다. 요청은 0.5초에 하나씩 보냅니다.
- 20초마다 `{"op":"ping","ping":초}`를 보냅니다. 75초 동안 조용하면 다시 연결합니다.
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 티커는 BTC-USDT까지 모든 종목을 10초에 하나만 남깁니다. 체결은 줄이지 않습니다.
- 전 종목을 줄이지 않고 받으면 원문이 하루 약 175 GB입니다(2026-12-27, 90초 동안 잰 값을 하루로 늘림).

## 알려진 한계

- 코인 증거금 계약(`BTCUSD` 등)은 수량 단위를 확인하지 못했습니다. 체결은 가격만 있고 `base_qty`는 `null`, 티커는 거래량이 `null`, 호가는 레코드가 없습니다.
- 체결 시각은 초 단위입니다. 한 메시지 안의 체결은 최신 것이 먼저입니다.
- 체결 번호를 보내지 않아 `trade_id`는 `{event_ts_us}_{메시지 안 순서}`로 만듭니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 37% | 15% | 100% | 15% | 4.9% | 4.1% | 4.0% | 9.0배 작음 |
| 호가창 | 53.1 MB | 35% | 14% | 100% | 13% | 4.9% | 4.0% | 4.0% | 8.8배 작음 |
| 체결 | 19.5 MB | 22% | 13% | 100% | 13% | 4.2% | 3.2% | 3.2% | 6.9배 작음 |
| 티커 | 9.69 MB | 40% | 20% | 100% | 19% | 6.2% | 5.1% | 5.1% | 7.8배 작음 |
| 변환하지 않는 메시지 | 17.7 MB | 27% | 12% | 100% | 12% | 5.0% | 4.2% | 4.2% | 6.4배 작음 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 37.4 | 0.21 | 126 | 0.07 | 366 |
| Parquet zstd | 15.3 | 0.31 | 126 | 0.10 | 326 |
| WSVault 레벨 1 | 100 | 0.92 | 260 | 0.66 | 204 |
| WSVault 레벨 2 | 14.9 | 2.1 | 175 | 0.66 | 220 |
| WSVault 레벨 3 | 4.88 | 6.5 | 496 | 0.77 | 453 |
| WSVault 레벨 4 | 4.14 | 13.4 | 378 | 0.79 | 301 |
| WSVault 레벨 5 | 3.95 | 63.9 | 378 | 0.70 | 314 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary bitunix_perp_20261228T030000Z.jsonl
wsvault read bitunix_perp_20261228T030000Z.jsonl --limit 5
```
