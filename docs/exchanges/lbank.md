# LBank

아카이브와 옵션에서 쓰는 거래소 이름: `lbank` · 시장: 현물 · 심볼: `btc_usdt` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| V3 `trade` | trade | `i` / `p` / `z` / `t` → trade_id / price / base_qty / event_ts_us |
| V3 `depth` | orderbook (스냅샷) | `b` / `a` / `l` / `t` → bids / asks / depth_limit / event_ts_us |
| V3 `tick` | ticker | `p` / `o` / `h` / `l` / `v` / `tv` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| `trade` | trade | `price` / `volume` / `direction` / `TS` → price / base_qty / side / event_ts_us |
| `rest_trades` | trade | `price` / `amount` / `type` / `date_ms` → price / base_qty / side / event_ts_us |
| `depth` | orderbook (스냅샷) | `bids` / `asks` / `count` / `TS` → bids / asks / depth_limit / event_ts_us |
| `tick` | ticker | `latest` / `high` / `low` / `vol` / `turnover` → last_px / high_24h / low_24h / vol_24h_base / turnover_24h_quote |

V3 표시가 없는 행은 2027년 1월에 끝나는 V2 소켓의 것입니다. `rest_trades`는 거래소 채널이 아니라, 수집기가 V2 REST 체결 목록에서 새 체결만 모아 쓴 행입니다.

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

이 거래소는 접속 버전이 여러 개입니다. 같은 종류의 레코드를 버전마다 나란히 보입니다.

**현물 · trade · V2 (2027년 1월 종료 예정)**

```json
{"r":1798443162906,"us":1798443162906241,"v":"lbank","c":"spot15","m":{"trade":{"volume":0.0024,"amount":3.69,"price":1537.5,"direction":"sell","TS":"2026-12-28T15:32:42.350"},"SERVER":"V2","type":"trade","pair":"eth_usdt","TS":"2026-12-28T15:32:42.419"}}
```

```json
{"record_type":"trade","exchange":"lbank","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"eth_usdt","recv_ts_ns":1798443162906241000,"event_ts_us":1798443162350000,"recv_seq":32,"sub_idx":0,"trade_id":"1798443162350000_0","price":"1537.5","base_qty":"0.0024","quote_qty":"3.69","side":0,"is_snapshot":false}
```

**현물 · orderbook · V2 (2027년 1월 종료 예정)**

```json
{"r":1798428053353,"us":1798428053353925,"v":"lbank","c":"spot15","m":{"depth":{"asks":[["0.4497","214.88"]]},"s":"t-06","SERVER":"V2","count":10,"type":"depth","pair":"exbt_usdt","TS":"2026-12-28T11:20:53.280","ds":"1798103964151"}}
```

```json
{"record_type":"orderbook","exchange":"lbank","market_type":"spot","symbol":"EXBT-USDT","raw_symbol":"exbt_usdt","recv_ts_ns":1798428053353925000,"event_ts_us":1798428053280000,"recv_seq":19,"sub_idx":0,"is_snapshot":true,"depth_limit":10,"bids":[],"asks":[["0.4497","214.88"]]}
```

**현물 · ticker · V2 (2027년 1월 종료 예정)**

```json
{"r":1798428035952,"us":1798428035952283,"v":"lbank","c":"spot17","m":{"SERVER":"V2","tick":{"to_cny":6.6808,"high":9.648E-7,"vol":5198045.53,"low":9.619E-7,"change":-0.3,"usd":0.0,"to_usd":1.0,"dir":"sell","turnover":4.9999,"latest":9.619E-7,"cny":0.0},"type":"tick","pair":"ghd_usdt","TS":"2026-12-28T11:20:35.922"}}
```

```json
{"record_type":"ticker","exchange":"lbank","market_type":"spot","symbol":"GHD-USDT","raw_symbol":"ghd_usdt","recv_ts_ns":1798428035952283000,"event_ts_us":1798428035922000,"recv_seq":7,"sub_idx":0,"last_px":"0.0000009619","high_24h":"0.0000009648","low_24h":"0.0000009619","vol_24h_base":"5198045.53","turnover_24h_quote":"4.9999","window_type":"rolling_24h"}
```

**현물 · trade · V3**

```json
{"r":1798570124892,"us":1798570124892137,"v":"lbank","c":"spot","m":{"ts":1798570124917,"tps":{"ch":"spot","t":"trade","p":{"pairs":["eth_usdt"]}},"data":{"s":"eth_usdt","t":1798570124899,"x":[{"i":"f682255e-49d0-466e-a7d8-cf7e3f3dbe9d.0","d":"b","p":"1530.7","z":"0.0078","v":"11.93946","t":"1798570124896"}]}}}
```

```json
{"record_type":"trade","exchange":"lbank","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"eth_usdt","recv_ts_ns":1798570124892137000,"event_ts_us":1798570124896000,"recv_seq":23,"sub_idx":0,"trade_id":"f682255e-49d0-466e-a7d8-cf7e3f3dbe9d.0","price":"1530.7","base_qty":"0.0078","quote_qty":"11.93946","side":0,"is_snapshot":false}
```

**현물 · orderbook · V3**

```json
{"r":1798570118024,"us":1798570118024137,"v":"lbank","c":"spot","m":{"ts":1798570118106,"tps":{"ch":"spot","t":"depth","p":{"l":25,"pairs":["eth_usdt"]}},"data":{"s":"eth_usdt","l":25,"b":[["1530.79","121.9737"],["1530.78","3.3795"],"… 23 more"],"a":[["1530.8","56.5381"],["1530.81","0.0064"],"… 23 more"],"t":1798570118106,"q":8982726238}}}
```

```json
{"record_type":"orderbook","exchange":"lbank","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"eth_usdt","recv_ts_ns":1798570118024137000,"event_ts_us":1798570118106000,"recv_seq":6,"sub_idx":0,"is_snapshot":true,"depth_limit":25,"bids":[["1530.79","121.9737"],["1530.78","3.3795"],"… 23 more"],"asks":[["1530.8","56.5381"],["1530.81","0.0064"],"… 23 more"]}
```

**현물 · ticker · V3**

```json
{"r":1798570118194,"us":1798570118194137,"v":"lbank","c":"spot","m":{"ts":1798570118289,"tps":{"ch":"spot","t":"tick","p":{"pairs":["eth_usdt"]}},"data":{"s":"eth_usdt","p":"1530.98","t":1798570117558,"c":"-0.008","o":"1543.28","h":"1587.15","l":"1528.12","v":"28151.2697","tv":"43806924.94"}}}
```

```json
{"record_type":"ticker","exchange":"lbank","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"eth_usdt","recv_ts_ns":1798570118194137000,"event_ts_us":1798570117558000,"recv_seq":10,"sub_idx":0,"last_px":"1530.98","open_24h":"1543.28","high_24h":"1587.15","low_24h":"1528.12","vol_24h_base":"28151.2697","turnover_24h_quote":"43806924.94","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다.
- 주소는 `wss://openapi.lbank.com/wss/openapi/public`(V3), 채널은 `spot`입니다. 종목은 `btc_usdt`로 씁니다. 문서에 나온 `BTCUSDT`로 물으면 `symbol not found`로 거절합니다.
- 소켓 하나에 90종목을 싣고, 종목마다 `trade`, `depth`(25단계), `tick`을 구독합니다. 요청 하나에는 30종목까지 넣습니다. 50초 시험에서 이런 소켓이 0.4초 넘게 조용한 적은 없었습니다(2026-12-30).
- 50초 동안 V3 소켓은 REST 목록에 있는 BTC와 ETH 체결 114건을 모두 보냈습니다(2026-12-30). V2 소켓은 절반쯤만 보내 REST로 채워야 했지만, V3에서는 수집기가 REST를 묻지 않습니다. REST에 더 있는 정보도 없습니다. 견준 체결 116건에서 `tid`와 `type`이 소켓의 `i`, `d`와 모두 같았습니다(2026-12-30).
- 구독하면 종목마다 마지막 체결 50건이 먼저 옵니다.
- 20초마다 `{"op":"ping","ts":…}`을 보냅니다. 서버가 보내는 `{"op":"ping"}`에는 `{"op":"pong"}`으로 답합니다.
- 소켓이 75초 동안 조용하면 다시 연결합니다. 연결은 1초에 하나씩 엽니다.
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 티커는 BTC-USDT까지 모든 종목을 10초에 하나만 남깁니다. 체결은 줄이지 않습니다.

## 알려진 한계

- V3 체결의 `side`는 늘 0(모름)입니다. 체결 266건에서 `d`(`b` / `s`)는 호가와 관계가 없었고(2026-12-30), 문서에도 누구의 방향인지 적혀 있지 않습니다.
- V3 호가의 `q`는 겹치거나 건너뛸 수 있어 순번으로 내지 않습니다.
- 아래는 V2 행에 대한 설명입니다.
- `side`는 `buy_market`, `sell_ioc`, `buy_fok`처럼 뒤에 말이 붙은 주문만 채웁니다. 그냥 `buy`나 `sell`은 가격과 관계가 없어 0(모름)입니다.
- 시각 글자(`TS`)는 시간대 표시가 없는 중국 시각(UTC+8)입니다. `read`는 UTC로 바꿉니다. REST의 `date_ms`는 그대로 씁니다.
- 같은 체결이 소켓과 REST에 모두 있으면 한 번만 냅니다. 파일마다 따로 세므로 파일이 이어지는 자리에서는 같은 체결이 다시 나올 수 있습니다.
- `trade_id`는 `{event_ts_us}_{같은 시각 안 순서}`로 만듭니다. REST의 `tid`는 뜻 없는 긴 값이라 수집기가 저장하지 않습니다.
- 작은 가격은 `9.579E-4`처럼 옵니다. `read`는 `0.0009579`로 냅니다.
- 호가 한쪽이 비면 그쪽 칸이 아예 오지 않습니다.

## 과거 자료

- REST 체결 목록은 마지막 600건만 줍니다. BTC라면 12분쯤입니다. 가격이 크게 움직이면 더 빨리 지나가므로 나중에 채울 수 없습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 (V3 연결) 모든 채널** | 65.6 MB | 39% | 24% | 100% | 24% | 11% | 8.8% | 8.8% | 4.4배 작음 |
| 현물 (V3 연결) 호가창 | 8.28 MB | 47% | 31% | 100% | 26% | 9.8% | 8.5% | 8.5% | 5.5배 작음 |
| 현물 (V3 연결) 체결 | 47.0 MB | 38% | 23% | 100% | 23% | 12% | 10% | 10% | 3.7배 작음 |
| 현물 (V3 연결) 티커 | 10.1 MB | 32% | 16% | 100% | 14% | 4.1% | 3.4% | 3.4% | 9.5배 작음 |
| **현물 모든 채널** | 100.0 MB | 28% | 16% | 100% | 16% | 4.8% | 3.8% | 3.7% | 7.5배 작음 |
| 현물 호가창 | 17.2 MB | 34% | 19% | 100% | 18% | 7.1% | 6.0% | 6.0% | 5.8배 작음 |
| 현물 체결 | 65.3 MB | 24% | 15% | 100% | 15% | 4.4% | 3.2% | 3.2% | 7.6배 작음 |
| 현물 티커 | 14.4 MB | 30% | 14% | 100% | 13% | 4.0% | 3.4% | 3.4% | 8.8배 작음 |
| 현물 변환하지 않는 메시지 | 3.06 MB | 25% | 15% | 100% | 15% | 5.3% | 4.3% | 4.3% | 5.7배 작음 |

현물 (V3 연결) 모든 채널 65.6 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 25.4 | 0.14 | 142 | 0.05 | 326 |
| Parquet zstd | 15.8 | 0.30 | 124 | 0.07 | 266 |
| WSVault 레벨 1 | 65.6 | 0.64 | 190 | 0.36 | 137 |
| WSVault 레벨 2 | 15.6 | 1.2 | 155 | 0.36 | 189 |
| WSVault 레벨 3 | 7.08 | 5.7 | 361 | 0.53 | 263 |
| WSVault 레벨 4 | 5.79 | 49.5 | 560 | 0.56 | 261 |
| WSVault 레벨 5 | 5.79 | 47.1 | 541 | 0.67 | 261 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 28.1 | 0.18 | 144 | 0.06 | 369 |
| Parquet zstd | 16.4 | 0.29 | 125 | 0.10 | 335 |
| WSVault 레벨 1 | 100 | 0.83 | 225 | 0.42 | 203 |
| WSVault 레벨 2 | 16.4 | 1.5 | 176 | 0.54 | 218 |
| WSVault 레벨 3 | 4.78 | 8.0 | 506 | 0.79 | 395 |
| WSVault 레벨 4 | 3.76 | 6.5 | 320 | 0.70 | 253 |
| WSVault 레벨 5 | 3.72 | 26.2 | 317 | 0.58 | 241 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary lbank_spot_20261228T030000Z.jsonl
wsvault read lbank_spot_20261228T030000Z.jsonl --limit 5
```
