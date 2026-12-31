# BingX

아카이브와 옵션에서 쓰는 거래소 이름: `bingx` · 시장: 현물, USDT-M 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `SYM@trade` | trade |
| `SYM@bookTicker` | bbo |
| `SYM@depthN` | orderbook (스냅샷) |
| `SYM@ticker` | ticker |
| `SYM@markPrice` | derivative |
| `SYM@kline_*` | candle |
| `SYM@lastPrice`, `ping`, 응답 | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bingx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기는 gzip을 푼 JSON `{"code","dataType":"SYM@kind","data"}`을 저장합니다. 시장은 파일 이름에서 정해집니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` / `t` / `T` | price / base_qty / trade_id / event_ts_us |
| `m` (매수자가 메이커) | 무기한은 side, 현물은 0 |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c`, `L`, `B` `b`, `A` `a`, `h`, `l`, `v`, `q` | ticker 필드 |
| `o` | open_24h. `O`가 `E`보다 하루 앞일 때만 채우고, 아니면 `null` |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 무기한 `[{o,h,l,c,v,T}]`, 현물 `K{t,o,h,l,c,v,q,n}` | candle 필드 |

**bbo** (`SYM@bookTicker`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `b` / `B`, `a` / `A` | bid / ask |
| `u` | update_id |
| `T`, else `E` | event_ts_us |

**orderbook** (`SYM@depthN`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` `[price, qty]` | 스냅샷, depth_limit N |
| `ts`, else `timestamp` | event_ts_us |

**derivative** (`SYM@markPrice`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` | mark_px |
| `E` | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797432407603,"local_ts_us":1797432407603763,"m":{"code":0,"dataType":"ETH-USDT@trade","data":[{"t":"595044688","q":"0.02","p":"1344.92","T":1797432407415,"m":true,"s":"ETH-USDT"}]}}
```

```json
{"record_type":"trade","exchange":"bingx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407603763000,"event_ts_us":1797432407415000,"recv_seq":20,"sub_idx":0,"trade_id":"595044688","price":"1344.92","base_qty":"0.02","quote_qty":"26.8984","side":-1,"is_snapshot":false}
```

**무기한 · bbo**

```json
{"r":1797432407467,"local_ts_us":1797432407467962,"m":{"code":0,"dataType":"ETH-USDT@bookTicker","data":{"e":"bookTicker","u":370280499,"E":1797432407420,"T":1797432407311,"s":"ETH-USDT","b":"1344.92","B":"48.50","a":"1344.93","A":"375.13"}}}
```

```json
{"record_type":"bbo","exchange":"bingx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407467962000,"event_ts_us":1797432407311000,"recv_seq":9,"sub_idx":0,"bid_px":"1344.92","bid_qty":"48.50","ask_px":"1344.93","ask_qty":"375.13","mid_px":"1344.925","spread":"0.01","update_id":370280499}
```

**무기한 · orderbook**

```json
{"r":1797432407511,"local_ts_us":1797432407511071,"m":{"code":0,"dataType":"ETH-USDT@depth20@100ms","ts":1797432407465,"data":{"bids":[["1344.92","48.50"],["1344.90","0.20"],"… 18 more"],"asks":[["1344.93","375.13"],["1344.94","74.98"],"… 18 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"bingx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407511071000,"event_ts_us":1797432407465000,"recv_seq":11,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[["1344.92","48.50"],["1344.90","0.20"],"… 18 more"],"asks":[["1344.93","375.13"],["1344.94","74.98"],"… 18 more"]}
```

**무기한 · ticker**

```json
{"r":1797432407511,"local_ts_us":1797432407511222,"m":{"code":0,"dataType":"ETH-USDT@ticker","data":{"e":"24hTicker","E":1797432407465,"s":"ETH-USDT","p":"1.98","P":"0.15","c":"1344.92","L":"0.02","h":"1421.89","l":"1332.99","v":"287877.83","q":"397996853.28","o":"1342.94","O":1797432228790,"C":1797432407389,"A":"1345.40","a":"291.41","B":"1344.92","b":"48.50"}}}
```

```json
{"record_type":"ticker","exchange":"bingx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407511222000,"event_ts_us":1797432407465000,"recv_seq":12,"sub_idx":0,"last_px":"1344.92","last_qty":"0.02","bid_px":"1344.92","bid_qty":"48.50","ask_px":"1345.40","ask_qty":"291.41","high_24h":"1421.89","low_24h":"1332.99","vol_24h_base":"287877.83","turnover_24h_quote":"397996853.28","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1797432407589,"local_ts_us":1797432407589779,"m":{"code":0,"dataType":"BTC-USDT@markPrice","data":{"e":"markPriceUpdate","E":1797432407296,"s":"BTC-USDT","p":"43547.2"}}}
```

```json
{"record_type":"derivative","exchange":"bingx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797432407589779000,"event_ts_us":1797432407296000,"recv_seq":15,"sub_idx":0,"sub_event":"mark_funding","mark_px":"43547.2"}
```

**무기한 · candle**

```json
{"r":1797432407279,"local_ts_us":1797432407279106,"m":{"code":0,"dataType":"ETH-USDT@kline_1m","s":"ETH-USDT","data":[{"c":"1344.95","o":"1342.65","h":"1344.95","l":"1342.11","v":"122.47","T":1797432360000}]}}
```

```json
{"record_type":"candle","exchange":"bingx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407279106000,"event_ts_us":1797432407279106,"recv_seq":6,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1342.65","high":"1344.95","low":"1342.11","close":"1344.95","vol_base":"122.47"}
```

**현물 · trade**

```json
{"r":1797432408230,"local_ts_us":1797432408230115,"m":{"code":0,"data":{"E":1797432408189,"T":1797432408135,"e":"trade","m":true,"p":"1345.60","q":"0.25","s":"ETH-USDT","t":"241261002"},"dataType":"ETH-USDT@trade","success":true,"timestamp":1797432408189}}
```

```json
{"record_type":"trade","exchange":"bingx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432408230115000,"event_ts_us":1797432408135000,"recv_seq":18,"sub_idx":0,"trade_id":"241261002","price":"1345.60","base_qty":"0.25","quote_qty":"336.4","side":0,"is_snapshot":false}
```

**현물 · bbo**

```json
{"r":1797432407257,"local_ts_us":1797432407257248,"m":{"code":0,"data":{"A":"0.1278","B":"0.1989","E":1797432407216,"a":"1345.62","b":"1345.60","e":"bookTicker","s":"ETH-USDT"},"dataType":"ETH-USDT@bookTicker","success":true,"timestamp":1797432407216}}
```

```json
{"record_type":"bbo","exchange":"bingx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407257248000,"event_ts_us":1797432407216000,"recv_seq":4,"sub_idx":0,"bid_px":"1345.60","bid_qty":"0.1989","ask_px":"1345.62","ask_qty":"0.1278","mid_px":"1345.61","spread":"0.02"}
```

**현물 · orderbook**

```json
{"r":1797432407863,"local_ts_us":1797432407863664,"m":{"code":0,"data":{"asks":[["1346.23","7.2168"],["1346.22","12.3821"],"… 18 more"],"bids":[["1345.60","0.0007"],["1345.24","0.0071"],"… 18 more"],"lastUpdateId":22434002430},"dataType":"ETH-USDT@depth20","success":true,"timestamp":1797432407822}}
```

```json
{"record_type":"orderbook","exchange":"bingx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407863664000,"event_ts_us":1797432407822000,"recv_seq":11,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[["1345.60","0.0007"],["1345.24","0.0071"],"… 18 more"],"asks":[["1345.61","0.2961"],["1345.97","20.5465"],"… 18 more"]}
```

**현물 · ticker**

```json
{"r":1797432410092,"local_ts_us":1797432410092324,"m":{"code":0,"timestamp":1797432410050,"dataType":"ETH-USDT@ticker","data":{"e":"24hTicker","E":1797432410049,"s":"ETH-USDT","p":-44.19,"P":"-3.18%","o":1390.17,"h":1422.60,"l":1333.95,"c":1345.98,"v":18238.76,"q":25335188.35,"O":1797346010049,"C":1797432410049,"A":1345.63,"a":0.0003,"B":1345.62,"b":0.346}}}
```

```json
{"record_type":"ticker","exchange":"bingx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432410092324000,"event_ts_us":1797432410049000,"recv_seq":38,"sub_idx":0,"last_px":"1345.98","bid_px":"1345.62","bid_qty":"0.346","ask_px":"1345.63","ask_qty":"0.0003","open_24h":"1390.17","high_24h":"1422.60","low_24h":"1333.95","vol_24h_base":"18238.76","turnover_24h_quote":"25335188.35","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797432408199,"local_ts_us":1797432408199891,"m":{"code":0,"data":{"E":1797432408158,"K":{"T":1797432419999,"c":"1345.607","h":"1345.607","i":"1min","l":"1342.922","n":64,"o":"1343.3","q":"14197.906317","s":"ETH-USDT","t":1797432360000,"v":"10.564500000000000000"},"e":"kline","s":"ETH-USDT"},"dataType":"ETH-USDT@kline_1min","success":true,"timestamp":1797432408158}}
```

```json
{"record_type":"candle","exchange":"bingx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432408199891000,"event_ts_us":1797432408158000,"recv_seq":17,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1343.3","high":"1345.607","low":"1342.922","close":"1345.607","vol_base":"10.564500000000000000","turnover_quote":"14197.906317","trade_count":64}
```
<!-- /samples -->

## 알려진 한계

- 현물 체결 방향: 현물에서 `m`의 의미를 데이터로 확정할 수 없어 `side`는 0입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 내장 수집기는 무기한만 받습니다. 주소는 `wss://open-api-swap.bingx.com/swap-market`입니다. 메시지는 gzip으로 압축되어 옵니다.
- 거래소가 ping을 보내면 답해야 합니다. 수집기가 먼저 보내지는 않습니다.

| 채널 | 종목 |
|---|---|
| `@trade` | 거래 중인 계약 전부(1,310개, 연결 15개, 2026-12-29) |
| `@depth20@500ms` | BTC, ETH, SOL, XRP의 USDT 계약 |
| `@ticker`, `@kline_1m` | BTC-USDT |

- 문서에서 연결과 구독의 한도를 찾지 못했습니다. 수집기는 연결 하나에 100종목을 넣고, 구독은 0.05초, 새 연결은 1초 간격으로 보냅니다. 이 값은 저희가 정한 것입니다.
- `depth20`은 변경분이 아니라 매번 상위 20단계 전체입니다.

데이터에서 조심할 점:

- 무기한 `ticker`의 `o`는 24시간 전 가격이 아니라 1–3분 전 가격입니다. 그래서 `open_24h`를 비워 둡니다.
- 1분봉이 그 분의 체결과 맞은 비율은 38.17%뿐이었습니다(2026-12-24). 이 봉으로 체결이 빠졌는지 판단하지 마십시오.

## 과거 자료

- 무기한 봉: 1m, 3m, 5m, 15m, 30m, 1h, 4h, 1d, 1w, 1M이 있습니다. 한 번에 1,000개를 주며, 끝에서부터 거꾸로 받아 갑니다. WSVault는 2020-01-01부터 요청합니다.
- 응답에 종목 이름이 없습니다. 이름은 파일 이름으로만 알 수 있습니다.
- 현물 봉은 WSVault가 내려받지 않습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 26% | 13% | 100% | 12% | 3.4% | 2.9% | 2.9% | 8.9배 작음 |
| 호가창 | 19.6 MB | 22% | 10% | 100% | 9.9% | 4.4% | 3.7% | 3.7% | 5.9배 작음 |
| 체결 | 79.1 MB | 24% | 14% | 100% | 12% | 3.2% | 2.8% | 2.7% | 8.6배 작음 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 26.2 | 0.20 | 123 | 0.10 | 325 |
| Parquet zstd | 13.3 | 0.36 | 121 | 0.19 | 306 |
| WSVault 레벨 1 | 100 | 1.3 | 222 | 0.63 | 203 |
| WSVault 레벨 2 | 12.3 | 2.2 | 168 | 0.70 | 226 |
| WSVault 레벨 3 | 3.42 | 6.5 | 429 | 0.77 | 379 |
| WSVault 레벨 4 | 2.94 | 41.2 | 417 | 0.98 | 378 |
| WSVault 레벨 5 | 2.94 | 33.3 | 437 | 0.86 | 378 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack bingx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o bingx.wsvault
wsvault read --summary bingx.wsvault
wsvault read bingx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bingx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bingx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
