# Bitget

아카이브와 옵션에서 쓰는 거래소 이름: `bitget` · 시장: 현물, USDT-M 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade` | trade |
| `books1` | bbo |
| `books5`, `books15` | orderbook (스냅샷) |
| `books` | orderbook (스냅샷 / 업데이트) |
| `ticker` | ticker (무기한은 derivative와 미결제약정 추가) |
| `candle*` | candle |
| 구독 응답, `pong` | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bitget_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"action","arg":{"instType","channel","instId"},"data":[..],"ts"}`. `instType`이 `SPOT`이면 현물, 그 외는 무기한입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `size` / `side` / `tradeId` / `ts` | price / base_qty / side / trade_id / event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` | 호가 레벨 |
| `seq` / `pseq` | seq_start, seq_end / seq_prev |
| `checksum` (`books`만) | checksum |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastPr`, `bidPr` `bidSz`, `askPr` `askSz`, `open24h`, `high24h`, `low24h` | ticker 필드 |
| `baseVolume` / `quoteVolume` | vol_24h_base / turnover_24h_quote |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `markPrice` / `indexPrice` / `fundingRate` / `nextFundingTime` | mark_funding 필드 |
| `holdingAmount` | open_interest_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[ts, o, h, l, c, baseVol, quoteVol]` | open_ts_us, OHLC, vol_base, turnover_quote |

**bbo** (`books1`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids[0]` / `asks[0]` `[price, size]` | bid / ask (0이면 그쪽 `null`) |
| `seq` | update_id |
| `ts` | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797432407944,"local_ts_us":1797432407944529,"m":{"action":"update","arg":{"instType":"USDT-FUTURES","channel":"trade","instId":"ETHUSDT"},"data":[{"ts":"1797432407924","price":"1344.66","size":"1.6","side":"buy","tradeId":"1517106966288908288"}],"ts":1797432407925}}
```

```json
{"record_type":"trade","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407944529000,"event_ts_us":1797432407924000,"recv_seq":42,"sub_idx":0,"trade_id":"1517106966288908288","price":"1344.66","base_qty":"1.6","quote_qty":"2151.456","side":1,"is_snapshot":false}
```

**무기한 · bbo**

```json
{"r":1797432407239,"local_ts_us":1797432407239712,"m":{"action":"snapshot","arg":{"instType":"USDT-FUTURES","channel":"books1","instId":"ETHUSDT"},"data":[{"asks":[["1344.77","50.8"]],"bids":[["1344.76","0.2"]],"ts":"1797432407190","seq":1145275636768,"pseq":0}],"ts":1797432407191}}
```

```json
{"record_type":"bbo","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407239712000,"event_ts_us":1797432407190000,"recv_seq":15,"sub_idx":0,"bid_px":"1344.76","bid_qty":"0.2","ask_px":"1344.77","ask_qty":"50.8","mid_px":"1344.765","spread":"0.01","update_id":1145275636768}
```

**무기한 · orderbook**

```json
{"r":1797432407416,"local_ts_us":1797432407416395,"m":{"action":"snapshot","arg":{"instType":"USDT-FUTURES","channel":"books5","instId":"ETHUSDT"},"data":[{"asks":[["1344.66","67.29"],["1344.67","0.15"],"… 3 more"],"bids":[["1344.65","6.5"],["1344.61","0.02"],"… 3 more"],"ts":"1797432407400","seq":1145275648147,"pseq":0}],"ts":1797432407401}}
```

```json
{"record_type":"orderbook","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407416395000,"event_ts_us":1797432407400000,"recv_seq":37,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"seq_start":1145275648147,"seq_end":1145275648147,"bids":[["1344.65","6.5"],["1344.61","0.02"],"… 3 more"],"asks":[["1344.66","67.29"],["1344.67","0.15"],"… 3 more"]}
```

**무기한 · ticker**

```json
{"r":1797432407273,"local_ts_us":1797432407273605,"m":{"action":"snapshot","arg":{"instType":"USDT-FUTURES","channel":"ticker","instId":"ETHUSDT"},"data":[{"instId":"ETHUSDT","lastPr":"1344.74","bidPr":"1344.59","askPr":"1344.6","bidSz":"92.44","askSz":"0.02","open24h":"1390.70","high24h":"1422.37","low24h":"1332.49","change24h":"-0.03305","fundingRate":"0.000057","nextFundingTime":"1797436800000","markPrice":"1344.51","indexPrice":"1345.4741304347826087","holdingAmount":"761337.70000000415","baseVolume":"774621.72","quoteVolume":"1070291676.9217","openUtc":"1380.40","symbolType":"1","symbol":"ETHUSDT","ts":"1797432407231"}],"ts":1797432407232}}
```

```json
{"record_type":"ticker","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407273605000,"event_ts_us":1797432407231000,"recv_seq":25,"sub_idx":0,"last_px":"1344.74","bid_px":"1344.59","bid_qty":"92.44","ask_px":"1344.6","ask_qty":"0.02","open_24h":"1390.70","high_24h":"1422.37","low_24h":"1332.49","vol_24h_base":"774621.72","turnover_24h_quote":"1070291676.9217","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1797432407273,"local_ts_us":1797432407273605,"m":{"action":"snapshot","arg":{"instType":"USDT-FUTURES","channel":"ticker","instId":"ETHUSDT"},"data":[{"instId":"ETHUSDT","lastPr":"1344.74","bidPr":"1344.59","askPr":"1344.6","bidSz":"92.44","askSz":"0.02","open24h":"1390.70","high24h":"1422.37","low24h":"1332.49","change24h":"-0.03305","fundingRate":"0.000057","nextFundingTime":"1797436800000","markPrice":"1344.51","indexPrice":"1345.4741304347826087","holdingAmount":"761337.70000000415","baseVolume":"774621.72","quoteVolume":"1070291676.9217","openUtc":"1380.40","symbolType":"1","symbol":"ETHUSDT","ts":"1797432407231"}],"ts":1797432407232}}
```

```json
{"record_type":"derivative","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407273605000,"event_ts_us":1797432407231000,"recv_seq":25,"sub_idx":0,"sub_event":"mark_funding","mark_px":"1344.51","index_px":"1345.4741304347826087","funding_rate":"0.000057","next_funding_ts_us":1797436800000000}
```

**무기한 · candle**

```json
{"r":1797432411049,"local_ts_us":1797432411049623,"m":{"action":"update","arg":{"instType":"USDT-FUTURES","channel":"candle1m","instId":"ETHUSDT"},"data":[["1797432360000","1342.29","1345.13","1341.91","1344.97","235.7","316743.4385","316743.4385"]],"ts":1797432411014}}
```

```json
{"record_type":"candle","exchange":"bitget","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432411049623000,"event_ts_us":1797432411049623,"recv_seq":49,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1342.29","high":"1345.13","low":"1341.91","close":"1344.97","vol_base":"235.7","turnover_quote":"316743.4385"}
```

**현물 · trade**

```json
{"r":1797432407759,"local_ts_us":1797432407759042,"m":{"action":"update","arg":{"instType":"SPOT","channel":"trade","instId":"ETHUSDT"},"data":[{"ts":"1797432407743","price":"1345.6","size":"0.0089","side":"buy","tradeId":"1517106965529772032"}],"ts":1797432407743}}
```

```json
{"record_type":"trade","exchange":"bitget","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407759042000,"event_ts_us":1797432407743000,"recv_seq":42,"sub_idx":0,"trade_id":"1517106965529772032","price":"1345.6","base_qty":"0.0089","quote_qty":"11.97584","side":1,"is_snapshot":false}
```

**현물 · bbo**

```json
{"r":1797432407025,"local_ts_us":1797432407025106,"m":{"action":"snapshot","arg":{"instType":"SPOT","channel":"books1","instId":"ETHUSDT"},"data":[{"asks":[["1345.73","4.8236"]],"bids":[["1345.72","1.0857"]],"ts":"1797432407010","seq":1425171838984,"pseq":0}],"ts":1797432407010}}
```

```json
{"record_type":"bbo","exchange":"bitget","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407025106000,"event_ts_us":1797432407010000,"recv_seq":26,"sub_idx":0,"bid_px":"1345.72","bid_qty":"1.0857","ask_px":"1345.73","ask_qty":"4.8236","mid_px":"1345.725","spread":"0.01","update_id":1425171838984}
```

**현물 · orderbook**

```json
{"r":1797432407012,"local_ts_us":1797432407012427,"m":{"action":"snapshot","arg":{"instType":"SPOT","channel":"books5","instId":"ETHUSDT"},"data":[{"asks":[["1345.62","0.8191"],["1345.63","90.7137"],"… 3 more"],"bids":[["1345.61","15.1462"],["1345.6","0.3229"],"… 3 more"],"ts":"1797432407000","seq":1425171837015,"pseq":0}],"ts":1797432407000}}
```

```json
{"record_type":"orderbook","exchange":"bitget","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407012427000,"event_ts_us":1797432407000000,"recv_seq":25,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"seq_start":1425171837015,"seq_end":1425171837015,"bids":[["1345.61","15.1462"],["1345.6","0.3229"],"… 3 more"],"asks":[["1345.62","0.8191"],["1345.63","90.7137"],"… 3 more"]}
```

**현물 · ticker**

```json
{"r":1797432407769,"local_ts_us":1797432407769014,"m":{"action":"snapshot","arg":{"instType":"SPOT","channel":"ticker","instId":"ETHUSDT"},"data":[{"instId":"ETHUSDT","lastPr":"1345.6","open24h":"1385.22","high24h":"1423","low24h":"1333.73","change24h":"-0.03295","bidPr":"1345.59","askPr":"1345.6","bidSz":"1.0857","askSz":"80.329","baseVolume":"140160.9006","quoteVolume":"194108398.3974","openUtc":"1381.19","changeUtc24h":"-0.02627","ts":"1797432407748"}],"ts":1797432407753}}
```

```json
{"record_type":"ticker","exchange":"bitget","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432407769014000,"event_ts_us":1797432407748000,"recv_seq":44,"sub_idx":0,"last_px":"1345.6","bid_px":"1345.59","bid_qty":"1.0857","ask_px":"1345.6","ask_qty":"80.329","open_24h":"1385.22","high_24h":"1423","low_24h":"1333.73","vol_24h_base":"140160.9006","turnover_24h_quote":"194108398.3974","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797432409512,"local_ts_us":1797432409512902,"m":{"action":"update","arg":{"instType":"SPOT","channel":"candle1m","instId":"ETHUSDT"},"data":[["1797432360000","1343.31","1345.75","1342.97","1345.72","130.8775","175999.08885","175999.08885"]],"ts":1797432409492}}
```

```json
{"record_type":"candle","exchange":"bitget","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432409512902000,"event_ts_us":1797432409512902,"recv_seq":48,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1343.31","high":"1345.75","low":"1342.97","close":"1345.72","vol_base":"130.8775","turnover_quote":"175999.08885"}
```
<!-- /samples -->

## 알려진 한계

- 코인 마진(`BTCUSD`) 계약은 지원하지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws.bitget.com/v2/ws/public`입니다. 내장 수집기는 거래 중인 모든 현물과 USDT 무기한의 `trade`를 구독합니다.
- `books15`와 `ticker`는 BTC·ETH·SOL·XRPUSDT만, `candle1m`은 무기한 BTCUSDT만 받습니다. 모든 심볼로 넓히면 `books15`는 초당 약 12,000행, `ticker`는 초당 약 17,000행이 됩니다(2026-12-28).
- 연결 하나에 심볼 100개, 구독 요청 하나에 40개를 넣고 연결은 1초 간격으로 엽니다.
- 문서에 적힌 제한: 채널은 연결당 1,000개(50개 미만 권장), 구독 요청은 시간당 240번, 요청 하나는 4,096바이트, 연결은 주소당 100개.
- 연결을 유지하려면 글자 그대로 `ping`을 보냅니다. 거래가 드문 심볼만 모인 연결은 오래 조용할 수 있습니다. `pong`이 오면 살아 있는 연결입니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- UTC 18:00과 21:00에 여러 거래소의 연결이 같은 순간에 끊기는 일을 이틀 연속 보았습니다(2026-12-28, 29). 대개 1~2초 안에 다시 붙습니다.
- 심볼에 한자가 들어 있는 것도 있습니다(`哈基米USDT`). 이 심볼은 봉 요청에 `invalid symbol`로 답했습니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월(현물과 무기한). 한 번에 200개씩 옵니다.
- 요청을 0.35초 간격으로 보내면 거절 표시 없이 연결이 끊깁니다. wsvault는 0.5초 간격으로 보냅니다.
- 현물 일봉은 16:00 UTC에 시작하고, 무기한 일봉은 00:00 UTC에 시작하는 것으로 받습니다. 둘을 날짜로 맞대면 안 됩니다.
- 거래소에 지난 체결을 내려받는 화면이 있습니다. 자동으로 받을 수 있는지는 확인 안 됨.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 18% | 8.2% | 100% | 8.5% | 3.5% | 2.6% | 2.6% | 7.0배 작음 |
| 현물 호가창 | 63.1 MB | 16% | 7.1% | 100% | 7.0% | 2.7% | 2.1% | 2.1% | 7.4배 작음 |
| 현물 체결 | 23.2 MB | 20% | 11% | 100% | 11% | 4.3% | 3.7% | 3.7% | 5.3배 작음 |
| 현물 티커 | 13.2 MB | 13% | 6.6% | 100% | 6.0% | 2.1% | 1.7% | 1.7% | 7.8배 작음 |
| **선물 모든 채널** | 100.0 MB | 18% | 8.3% | 100% | 8.5% | 3.1% | 2.5% | 2.5% | 7.1배 작음 |
| 선물 호가창 | 38.6 MB | 18% | 8.8% | 100% | 8.8% | 3.4% | 2.6% | 2.6% | 7.0배 작음 |
| 선물 체결 | 30.8 MB | 17% | 9.9% | 100% | 9.8% | 3.8% | 3.3% | 3.3% | 5.2배 작음 |
| 선물 티커 | 30.3 MB | 11% | 4.4% | 100% | 3.9% | 1.2% | 0.93% | 0.93% | 12배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 18.1 | 0.12 | 123 | 0.04 | 281 |
| Parquet zstd | 8.24 | 0.18 | 128 | 0.06 | 274 |
| WSVault 레벨 1 | 100 | 0.67 | 227 | 0.46 | 203 |
| WSVault 레벨 2 | 8.47 | 1.3 | 241 | 0.45 | 224 |
| WSVault 레벨 3 | 3.48 | 5.8 | 533 | 0.77 | 448 |
| WSVault 레벨 4 | 2.60 | 13.8 | 388 | 0.77 | 275 |
| WSVault 레벨 5 | 2.55 | 64.4 | 387 | 0.54 | 274 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 17.7 | 0.11 | 125 | 0.05 | 269 |
| Parquet zstd | 8.27 | 0.18 | 126 | 0.07 | 299 |
| WSVault 레벨 1 | 100 | 0.79 | 264 | 0.45 | 203 |
| WSVault 레벨 2 | 8.50 | 1.4 | 233 | 0.57 | 223 |
| WSVault 레벨 3 | 3.15 | 5.5 | 304 | 0.72 | 262 |
| WSVault 레벨 4 | 2.49 | 18.4 | 325 | 0.70 | 260 |
| WSVault 레벨 5 | 2.54 | 78.8 | 372 | 0.70 | 263 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack bitget_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitget.wsvault
wsvault read --summary bitget.wsvault
wsvault read bitget.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitget.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitget.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
