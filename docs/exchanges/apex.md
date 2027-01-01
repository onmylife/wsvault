# ApeX Omni

아카이브와 옵션에서 쓰는 거래소 이름: `apex` · 시장: 무기한 · 심볼: `BTCUSDT` → `BTC-USDT`

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `recentlyTrade` | trade | `i` / `p` / `v` / `S` / `T` → trade_id / price / base_qty / side / event_ts_us |
| `orderBook200` | orderbook (스냅샷, 변경분) | `b` / `a` / `u` / `ts` → bids / asks / seq_start, seq_end / event_ts_us |
| `instrumentInfo` | ticker | `lastPrice` / `highPrice24h` / `lowPrice24h` / `volume24h` / `turnover24h` → last_px / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| `instrumentInfo` | derivative (mark_funding) | `markPrice` / `indexPrice` / `fundingRate` / `predictedFundingRate` / `nextFundingTime` → mark_px / index_px / funding_rate / next_funding_rate / next_funding_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798720536786,"us":1798720536786672,"v":"apex","c":"perp2","m":{"topic":"recentlyTrade.H.PRLUSDT","type":"delta","data":[{"T":1798720537729,"s":"PRLUSDT","S":"Sell","v":"18.8","p":"1.4575","L":"PlusTick","i":"bc8a8582-cabf-5a3a-8a8e-b8c422666b75"}],"cs":71690052930,"ts":1798720537766305}}
```

```json
{"record_type":"trade","exchange":"apex","market_type":"perp","symbol":"PRL-USDT","raw_symbol":"PRLUSDT","recv_ts_ns":1798720536786672000,"event_ts_us":1798720537729000,"recv_seq":10,"sub_idx":0,"trade_id":"bc8a8582-cabf-5a3a-8a8e-b8c422666b75","price":"1.4575","base_qty":"18.8","quote_qty":"27.401","side":-1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1798720536592,"us":1798720536592575,"v":"apex","c":"perp1","m":{"topic":"orderBook200.H.ADAUSDT","type":"delta","data":{"s":"ADAUSDT","b":[["0.1298","46999"]],"a":[],"u":2059489},"cs":71690053370,"ts":1798720538759546}}
```

```json
{"record_type":"orderbook","exchange":"apex","market_type":"perp","symbol":"ADA-USDT","raw_symbol":"ADAUSDT","recv_ts_ns":1798720536592575000,"event_ts_us":1798720538759546,"recv_seq":7,"sub_idx":0,"is_snapshot":false,"seq_start":2059489,"seq_end":2059489,"bids":[["0.1298","46999"]],"asks":[]}
```

**무기한 · ticker**

```json
{"r":1798720536786,"us":1798720536786741,"v":"apex","c":"perp2","m":{"topic":"instrumentInfo.H.PRLUSDT","type":"delta","data":{"symbol":"PRLUSDT","lastPrice":"1.4575","price24hPcnt":"0.0225199943875403","volume24h":"248598.1","symbolStatus":"0"},"cs":71690052930,"ts":1798720537766305}}
```

```json
{"record_type":"ticker","exchange":"apex","market_type":"perp","symbol":"PRL-USDT","raw_symbol":"PRLUSDT","recv_ts_ns":1798720536786741000,"event_ts_us":1798720537766305,"recv_seq":11,"sub_idx":0,"last_px":"1.4575","vol_24h_base":"248598.1","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1798720536513,"us":1798720536513907,"v":"apex","c":"perp1","m":{"topic":"instrumentInfo.H.AVAXUSDT","type":"delta","data":{"symbol":"AVAXUSDT","indexPrice":"5.688","symbolStatus":"0"},"cs":71690050310,"ts":1798720538468799}}
```

```json
{"record_type":"derivative","exchange":"apex","market_type":"perp","symbol":"AVAX-USDT","raw_symbol":"AVAXUSDT","recv_ts_ns":1798720536513907000,"event_ts_us":1798720538468799,"recv_seq":6,"sub_idx":1,"sub_event":"mark_funding","index_px":"5.688"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 `wss://quote.omni.apex.exchange/realtime_public`에 붙어 `{"op":"subscribe","args":["recentlyTrade.H.BTCUSDT","orderBook200.H.BTCUSDT","instrumentInfo.H.BTCUSDT"]}` 꼴로 구독합니다. 주소에는 `v=2`와 `timestamp` 값이 붙습니다. 수집기는 고정된 `timestamp` 값을 보내며 서버가 그대로 받았습니다.
- 종목 목록은 `GET https://omni.apex.exchange/api/v3/symbols`로 한 번 읽습니다. 받은 날에는 무기한 139개 가운데 거래가 열린(`enableTrade`) 72개를 구독했습니다.
- 문서에는 연결 수와 연결당 토픽 수 한도가 적혀 있지 않습니다. REST는 IP마다 60초에 600회이며 넘으면 403으로 막힙니다. 수집기는 소켓 하나에 40종목(토픽 120개, 요청 하나에 30개)씩 소켓 2개로 받았고 거절이 없었습니다.
- 15초마다 `{"op":"ping","args":["<밀리초>"]}`를 보냅니다. 문서로는 150초 동안 ping이 없으면 끊깁니다. 서버가 ping을 보내면 받은 값을 그대로 넣어 `{"op":"pong","args":[...]}`로 답합니다.
- 구독하면 스트림마다 `"type":"snapshot"` 행이 먼저 옵니다: 지난 체결 목록, 호가 전체(한쪽 최대 200단계), 종목 정보 전체. 그 뒤로는 `"type":"delta"` 행입니다.
- 호가 변경분의 `u`는 종목마다 행 하나에 1씩 늡니다(받은 243,072행 모두). 수량이 `0`이면 그 가격 단계가 없어진 것입니다.
- 종목 정보 변경분은 바뀐 필드만 담습니다. `symbol`과 `symbolStatus`만 있는 행이 많으며(받은 행의 65%) 이런 행은 레코드를 만들지 않습니다.
- 행의 `ts`는 마이크로초, 체결의 `T`는 밀리초, `nextFundingTime`은 ISO 8601 문자열입니다.
- 받는 양은 하루 약 3.4 GB입니다(65분 동안 잰 값을 하루로 늘림).

## 알려진 한계

- `openInterest`는 옮기지 않습니다. 문서에 단위가 적혀 있지 않습니다. 값은 원본에 그대로 있습니다.
- ticker와 derivative 레코드는 그 행에 온 필드만 담습니다. 한 시점의 전체 값을 보려면 종목별로 앞의 값을 이어 붙여야 합니다.
- 구독할 때 오는 지난 체결은 `is_snapshot: true`로 표시합니다. 다시 붙으면 같은 체결이 또 옵니다.
- `price24hPcnt`, `tradeCount`, `symbolStatus`, 체결의 `L`(틱 방향), 행의 `cs`는 레코드에 담지 않습니다.
- 호가는 `orderBook200`(한쪽 200단계)만 받습니다. 25단계 스트림, 캔들, 전체 종목 한 번에 오는 `instrumentInfo.all`은 받지 않습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 선물 · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary apex_perp_20261231T124500Z.jsonl
wsvault read apex_perp_20261231T124500Z.jsonl --limit 5
```
