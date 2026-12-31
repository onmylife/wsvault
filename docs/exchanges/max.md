# MAX

아카이브와 옵션에서 쓰는 거래소 이름: `max` · 시장: 현물(`btctwd`, `btcusdt` → `BTC-TWD`, `BTC-USDT` 등)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `book` `snapshot` / `update` | orderbook (스냅샷 / 업데이트) |
| `trade` | trade (`snapshot`은 최근 체결, `is_snapshot`) |
| `ticker` | ticker |
| `kline` | candle |
| `subscribed` | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 10:00 UTC): 49,366행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"c","e","M",..,"T"}`: `c` 채널, `e` `snapshot`/`update`, `M` 시장, `T` ms.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `v` / `T` | price / base_qty / event_ts_us |
| `tr`: up → buy, down → sell (테이커) | side |
| 체결 ID 없음: `<T>_<메시지 안 순번>` | trade_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `fi` / `li` | seq_start / seq_end |
| `b` / `a` (수량 0은 그 가격 삭제) | 호가 레벨 |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `tk`: `C`, `O`, `H`, `L`, `v` | last_px, open_24h, high_24h, low_24h, vol_24h_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `k`: `ST` / `R` / `O`, `H`, `L`, `C` / `v` / `qv` / `x` | open_ts_us / interval / open, high, low, close / vol_base / turnover_quote / is_closed |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797440358308,"us":1797440358308345,"v":"max","c":"btc","m":{"c":"trade","M":"btctwd","e":"update","t":[{"p":"1422331.3","v":"0.005","T":1797440358246,"tr":"up","rpi":false}],"T":1797440358270}}
```

```json
{"record_type":"trade","exchange":"max","market_type":"spot","symbol":"BTC-TWD","raw_symbol":"btctwd","recv_ts_ns":1797440358308345000,"event_ts_us":1797440358246000,"recv_seq":25,"sub_idx":0,"trade_id":"1797440358246_0","price":"1422331.3","base_qty":"0.005","quote_qty":"7111.6565","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797440285817,"us":1797440285817341,"v":"max","c":"btc","m":{"c":"book","M":"btcusdt","e":"update","a":[["42975.7","0.0036"],["43238.09","0"]],"b":[],"T":1797440285778,"fi":335601,"li":335601,"v":1797410730835}}
```

```json
{"record_type":"orderbook","exchange":"max","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"btcusdt","recv_ts_ns":1797440285817341000,"event_ts_us":1797440285778000,"recv_seq":10,"sub_idx":0,"is_snapshot":false,"seq_start":335601,"seq_end":335601,"bids":[],"asks":[["42975.7","0.0036"],["43238.09","0"]]}
```

**현물 · ticker**

```json
{"r":1797440287422,"us":1797440287422944,"v":"max","c":"btc","m":{"c":"ticker","M":"btcusdt","e":"update","tk":{"M":"btcusdt","O":"45091.6","H":"45841.58","L":"42565.0","C":"42807.35","v":"14.7451","V":"14.7451"},"T":1797440287385}}
```

```json
{"record_type":"ticker","exchange":"max","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"btcusdt","recv_ts_ns":1797440287422944000,"event_ts_us":1797440287385000,"recv_seq":15,"sub_idx":0,"last_px":"42807.35","open_24h":"45091.6","high_24h":"45841.58","low_24h":"42565.0","vol_24h_base":"14.7451","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797588001086,"us":1797588001086623,"v":"max","c":"btc","m":{"c":"kline","M":"btcusdt","e":"update","T":1797588001042,"k":{"ST":1797587940000,"ET":1797587999999,"M":"btcusdt","R":"1m","O":"44400","H":"44400","L":"44400","C":"44400","v":"0","qv":"0","ti":158699435,"x":true}}}
```

```json
{"record_type":"candle","exchange":"max","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"btcusdt","recv_ts_ns":1797588001086623000,"event_ts_us":1797588001042000,"recv_seq":27,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797587940000000,"open":"44400","high":"44400","low":"44400","close":"44400","vol_base":"0","turnover_quote":"0","is_closed":true}
```
<!-- /samples -->

## 알려진 한계

- `tr`이 테이커 쪽이라는 것은 체결 직후 업데이트에서 잔량이 줄어든 쪽으로 확인했습니다(up → 매도호가 감소 849건, 매수호가 감소 0건; down → 매수호가 663건, 매도호가 0건). 1분 캔들 거래량은 그 분의 체결 합계와 같습니다(327분 중 248분).
- 체결 ID가 없어 `trade_id`는 `<T>_<순번>`이며, 같은 밀리초의 다른 메시지와 겹칠 수 있습니다. 티커에는 최우선 호가와 거래대금이 없어 `null`입니다. `rpi` 표시는 옮기지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 내장 수집기는 거래 중인 모든 종목의 체결을 받습니다. 호가(`depth` 20), 시세, 1분봉은 `btctwd`와 `btcusdt`만 받습니다.
- 구독 수 한도는 거래소 문서에서 찾지 못했습니다. 수집기는 연결 하나에 100종목, 요청 하나에 50종목까지 넣습니다. 2026-12-29에 94종목을 이렇게 받았습니다.
- 60초 동안 자료가 없으면 수집기가 연결을 다시 엽니다. 거래가 드문 종목의 연결은 거래소가 핑에 답하는 동안 30분까지 기다립니다.
- 호가는 구독 직후 한 번만 전체를 주고 그 뒤에는 바뀐 가격만 줍니다. 줄을 솎아 내면 호가를 다시 만들 수 없습니다.
- 체결 채널은 구독할 때마다 최근 체결 목록(`snapshot`)을 먼저 보냅니다. 다시 연결하면 이미 받은 체결이 또 올 수 있습니다.
- 체결 번호가 없으므로, 한 메시지 안에 시각·가격·수량이 같은 체결이 둘 있어도 하나로 합치지 마세요.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 23% | 14% | 100% | 15% | 4.0% | 3.0% | 3.0% | 7.7배 작음 |
| 호가창 | 93.9 MB | 23% | 14% | 100% | 15% | 4.0% | 2.9% | 2.9% | 7.8배 작음 |
| 체결 | 1.95 MB | 26% | 17% | 100% | 16% | 7.3% | 6.4% | 6.4% | 4.1배 작음 |
| 티커 | 3.21 MB | 14% | 7.9% | 100% | 6.9% | 1.7% | 1.3% | 1.3% | 11배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 22.7 | 0.27 | 155 | 0.10 | 304 |
| Parquet zstd | 13.9 | 0.45 | 154 | 0.19 | 330 |
| WSVault 레벨 1 | 100 | 1.4 | 255 | 0.91 | 204 |
| WSVault 레벨 2 | 14.7 | 2.3 | 174 | 0.98 | 219 |
| WSVault 레벨 3 | 4.05 | 6.8 | 468 | 0.92 | 394 |
| WSVault 레벨 4 | 2.96 | 38.4 | 340 | 0.98 | 279 |
| WSVault 레벨 5 | 2.96 | 38.6 | 336 | 0.77 | 279 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack max_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o max.wsvault
wsvault read --summary max.wsvault
wsvault read max.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("max.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('max.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
