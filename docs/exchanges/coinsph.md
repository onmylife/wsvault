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

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary coinsph_spot_20261228T030000Z.jsonl
wsvault read coinsph_spot_20261228T030000Z.jsonl --limit 5
```
