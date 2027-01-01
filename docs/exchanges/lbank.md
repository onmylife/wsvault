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

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 V3 REST에서 6시간마다 다시 읽습니다. 2027-01-01에는 1,537종목이었습니다.
- 주소는 `wss://openapi.lbank.com/wss/openapi/public`(V3), 채널은 `spot`입니다. 종목은 `btc_usdt`로 씁니다. 문서에 나온 `BTCUSDT`로 물으면 `symbol not found`로 거절합니다.
- 소켓 하나에 90종목을 싣고, 종목마다 `trade`, `depth`(25단계), `tick`을 구독합니다. 요청 하나에는 30종목까지 넣습니다. 50초 시험에서 이런 소켓이 0.4초 넘게 조용한 적은 없었습니다(2026-12-30).
- **V3 소켓은 체결을 거의 다 보내지만 전부는 아닙니다.** 2시간 18분 동안 소켓 둘로 받아 거래소의 V2 목록과 체결 하나하나를 맞춰 보았습니다(2027-01-01). 받은 체결의 번호, 시각, 가격, 수량, 방향은 모두 목록과 같았고, 겹치거나 목록에 없는 체결은 없었습니다. 연결은 한 번도 끊기지 않았습니다.

    | 소켓 | 종목 | 목록의 체결 | 소켓이 보낸 것 | 빠진 것 |
    |---|---:|---:|---:|---|
    | 체결만 | 10 | 44,076 | 44,071 | 5건. 네 종목에서 한두 건씩 |
    | 체결, 호가, 시세 | 90 | 469,777 | 467,886 | SOL 610건, 구독이 거절된 네 종목의 1,281건 |

    - **한 종목만 조용해질 수 있습니다.** SOL은 22분 동안 체결이 하나도 오지 않았습니다. 같은 소켓의 다른 85종목은 그동안 빠짐없이 왔으므로, 연결이 살아 있는지만 보아서는 알 수 없습니다.
    - **구독이 거절되는 종목이 있습니다.** `unifi_usdt`, `ocn2_usdt`, `aimeme_usdt`, `poodl_usdt`는 코드 1703407(허용된 주소가 아님)로 거절됐습니다. 이 종목들도 REST 목록으로는 볼 수 있습니다.
    - **소켓마다 빠지는 체결이 다릅니다.** 첫 소켓에서 빠진 5건은 모두 둘째 소켓으로 왔습니다. 같은 종목을 소켓 둘로 받으면 서로 채웁니다.
    - **REST 목록:** V2 목록은 시각으로 지난 체결을 주지만 2027년 1월에 종료될 예정입니다. V3 목록은 최근 100건뿐이고, 가장 바쁠 때는 100건이 17초 만에 지나갔습니다. 목록의 번호 `execId`에는 소켓의 `i`에 붙는 `.0`이 없습니다.
- **수집기가 소켓을 늘 확인합니다.** V3 소켓이 주 경로이고, 그 옆에서 V3 REST 목록을 1초에 8번까지 물어 소켓이 빠뜨린 체결을 찾아 채웁니다.
    - **채운 행.** 소켓의 행과 모양도 채널(`c`)도 같고, 채웠다는 표시는 하지 않습니다. 목록이 주지 않는 칸(바깥의 `ts`, `data.t`, 거래대금 `v`)은 없으며 지어내지 않습니다. 체결마다 한 번만 적습니다.
    - **조용해진 종목.** 목록에는 체결이 있는데 소켓에는 없으면 빠진 것을 채우고 그 종목만 다시 구독합니다.
    - **얼마나 늦게 알아채나.** 소켓이 조용해진 것은 그 종목의 평소 속도로 체결 60건이 쌓일 시간이 지나야 압니다. 길어도 15분에 차례를 기다리는 몇 초가 더해집니다. 채운 체결은 그만큼 늦게 적힙니다.
    - **목록으로만 오는 종목.** 구독이 거절되거나 다시 구독해도 조용한 종목은 목록으로만 받습니다. 40건이 쌓일 시간마다, 길어도 90초마다 묻습니다.
    - **채울 수 없는 것.** V3 목록은 최근 100건뿐이고 그 앞을 볼 방법이 없습니다. 목록으로만 받는 종목에서 90초 안에 100건이 넘게 몰리면 그 앞의 체결은 잃습니다. 수집기는 이런 일을 로그에 적고 수(`holes`)를 셉니다. 저장된 행에는 표시가 없습니다.
    - **목록끼리 다른 종목.** `nvex_usdt`는 V2 목록에만 있는 체결이 대부분입니다(67분 동안 354건 중 350건). 이 행은 번호에 `-`가 없고, 같은 가격과 수량의 매수와 매도가 거의 같은 순간에 짝으로 나옵니다. V3 소켓과 V3 목록은 주지 않습니다. V2 목록으로 견준 1,326종목 중 이런 종목은 이 하나뿐이었습니다.
- 구독하면 종목마다 마지막 체결 50건이 먼저 옵니다.
- 20초마다 `{"op":"ping","ts":…}`을 보냅니다. 서버가 보내는 `{"op":"ping"}`에는 `{"op":"pong"}`으로 답합니다.
- 소켓이 75초 동안 조용하면 다시 연결합니다. 연결은 1초에 하나씩 엽니다.
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 티커는 BTC-USDT까지 모든 종목을 10초에 하나만 남깁니다. 체결은 줄이지 않습니다.

## 알려진 한계

- V3 체결의 `side`는 늘 0(모름)입니다. 문서는 `d`를 체결을 일으킨 쪽(`b` 매수, `s` 매도)이라고 적었지만 받은 값과 맞지 않습니다. 12종목의 체결 4,077건을 직전 호가와 견주니, 매도 호가 이상에서 체결된 것이 `b` 555건과 `s` 509건으로 거의 반반이었습니다(2027-01-01). 시장가로 친 쪽이라면 한쪽으로 몰려야 합니다. V3 REST 목록의 `isBuyerMaker`는 `side`와 늘 짝이 맞지만, 같은 값을 다르게 적은 것일 수 있어 근거로 쓰지 않습니다.
- V3 호가의 `q`는 겹치거나 건너뛸 수 있어 순번으로 내지 않습니다.
- V3에서 같은 체결이 소켓과 REST에 모두 있으면 한 번만 냅니다. 번호 끝의 `.0`은 떼고 견줍니다.
- 아래는 V2 행에 대한 설명입니다.
- `side`는 `buy_market`, `sell_ioc`, `buy_fok`처럼 뒤에 말이 붙은 주문만 채웁니다. 그냥 `buy`나 `sell`은 가격과 관계가 없어 0(모름)입니다.
- 시각 글자(`TS`)는 시간대 표시가 없는 중국 시각(UTC+8)입니다. `read`는 UTC로 바꿉니다. REST의 `date_ms`는 그대로 씁니다.
- 같은 체결이 소켓과 REST에 모두 있으면 한 번만 냅니다. 파일마다 따로 세므로 파일이 이어지는 자리에서는 같은 체결이 다시 나올 수 있습니다.
- `trade_id`는 `{event_ts_us}_{같은 시각 안 순서}`로 만듭니다. REST의 `tid`는 뜻 없는 긴 값이라 수집기가 저장하지 않습니다.
- 작은 가격은 `9.579E-4`처럼 옵니다. `read`는 `0.0009579`로 냅니다.
- 호가 한쪽이 비면 그쪽 칸이 아예 오지 않습니다.

## 과거 자료

- V2 REST 체결 목록은 시각을 주면 그 뒤의 체결을 600건씩, 2018년 3월 것부터 줍니다. wsvault로 받는 법은 [LBank 과거 자료](../history/lbank.md)에 있습니다. V2는 2027년 1월에 종료될 예정입니다.
- V3 REST 목록은 최근 100건(BTC는 2분쯤)만 주고, 시각을 주어도 지난 체결을 주지 않습니다(2027-01-01 확인).

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · v3 · 2026-12-30 | 65.6 MB | – | – | 100% | 24% | 11% | 8.9% | – | – | 0.65 | 62 | 0.8.0 (2026-12-31) | 2027-01-01 |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary lbank_spot_20261228T030000Z.jsonl
wsvault read lbank_spot_20261228T030000Z.jsonl --limit 5
```
