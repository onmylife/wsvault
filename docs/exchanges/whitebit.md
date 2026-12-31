# WhiteBIT

아카이브와 옵션에서 쓰는 거래소 이름: `whitebit` · 시장: 현물, 무기한(`_PERP`, USDT 정산)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades_update` | trade |
| `market_update` (period 86400) | ticker |
| `bookTicker_update` | bbo |
| `depth_update` | orderbook (전체 재전송이면 스냅샷) |
| `candles_update` | 정규화 미변환 (원본 무손실 저장) · 행에 간격 정보 없음 |
| 응답 | 정규화 미변환 (원본 무손실 저장) |

## 수집 파일과 봉투(envelope)

- 파일 이름: `whitebit_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- JSON-RPC `{"method":"…_update","params":[..]}`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `amount` / `type` / `id` / `time` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `last`, `open`, `high`, `low`, `volume`, `deal` | ticker 필드 |

**bbo**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[time, msg time, market, update id, bid, bid qty, ask, ask qty]` | bbo 필드 |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `update_id` / `past_update_id` | seq_start, seq_end / seq_prev |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797432409938,"local_ts_us":1797432409938265,"m":{"method":"trades_update","params":["BTC_PERP",[{"id":25284173460,"time":1797432409.8239391,"price":"43560.2","amount":"11.363","type":"sell","rpi":false}]],"id":null}}
```

```json
{"record_type":"trade","exchange":"whitebit","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_PERP","recv_ts_ns":1797432409938265000,"event_ts_us":1797432409823939,"recv_seq":15,"sub_idx":0,"trade_id":"25284173460","price":"43560.2","base_qty":"11.363","quote_qty":"494974.5526","side":-1,"is_snapshot":false}
```

**무기한 · bbo**

```json
{"r":1797432408131,"local_ts_us":1797432408131378,"m":{"method":"bookTicker_update","params":[[1797432407.2768509,1797432407.7766881,"ETH_PERP",23600532624,"1344.58","0.19","1344.59","0.4"]],"id":null}}
```

```json
{"record_type":"bbo","exchange":"whitebit","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH_PERP","recv_ts_ns":1797432408131378000,"event_ts_us":1797432407276850,"recv_seq":8,"sub_idx":0,"bid_px":"1344.58","bid_qty":"0.19","ask_px":"1344.59","ask_qty":"0.4","mid_px":"1344.585","spread":"0.01","update_id":23600532624}
```

**무기한 · orderbook**

```json
{"r":1797432408131,"local_ts_us":1797432408131468,"m":{"method":"depth_update","params":[false,{"timestamp":1797432407.9463999,"update_id":27612701156,"past_update_id":27612701108,"asks":[["43560.3","0.05"]],"bids":[["43527.5","0"],["43523.3","0.259"]],"event_time":1797432407.9899521},"BTC_PERP"],"id":null}}
```

```json
{"record_type":"orderbook","exchange":"whitebit","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_PERP","recv_ts_ns":1797432408131468000,"event_ts_us":1797432407946399,"recv_seq":13,"sub_idx":0,"is_snapshot":false,"seq_start":27612701156,"seq_end":27612701156,"seq_prev":27612701108,"bids":[["43527.5","0"],["43523.3","0.259"]],"asks":[["43560.3","0.05"]]}
```

**무기한 · ticker**

```json
{"r":1797432408789,"local_ts_us":1797432408789715,"m":{"method":"market_update","params":["BTC_PERP",{"open":"45109.2","close":"43545","high":"45832.2","low":"43239.7","volume":"38163.892","deal":"1686416763.8691","last":"43545","period":86400}],"id":null}}
```

```json
{"record_type":"ticker","exchange":"whitebit","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC_PERP","recv_ts_ns":1797432408789715000,"event_ts_us":1797432408789715,"recv_seq":14,"sub_idx":0,"last_px":"43545","open_24h":"45109.2","high_24h":"45832.2","low_24h":"43239.7","vol_24h_base":"38163.892","turnover_24h_quote":"1686416763.8691","window_type":"rolling_24h"}
```

**현물 · trade**

```json
{"r":1797432409131,"local_ts_us":1797432409131209,"m":{"method":"trades_update","params":["ETH_USDT",[{"id":25284173122,"time":1797432408.795259,"price":"1345.9","amount":"0.20445","type":"buy","rpi":false}]],"id":null}}
```

```json
{"record_type":"trade","exchange":"whitebit","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432409131209000,"event_ts_us":1797432408795259,"recv_seq":11,"sub_idx":0,"trade_id":"25284173122","price":"1345.9","base_qty":"0.20445","quote_qty":"275.169255","side":1,"is_snapshot":false}
```

**현물 · bbo**

```json
{"r":1797432409131,"local_ts_us":1797432409131162,"m":{"method":"bookTicker_update","params":[[1797432408.746048,1797432408.748467,"ETH_USDT",16259303710,"1345.74","0.18575","1345.9","0.39021"]],"id":null}}
```

```json
{"record_type":"bbo","exchange":"whitebit","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432409131162000,"event_ts_us":1797432408746048,"recv_seq":8,"sub_idx":0,"bid_px":"1345.74","bid_qty":"0.18575","ask_px":"1345.9","ask_qty":"0.39021","mid_px":"1345.82","spread":"0.16","update_id":16259303710}
```

**현물 · orderbook**

```json
{"r":1797432409131,"local_ts_us":1797432409131309,"m":{"method":"depth_update","params":[false,{"timestamp":1797432408.8460441,"update_id":16360493960,"past_update_id":16360493953,"asks":[["43592.94","0"],["43594.06","0.05736"]],"bids":[["43575.02","0"],["43555.4","0.163009"]],"event_time":1797432408.9139709},"BTC_USDT"],"id":null}}
```

```json
{"record_type":"orderbook","exchange":"whitebit","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432409131309000,"event_ts_us":1797432408846044,"recv_seq":15,"sub_idx":0,"is_snapshot":false,"seq_start":16360493960,"seq_end":16360493960,"seq_prev":16360493953,"bids":[["43575.02","0"],["43555.4","0.163009"]],"asks":[["43592.94","0"],["43594.06","0.05736"]]}
```

**현물 · ticker**

```json
{"r":1797432409131,"local_ts_us":1797432409131273,"m":{"method":"market_update","params":["ETH_USDT",{"open":"1391.72","close":"1345.9","high":"1422.48","low":"1333.74","volume":"308082.44784","deal":"426326281.2055252","last":"1345.9","period":86400}],"id":null}}
```

```json
{"record_type":"ticker","exchange":"whitebit","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432409131273000,"event_ts_us":1797432409131273,"recv_seq":14,"sub_idx":0,"last_px":"1345.9","open_24h":"1391.72","high_24h":"1422.48","low_24h":"1333.74","vol_24h_base":"308082.44784","turnover_24h_quote":"426326281.2055252","window_type":"rolling_24h"}
```
<!-- /samples -->

## 알려진 한계

- 캔들은 정규화 미변환입니다(행에 간격 정보 없음, 원본 무손실 저장).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://wss.whitebit.com/ws`입니다.

| 채널 | 종목 |
|---|---|
| `trades`, `market` | 거래 중인 현물과 무기한 전부. `XAU_PERP`처럼 코인이 아닌 무기한도 있습니다 |
| `bookTicker` | 모든 시장. 빈 목록으로 구독하면 연결 하나로 다 받습니다 |
| `depth` (50단계) | BTC_USDT, BTC_PERP |

- `trades_subscribe`는 요청 하나에 시장을 100개까지 받습니다. 같은 연결에서 다시 보내면 앞의 구독에 더해지지 않고 **바뀝니다**. 그래서 연결마다 한 번만 보내고, 100개가 넘으면 연결을 늘립니다.
- `depth_subscribe`는 요청 하나에 시장 하나입니다. 마지막 값을 `true`로 보내야 앞의 구독에 더해집니다.
- 수집기는 BTC_USDT와 BTC_PERP의 `bookTicker`를 모두 남기고, 나머지 시장은 1분에 하나로 줄입니다. `market`은 모든 시장을 10초에 하나로 줄입니다.
- 봉은 행에 간격이 없어 묻지 않습니다.
- 호가는 처음 한 번만 전체이고 그 뒤는 변경분입니다. `past_update_id`는 확인한 모든 행에서 바로 앞 행의 `update_id`와 같았습니다(2026-12-28). 다르면 빠진 행이 있는 것입니다.
- `bookTicker` 한 연결에 현물과 무기한이 섞여 옵니다. 이름이 `_PERP`로 끝나면 무기한입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 32% | 18% | 100% | 18% | 6.0% | 4.8% | 4.8% | 6.6배 작음 |
| 현물 호가창 | 57.3 MB | 35% | 20% | 100% | 19% | 6.7% | 5.4% | 5.4% | 6.5배 작음 |
| 현물 체결 | 6.37 MB | 22% | 13% | 100% | 12% | 4.5% | 3.7% | 3.7% | 5.9배 작음 |
| 현물 티커 | 4.09 MB | 29% | 13% | 100% | 12% | 4.8% | 4.2% | 4.2% | 6.9배 작음 |
| 현물 최우선 호가 | 32.2 MB | 22% | 13% | 100% | 12% | 4.4% | 3.7% | 3.7% | 6.1배 작음 |
| **선물 모든 채널** | 100.0 MB | 25% | 15% | 100% | 14% | 4.6% | 3.7% | 3.7% | 6.8배 작음 |
| 선물 호가창 | 28.8 MB | 28% | 16% | 100% | 15% | 4.9% | 4.0% | 4.0% | 6.9배 작음 |
| 선물 체결 | 45.4 MB | 20% | 12% | 100% | 12% | 3.9% | 3.3% | 3.3% | 6.2배 작음 |
| 선물 티커 | 8.72 MB | 28% | 12% | 100% | 11% | 3.8% | 3.3% | 3.3% | 8.7배 작음 |
| 선물 최우선 호가 | 17.1 MB | 22% | 13% | 100% | 13% | 4.4% | 3.7% | 3.7% | 5.8배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 31.5 | 0.26 | 135 | 0.11 | 329 |
| Parquet zstd | 18.5 | 0.49 | 122 | 0.17 | 265 |
| WSVault 레벨 1 | 100 | 1.4 | 158 | 0.63 | 140 |
| WSVault 레벨 2 | 17.6 | 2.6 | 126 | 0.83 | 222 |
| WSVault 레벨 3 | 6.01 | 7.5 | 355 | 0.66 | 317 |
| WSVault 레벨 4 | 4.79 | 30.4 | 314 | 0.79 | 275 |
| WSVault 레벨 5 | 4.79 | 27.0 | 312 | 0.79 | 275 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 25.1 | 0.21 | 173 | 0.07 | 340 |
| Parquet zstd | 14.9 | 0.38 | 173 | 0.12 | 299 |
| WSVault 레벨 1 | 100 | 1.1 | 148 | 0.57 | 172 |
| WSVault 레벨 2 | 14.3 | 1.7 | 160 | 0.70 | 254 |
| WSVault 레벨 3 | 4.60 | 8.8 | 274 | 0.83 | 283 |
| WSVault 레벨 4 | 3.67 | 28.6 | 301 | 0.79 | 241 |
| WSVault 레벨 5 | 3.67 | 32.8 | 300 | 0.88 | 241 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack whitebit_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o whitebit.wsvault
wsvault read --summary whitebit.wsvault
wsvault read whitebit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("whitebit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('whitebit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
