# Gemini

아카이브와 옵션에서 쓰는 거래소 이름: `gemini` · 시장: 현물

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `l2_updates` | orderbook (심볼별 첫 행은 호가창 전체)과 그 안의 최근 체결 |
| `trade` | trade |
| `candles_*_updates` | candle |
| `heartbeat` | 정규화 미변환 (원본 무손실 저장) |

## 수집 파일과 봉투(envelope)

- 파일 이름: `gemini_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- Market data v2 행 `{"type",..}`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `quantity` / `side` / `tid` / `timestamp` | price / base_qty / side / trade_id / event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `changes` `[side, price, quantity]` | 호가 레벨 |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `changes` `[MTS, OPEN, HIGH, LOW, CLOSE, VOLUME]` | candle 필드 |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797432485109,"local_ts_us":1797432485109772,"m":{"event_id":1794984568522414,"price":"1339.36","quantity":"0.53631","side":"buy","symbol":"ETHUSD","tid":2840141040718155,"timestamp":1797432484876,"type":"trade"}}
```

```json
{"record_type":"trade","exchange":"gemini","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETHUSD","recv_ts_ns":1797432485109772000,"event_ts_us":1797432484876000,"recv_seq":20,"sub_idx":0,"trade_id":"2840141040718155","price":"1339.36","base_qty":"0.53631","quote_qty":"718.3121616","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797432408238,"local_ts_us":1797432408238572,"m":{"changes":[["buy","1343.02","0.0"]],"symbol":"ETHUSD","type":"l2_updates"}}
```

```json
{"record_type":"orderbook","exchange":"gemini","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETHUSD","recv_ts_ns":1797432408238572000,"event_ts_us":1797432408238572,"recv_seq":2,"sub_idx":0,"is_snapshot":false,"bids":[["1343.02","0.0"]],"asks":[]}
```

**현물 · candle**

```json
{"r":1797432420725,"local_ts_us":1797432420725498,"m":{"changes":[[1797432360000,1340.17,1344.46,1340.17,1344.46,0.016451]],"symbol":"ETHUSD","type":"candles_1m_updates"}}
```

```json
{"record_type":"candle","exchange":"gemini","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETHUSD","recv_ts_ns":1797432420725498000,"event_ts_us":1797432420725498,"recv_seq":13,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1340.17","high":"1344.46","low":"1340.17","close":"1344.46","vol_base":"0.016451"}
```
<!-- /samples -->

## 알려진 한계

- 호가창 행에는 거래소 시각도 시퀀스도 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://api.gemini.com/v2/marketdata`입니다. 거래소는 이 주소의 문서를 옛것으로 분류합니다. 언제 닫히는지는 확인 안 됨.
- 내장 수집기는 모든 현물 종목의 `l2`와 `candles_1m`을 묻습니다. 이름에 `perp`가 든 종목은 뺍니다. 종목 이름은 대문자로 물어야 합니다.
- 거래소는 한 종목을 1분에 한 번 넘게 요청하지 말라고 권합니다. 연결 수의 한도는 적혀 있지 않습니다. 수집기는 연결 하나에 100종목을 맡기고, 채널마다 요청 하나로 한꺼번에 묻습니다.
- 체결은 따로 구독할 수 없고 `l2`에 함께 옵니다. 그래서 모든 종목의 `l2`를 묻되, 호가 변경분은 btcusd만 남기고 나머지 종목은 버립니다. 체결은 모두 남깁니다.

데이터에서 조심할 점:

- 종목별 첫 `l2_updates`에는 호가창 전체와 최근 체결이 함께 있습니다. 그 체결은 `is_snapshot`이 참이며, 다시 연결할 때마다 또 옵니다. `trade_id`로 중복을 지우십시오.
- 그 뒤의 호가는 변경분입니다. 시퀀스가 없어 빠진 행이 있는지 알 수 없습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-28 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault pack gemini_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o gemini.wsvault
wsvault read --summary gemini.wsvault
wsvault read gemini.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("gemini.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('gemini.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
