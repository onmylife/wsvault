# Phemex

아카이브와 옵션에서 쓰는 거래소 이름: `phemex` · 시장: 현물(스케일된 정수), USDT 무기한(실수 값, `_p` 채널), 코인 담보 무기한(24시간 값, `BTCUSD`의 체결과 호가)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| 현물 `trades`, 무기한 `trades_p` | trade |
| 현물 `book`, 무기한 `orderbook_p` | orderbook |
| 현물 `kline`, 무기한 `kline_p` | candle |
| `spot_market24h` (USDT 종목) | ticker |
| `perp_market24h_pack_p` | ticker + derivative |
| `market24h` (코인 담보 무기한) | ticker + derivative |
| `BTCUSD`(코인 담보)의 `trades` | trade · 수량은 USD 금액(`quote_qty`, `raw_contracts`), 기초자산 수량 없음 |
| `BTCUSD`(코인 담보)의 `book` | orderbook · `qty_quote` |
| 다른 코인 담보 무기한의 `trades`, `book` | 정규화 미변환 (원본 무손실 저장) · 행에 스케일 없음 |
| `tick_p` (`.M<SYM>`) | derivative (마크 가격) |
| `result` / `error` 응답 | 정규화 미변환 (원본 무손실 저장) |

## 수집 파일과 봉투(envelope)

- 파일 이름: `phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 현물 값은 스케일된 정수(`Ep`, `Ev`)이며, 스케일은 행(`priceScale`, `qtyScale`, `valueScale`)이나 알려진 심볼 표에서 가져옵니다.
- 24시간 팩은 필드 이름 14개를 연결한 뒤 한 번만 보냅니다. 연결 도중에 시작한 파일에는 이름이 없습니다. 이때 행의 값이 14개이면 알려진 순서로 읽습니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[ts_ns, side, price, qty]` | event_ts_us, side, price, base_qty, trade_id는 `{ts_ns}_{i}` (거래소가 보내지 않음) |
| `BTCUSD` `[ts_ns, side, priceEp, qty]` | price는 `priceEp`를 10,000으로 나눈 값. `qty`(1 USD짜리 계약 수) → quote_qty와 raw_contracts. base_qty는 `null` |

**ticker와 derivative (팩)**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastRp`, `bidRp`, `askRp`, `openRp`, `highRp`, `lowRp`, `volumeRq`, `turnoverRv` | ticker 필드 |
| `markRp`, `indexRp`, `fundingRateRr`, `predFundingRateRr` | derivative 필드 |

**ticker와 derivative (`market24h`)**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `close`, `open`, `high`, `low` | ticker 가격(10,000으로 나눔) |
| `volume` / `turnover` | turnover_24h_quote (USD) / vol_24h_base (100,000,000으로 나눔) |
| `markPrice` / `indexPrice` | mark_px / index_px (10,000으로 나눔) |
| `fundingRate` / `predFundingRate` | funding_rate / next_funding_rate (100,000,000으로 나눔) |
| `openInterest` | open_interest_quote (USD) |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[ts, interval, lastClose, open, high, low, close, volume, turnover]` | candle 필드 |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `book` `bids` / `asks` `[priceEp, qtyEv]` | `priceScale` / `qtyScale`로 나눈 단계 |
| 무기한 `orderbook_p` `bids` / `asks` `[price, qty]` | 단계(실제 값) |
| `BTCUSD` `book` `bids` / `asks` `[priceEp, qty]` | 가격은 10,000으로 나눈 값. 수량은 USD 금액이며 `qty_quote`로 적음(0은 그 가격을 지움) |
| `type` `snapshot` / `incremental`, `depth` | is_snapshot, depth_limit(스냅샷) |
| `sequence` | seq_start = seq_end |
| `timestamp` | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797432414889,"local_ts_us":1797432414889304,"m":{"dts":1797432414831335323,"mts":1797432414830615552,"sequence":74015034425,"symbol":"BTCUSDT","trades_p":[[1797432414826290954,"Buy","43578.8","0.1"]],"type":"incremental"}}
```

```json
{"record_type":"trade","exchange":"phemex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797432414889304000,"event_ts_us":1797432414826290,"recv_seq":20,"sub_idx":0,"trade_id":"1797432414826290954_0","price":"43578.8","base_qty":"0.1","quote_qty":"4357.88","side":1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1797432407430,"local_ts_us":1797432407430505,"m":{"depth":30,"dts":1797432407114337065,"mts":1797432407112843498,"orderbook_p":{"asks":[["43559.1","5.014"],["43563.4","0.094"],["43598.2","0"]],"bids":[["43554.6","0"],["43538.2","0.803"],"… 4 more"]},"sequence":74015025045,"symbol":"BTCUSDT","timestamp":1797432407108494776,"type":"incremental"}}
```

```json
{"record_type":"orderbook","exchange":"phemex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797432407430505000,"event_ts_us":1797432407108494,"recv_seq":9,"sub_idx":0,"is_snapshot":false,"seq_start":74015025045,"seq_end":74015025045,"bids":[["43554.6","0"],["43538.2","0.803"],"… 4 more"],"asks":[["43559.1","5.014"],["43563.4","0.094"],["43598.2","0"]]}
```

**무기한 · ticker**

```json
{"r":1797432413379,"local_ts_us":1797432413379750,"m":{"data":[["ANTUSDT","127.97","135.16","126.68","132.92","19458.75","2565831.5952","17941.09","132.986","132.92","0","0","132.91","133.07"],["PATHUSDT","9.19","9.26","8.91","9.02","2196.05","19928.7343","69200.57","8.9749","8.97","0","0","8.96","9.01"],"… 130 more"],"method":"perp_market24h_pack_p.update","timestamp":1797432413337818938,"type":"incremental"}}
```

```json
{"record_type":"ticker","exchange":"phemex","market_type":"perp","symbol":"ANT-USDT","raw_symbol":"ANTUSDT","recv_ts_ns":1797432413379750000,"event_ts_us":1797432413337818,"recv_seq":19,"sub_idx":0,"last_px":"132.92","bid_px":"132.91","ask_px":"133.07","open_24h":"127.97","high_24h":"135.16","low_24h":"126.68","vol_24h_base":"19458.75","turnover_24h_quote":"2565831.5952","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1797432407430,"local_ts_us":1797432407430589,"m":{"tick_p":{"last":"43556.3","symbol":".MBTCUSDT","timestamp":1797432406964065119}}}
```

```json
{"record_type":"derivative","exchange":"phemex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797432407430589000,"event_ts_us":1797432406964065,"recv_seq":10,"sub_idx":0,"sub_event":"mark_funding","mark_px":"43556.3"}
```

**무기한 · candle**

```json
{"r":1797432407429,"local_ts_us":1797432407429918,"m":{"dts":1797432400385864531,"kline_p":[[1797432360,60,"43515.7","43511.1","43553.4","43497.1","43527.8","1.117","48620.9198"]],"mts":1797432400384275421,"sequence":74015014852,"symbol":"BTCUSDT","type":"incremental"}}
```

```json
{"record_type":"candle","exchange":"phemex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797432407429918000,"event_ts_us":1797432407429918,"recv_seq":6,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43511.1","high":"43553.4","low":"43497.1","close":"43527.8","vol_base":"1.117","turnover_quote":"48620.9198"}
```

**현물 · trade**

```json
{"r":1797432411363,"local_ts_us":1797432411363165,"m":{"sequence":41191254550,"symbol":"sBTCUSDT","trades":[[1797432411270062301,"Sell",4358051000000,6238100]],"type":"incremental"}}
```

```json
{"record_type":"trade","exchange":"phemex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"sBTCUSDT","recv_ts_ns":1797432411363165000,"event_ts_us":1797432411270062,"recv_seq":14,"sub_idx":0,"trade_id":"1797432411270062301_0","price":"43580.51","base_qty":"0.062381","quote_qty":"2718.59579431","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797432407449,"local_ts_us":1797432407449929,"m":{"book":{"asks":[[4359709000000,0],[4363919000000,445640100]],"bids":[]},"depth":30,"sequence":41191253882,"symbol":"sBTCUSDT","timestamp":1797432407112390354,"type":"incremental"}}
```

```json
{"record_type":"orderbook","exchange":"phemex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"sBTCUSDT","recv_ts_ns":1797432407449929000,"event_ts_us":1797432407112390,"recv_seq":11,"sub_idx":0,"is_snapshot":false,"seq_start":41191253882,"seq_end":41191253882,"bids":[],"asks":[["43597.09","0"],["43639.19","4.456401"]]}
```

**현물 · ticker**

```json
{"r":1797432407442,"local_ts_us":1797432407442172,"m":{"spot_market24h":{"askEp":13840000,"bidEp":13760000,"highEp":15260000,"indexEp":13789978,"lastEp":13840000,"lowEp":13620000,"openEp":14260000,"symbol":"sPONSUSDT","turnoverEv":10424388492000,"volumeEv":73362050000000},"timestamp":1797432406670651148}}
```

```json
{"record_type":"ticker","exchange":"phemex","market_type":"spot","symbol":"PONS-USDT","raw_symbol":"sPONSUSDT","recv_ts_ns":1797432407442172000,"event_ts_us":1797432406670651,"recv_seq":7,"sub_idx":0,"last_px":"0.1384","bid_px":"0.1376","ask_px":"0.1384","open_24h":"0.1426","high_24h":"0.1526","low_24h":"0.1362","turnover_24h_quote":"104243.88492","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797432407442,"local_ts_us":1797432407442127,"m":{"kline":[[1797432360,60,4352899000000,4352752000000,4357295000000,4352299000000,4357001000000,138708900,6040112580804]],"priceScale":8,"qtyScale":8,"sequence":41191253636,"symbol":"sBTCUSDT","type":"incremental","valueScale":8}}
```

```json
{"record_type":"candle","exchange":"phemex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"sBTCUSDT","recv_ts_ns":1797432407442127000,"event_ts_us":1797432407442127,"recv_seq":6,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43527.52","high":"43572.95","low":"43522.99","close":"43570.01","vol_base":"1.387089","turnover_quote":"60401.12580804"}
```
<!-- /samples -->

## 알려진 한계

- 현물 체결·호가·봉은 스케일이 행에 있거나 알려진 심볼(`sBTCUSDT`)일 때만 변환합니다. 나머지는 원본만 남습니다.
- `spot_market24h`는 USDT 종목의 가격과 거래대금을 읽습니다(가격은 소수 8자리, 1,019개 시장에서 확인, 2026-12-28). 거래량의 자릿수는 코인마다 달라 `sBTCUSDT`가 아니면 `null`입니다. USDT가 아닌 종목은 변환하지 않습니다.
- 코인 담보 계약의 `trades`와 `book` 행에는 스케일이 없습니다. `BTCUSD`만 변환합니다. 가격은 `market24h` 행처럼 소수 4자리이고 계약 하나가 1 USD입니다. 두 `market24h` 행 사이에 24시간 `volume`은 그 사이 체결 수량의 합만큼, `turnover`는 수량 ÷ 가격의 합만큼 정확히 늘었습니다(사이에 체결이 있는 1,327쌍 중 1,264쌍, 2026-12-29의 세 시간). 다른 코인 담보 종목의 체결과 호가는 레코드가 없습니다.
- `BTCUSD`의 `Buy`는 테이커 매수입니다. 같은 파일로 다시 쌓은 호가창과 견준 체결 1,546건 중 매수 614건이 최우선 매도 호가 이상, 매도 593건이 최우선 매수 호가 이하였고, 336건은 둘 사이, 3건은 반대쪽이었습니다(2026-12-27).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws.phemex.com`입니다. 옛 주소 `wss://phemex.com/ws`는 HTTP 410(없어짐)으로 답합니다(2026-12-27 확인).
- 15초마다 `server.ping`을 보냅니다.
- 문서의 한도는 연결 5개, 연결마다 구독 20개, 구독 하나에 종목 하나입니다. 그래서 무기한 311개의 체결을 모두 받을 수는 없습니다.

| 연결 | 내장 수집기가 묻는 것 |
|---|---|
| 현물 | sBTCUSDT의 체결, 호가, 1분봉. 모든 현물의 `spot_market24h` |
| 무기한 | BTCUSDT의 체결, 호가, 1분봉, 마크 가격. BTCUSD의 체결과 호가. 모든 USDT 무기한의 24시간 팩. 코인 담보 계약 8개의 `market24h` |

- 모든 현물의 `spot_market24h`는 1초에 84행쯤 옵니다(2026-12-28). 따로 정하지 않으면 모두 남깁니다. [`ticker_s`](../integration/hub.md#thinning)를 10으로 두면 종목마다 10초에 한 행만 남깁니다.
- 호가는 처음 한 번만 전체이고 그 뒤는 변경분입니다.

데이터에서 조심할 점:

- 체결 번호가 없습니다. `trade_id`는 시각과 메시지 안의 순서로 만든 값입니다. 한 메시지에 똑같은 체결이 둘 있으면 둘 다 진짜입니다.
- 체결과 호가의 시각은 나노초입니다.
- 코인 담보 계약에서는 `volume`이 USD 금액이고 `turnover`가 코인 수량입니다. 이름과 반대로 보이기 쉽습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 22% | 14% | 100% | 14% | 8.9% | 6.1% | 6.0% | 3.6배 작음 |
| 현물 호가창 | 85.0 MB | 22% | 14% | 100% | 14% | 9.1% | 6.3% | 6.3% | 3.6배 작음 |
| 현물 체결 | 2.68 MB | 28% | 18% | 100% | 16% | 8.9% | 6.6% | 6.6% | 4.3배 작음 |
| 현물 캔들 | 4.40 MB | 24% | 15% | 100% | 12% | 7.5% | 6.2% | 6.2% | 3.9배 작음 |
| 현물 변환하지 않는 메시지 | 7.89 MB | 13% | 7.2% | 100% | 7.3% | 7.3% | 2.4% | 2.4% | 5.6배 작음 |
| **선물 모든 채널** | 100.0 MB | 33% | 16% | 100% | 16% | 10.0% | 7.5% | 7.3% | 4.4배 작음 |
| 선물 호가창 | 52.2 MB | 27% | 17% | 100% | 17% | 7.1% | 6.4% | 6.4% | 4.2배 작음 |
| 선물 티커 | 29.8 MB | 32% | 12% | 100% | 12% | 12% | 6.6% | 6.6% | 4.9배 작음 |
| 선물 변환하지 않는 메시지 | 16.9 MB | 26% | 17% | 100% | 16% | 9.8% | 7.1% | 7.1% | 3.6배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 21.8 | 0.18 | 184 | 0.08 | 333 |
| Parquet zstd | 13.6 | 0.34 | 174 | 0.10 | 280 |
| WSVault 레벨 1 | 100 | 3.3 | 230 | 0.42 | 204 |
| WSVault 레벨 2 | 13.8 | 4.2 | 152 | 0.51 | 228 |
| WSVault 레벨 3 | 8.86 | 16.6 | 436 | 0.83 | 391 |
| WSVault 레벨 4 | 6.09 | 32.1 | 415 | 0.92 | 248 |
| WSVault 레벨 5 | 5.97 | 68.3 | 449 | 0.82 | 248 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 32.9 | 0.29 | 124 | 0.10 | 363 |
| Parquet zstd | 16.2 | 0.41 | 125 | 0.14 | 331 |
| WSVault 레벨 1 | 100.0 | 1.8 | 195 | 0.66 | 172 |
| WSVault 레벨 2 | 16.2 | 3.0 | 157 | 0.79 | 255 |
| WSVault 레벨 3 | 9.98 | 9.0 | 328 | 0.92 | 319 |
| WSVault 레벨 4 | 7.52 | 72.6 | 507 | 1.2 | 393 |
| WSVault 레벨 5 | 7.29 | 171.9 | 544 | 1.3 | 395 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o phemex.wsvault
wsvault read --summary phemex.wsvault
wsvault read phemex.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("phemex.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('phemex.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
