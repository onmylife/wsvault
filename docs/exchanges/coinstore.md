# Coinstore

아카이브와 옵션에서 쓰는 거래소 이름: `coinstore` · 시장: 현물 · 심볼: `BTCUSDT` → `BTC-USDT`

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `<종목>@trade` | trade | `tradeId` / `price` / `volume` / `takerSide` / `ts` → trade_id / price / base_qty / side / event_ts_us |
| `<종목>@depth@50` | orderbook (스냅샷) | `b` / `a` / `level` → bids / asks / depth_limit |
| `<종목>@ticker` | ticker | `close` / `open` / `high` / `low` / `volume` / `amount` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798721112325,"us":1798721112325115,"v":"coinstore","c":"spot2","m":{"S":195,"T":"trade","channel":"btcusdt@trade","time":1798721113,"tradeId":288026664,"price":"51002.95","volume":"0.000033","takerSide":"SELL","seq":288026664,"ts":1798721113000,"symbol":"BTCUSDT","instrumentId":4}}
```

```json
{"record_type":"trade","exchange":"coinstore","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1798721112325115000,"event_ts_us":1798721113000000,"recv_seq":6,"sub_idx":0,"trade_id":"288026664","price":"51002.95","base_qty":"0.000033","quote_qty":"1.68309735","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798721111644,"us":1798721111644967,"v":"coinstore","c":"spot1","m":{"S":104,"T":"depth","channel":"ahf2usdt@depth@50","a":[["0.0944","109.55",-1],["0.097","200",-1],"… 48 more"],"b":[["0.07","309.22",1],["0.0314","290.11",1],"… 3 more"],"level":50,"lastPrice":"0.07","symbol":"AHF2USDT","instrumentId":1650}}
```

```json
{"record_type":"orderbook","exchange":"coinstore","market_type":"spot","symbol":"AHF2-USDT","raw_symbol":"AHF2USDT","recv_ts_ns":1798721111644967000,"event_ts_us":1798721111644967,"recv_seq":4,"sub_idx":0,"is_snapshot":true,"depth_limit":50,"bids":[["0.07","309.22"],["0.0314","290.11"],"… 3 more"],"asks":[["0.0944","109.55"],["0.097","200"],"… 48 more"]}
```

**현물 · ticker**

```json
{"r":1798721111262,"us":1798721111262655,"v":"coinstore","c":"spot1","m":{"S":6,"T":"ticker","instrumentId":1742,"symbol":"0GUSDT","count":32950,"amount":"205663.975172","volume":"2877858.82","open":"0.0717","close":"0.0711","high":"0.0747","low":"0.068","channel":"1742@ticker"}}
```

```json
{"record_type":"ticker","exchange":"coinstore","market_type":"spot","symbol":"0G-USDT","raw_symbol":"0GUSDT","recv_ts_ns":1798721111262655000,"event_ts_us":1798721111262655,"recv_seq":1,"sub_idx":0,"last_px":"0.0711","open_24h":"0.0717","high_24h":"0.0747","low_24h":"0.068","vol_24h_base":"2877858.82","turnover_24h_quote":"205663.975172","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 `wss://ws.coinstore.com/s/ws`에 붙어 `{"op":"SUB","channel":["btcusdt@trade","btcusdt@depth@50","btcusdt@ticker"],"id":1}` 꼴로 구독합니다. 문서는 채널의 종목을 글자로도 숫자 번호로도 적고 있는데, 소문자 글자로 보낸 구독이 받아들여졌습니다. 티커 행의 `channel`은 숫자 번호로 옵니다(`3@ticker`).
- 종목 목록은 `POST https://api.coinstore.com/api/v2/public/config/spot/symbols`(본문 `{}`)로 한 번 읽습니다. 받은 날에는 거래가 열린 331개를 구독했습니다.
- 문서에는 연결 수와 채널 수 한도가 적혀 있지 않고, 연결 하나는 24시간까지 산다고 적혀 있습니다. 수집기는 소켓 하나에 50종목(채널 150개, 요청 하나에 30개)씩 소켓 7개로 받았고 거절이 없었습니다.
- 구독하면 종목마다 지난 체결이 `data` 목록 한 행으로 먼저 옵니다. 거래가 드문 종목은 며칠 전 체결일 수 있습니다. 그 뒤로는 체결 하나가 한 행입니다.
- `depth@50`은 좋은 쪽부터 한쪽 최대 50단계를 매번 통째로 보냅니다. 변경분 스트림은 없습니다. 단계는 `[가격, 수량, 방향]`이며 방향은 매도 쪽이 `-1`, 매수 쪽이 `1`이었습니다.
- 기본 2종목(`BTCUSDT`, `ETHUSDT`) 밖 시장의 호가와 티커 행은 저장할 때 간격을 두고 솎습니다. 받는 양은 하루 약 13 GB, 저장하는 양은 약 2.8 GB입니다(65분 동안 잰 값을 하루로 늘림).
- 체결의 `ts`는 밀리초로 적혀 있지만 초 단위까지만 있습니다(끝 세 자리가 `000`). `seq`는 `tradeId`와 같았습니다.
- 티커는 문서에 최근 24시간 값이라고 적혀 있습니다.

## 알려진 한계

- 호가와 티커 행에는 시각도 번호도 없습니다. 이 레코드의 `event_ts_us`는 받은 시각입니다.
- `volume`은 코인 수량, `amount`는 거래대금으로 옮깁니다. 받은 값에서 `amount ÷ volume`이 가격과 맞았습니다. 문서의 REST 설명은 반대로 적고 있습니다.
- 구독할 때 오는 지난 체결은 `is_snapshot: true`로 표시합니다. 다시 붙으면 같은 체결이 또 옵니다.
- 호가 단계의 세 번째 값, 티커의 `count`, 호가 행의 `lastPrice`는 레코드에 담지 않습니다.
- 선물 시장은 받지 않습니다. 캔들 스트림도 받지 않으며 파서도 없습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary coinstore_spot_20261231T124500Z.jsonl
wsvault read coinstore_spot_20261231T124500Z.jsonl --limit 5
```
