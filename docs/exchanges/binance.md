# Binance

아카이브와 옵션에서 쓰는 거래소 이름: `binance` · 시장: 현물, USDⓈ-M 무기한, COIN-M 무기한, 만기 선물

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `@aggTrade`, `@trade` | trade |
| `@depthN` (부분 호가창) | orderbook (스냅샷) |
| `@depth` (차분) | orderbook (업데이트) |
| `@bookTicker` | bbo |
| 수집기 최우선 호가 행 `{"c","a","as","b","bs","t",…}` (스트림 `top`) | bbo |
| `!miniTicker@arr` | ticker |
| `!markPrice@arr`, `@markPrice` | derivative (mark_funding) |
| `@forceOrder` | derivative (liquidation) |
| `@kline_*` | candle |
| 위에 없는 이벤트: 전체 `24hrTicker`(`@ticker`), `avgPrice`, 롤링 윈도 티커, 새 `e` 타입. COIN-M `@kline`(거래량이 계약 단위). `!…@arr` 배열 중 `24hrMiniTicker` / `markPriceUpdate`가 아닌 요소. 실측 데이터에는 없음. (`@forceOrder` 청산은 derivative로 *변환됩니다*) | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `binance_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 결합 스트림: 수집기 봉투 안의 `{"stream":..,"data":..}`.
- 파일 접두사 `binancef_`는 USDⓈ-M(`market: perp`)입니다. 심볼에 `_PERP`가 붙으면 무기한, 여섯 자리 날짜가 붙으면 `futures`입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` | price / base_qty |
| `m` (매수자가 메이커) | true면 side -1, false면 1 |
| `a` (aggTrade) / `t` (trade) | trade_id |
| `T`, else `E` | event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids`/`asks` 또는 `b`/`a` | 호가 레벨 |
| `U` / `u` / `lastUpdateId` | seq_start / seq_end |
| `pu` | seq_prev |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `i` / `r` / `T` | mark_px / index_px / funding_rate / next_funding_ts_us |
| `o.S` (SELL / BUY) | liq_side 1 (롱 청산) / -1 |
| `o.ap`, else `o.p` | liq_px |
| `o.z`, else `o.q` | liq_base_qty (COIN-M은 계약 수라 `liq_contracts`) |

**ticker (miniTicker)**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c` / `o` / `h` / `l` | last_px / open_24h / high_24h / low_24h |
| `v` / `q` | vol_24h_base / turnover_24h_quote (COIN-M: `q`가 기준 수량, turnover는 null) |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `k.t` | open_ts_us |
| `k.o` `h` `l` `c` | OHLC |
| `k.v` / `k.q` / `k.n` / `k.x` | vol_base / turnover_quote / trade_count / is_closed |

**bbo** (`@bookTicker`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `s` | symbol / raw_symbol |
| `b` / `B` | bid_px / bid_qty (0이면 그쪽 `null`) |
| `a` / `A` | ask_px / ask_qty |
| `u` | update_id |
| `T`, else `E` | event_ts_us (현물은 둘 다 없어 수신 시각) |

**bbo** (수집기 최우선 호가 행, 스트림 `top`)

| 행 필드 | Canonical 필드 |
|---|---|
| `c` | symbol / raw_symbol (`SHELLUSDT` → `SHELL-USDT`) |
| `b` / `bs` | bid_px / bid_qty (가격이나 수량이 0이면 그쪽 `null`) |
| `a` / `as` | ask_px / ask_qty (같음) |
| (계산) | mid_px / spread, 양쪽이 있을 때 |
| `t` (ms, 현물은 `null`) | event_ts_us. `null`이면 수신 시각 |
| `tas`, `tbs` | 쓰지 않음(원본에 보존) |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · orderbook**

```json
{"r":1797303600265,"envelope_version":2,"local_ts_us":1797303600265940,"recv_seq":26261267,"collector_id":"coin-wscol-a1:binance","session_id":"1797240631399804305-424876","conn_epoch":2,"m":{"stream":"wlfiusdt@depth20@1000ms","data":{"lastUpdateId":948634116,"bids":[["0.00630000","4463500.70"],["0.00620000","7642887.10"],"… 18 more"],"asks":[["0.00640000","6877245.40"],["0.00650000","4839582.20"],"… 18 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"binance","market_type":"spot","symbol":"WLFI-USDT","raw_symbol":"WLFIUSDT","recv_ts_ns":1797303600265940000,"event_ts_us":1797303600265940,"recv_seq":9,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":948634116,"seq_end":948634116,"bids":[["0.00630000","4463500.70"],["0.00620000","7642887.10"],"… 18 more"],"asks":[["0.00640000","6877245.40"],["0.00650000","4839582.20"],"… 18 more"]}
```

**무기한 · trade**

```json
{"r":1797296400021,"envelope_version":2,"local_ts_us":1797296400021469,"recv_seq":66599756,"collector_id":"coin-wscol-a1:binancef","session_id":"1797240632906217315-424910","conn_epoch":1,"m":{"stream":"arusdt@aggTrade","data":{"e":"aggTrade","E":1797296400016,"a":222480437,"s":"ARUSDT","p":"1.811","q":"5.5","nq":"5.5","f":461772812,"l":461772812,"T":1797296399915,"m":true,"st":1}}}
```

```json
{"record_type":"trade","exchange":"binance","market_type":"perp","symbol":"AR-USDT","raw_symbol":"ARUSDT","recv_ts_ns":1797296400021469000,"event_ts_us":1797296399915000,"recv_seq":9,"sub_idx":0,"trade_id":"222480437","price":"1.811","base_qty":"5.5","quote_qty":"9.9605","side":-1,"is_snapshot":false}
```

**현물 · ticker**

```json
{"r":1797458405005,"envelope_version":2,"local_ts_us":1797458405005322,"recv_seq":7890043,"collector_id":"coin-wscol-a1:binance","session_id":"1797440353583610813-685087","conn_epoch":1,"m":{"stream":"!miniTicker@arr","data":[{"e":"24hrMiniTicker","E":1797458404014,"s":"BTCUSDT","c":"43979.18000000","o":"45240.60000000","h":"45387.15000000","l":"42507.00000000","v":"35816.20043000","q":"1568253332.00134430"},{"e":"24hrMiniTicker","E":1797458404017,"s":"ETHUSDT","c":"1351.17000000","o":"1399.56000000","h":"1414.79000000","l":"1304.55000000","v":"367549.01560000","q":"499504729.15452400"},"… 90 more"]}}
```

```json
{"record_type":"ticker","exchange":"binance","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797458405005322000,"event_ts_us":1797458404014000,"recv_seq":3,"sub_idx":0,"last_px":"43979.18000000","open_24h":"45240.60000000","high_24h":"45387.15000000","low_24h":"42507.00000000","vol_24h_base":"35816.20043000","turnover_24h_quote":"1568253332.00134430","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797458400038,"envelope_version":2,"local_ts_us":1797458400038599,"recv_seq":7886737,"collector_id":"coin-wscol-a1:binance","session_id":"1797440353583610813-685087","conn_epoch":3,"m":{"stream":"redusdt@kline_1m","data":{"e":"kline","E":1797458400030,"s":"REDUSDT","k":{"t":1797458340000,"T":1797458399999,"s":"REDUSDT","i":"1m","f":21813677,"L":21813679,"o":"0.07550000","c":"0.07560000","h":"0.07560000","l":"0.07550000","v":"2084.00000000","n":3,"x":true,"q":"157.40897000","V":"2084.00000000","Q":"157.40897000","B":"0"}}}}
```

```json
{"record_type":"candle","exchange":"binance","market_type":"spot","symbol":"RED-USDT","raw_symbol":"REDUSDT","recv_ts_ns":1797458400038599000,"event_ts_us":1797458400030000,"recv_seq":2,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797458340000000,"open":"0.07550000","high":"0.07560000","low":"0.07550000","close":"0.07560000","vol_base":"2084.00000000","turnover_quote":"157.40897000","trade_count":3,"is_closed":true}
```

**만기 선물 · ticker**

```json
{"r":1797458419232,"envelope_version":2,"local_ts_us":1797458419232832,"recv_seq":22854151,"collector_id":"coin-wscol-a1:binancef","session_id":"1797440354334051085-685096","conn_epoch":1,"m":{"stream":"!miniTicker@arr","data":[{"e":"24hrMiniTicker","E":1797458419220,"s":"XANUSDT","ps":"XANUSDT","c":"0.0088470","o":"0.0088340","h":"0.0092240","l":"0.0078010","v":"383699794","q":"3310167.4589900","st":1},{"e":"24hrMiniTicker","E":1797458418324,"s":"ETHUSD_261225","ps":"ETHUSD","c":"1349.57","o":"1397.25","h":"1412.44","l":"1303.00","v":"333922","q":"2470.67","st":2},"… 157 more"]}}
```

```json
{"record_type":"ticker","exchange":"binance","market_type":"futures","symbol":"ETH-USD-261225","raw_symbol":"ETHUSD_261225","recv_ts_ns":1797458419232832000,"event_ts_us":1797458418324000,"recv_seq":3,"sub_idx":1,"last_px":"1349.57","open_24h":"1397.25","high_24h":"1412.44","low_24h":"1303.00","vol_24h_base":"2470.67","window_type":"rolling_24h"}
```

**무기한 · ticker**

```json
{"r":1797458419232,"envelope_version":2,"local_ts_us":1797458419232832,"recv_seq":22854151,"collector_id":"coin-wscol-a1:binancef","session_id":"1797440354334051085-685096","conn_epoch":1,"m":{"stream":"!miniTicker@arr","data":[{"e":"24hrMiniTicker","E":1797458419220,"s":"XANUSDT","ps":"XANUSDT","c":"0.0088470","o":"0.0088340","h":"0.0092240","l":"0.0078010","v":"383699794","q":"3310167.4589900","st":1},{"e":"24hrMiniTicker","E":1797458418324,"s":"ETHUSD_261225","ps":"ETHUSD","c":"1349.57","o":"1397.25","h":"1412.44","l":"1303.00","v":"333922","q":"2470.67","st":2},"… 157 more"]}}
```

```json
{"record_type":"ticker","exchange":"binance","market_type":"perp","symbol":"XAN-USDT","raw_symbol":"XANUSDT","recv_ts_ns":1797458419232832000,"event_ts_us":1797458419220000,"recv_seq":3,"sub_idx":0,"last_px":"0.0088470","open_24h":"0.0088340","high_24h":"0.0092240","low_24h":"0.0078010","vol_24h_base":"383699794","turnover_24h_quote":"3310167.4589900","window_type":"rolling_24h"}
```

**무기한 · candle**

```json
{"r":1797458400022,"envelope_version":2,"local_ts_us":1797458400022865,"recv_seq":22827939,"collector_id":"coin-wscol-a1:binancef","session_id":"1797440354334051085-685096","conn_epoch":3,"m":{"stream":"dataipusdt@kline_1m","data":{"e":"kline","E":1797458400012,"s":"DATAIPUSDT","k":{"t":1797458340000,"T":1797458399999,"s":"DATAIPUSDT","i":"1m","f":7174245,"L":7174270,"o":"0.0583600","c":"0.0583100","h":"0.0583600","l":"0.0582900","v":"6967","n":26,"x":true,"q":"406.3176300","V":"226","Q":"13.1848100","B":"0"}}}}
```

```json
{"record_type":"candle","exchange":"binance","market_type":"perp","symbol":"DATAIP-USDT","raw_symbol":"DATAIPUSDT","recv_ts_ns":1797458400022865000,"event_ts_us":1797458400012000,"recv_seq":2,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797458340000000,"open":"0.0583600","high":"0.0583600","low":"0.0582900","close":"0.0583100","vol_base":"6967","turnover_quote":"406.3176300","trade_count":26,"is_closed":true}
```

**만기 선물 · candle**

```json
{"r":1798551603018,"us":1798551603018239,"v":"binance","c":"candle1","m":{"stream":"btcusdt_270625@kline_1m","data":{"e":"kline","E":1798551603000,"s":"BTCUSDT_270625","k":{"t":1798551540000,"T":1798551599999,"s":"BTCUSDT_270625","i":"1m","f":33079,"L":33079,"o":"49222.7","c":"49222.7","h":"49222.7","l":"49222.7","v":"0.001","n":1,"x":true,"q":"49.2227","V":"0","Q":"0","B":"0"}}}}
```

```json
{"record_type":"candle","exchange":"binance","market_type":"futures","symbol":"BTC-USDT-270625","raw_symbol":"BTCUSDT_270625","recv_ts_ns":1798551603018239000,"event_ts_us":1798551603000000,"recv_seq":2,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1798551540000000,"open":"49222.7","high":"49222.7","low":"49222.7","close":"49222.7","vol_base":"0.001","turnover_quote":"49.2227","trade_count":1,"is_closed":true}
```

**무기한 · orderbook**

```json
{"r":1798551606771,"us":1798551606771904,"v":"binance","c":"depth1","m":{"stream":"aaveusdc@depth20@500ms","data":{"e":"depthUpdate","E":1798551606766,"T":1798551606562,"s":"AAVEUSDC","ps":"AAVEUSDC","U":12574601287193,"u":12574601330651,"pu":12574601283278,"b":[["94.810","0.2"],["94.800","0.7"],"… 18 more"],"a":[["94.830","1.0"],["94.840","0.7"],"… 18 more"],"st":1}}}
```

```json
{"record_type":"orderbook","exchange":"binance","market_type":"perp","symbol":"AAVE-USDC","raw_symbol":"AAVEUSDC","recv_ts_ns":1798551606771904000,"event_ts_us":1798551606562000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":12574601287193,"seq_end":12574601330651,"seq_prev":12574601283278,"bids":[["94.810","0.2"],["94.800","0.7"],"… 18 more"],"asks":[["94.830","1.0"],["94.840","0.7"],"… 18 more"]}
```

**무기한 · derivative**

```json
{"r":1798551607120,"us":1798551607120518,"v":"binance","c":"trade1","m":{"stream":"!forceOrder@arr","data":{"e":"forceOrder","E":1798551607115,"o":{"s":"BTWUSDT","S":"SELL","o":"LIMIT","f":"IOC","q":"100","p":"0.4362000","ap":"0.4580000","X":"FILLED","l":"100","z":"100","T":1798551606108,"ps":"BTWUSDT","st":1}}}}
```

```json
{"record_type":"derivative","exchange":"binance","market_type":"perp","symbol":"BTW-USDT","raw_symbol":"BTWUSDT","recv_ts_ns":1798551607120518000,"event_ts_us":1798551606108000,"recv_seq":1,"sub_idx":0,"sub_event":"liquidation","liq_side":1,"liq_px":"0.4580000","liq_base_qty":"100"}
```

**현물 · trade**

```json
{"r":1798529782975,"us":1798529782975417,"v":"binance","c":"trade1","m":{"stream":"montry@aggTrade","data":{"e":"aggTrade","E":1798529782970,"s":"MONTRY","a":198260,"p":"0.47050000","q":"37672.00","f":227361,"l":227362,"T":1798529782970,"m":true,"M":true}}}
```

```json
{"record_type":"trade","exchange":"binance","market_type":"spot","symbol":"MON-TRY","raw_symbol":"MONTRY","recv_ts_ns":1798529782975417000,"event_ts_us":1798529782970000,"recv_seq":0,"sub_idx":0,"trade_id":"198260","price":"0.47050000","base_qty":"37672.00","quote_qty":"17724.676","side":-1,"is_snapshot":false}
```
<!-- /samples -->

## 알려진 한계

- COIN-M 캔들(거래량이 계약 수 단위)과 월봉(`1M`)은 정규화 미변환입니다(원본 무손실 저장).
- 현물의 부분 호가 행에는 거래소 시각이 없어 `event_ts_us`는 수신 시각입니다. 선물은 `T`를 씁니다.
- COIN-M 청산 수량은 계약 수입니다(BTC는 1계약 100 USD, 그 밖은 10 USD). `liq_contracts`에 넣고 `liq_base_qty`는 null입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 현물 주소는 `wss://stream.binance.com:9443/stream`입니다. 선물은 채널에 따라 둘로 나뉩니다: 체결·봉·마크 가격·청산은 `wss://fstream.binance.com/market/stream`, 호가창은 `wss://fstream.binance.com/public/stream`.
- 내장 수집기는 상태가 `TRADING`인 모든 심볼을 구독합니다(2026-12-28: 현물 1,389개, 선물 838개).
- 심볼마다 `@aggTrade`, `@kline_1m`, 호가창 20단계를 받습니다. 호가창은 현물 `@depth20@1000ms`, 선물 `@depth20@500ms`입니다.
- 전체 심볼을 한 번에 주는 `!miniTicker@arr`, 선물의 `!markPrice@arr@1s`, `!forceOrder@arr`도 받습니다. 이 선물 배열에는 COIN-M 심볼도 섞여 옵니다.
- 연결 하나에 스트림을 1,000개까지, 구독 요청 하나에 200개까지 넣습니다.
- 서버가 스스로 연결을 닫는 일이 잦습니다. 호가창 연결 하나가 8일 동안 99번 끊겼습니다. 끊기면 길어도 약 30초만 기다렸다가 다시 붙고, 429나 418을 받으면 최소 60초 쉽니다.
- 호가창 메시지에는 심볼이 없을 수 있습니다. 바깥의 `stream` 이름을 함께 보관해야 합니다.
- 선물의 `@depth20`은 이름이 `depthUpdate`이지만 변경분이 아니라 전체 스냅샷입니다.
- 같은 코인이라도 현물과 선물의 이름과 단위가 다를 수 있습니다(`PEPEUSDT`와 `1000PEPEUSDT`).

## 과거 자료

- 공개 자료실 `data.binance.vision`에서 파일로 받습니다. 현물과 USDⓈ-M의 체결은 하루 파일, 봉(1분, 5분, 15분, 1시간, 4시간, 일, 주, 월)은 한 달 파일입니다. 한 달 파일이 없으면 하루 파일을 씁니다.
- 가장 오래된 봉은 2017년입니다. 상장 전 기간은 404이므로 파일 목록을 먼저 읽는 편이 좋습니다.
- 상장 폐지된 심볼도 자료실에는 남아 있습니다(`XMRUSDT`, `SRMUSDT`, `MCOBTC`).
- 크기가 0바이트인 한 달 파일이 있습니다.
- 목록을 너무 빨리 읽으면 503 `Slow Down`이 옵니다. wsvault는 15초부터 두 배씩 늘려 기다립니다.
- 무기한의 미결제약정과 롱·숏 비율은 5분 간격 하루 파일(`metrics`)로 있습니다. REST로는 최근 30일만 줍니다.
- 지난 청산 자료는 자료실에 없습니다. 실시간으로 받지 않으면 남지 않습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 31% | 14% | 100% | 14% | 5.2% | 3.9% | 3.9% | 7.9배 작음 |
| 현물 호가창 | 42.2 MB | 37% | 16% | 100% | 15% | 5.9% | 5.0% | 5.0% | 7.3배 작음 |
| 현물 체결 | 31.0 MB | 22% | 11% | 100% | 11% | 3.1% | 2.5% | 2.5% | 8.7배 작음 |
| 현물 캔들 | 26.0 MB | 23% | 11% | 100% | 9.1% | 3.7% | 3.0% | 3.0% | 7.7배 작음 |
| **선물 모든 채널** | 99.9 MB | 26% | 13% | 100% | 12% | 3.2% | 2.7% | 2.7% | 9.8배 작음 |
| 선물 호가창 | 7.21 MB | 40% | 18% | 100% | 18% | 7.5% | 6.5% | 6.5% | 6.2배 작음 |
| 선물 체결 | 58.0 MB | 20% | 10% | 100% | 10% | 2.4% | 1.8% | 1.8% | 11배 작음 |
| 선물 펀딩·미결제약정 | 20.4 MB | 28% | 7.0% | 100% | 7.0% | 3.6% | 3.0% | 3.0% | 9.6배 작음 |
| 선물 캔들 | 13.9 MB | 32% | 14% | 100% | 12% | 4.7% | 4.0% | 4.0% | 8.0배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 30.6 | 0.29 | 129 | 0.09 | 333 |
| Parquet zstd | 14.3 | 0.38 | 130 | 0.16 | 318 |
| WSVault 레벨 1 | 100 | 1.3 | 242 | 0.61 | 137 |
| WSVault 레벨 2 | 13.6 | 4.0 | 118 | 0.86 | 219 |
| WSVault 레벨 3 | 5.17 | 12.7 | 308 | 0.88 | 340 |
| WSVault 레벨 4 | 3.86 | 35.6 | 393 | 0.72 | 282 |
| WSVault 레벨 5 | 3.86 | 43.0 | 387 | 0.82 | 282 |

선물 모든 채널 99.9 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 26.4 | 0.23 | 148 | 0.08 | 268 |
| Parquet zstd | 13.5 | 0.31 | 149 | 0.10 | 279 |
| WSVault 레벨 1 | 99.9 | 0.83 | 253 | 0.63 | 204 |
| WSVault 레벨 2 | 11.7 | 2.5 | 153 | 0.63 | 225 |
| WSVault 레벨 3 | 3.18 | 3.9 | 398 | 0.70 | 311 |
| WSVault 레벨 4 | 2.70 | 20.5 | 360 | 0.92 | 270 |
| WSVault 레벨 5 | 2.67 | 61.4 | 414 | 0.95 | 270 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack binance_spot_20261217T050000Z_orderbook_run-1-1.jsonl.zst -o binance.wsvault
wsvault read --summary binance.wsvault
wsvault read binance.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("binance.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('binance.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
