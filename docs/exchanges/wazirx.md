# WazirX

아카이브와 옵션에서 쓰는 거래소 이름: `wazirx` · 시장: 현물 · 심볼: `btcinr` → `BTC-INR`

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `<종목>@trades` | trade | `p` / `q` / `m` / `t` / `E` → price / base_qty / side / trade_id / event_ts_us |
| `<종목>@depth` | orderbook (스냅샷) | `b` / `a` / `E` → bids / asks / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798733048178,"us":1798733048178536,"v":"wazirx","c":"spot2","m":{"data":{"trades":[{"E":1798733048000,"S":"buy","a":5163210947,"b":5163209724,"m":false,"p":"0.000301","q":"455421.0","s":"shibinr","t":422562600}]},"stream":"shibinr@trades"}}
```

```json
{"record_type":"trade","exchange":"wazirx","market_type":"spot","symbol":"SHIB-INR","raw_symbol":"shibinr","recv_ts_ns":1798733048178536000,"event_ts_us":1798733048000000,"recv_seq":3,"sub_idx":0,"trade_id":"422562600","price":"0.000301","base_qty":"455421.0","quote_qty":"137.081721","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798733021968,"us":1798733021968993,"v":"wazirx","c":"spot1","m":{"data":{"E":1798733021000,"a":[["12.4433","783.7"],["12.4434","787.4"],"… 15 more"],"b":[["12.2987","500.0"],["12.1407","783.7"],"… 15 more"],"s":"adainr"},"stream":"adainr@depth"}}
```

```json
{"record_type":"orderbook","exchange":"wazirx","market_type":"spot","symbol":"ADA-INR","raw_symbol":"adainr","recv_ts_ns":1798733021968993000,"event_ts_us":1798733021000000,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"bids":[["12.2987","500.0"],["12.1407","783.7"],"… 15 more"],"asks":[["12.4433","783.7"],["12.4434","787.4"],"… 15 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 `wss://stream.wazirx.com/stream`에 붙어 `{"event":"subscribe","streams":["btcinr@trades","btcinr@depth"]}`로 구독합니다.
- 종목 목록은 `GET https://api.wazirx.com/sapi/v1/exchangeInfo`로 한 번 읽습니다. 받은 날에는 `status`가 `trading`인 318개(USDT 마켓 219, INR 마켓 99)를 연결 2개로 구독했습니다.
- 문서의 한도는 연결 하나에 스트림 1024개, 보내는 메시지 초당 5개입니다. 수집기는 연결 하나에 200종목(스트림 400개), 요청 하나에 20종목, 요청 사이 0.5초로 둡니다.
- 60초마다 `{"event":"ping"}`을 보냅니다. 문서에는 연결이 30분만 유효하다고 적혀 있으나, 받은 날에는 5시간 10분 동안 끊김이 없었습니다.
- 호가(`@depth`)는 변경분이 아니라 전체입니다. 바쁜 종목은 약 2초마다, 바뀌지 않는 종목은 약 10초마다 왔고 한쪽에 최대 50단계였습니다. 순번은 없습니다.
- 모든 종목을 구독하며, 기본 3종목(`btcinr`, `ethinr`, `btcusdt`) 밖 시장의 호가 행은 저장할 때 간격을 두고 솎습니다. 받는 양은 하루 약 1.9 GB, 저장하는 양은 하루 약 0.34 GB입니다(310분 동안 잰 값을 하루로 늘림).
- 체결은 드뭅니다. 7시간 동안 617건이었습니다.
- 구독하지 않은 `@depth5@100ms`, `@depth10@100ms` 같은 스트림의 행이 가끔 섞여 옵니다(7시간에 20행). 받은 그대로 저장하며, 이 행의 `E`는 초 단위입니다.

## 알려진 한계

- 체결 방향은 `m`으로 정합니다. `m`이 참이면 테이커 매도, 거짓이면 테이커 매수입니다. 같은 시각의 호가와 견주어 확인했습니다. `S` 필드는 테이커 방향이 아니어서 쓰지 않습니다.
- 호가는 언제나 스냅샷으로 표시합니다. 순번이 없어 `seq_*` 필드는 비어 있습니다.
- 체결 행의 주문 id(`a`, `b`)는 레코드에 담지 않습니다.
- 선물은 주소가 달라 받지 않습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-31 | 98.1 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

표본은 두 번의 수집에서 받은 행을 받은 순서대로 이은 것이라 사이 19분(17:38:36~17:57:40 UTC)이 비어 있고 종목 목록 행이 두 번 들어 있습니다. 거의 모두가 전체 호가라 아주 작게 줄어듭니다.

## 예제

```sh
wsvault read --summary wazirx_spot_20261231T160339Z.jsonl
wsvault read wazirx_spot_20261231T160339Z.jsonl --limit 5
```
