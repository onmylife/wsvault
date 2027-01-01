# Upbit

아카이브와 옵션에서 쓰는 거래소 이름: `upbit` · 시장: 현물 (KRW, BTC, USDT 마켓)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade` (`ty`) | trade |
| `ticker` | ticker |
| `orderbook` | orderbook (스냅샷) |
| `candle.1s`, `candle.1m` | candle |
| 수집기 최우선 호가 행 (`c`, `a`/`b`) | bbo |
| 위에 없는 `ty` 값(실측 데이터에는 없음) | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 행은 수집기 봉투 `{"r":ms,"m":{..}}`(또는 `us` / `local_ts_us`)이며, 페이로드는 축약(`SIMPLE`) 형식 `ty`, `cd`, `tp`, `tv`, …입니다.
- 심볼은 `KRW-BTC`로 들어와 `BTC-KRW`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `cd` | symbol / raw_symbol |
| `tp` | price |
| `tv` | base_qty |
| `ab` (`BID`/`ASK`) | side 1 / -1 |
| `sid` | trade_id (else `{event_ts_us}_0`) |
| `ttms` or `tms` | event_ts_us |
| `st` = `SNAPSHOT` | is_snapshot |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `tp` / `tv` | last_px / last_qty |
| `op` / `hp` / `lp` | open_24h / high_24h / low_24h (한계 참고) |
| `atv24h` / `atp24h` | vol_24h_base / turnover_24h_quote |
| `tms` | event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `obu[].bp` / `bs` | bids |
| `obu[].ap` / `as` | asks |
| `obu` 개수 | depth_limit |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `cdttmu` | open_ts_us |
| `op` / `hp` / `lp` / `tp` | open / high / low / close |
| `catv` / `catp` | vol_base / turnover_quote |

**bbo** (수집기 최우선 호가 행)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c` | symbol / raw_symbol |
| `b` / `bs` | bid_px / bid_qty (가격이나 수량이 0이면 그쪽 `null`) |
| `a` / `as` | ask_px / ask_qty (같음) |
| (계산) | mid_px / spread, 양쪽이 있을 때 |
| `t` | event_ts_us |
| — | update_id `null` |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797310801621,"envelope_version":2,"local_ts_us":1797310801621585,"recv_seq":58772850,"collector_id":"coin-wscol-a1:upbit","session_id":"1797240633456869908-424918","conn_epoch":10,"m":{"ty":"trade","cd":"KRW-LINK","tms":1797310801584,"td":"2026-12-15","ttm":"05:00:01","ttms":1797310801540,"tp":9290.00000000,"tv":33.93170660,"ab":"ASK","pcp":9300.00000000,"c":"FALL","cp":10.00000000,"sid":17973108015400000,"bap":9295,"bas":297.18149765,"bbp":9290,"bbs":6E-8,"st":"REALTIME"}}
```

```json
{"record_type":"trade","exchange":"upbit","market_type":"spot","symbol":"LINK-KRW","raw_symbol":"KRW-LINK","recv_ts_ns":1797310801621585000,"event_ts_us":1797310801540000,"recv_seq":61,"sub_idx":0,"trade_id":"17973108015400000","price":"9290.00000000","base_qty":"33.93170660","quote_qty":"315225.554314","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797303600017,"envelope_version":2,"local_ts_us":1797303600017806,"recv_seq":52418401,"collector_id":"coin-wscol-a1:upbit","session_id":"1797240633456869908-424918","conn_epoch":10,"m":{"ty":"orderbook","cd":"USDT-YB","tms":1797303599939,"tas":383.67839203,"tbs":313149142.17315245,"obu":[{"ap":0.08,"bp":0.05705,"as":48.80057563,"bs":11870.427},{"ap":0.1,"bp":0.05704,"as":20,"bs":3969.4090866},"… 28 more"],"st":"REALTIME","lv":0}}
```

```json
{"record_type":"orderbook","exchange":"upbit","market_type":"spot","symbol":"YB-USDT","raw_symbol":"USDT-YB","recv_ts_ns":1797303600017806000,"event_ts_us":1797303599939000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"depth_limit":30,"bids":[["0.05705","11870.427"],["0.05704","3969.4090866"],"… 20 more"],"asks":[["0.08","48.80057563"],["0.1","20"],"… 11 more"]}
```

**현물 · ticker**

```json
{"r":1797310803031,"envelope_version":2,"local_ts_us":1797310803031671,"recv_seq":58774134,"collector_id":"coin-wscol-a1:upbit","session_id":"1797240633456869908-424918","conn_epoch":6,"m":{"ty":"ticker","cd":"BTC-EDEN","op":0.00000353,"hp":0.00000397,"lp":0.00000305,"tp":0.00000383,"pcp":0.00000347,"atp":7.4731129475537683,"c":"RISE","cp":3.6E-7,"scp":3.6E-7,"cr":0.1037463977,"scr":0.1037463977,"ab":"ASK","tv":389.02226299,"atv":2197626.51841609,"tdt":"20261215","ttm":"045749","ttms":1797310669374,"aav":1031598.17607934,"abv":1166028.34233675,"h52wp":0.00000482,"h52wdt":"2026-12-14","l52wp":5.9E-7,"l52wdt":"2026-08-25","ms":"ACTIVE","its":false,"dd":null,"mw":"NONE","tms":1797310802984,"atp24h":21.49782631,"atv24h":6428005.04351983,"st":"REALTIME"}}
```

```json
{"record_type":"ticker","exchange":"upbit","market_type":"spot","symbol":"EDEN-BTC","raw_symbol":"BTC-EDEN","recv_ts_ns":1797310803031671000,"event_ts_us":1797310802984000,"recv_seq":65,"sub_idx":0,"last_px":"0.00000383","last_qty":"389.02226299","open_24h":"0.00000353","high_24h":"0.00000397","low_24h":"0.00000305","vol_24h_base":"6428005.04351983","turnover_24h_quote":"21.49782631","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797432412089,"local_ts_us":1797432412089820,"m":{"ty":"candle.1s","cd":"KRW-ETH","cdttmu":"2026-12-16T14:46:51","cdttmk":"2026-12-16T23:46:51","op":1848000.00000000,"hp":1848000.00000000,"lp":1848000.00000000,"tp":1848000.00000000,"catv":0.02380000,"catp":43982.40000000,"tms":1797432411887,"st":"REALTIME"}}
```

```json
{"record_type":"candle","exchange":"upbit","market_type":"spot","symbol":"ETH-KRW","raw_symbol":"KRW-ETH","recv_ts_ns":1797432412089820000,"event_ts_us":1797432411887000,"recv_seq":7,"sub_idx":0,"interval":"1s","interval_sec":1,"open_ts_us":1797432411000000,"open":"1848000.00000000","high":"1848000.00000000","low":"1848000.00000000","close":"1848000.00000000","vol_base":"0.02380000","turnover_quote":"43982.40000000"}
```
<!-- /samples -->

## 알려진 한계

- `open_24h`, `high_24h`, `low_24h`는 최근 24시간이 아니라 00:00 UTC에 시작하는 거래소 거래일 기준입니다. 거래량은 최근 24시간 기준이며, `window_type`은 `rolling_24h`입니다.
- 호가창은 매번 전체 스냅샷이고 시퀀스 번호는 오지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

내장 수집기(`wsvault-crawler`)가 하는 일과 실제로 본 동작입니다.

- 주소는 `wss://api.upbit.com/websocket/v1`입니다. 연결 세 개가 각각 KRW·BTC·USDT 전체 마켓을 구독합니다: `trade`와 `orderbook`, `ticker`, `candle.1s`.
- 짧은 시간에 여러 번 접속하면 429로 거절됩니다(2026-12-25, 27에 확인).
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 구독하면 종목마다 마지막 체결 한 건만 `st`가 `SNAPSHOT`인 행으로 먼저 옵니다. 끊긴 동안의 나머지 체결은 아래처럼 REST 목록으로 메웁니다.
- **빠진 체결을 채웁니다.** 수집기는 10분마다, 그리고 체결 소켓이 새로 열릴 때마다 `GET /v1/trades/ticks`의 목록을 소켓으로 받은 체결과 견줍니다. 목록에만 있는 체결을 소켓과 같은 모양의 행으로 적습니다.
    - 채운 행에는 따로 표시가 없습니다. 칸의 순서와 채널 이름이 그 종목의 소켓 행과 같고, 받은 시각은 REST 답이 온 시각입니다. 목록이 주지 않는 칸(`tms`, 최우선 호가 `bap`·`bas`·`bbp`·`bbs`, `st`)은 비워 두지 않고 아예 적지 않습니다. 안쪽의 `c`와 `cp`는 목록의 `change_price`를 방향과 크기로 나눈 값입니다.
    - 목록은 7일 전까지 줍니다. 수집기가 꺼져 있던 동안의 체결도 그 안이면 채웁니다. 더 오래된 구간은 로그와 `lists/upbit.holes.jsonl`에 남깁니다.
    - 거래가 없는 종목은 묻는 간격을 늘리지만 1시간에 한 번은 묻습니다. 요청은 1초에 2번까지입니다.
    - 정전 뒤에는 채운 체결이 두 번 적혀 있을 수 있습니다. 같은 체결은 `trade_id`가 같습니다.
- **`days_ago`는 오늘부터 세지 않습니다.** 그 종목의 마지막 체결이 있던 날부터 거꾸로 셉니다(2027-01-01에 본 동작이며 문서에는 없습니다). 마지막 체결이 12-31인 `USDT-XLM`에 `days_ago=2`로 물으면 12-29의 체결이 옵니다. 한 답에는 하루(UTC)의 체결만 들어 있고, `cursor`는 자정을 넘지 않습니다.
- Open API 이용약관(2026-12-10 시행, 2027-01-01에 읽음) 제5조는 API가 주는 데이터의 저작권이 두나무에 있으며, 무단 사용·복제·배포·변경과 영리 목적 이용을 금지한다고 적고 있습니다.
- 마켓 목록은 `/v1/market/all`에서 읽습니다. 2026-12-26에 941개였습니다(KRW 308, BTC 356, USDT 277).
- 받은 체결의 합은 거래소가 알려 주는 하루 거래량의 99.88%(12-15), 99.93%(12-20)였습니다. 나머지 차이의 원인은 확인 안 됨.

## 과거 자료

내려받을 수 있는 봉과 과거 파일은 [업비트 차트와 과거 자료](../history/upbit.md)에 따로 정리했습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-29 | 100.0 MB | 34% | 11% | 100% | 10% | 2.0% | 1.7% | 1.7% | 20배 | 4.7 | 77 | 0.8.0 (2026-12-31) | 2027-01-01 |
<!-- /bench-auto -->

## 예제

```sh
wsvault pack upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o upbit.wsvault
wsvault read --summary upbit.wsvault
wsvault read upbit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("upbit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('upbit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
