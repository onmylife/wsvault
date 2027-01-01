# Orderly

아카이브와 옵션에서 쓰는 거래소 이름: `orderly` · 시장: 무기한 · 심볼: `PERP_BTC_USDC` → `BTC-USDC`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `{symbol}@trade` | trade | `price` / `size` / `side` / `ts` → price / base_qty / side / event_ts_us |
| `{symbol}@orderbook` | orderbook (스냅샷) | `bids` / `asks` / `ts` → bids / asks / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798359654099,"us":1798359654099530,"v":"orderly","c":"perp1","m":{"topic":"PERP_FET_USDC@trade","ts":1798359654083,"data":{"symbol":"PERP_FET_USDC","price":0.0789,"size":284,"side":"BUY"}}}
```

```json
{"record_type":"trade","exchange":"orderly","market_type":"perp","symbol":"FET-USDC","raw_symbol":"PERP_FET_USDC","recv_ts_ns":1798359654099530000,"event_ts_us":1798359654083000,"recv_seq":4,"sub_idx":0,"trade_id":"1798359654083000_0","price":"0.0789","base_qty":"284","quote_qty":"22.4076","side":1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1798359631884,"us":1798359631884866,"v":"orderly","c":"perp4","m":{"topic":"PERP_ZHONGJI_USDC_mythos@orderbook","ts":1798359548083,"data":{"symbol":"PERP_ZHONGJI_USDC_mythos","asks":[[54.60,3.05],[54.63,35.14],"… 14 more"],"bids":[[54.45,3.05],[54.37,33.79],"… 14 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"orderly","market_type":"perp","symbol":"ZHONGJI-USDC-MYTHOS","raw_symbol":"PERP_ZHONGJI_USDC_mythos","recv_ts_ns":1798359631884866000,"event_ts_us":1798359548083000,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"bids":[["54.45","3.05"],["54.37","33.79"],"… 14 more"],"asks":[["54.60","3.05"],["54.63","35.14"],"… 14 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다.
- 소켓 하나에 45종목, 두 채널씩 90개를 구독합니다. 약 100번째에서 `your subscribed topics have reached limit`이라고 거절했습니다(2026-12-27). 문서에는 없는 한도입니다.
- 요청 하나에 한 채널을 적고 0.1초에 하나씩 보냅니다.
- 서버의 `{"event":"ping"}`에 `{"event":"pong","ts":밀리초}`로 답해야 합니다. 75초 동안 조용하면 다시 연결합니다.
- `orderbook`은 1초마다 가장 좋은 100단계를 통째로 보냅니다.
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDC 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 체결은 줄이지 않습니다.
- 전 종목을 줄이지 않고 받으면 원문이 하루 약 4 GB입니다(2026-12-27, 90초 동안 잰 값을 하루로 늘림).

## 알려진 한계

- 체결에는 자기 시각이 없습니다. `event_ts_us`는 메시지의 시각입니다.
- 체결 번호를 보내지 않아 `trade_id`는 `{event_ts_us}_{메시지 안 순서}`로 만듭니다.
- 다른 사업자가 연 시장은 이름 뒤에 말이 더 붙습니다(`PERP_BTC_USDC_mythos` → `BTC-USDC-MYTHOS`).

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 선물 · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary orderly_perp_20261228T030000Z.jsonl
wsvault read orderly_perp_20261228T030000Z.jsonl --limit 5
```
