# Crypto.com

아카이브와 옵션에서 쓰는 거래소 이름: `cryptocom` · 시장: 현물, 무기한(`-PERP`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade` | trade |
| `ticker` | ticker (무기한은 미결제약정 추가) |
| `book` | orderbook (스냅샷) |
| `candlestick` | candle |
| `mark`, `index`, `funding`, `estimatedfunding` | derivative |
| 하트비트, `result.channel`이 없는 응답 | 정규화 미변환 (원본 무손실 저장) |

## 수집 파일과 봉투(envelope)

- 파일 이름: `cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"id","method":"subscribe","result":{"channel","instrument_name","data"}}`. `id`가 1이면 최근 이력을 담은 구독 응답(`is_snapshot`), -1이면 푸시입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` / `s` / `d` / `t` | price / base_qty / side / trade_id / event_ts_us |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `a`, `b` `bs`, `k` `ks`, `h`, `l`, `v`, `vv` | last_px, 매수 호가, 매도 호가, 고가, 저가, vol_24h_base, turnover_24h_quote |
| `oi` | open_interest_base |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` / `u` | 호가 레벨 / seq |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `v` | 채널에 따라 mark_px / index_px / funding_rate / next_funding_rate |

**candle** (`candlestick`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `interval` | interval / interval_sec |
| `t` | open_ts_us |
| `o` / `h` / `l` / `c` | open / high / low / close |
| `v` | vol_base |
| `ut` | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797432408862,"local_ts_us":1797432408862762,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"BTCUSD-PERP","subscription":"trade.BTCUSD-PERP","channel":"trade","data":[{"d":"1797432408849347516","t":1797432408849,"p":"43530.0","q":"0.0336","s":"BUY","i":"BTCUSD-PERP","m":"4611686018810395530"}]}}}
```

```json
{"record_type":"trade","exchange":"cryptocom","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD-PERP","recv_ts_ns":1797432408862762000,"event_ts_us":1797432408849000,"recv_seq":21,"sub_idx":0,"trade_id":"1797432408849347516","price":"43530.0","base_qty":"0.0336","quote_qty":"1462.608","side":1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1797432408862,"local_ts_us":1797432408862732,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"ETHUSD-PERP","subscription":"book.ETHUSD-PERP.10","channel":"book","depth":10,"data":[{"asks":[["1344.27","0.7000","1"],["1344.33","0.5719","2"],"… 8 more"],"bids":[["1344.23","0.0001","1"],["1344.18","0.2015","2"],"… 8 more"],"t":1797432408803,"tt":1797432408791,"u":414656990334496,"cs":-159872817}]}}}
```

```json
{"record_type":"orderbook","exchange":"cryptocom","market_type":"perp","symbol":"ETH-USD","raw_symbol":"ETHUSD-PERP","recv_ts_ns":1797432408862732000,"event_ts_us":1797432408803000,"recv_seq":20,"sub_idx":0,"is_snapshot":true,"depth_limit":10,"seq_start":414656990334496,"seq_end":414656990334496,"bids":[["1344.23","0.0001"],["1344.18","0.2015"],"… 8 more"],"asks":[["1344.27","0.7000"],["1344.33","0.5719"],"… 8 more"]}
```

**무기한 · ticker**

```json
{"r":1797432408562,"local_ts_us":1797432408562518,"m":{"id":1,"method":"subscribe","code":0,"result":{"instrument_name":"BTCUSD-PERP","subscription":"ticker.BTCUSD-PERP","channel":"ticker","data":[{"h":"45820.3","l":"43220.4","a":"43532.0","c":"-0.0337","b":"43528.2","bs":"0.0138","k":"43529.2","ks":"0.0751","i":"BTCUSD-PERP","v":"5241.1504","vv":"232602692.73","oi":"6069.6128","t":1797432408537}]}}}
```

```json
{"record_type":"ticker","exchange":"cryptocom","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD-PERP","recv_ts_ns":1797432408562518000,"event_ts_us":1797432408537000,"recv_seq":4,"sub_idx":0,"last_px":"43532.0","bid_px":"43528.2","bid_qty":"0.0138","ask_px":"43529.2","ask_qty":"0.0751","high_24h":"45820.3","low_24h":"43220.4","vol_24h_base":"5241.1504","turnover_24h_quote":"232602692.73","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1797432408571,"local_ts_us":1797432408571188,"m":{"id":1,"method":"subscribe","code":0,"result":{"instrument_name":"BTCUSD-PERP","subscription":"mark.BTCUSD-PERP","channel":"mark","data":[{"v":"43514.7","t":1797432408000}]}}}
```

```json
{"record_type":"derivative","exchange":"cryptocom","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD-PERP","recv_ts_ns":1797432408571188000,"event_ts_us":1797432408000000,"recv_seq":10,"sub_idx":0,"sub_event":"mark_funding","mark_px":"43514.7"}
```

**무기한 · candle**

```json
{"r":1797432409073,"local_ts_us":1797432409073824,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"BTCUSD-PERP","subscription":"candlestick.1m.BTCUSD-PERP","channel":"candlestick","interval":"1m","data":[{"o":"43482.6","h":"43534.8","l":"43466.5","c":"43534.8","v":"8.5923","t":1797432360000,"ut":1797432408877}]}}}
```

```json
{"record_type":"candle","exchange":"cryptocom","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD-PERP","recv_ts_ns":1797432409073824000,"event_ts_us":1797432408877000,"recv_seq":29,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43482.6","high":"43534.8","low":"43466.5","close":"43534.8","vol_base":"8.5923"}
```

**현물 · trade**

```json
{"r":1797432409283,"local_ts_us":1797432409283315,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"BTC_USDT","subscription":"trade.BTC_USDT","channel":"trade","data":[{"d":"1797432409091934330","t":1797432409091,"p":"43577.33","q":"0.00005","s":"BUY","i":"BTC_USDT","m":"4611686018703357382"}]}}}
```

```json
{"record_type":"trade","exchange":"cryptocom","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1797432409283315000,"event_ts_us":1797432409091000,"recv_seq":24,"sub_idx":0,"trade_id":"1797432409091934330","price":"43577.33","base_qty":"0.00005","quote_qty":"2.1788665","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797432408290,"local_ts_us":1797432408290491,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"ETH_USDT","subscription":"book.ETH_USDT.10","channel":"book","depth":10,"data":[{"asks":[["1345.55","0.4177","2"],["1345.62","0.0009","1"],"… 8 more"],"bids":[["1345.54","0.3590","2"],["1345.47","0.0028","1"],"… 8 more"],"t":1797432408281,"tt":1797432408270,"u":414656985894272,"cs":933472064}]}}}
```

```json
{"record_type":"orderbook","exchange":"cryptocom","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432408290491000,"event_ts_us":1797432408281000,"recv_seq":12,"sub_idx":0,"is_snapshot":true,"depth_limit":10,"seq_start":414656985894272,"seq_end":414656985894272,"bids":[["1345.54","0.3590"],["1345.47","0.0028"],"… 8 more"],"asks":[["1345.55","0.4177"],["1345.62","0.0009"],"… 8 more"]}
```

**현물 · ticker**

```json
{"r":1797432407863,"local_ts_us":1797432407863125,"m":{"id":1,"method":"subscribe","code":0,"result":{"instrument_name":"ETH_USDT","subscription":"ticker.ETH_USDT","channel":"ticker","data":[{"h":"1423.08","l":"1333.30","a":"1345.74","c":"-0.0314","b":"1345.58","bs":"0.2070","k":"1345.59","ks":"0.4919","i":"ETH_USDT","v":"30544.7895","vv":"42390517.06","oi":"0","t":1797432407854}]}}}
```

```json
{"record_type":"ticker","exchange":"cryptocom","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432407863125000,"event_ts_us":1797432407854000,"recv_seq":2,"sub_idx":0,"last_px":"1345.74","bid_px":"1345.58","bid_qty":"0.2070","ask_px":"1345.59","ask_qty":"0.4919","high_24h":"1423.08","low_24h":"1333.30","vol_24h_base":"30544.7895","turnover_24h_quote":"42390517.06","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797432409086,"local_ts_us":1797432409086509,"m":{"id":-1,"method":"subscribe","code":0,"result":{"instrument_name":"ETH_USDT","subscription":"candlestick.1m.ETH_USDT","channel":"candlestick","interval":"1m","data":[{"o":"1343.35","h":"1345.82","l":"1342.65","c":"1345.82","v":"11.131","t":1797432360000,"ut":1797432408877}]}}}
```

```json
{"record_type":"candle","exchange":"cryptocom","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH_USDT","recv_ts_ns":1797432409086509000,"event_ts_us":1797432408877000,"recv_seq":23,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1343.35","high":"1345.82","low":"1342.65","close":"1345.82","vol_base":"11.131"}
```
<!-- /samples -->

## 알려진 한계

- 티커는 시가를 보내지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://stream.crypto.com/exchange/v1/market`입니다. 연결한 뒤 1초 기다렸다가 첫 요청을 보냅니다. 요청 한도는 1초에 100번입니다.
- 거래소가 `public/heartbeat`를 보내면 같은 `id`로 `public/respond-heartbeat`를 답해야 합니다.

| 시장 | 내장 수집기가 묻는 채널 |
|---|---|
| 거래 중인 현물 전부(516개) | `trade`, `book` 50단계, `ticker`, 1분 `candlestick` |
| 무기한 전부(408개) | 위의 네 가지와 `mark`, `funding` |

- 만기가 있는 선물은 받지 않습니다. `index`와 `estimatedfunding`은 읽을 수 있지만 묻지 않습니다.
- 연결 하나가 채널 400개까지 받고 그 이상은 거절했습니다(오류 40107 `EXCEED_MAX_SUBSCRIPTIONS`, 2026-12-27). 문서에는 이 수가 없습니다. 수집기는 연결 하나에 360개를 넣습니다.
- `book` 50단계는 500ms마다 오는 전체 호가창입니다. 앞 행이 없어도 읽을 수 있으므로, 수집기는 BTC_USDT와 BTCUSD-PERP만 모두 남기고 나머지는 1분에 하나로 줄입니다. `ticker`는 모든 종목을 10초에 하나만 남깁니다.
- 거래소가 연결을 하나씩 끊는 일이 가끔 있습니다. 다시 연결하면 됩니다.

데이터에서 조심할 점:

- 구독 응답에는 지난 체결이 들어 있습니다. 다시 연결할 때마다 또 오므로 `trade_id`로 중복을 지우십시오.
- 호가의 검사값 `cs`는 레코드에 옮기지 않습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 39% | 8.1% | 100% | 7.2% | 6.2% | 1.7% | 1.7% | 22배 작음 |
| 현물 호가창 | 61.5 MB | 40% | 6.9% | 100% | 6.1% | 6.1% | 1.6% | 1.6% | 25배 작음 |
| 현물 체결 | 1.24 MB | 18% | 10% | 100% | 9.4% | 4.1% | 3.6% | 3.6% | 4.9배 작음 |
| 현물 티커 | 3.24 MB | 31% | 11% | 100% | 11% | 5.0% | 2.7% | 2.7% | 12배 작음 |
| 현물 캔들 | 1.12 MB | 17% | 9.4% | 100% | 8.8% | 5.1% | 2.7% | 2.7% | 6.1배 작음 |
| **선물 모든 채널** | 67.1 MB | 24% | 8.1% | 100% | 7.4% | 3.6% | 1.2% | 1.2% | 19배 작음 |
| 선물 호가창 | 26.7 MB | 30% | 6.6% | 100% | 6.2% | 6.2% | 1.6% | 1.6% | 19배 작음 |
| 선물 티커 | 2.81 MB | 31% | 10% | 100% | 9.4% | 4.7% | 2.3% | 2.3% | 13배 작음 |
| 선물 펀딩·미결제약정 | 36.1 MB | 14% | 7.0% | 100% | 6.3% | 1.8% | 0.77% | 0.77% | 19배 작음 |
| 선물 캔들 | 1.06 MB | 16% | 8.5% | 100% | 7.7% | 4.3% | 2.2% | 2.2% | 7.5배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 26.1 | 0.23 | 120 | 0.06 | 333 |
| Parquet zstd | 5.41 | 0.17 | 121 | 0.06 | 339 |
| WSVault 레벨 1 | 67.1 | 0.84 | 154 | 1.7 | 140 |
| WSVault 레벨 2 | 4.81 | 2.2 | 127 | 1.8 | 138 |
| WSVault 레벨 3 | 4.18 | 7.8 | 229 | 1.9 | 234 |
| WSVault 레벨 4 | 1.16 | 16.9 | 495 | 2.5 | 407 |
| WSVault 레벨 5 | 1.14 | 43.0 | 486 | 2.1 | 404 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 15.9 | 0.19 | 128 | 0.07 | 340 |
| Parquet zstd | 5.45 | 0.23 | 124 | 0.08 | 330 |
| WSVault 레벨 1 | 67.1 | 1.1 | 229 | 1.6 | 204 |
| WSVault 레벨 2 | 4.99 | 1.9 | 210 | 1.6 | 223 |
| WSVault 레벨 3 | 2.44 | 9.4 | 459 | 2.1 | 381 |
| WSVault 레벨 4 | 0.83 | 35.6 | 375 | 1.8 | 301 |
| WSVault 레벨 5 | 0.83 | 33.6 | 372 | 1.6 | 301 |
<!-- /size-table -->

## 예제

```sh
wsvault pack cryptocom_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o cryptocom.wsvault
wsvault read --summary cryptocom.wsvault
wsvault read cryptocom.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("cryptocom.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('cryptocom.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
