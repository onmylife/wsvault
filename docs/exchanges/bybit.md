# Bybit

아카이브와 옵션에서 쓰는 거래소 이름: `bybit` · 시장: 현물, 선형 무기한(USDT), 인버스 무기한(USD)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `publicTrade` | trade |
| `orderbook.1` | bbo |
| `orderbook.N` (N > 1) | orderbook (스냅샷 / 업데이트) |
| `tickers` | ticker (무기한은 derivative 추가) |
| `kline.*` | candle |
| `allLiquidation` | derivative (liquidation) |
| `op` / `success` 응답(`ping` 응답 포함) | 정규화 미변환 (원본 무손실 저장) |
| 인버스 호가창 | orderbook · `qty_quote` (USD) |
| 인버스 청산 | 정규화 미변환 |

인버스 호가 지원 이전 · 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 80,000행 중 15,497행 정규화 미변환: 인버스 `orderbook.50`(수량 USD) 15,432, `op: ping` 응답 65.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bybit_deriv_20261216T230000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"topic","type","ts","data"}`. 수집기 봉투의 `c` 필드가 행의 카테고리(`spot`, `linear`, `inverse`)를 알려 주므로 한 파일에 세 가지가 섞여도 됩니다. `c`가 없으면 파일 이름으로 시장을 정합니다.
- 선형 티커는 스냅샷 뒤에 바뀐 필드만 델타로 보냅니다. 리더가 심볼별로 합친 상태를 유지하므로, 읽기는 그 연결의 스냅샷부터 시작해야 합니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `v` | price / base_qty (인버스: `v`는 quote_qty와 raw_contracts) |
| `S` | side |
| `i` / `T` | trade_id / event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `b` / `a` | 호가 레벨 |
| `u` | seq_start / seq_end |
| `cts`, else `ts` | event_ts_us |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastPrice`, `bid1Price` `bid1Size`, `ask1Price` `ask1Size` | 최종가, 매수 호가, 매도 호가 |
| `prevPrice24h` / `highPrice24h` / `lowPrice24h` | 24시간 필드 |
| `volume24h` / `turnover24h` | vol_24h_base / turnover_24h_quote (인버스는 서로 바뀜) |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `markPrice` / `indexPrice` / `fundingRate` | mark_px / index_px / funding_rate |
| `nextFundingTime` / `fundingIntervalHour` | next_funding_ts_us / funding_interval_sec |
| `openInterest` / `openInterestValue` | open_interest_base / _quote (인버스는 서로 바뀜) |
| `allLiquidation` `S`, `p`, `v` | liq_side, liq_px, liq_base_qty |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `start` / OHLC / `volume` / `turnover` / `confirm` | open_ts_us / OHLC / vol_base / turnover_quote / is_closed |

**bbo** (`orderbook.1`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `data.s` | symbol |
| `b[0]` / `a[0]` `[price, size]` | bid / ask. 인버스는 수량이 USD라 qty `null` |
| `u` | update_id |
| `cts`, else `ts` | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · orderbook**

```json
{"topic":"orderbook.500.BTCUSDT","type":"delta","ts":1674024184777,"data":{"s":"BTCUSDT","b":[["20999.50","2.053"],["20998.50","0.333"],"… 4 more"],"a":[["21001.50","0"],["21002.00","1.200"],"… 4 more"],"u":77,"seq":576}}
```

```json
{"record_type":"orderbook","exchange":"bybit","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1674024184777000000,"event_ts_us":1674024184777000,"recv_seq":76,"sub_idx":0,"is_snapshot":false,"depth_limit":500,"seq_start":77,"seq_end":77,"bids":[["20999.50","2.053"],["20998.50","0.333"],"… 4 more"],"asks":[["21001.50","0"],["21002.00","1.200"],"… 4 more"]}
```

**무기한 · trade**

```json
{"r":1797462004895,"us":1797462004895842,"v":"bybit","c":"inverse","m":{"topic":"publicTrade.BTCUSD","type":"snapshot","ts":1797462004888,"data":[{"T":1797462004886,"s":"BTCUSD","S":"Buy","v":"500","p":"43813.50","L":"MinusTick","i":"4edeffa1-8d1f-564a-8b67-fc207d34e025","BT":false,"RPI":false,"seq":125131835517}]}}
```

```json
{"record_type":"trade","exchange":"bybit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD","recv_ts_ns":1797462004895842000,"event_ts_us":1797462004886000,"recv_seq":36,"sub_idx":0,"trade_id":"4edeffa1-8d1f-564a-8b67-fc207d34e025","price":"43813.50","quote_qty":"500","side":1,"is_snapshot":false,"raw_contracts":"500"}
```

**무기한 · ticker**

```json
{"r":1797462000320,"us":1797462000320078,"v":"bybit","c":"inverse","m":{"topic":"tickers.BTCUSD","type":"delta","data":{"symbol":"BTCUSD","ask1Price":"43823.10","ask1Size":"1500"},"cs":125131827727,"ts":1797462000285}}
```

```json
{"record_type":"ticker","exchange":"bybit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD","recv_ts_ns":1797462000320078000,"event_ts_us":1797462000285000,"recv_seq":22,"sub_idx":0,"bid_px":"43823.00","ask_px":"43823.10","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1797463386350,"us":1797463386350465,"v":"bybit","c":"linear","m":{"topic":"allLiquidation.BTCUSDT","type":"snapshot","ts":1797463386344,"data":[{"T":1797463386338,"s":"BTCUSDT","S":"Sell","v":"0.001","p":"44204.50"}]}}
```

```json
{"record_type":"derivative","exchange":"bybit","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797463386350465000,"event_ts_us":1797463386338000,"recv_seq":48,"sub_idx":0,"sub_event":"liquidation","liq_side":-1,"liq_px":"44204.50","liq_base_qty":"0.001"}
```

**무기한 · candle**

```json
{"r":1797462004359,"us":1797462004359793,"v":"bybit","c":"inverse","m":{"topic":"kline.1.BTCUSD","data":[{"start":1797462000000,"end":1797462059999,"interval":"1","open":"43819.7","close":"43826.5","high":"43826.5","low":"43819.7","volume":"382","turnover":"0.00871618","confirm":false,"timestamp":1797462004352}],"ts":1797462004352,"type":"snapshot"}}
```

```json
{"record_type":"candle","exchange":"bybit","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCUSD","recv_ts_ns":1797462004359793000,"event_ts_us":1797462004352000,"recv_seq":34,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797462000000000,"open":"43819.7","high":"43826.5","low":"43819.7","close":"43826.5","vol_base":"0.00871618","turnover_quote":"382","is_closed":false}
```

**현물 · trade**

```json
{"r":1797462000101,"us":1797462000101154,"v":"bybit","c":"spot","m":{"topic":"publicTrade.BTCUSDT","ts":1797462000029,"type":"snapshot","data":[{"i":"2290000001308150018","T":1797462000027,"p":"43918","v":"0.000003","S":"Sell","seq":121883218467,"s":"BTCUSDT","BT":false,"RPI":false}]}}
```

```json
{"record_type":"trade","exchange":"bybit","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797462000101154000,"event_ts_us":1797462000027000,"recv_seq":11,"sub_idx":0,"trade_id":"2290000001308150018","price":"43918","base_qty":"0.000003","quote_qty":"0.131754","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797462000100,"us":1797462000100997,"v":"bybit","c":"spot","m":{"topic":"orderbook.50.BTCUSDT","ts":1797462000000,"type":"delta","data":{"s":"BTCUSDT","b":[["43901.6","0.031924"],["43901.1","0"],"… 4 more"],"a":[["43922.1","0.091218"],["43923.1","0.022803"],"… 6 more"],"u":44447728,"seq":121883218385},"cts":1797461999998}}
```

```json
{"record_type":"orderbook","exchange":"bybit","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797462000100997000,"event_ts_us":1797461999998000,"recv_seq":8,"sub_idx":0,"is_snapshot":false,"depth_limit":50,"seq_start":44447728,"seq_end":44447728,"bids":[["43901.6","0.031924"],["43901.1","0"],"… 4 more"],"asks":[["43922.1","0.091218"],["43923.1","0.022803"],"… 6 more"]}
```

**현물 · ticker**

```json
{"r":1797462000211,"us":1797462000211533,"v":"bybit","c":"spot","m":{"topic":"tickers.BTCUSDT","ts":1797462000119,"type":"snapshot","cs":121883218793,"data":{"symbol":"BTCUSDT","lastPrice":"43915","highPrice24h":"45242.4","lowPrice24h":"42508.3","prevPrice24h":"45076.7","volume24h":"20287.80536","turnover24h":"890668828.3800506","price24hPcnt":"-0.0258","usdIndexPrice":""}}}
```

```json
{"record_type":"ticker","exchange":"bybit","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797462000211533000,"event_ts_us":1797462000119000,"recv_seq":17,"sub_idx":0,"last_px":"43915","open_24h":"45076.7","high_24h":"45242.4","low_24h":"42508.3","vol_24h_base":"20287.80536","turnover_24h_quote":"890668828.3800506","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797462000387,"us":1797462000387623,"v":"bybit","c":"spot","m":{"type":"snapshot","topic":"kline.1.BTCUSDT","data":[{"start":1797462000000,"end":1797462059999,"interval":"1","open":"43918","close":"43915","high":"43918","low":"43915","volume":"0.218683","turnover":"9603.8628192","confirm":false,"timestamp":1797462000381}],"ts":1797462000381}}
```

```json
{"record_type":"candle","exchange":"bybit","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797462000387623000,"event_ts_us":1797462000381000,"recv_seq":27,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797462000000000,"open":"43918","high":"43918","low":"43915","close":"43915","vol_base":"0.218683","turnover_quote":"9603.8628192","is_closed":false}
```

**무기한 · bbo**

```json
{"r":1797432406750,"local_ts_us":1797432406750055,"m":{"topic":"orderbook.1.ETHUSDT","ts":1797432406363,"type":"snapshot","data":{"s":"ETHUSDT","b":[["1344.59","97.02"]],"a":[["1344.6","1.25"]],"u":16333824,"seq":490383571413},"cts":1797432406360}}
```

```json
{"record_type":"bbo","exchange":"bybit","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432406750055000,"event_ts_us":1797432406360000,"recv_seq":1,"sub_idx":0,"bid_px":"1344.59","bid_qty":"97.02","ask_px":"1344.6","ask_qty":"1.25","mid_px":"1344.595","spread":"0.01","update_id":16333824}
```

**현물 · bbo**

```json
{"r":1797432406895,"local_ts_us":1797432406895961,"m":{"topic":"orderbook.1.ETHUSDT","ts":1797432406846,"type":"snapshot","data":{"s":"ETHUSDT","b":[["1345.36","5.51092"]],"a":[["1345.37","4.24059"]],"u":21697236,"seq":190726525185},"cts":1797432406841}}
```

```json
{"record_type":"bbo","exchange":"bybit","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ETHUSDT","recv_ts_ns":1797432406895961000,"event_ts_us":1797432406841000,"recv_seq":2,"sub_idx":0,"bid_px":"1345.36","bid_qty":"5.51092","ask_px":"1345.37","ask_qty":"4.24059","mid_px":"1345.365","spread":"0.01","update_id":21697236}
```
<!-- /samples -->

## 알려진 한계

- 인버스 티커의 매수·매도 수량은 null입니다. 인버스 호가창 수량은 USD(`qty_quote`)입니다.
- 월봉은 간격이 고정되지 않아 `interval_sec`가 null입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://stream.bybit.com/v5/public/` 뒤에 `linear`, `spot`, `inverse`를 붙입니다. 메시지 안에는 어느 쪽인지 나오지 않으므로 봉투의 `c`에 적습니다.
- 내장 수집기는 거래 중인 모든 linear·spot 심볼의 `publicTrade`를 구독합니다.
- 호가창은 BTC·ETH·SOL·XRPUSDT만 `orderbook.50`(스냅샷 뒤 변경분)을 받습니다. 나머지는 최우선 호가만 담긴 `orderbook.1`을 받아 심볼마다 1분에 한 번만 저장합니다.
- `tickers`와 `kline.1`은 BTC만 받습니다. 인버스는 `BTCUSD`를 받습니다.
- 청산은 전체를 한 번에 받는 토픽이 없습니다. 모든 linear·inverse 심볼의 `allLiquidation.{symbol}`을 하나씩 구독합니다.
- 연결 하나에 심볼 150개를 넣습니다. 문서에 적힌 제한: 구독 인자는 연결당 21,000자, spot은 요청 하나에 10개, 접속은 5분에 500번.
- 연결을 유지하려면 `{"op":"ping"}`을 보냅니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- UTC 18:00과 21:00에 여러 거래소의 연결이 같은 순간에 끊기는 일을 이틀 연속 보았습니다(2026-12-28, 29). 대개 1~2초 안에 다시 붙습니다.
- linear 티커는 처음에만 전체가 오고 그 뒤에는 바뀐 필드만 옵니다. 연결의 첫 메시지부터 읽어야 합니다.
- 체결 번호는 순서가 없는 값이라 정렬이나 누락 확인에 쓸 수 없습니다.
- 청산의 `S`가 `Buy`이면 롱 포지션이 청산된 것입니다. 가격은 체결 가격이 아니라 파산 가격입니다.
- 현물 1분봉의 시가는 그 분의 첫 체결이 아니라 앞 봉의 종가입니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 3분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월(현물과 linear). 한 번에 200개씩 받습니다. 문서에 적힌 제한은 5초에 600번입니다.
- 체결은 `public.bybit.com`에서 하루 한 파일로 받습니다(현물과 무기한).
- 호가창도 하루 한 파일로 있습니다. 200단계이고, 무기한은 200단계 파일이 없으면 500단계 파일을 씁니다.
- 펀딩비 이력은 한 번에 200개씩 옵니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 29% | 17% | 100% | 17% | 6.3% | 5.0% | 5.0% | 5.8배 작음 |
| 현물 호가창 | 74.4 MB | 29% | 18% | 100% | 18% | 6.7% | 5.5% | 5.5% | 5.3배 작음 |
| 현물 체결 | 20.1 MB | 20% | 12% | 100% | 12% | 3.5% | 3.0% | 3.0% | 6.9배 작음 |
| 현물 티커 | 1.79 MB | 17% | 9.7% | 100% | 9.1% | 3.7% | 2.9% | 2.9% | 5.7배 작음 |
| 현물 최우선 호가 | 3.18 MB | 33% | 19% | 100% | 19% | 7.2% | 5.6% | 5.6% | 5.9배 작음 |
| **선물 모든 채널** | 100.0 MB | 33% | 19% | 100% | 19% | 9.5% | 8.1% | 8.0% | 4.1배 작음 |
| 선물 호가창 | 41.6 MB | 32% | 18% | 100% | 18% | 6.9% | 5.8% | 5.8% | 5.5배 작음 |
| 선물 체결 | 54.2 MB | 30% | 18% | 100% | 18% | 12% | 9.9% | 9.9% | 3.0배 작음 |
| 선물 티커 | 2.14 MB | 23% | 14% | 100% | 12% | 4.2% | 3.5% | 3.5% | 6.6배 작음 |
| 선물 최우선 호가 | 1.76 MB | 32% | 20% | 100% | 20% | 8.8% | 6.9% | 6.9% | 4.7배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 29.0 | 0.25 | 176 | 0.08 | 338 |
| Parquet zstd | 16.9 | 0.43 | 174 | 0.17 | 338 |
| WSVault 레벨 1 | 100 | 1.1 | 273 | 0.58 | 205 |
| WSVault 레벨 2 | 17.0 | 2.3 | 246 | 0.79 | 221 |
| WSVault 레벨 3 | 6.30 | 7.8 | 506 | 0.91 | 415 |
| WSVault 레벨 4 | 5.00 | 24.1 | 409 | 1.1 | 277 |
| WSVault 레벨 5 | 4.96 | 110.5 | 433 | 1.00 | 273 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 32.9 | 0.27 | 141 | 0.08 | 338 |
| Parquet zstd | 19.0 | 0.45 | 127 | 0.16 | 330 |
| WSVault 레벨 1 | 100 | 1.2 | 264 | 0.67 | 205 |
| WSVault 레벨 2 | 19.1 | 2.4 | 238 | 0.83 | 222 |
| WSVault 레벨 3 | 9.51 | 8.1 | 431 | 1.0 | 398 |
| WSVault 레벨 4 | 8.08 | 32.8 | 425 | 0.92 | 254 |
| WSVault 레벨 5 | 8.05 | 114.4 | 454 | 1.0 | 255 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack bybit_deriv_20261216T230000Z_raw_run-1-1.jsonl.zst -o bybit.wsvault
wsvault read --summary bybit.wsvault
wsvault read bybit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bybit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bybit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
