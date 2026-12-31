# KuCoin

아카이브와 옵션에서 쓰는 거래소 이름: `kucoin` · 시장: 현물, USDT-M 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `/market/match`, `/contractMarket/execution` | trade |
| `/market/ticker`, `/contractMarket/tickerV2` | bbo |
| `/spotMarket/level2Depth5`, `50`, `/contractMarket/level2Depth5`, `50` | orderbook (스냅샷) |
| `/market/level2`, `/contractMarket/level2` | orderbook (업데이트) |
| `/market/snapshot`, `/contractMarket/snapshot` | ticker |
| `/contract/instrument` (`mark.index.price`, `funding.rate`) | derivative |
| `/market/candles`, `/contractMarket/limitCandle` | candle |
| `welcome`, `ack`, `pong` | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 80,000행 중 169행 정규화 미변환: `pong`.

## 수집 파일과 봉투(envelope)

- 파일 이름: `kucoin_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"topic","type":"message","subject","data"}`. `/contract…` 토픽은 무기한입니다. `XBTUSDTM`은 `BTC-USDT`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `size` / `side` / `tradeId` | price / base_qty (무기한: raw_contracts, × 계약 크기) / side / trade_id |

**bbo**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bestBid` / `bestBidPrice`, `bestBidSize`, `bestAsk…`, `sequence` | bid / ask / update_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks`, `changes`, `change` ("price,side,size") | 호가 레벨 (무기한은 × 계약 크기, 크기를 모르면 계약 수 `qty_contracts`) |
| `sequence`, `sequenceStart` / `sequenceEnd` | seq_start / seq_end |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `lastTradedPrice`, `buy`, `sell`, `open`, `high`, `low`, `vol`, `volValue` | ticker 필드 |
| 무기한 `lastPrice`, `price24HoursBefore`, `highPrice`, `lowPrice`, `volume`, `turnover` | ticker 필드 |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `[t, o, c, h, l, volume, turnover]` | OHLC, vol_base, turnover_quote |
| perp `[t, o, c, h, l, turnover, lots]` | vol_base = lots × size |

**derivative** (`/contract/instrument`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| subject `mark.index.price`: `markPrice` / `indexPrice` | mark_px / index_px |
| subject `funding.rate`: `fundingRate` | funding_rate |
| `timestamp` | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797432410042,"local_ts_us":1797432410042660,"m":{"topic":"/contractMarket/execution:XBTUSDTM","type":"message","subject":"match","sn":1962148859064,"data":{"symbol":"XBTUSDTM","sequence":1962148859064,"side":"buy","size":4,"price":"43562.5","takerOrderId":"522690842666762240","makerOrderId":"522690156768161793","tradeId":"1962148859064","ts":1797432410036000000}}}
```

```json
{"record_type":"trade","exchange":"kucoin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"XBTUSDTM","recv_ts_ns":1797432410042660000,"event_ts_us":1797432410036000,"recv_seq":28,"sub_idx":0,"trade_id":"1962148859064","price":"43562.5","base_qty":"0.004","quote_qty":"174.25","side":1,"is_snapshot":false,"raw_contracts":"4"}
```

**무기한 · bbo**

```json
{"r":1797432407948,"local_ts_us":1797432407948886,"m":{"topic":"/contractMarket/tickerV2:ETHUSDTM","type":"message","subject":"tickerV2","sn":1739200568880,"data":{"symbol":"ETHUSDTM","sequence":1739200568880,"bestBidSize":243,"bestBidPrice":"1344.88","bestAskPrice":"1344.89","bestAskSize":627,"ts":1797432407943000000}}}
```

```json
{"record_type":"bbo","exchange":"kucoin","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDTM","recv_ts_ns":1797432407948886000,"event_ts_us":1797432407943000,"recv_seq":10,"sub_idx":0,"bid_px":"1344.88","bid_qty":"2.43","ask_px":"1344.89","ask_qty":"6.27","mid_px":"1344.885","spread":"0.01","update_id":1739200568880}
```

**무기한 · orderbook**

```json
{"r":1797432407915,"local_ts_us":1797432407915671,"m":{"topic":"/contractMarket/level2:XBTUSDTM","type":"message","subject":"level2","sn":1751789611434,"data":{"sequence":1751789611434,"change":"43543.7,buy,4","timestamp":1797432407909}}}
```

```json
{"record_type":"orderbook","exchange":"kucoin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"XBTUSDTM","recv_ts_ns":1797432407915671000,"event_ts_us":1797432407909000,"recv_seq":7,"sub_idx":0,"is_snapshot":false,"seq_start":1751789611434,"seq_end":1751789611434,"bids":[["43543.7","0.004"]],"asks":[]}
```

**무기한 · ticker**

```json
{"r":1797432415016,"local_ts_us":1797432415016291,"m":{"topic":"/contractMarket/snapshot:XBTUSDTM","type":"message","subject":"snapshot.24h","id":"6b22a45fe898be0001b83dfb","data":{"fundingRate":0.000029,"highPrice":45857.7,"lastPrice":43570,"lowPrice":43242.0,"price24HoursBefore":45114.3,"priceChg":-1544.3,"priceChgPct":-0.0342,"symbol":"XBTUSDTM","ts":1797432415010522431,"turnover":170381851.3147,"volume":3829.64}}}
```

```json
{"record_type":"ticker","exchange":"kucoin","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"XBTUSDTM","recv_ts_ns":1797432415016291000,"event_ts_us":1797432415010522,"recv_seq":42,"sub_idx":0,"last_px":"43570","open_24h":"45114.3","high_24h":"45857.7","low_24h":"43242.0","vol_24h_base":"3829.64","turnover_24h_quote":"170381851.3147","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1797432410868,"local_ts_us":1797432410868926,"m":{"topic":"/contract/instrument:ETHUSDTM","type":"message","subject":"mark.index.price","data":{"markPrice":1345.24,"indexPrice":1345.86,"granularity":1000,"timestamp":1797432410000}}}
```

```json
{"record_type":"derivative","exchange":"kucoin","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDTM","recv_ts_ns":1797432410868926000,"event_ts_us":1797432410000000,"recv_seq":31,"sub_idx":0,"sub_event":"mark_funding","mark_px":"1345.24","index_px":"1345.86"}
```

**무기한 · candle**

```json
{"r":1797432412906,"local_ts_us":1797432412906280,"m":{"topic":"/contractMarket/limitCandle:ETHUSDTM_1min","type":"message","data":{"symbol":"ETHUSDTM","candles":["1797432360","1342.17","1345.27","1345.28","1342.17","15575.877","1160"],"time":1797432412893},"subject":"candle.stick"}}
```

```json
{"record_type":"candle","exchange":"kucoin","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDTM","recv_ts_ns":1797432412906280000,"event_ts_us":1797432412893000,"recv_seq":38,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1342.17","high":"1345.28","low":"1342.17","close":"1345.27","vol_base":"11.6","turnover_quote":"15575.877"}
```

**현물 · trade**

```json
{"r":1797432408907,"local_ts_us":1797432408907809,"m":{"topic":"/market/match:ETH-USDT","type":"message","subject":"trade.l3match","data":{"makerOrderId":"6b22a457e182960007fc6a0a","price":"1345.54","sequence":"23972649430435840","side":"buy","size":"0.065","symbol":"ETH-USDT","takerOrderId":"522690837889466370","time":"1797432408881000000","tradeId":"23972649430435840","type":"match"}}}
```

```json
{"record_type":"trade","exchange":"kucoin","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432408907809000,"event_ts_us":1797432408881000,"recv_seq":24,"sub_idx":0,"trade_id":"23972649430435840","price":"1345.54","base_qty":"0.065","quote_qty":"87.4601","side":1,"is_snapshot":false}
```

**현물 · bbo**

```json
{"r":1797432408028,"local_ts_us":1797432408028975,"m":{"topic":"/market/ticker:ETH-USDT","type":"message","subject":"trade.ticker","data":{"bestAsk":"1345.54","bestAskSize":"3.5901551","bestBid":"1345.53","bestBidSize":"2.6992162","price":"1345.15","sequence":"25114568205","size":"0.008","time":1797432407029}}}
```

```json
{"record_type":"bbo","exchange":"kucoin","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432408028975000,"event_ts_us":1797432407029000,"recv_seq":15,"sub_idx":0,"bid_px":"1345.53","bid_qty":"2.6992162","ask_px":"1345.54","ask_qty":"3.5901551","mid_px":"1345.535","spread":"0.01","update_id":25114568205}
```

**현물 · orderbook**

```json
{"r":1797432407964,"local_ts_us":1797432407964881,"m":{"topic":"/market/level2:ETH-USDT","type":"message","subject":"trade.l2update","data":{"changes":{"asks":[],"bids":[["672.18","0","25114568193"]]},"sequenceEnd":25114568193,"sequenceStart":25114568193,"symbol":"ETH-USDT","time":1797432407959}}}
```

```json
{"record_type":"orderbook","exchange":"kucoin","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407964881000,"event_ts_us":1797432407959000,"recv_seq":7,"sub_idx":0,"is_snapshot":false,"seq_start":25114568193,"seq_end":25114568193,"bids":[["672.18","0"]],"asks":[]}
```

**현물 · ticker**

```json
{"r":1797432410064,"local_ts_us":1797432410064815,"m":{"topic":"/market/snapshot:ETH-USDT","type":"message","subject":"trade.snapshot","data":{"sequence":"25114569423","data":{"symbol":"ETH-USDT","symbolCode":"ETH-USDT","buy":1345.69,"bidSize":1.2204565,"sell":1345.7,"askSize":0.017,"low":1330,"high":1422.37,"open":1390.07,"lastTradedPrice":1345.62,"marketChange1h":{"low":1330,"high":1372.02,"open":1368.17,"changeRate":-0.0164,"changePrice":-22.55,"vol":7281.1280072,"volValue":9821473.87962226},"marketChange4h":{"low":1330,"high":1382.25,"open":1364.67,"changeRate":-0.0139,"changePrice":-19.05,"vol":12365.13569122,"volValue":16804007.3338194628},"marketChange24h":{"low":1330,"high":1422.37,"open":1390.07,"changeRate":-0.0319,"changePrice":-44.45,"vol":52106.89147494,"volValue":72148419.8946728422},"changeRate":-0.0319,"changePrice":-44.45,"datetime":1797432410036,"vol":52106.89147494,"volValue":72148419.8946728422,"close":1345.62,"lastSize":0.7431518,"baseCurrency":"ETH","quoteCurrency":"USDT","trading":true,"sort":100,"board":1,"mark":0,"market":"USDS","markets":["USDS","Majors","Layer1"],"averagePrice":1394.689909,"takerFeeRate":0.001,"makerFeeRate":0.001,"takerCoefficient":1.0000,"makerCoefficient":1.0000,"siteTypes":["global"],"sequence":"25114569423","marginTrade":true}}}}
```

```json
{"record_type":"ticker","exchange":"kucoin","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432410064815000,"event_ts_us":1797432410036000,"recv_seq":32,"sub_idx":0,"last_px":"1345.62","last_qty":"0.7431518","bid_px":"1345.69","bid_qty":"1.2204565","ask_px":"1345.7","ask_qty":"0.017","open_24h":"1390.07","high_24h":"1422.37","low_24h":"1330","vol_24h_base":"52106.89147494","turnover_24h_quote":"72148419.8946728422","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797432412920,"local_ts_us":1797432412920008,"m":{"topic":"/market/candles:BTC-USDT_1min","type":"message","subject":"trade.candles.update","data":{"symbol":"BTC-USDT","candles":["1797432360","43522.9","43580","43580","43509.9","2.9174396","127006.59390229"],"time":1797432412909700759}}}
```

```json
{"record_type":"candle","exchange":"kucoin","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1797432412920008000,"event_ts_us":1797432412909700,"recv_seq":39,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43522.9","high":"43580","low":"43509.9","close":"43580","vol_base":"2.9174396","turnover_quote":"127006.59390229"}
```
<!-- /samples -->

## 알려진 한계

- 확인된 계약 크기: `XBTUSDTM` 0.001, `ETHUSDTM` 0.01.
- 그 밖의 계약은 크기를 추측하지 않습니다. 체결은 `raw_contracts`만 있고 `level2Depth` 호가창은 계약 수로 줍니다. `tickerV2`, `limitCandle`, `/contractMarket/level2`는 레코드를 만들지 않습니다(`rows_bad`로 집계). 원본은 모두 남습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 정해진 WebSocket 주소가 없습니다. 접속할 때마다 `/api/v1/bullet-public`에 POST로 요청해 주소와 임시 토큰을 받습니다.
- 내장 수집기는 모든 현물의 `/market/match`와 모든 무기한의 `/contractMarket/execution`을 구독합니다.
- 호가창(`level2Depth50`)은 BTC·ETH·SOL·XRP만 받습니다. 티커, 봉, 마크 가격은 BTC만 받습니다.
- 연결 하나에 심볼 200개를 넣고, 토픽을 하나씩 0.12초 간격으로 구독합니다.
- 문서에 적힌 제한: 연결은 주소당 800개, 메시지는 10초에 100개, 현물 토픽은 연결당 400개.
- 75초 동안 아무것도 오지 않으면 죽은 연결로 보고 다시 접속합니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 무기한 메시지의 `sn`은 시각이 아니라 순번입니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주(현물과 무기한).
- 요청을 0.35초 간격으로 보내면 429가 옵니다. wsvault는 0.7초 간격으로 보냅니다.
- 응답 안에 심볼이 없습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 17% | 4.4% | 100% | 4.0% | 1.7% | 1.3% | 1.3% | 13배 작음 |
| 현물 호가창 | 84.4 MB | 14% | 2.8% | 100% | 2.5% | 1.0% | 0.77% | 0.77% | 18배 작음 |
| 현물 체결 | 12.5 MB | 20% | 12% | 100% | 12% | 5.9% | 4.5% | 4.5% | 4.6배 작음 |
| 현물 최우선 호가 | 2.65 MB | 12% | 5.3% | 100% | 4.9% | 2.0% | 1.7% | 1.7% | 6.7배 작음 |
| **선물 모든 채널** | 100.0 MB | 16% | 7.1% | 100% | 7.0% | 2.3% | 1.7% | 1.7% | 9.7배 작음 |
| 선물 호가창 | 61.5 MB | 12% | 3.7% | 100% | 3.6% | 1.1% | 0.86% | 0.86% | 14배 작음 |
| 선물 체결 | 30.4 MB | 22% | 13% | 100% | 13% | 4.3% | 3.4% | 3.4% | 6.5배 작음 |
| 선물 최우선 호가 | 7.74 MB | 12% | 5.9% | 100% | 5.8% | 1.6% | 1.3% | 1.3% | 9.1배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 16.7 | 0.10 | 122 | 0.04 | 250 |
| Parquet zstd | 4.39 | 0.14 | 121 | 0.04 | 283 |
| WSVault 레벨 1 | 100.0 | 0.79 | 277 | 0.45 | 204 |
| WSVault 레벨 2 | 4.01 | 1.5 | 200 | 0.54 | 220 |
| WSVault 레벨 3 | 1.72 | 6.0 | 510 | 0.77 | 440 |
| WSVault 레벨 4 | 1.30 | 58.9 | 479 | 0.74 | 437 |
| WSVault 레벨 5 | 1.30 | 56.5 | 475 | 1.00 | 437 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 16.4 | 0.14 | 121 | 0.06 | 314 |
| Parquet zstd | 7.10 | 0.20 | 122 | 0.08 | 301 |
| WSVault 레벨 1 | 100 | 1.1 | 266 | 0.42 | 204 |
| WSVault 레벨 2 | 6.97 | 2.0 | 202 | 0.61 | 223 |
| WSVault 레벨 3 | 2.27 | 7.5 | 448 | 0.88 | 354 |
| WSVault 레벨 4 | 1.69 | 57.2 | 485 | 0.92 | 425 |
| WSVault 레벨 5 | 1.69 | 58.2 | 484 | 0.79 | 425 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack kucoin_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o kucoin.wsvault
wsvault read --summary kucoin.wsvault
wsvault read kucoin.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("kucoin.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('kucoin.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
