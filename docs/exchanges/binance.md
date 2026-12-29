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

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 31% | 15% | 100% | 14% | 14% | 3.7% | 3.7% | 8.5배 작음 |
| 현물 호가창 | 32.3 MB | 36% | 16% | 100% | 15% | 5.3% | 4.5% | 4.5% | 8.2배 작음 |
| 현물 체결 | 15.8 MB | 22% | 12% | 100% | 11% | 3.4% | 2.6% | 2.6% | 8.8배 작음 |
| 현물 캔들 | 18.4 MB | 23% | 10% | 100% | 8.7% | 3.8% | 2.8% | 2.8% | 8.0배 작음 |
| **선물 모든 채널** | 67.1 MB | 31% | 14% | 100% | 12% | 3.4% | 2.9% | 2.9% | 11배 작음 |
| 선물 호가창 | 8.31 MB | 38% | 16% | 100% | 16% | 6.2% | 5.3% | 5.3% | 7.3배 작음 |
| 선물 체결 | 22.2 MB | 24% | 12% | 100% | 12% | 2.9% | 2.2% | 2.2% | 11배 작음 |
| 선물 펀딩·미결제약정 | 24.3 MB | 29% | 6.4% | 100% | 6.5% | 2.0% | 1.6% | 1.6% | 18배 작음 |
| 선물 캔들 | 11.9 MB | 32% | 13% | 100% | 12% | 4.8% | 3.7% | 3.7% | 8.6배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 21.1 | 0.20 | 123 | 0.08 | 335 |
| Parquet zstd | 9.74 | 0.34 | 144 | 0.11 | 335 |
| WSVault 레벨 1 | 67.1 | 1.0 | 245 | 1.1 | 204 |
| WSVault 레벨 2 | 9.24 | 3.2 | 155 | 1.1 | 226 |
| WSVault 레벨 3 | 9.24 | 5.7 | 284 | 1.2 | 226 |
| WSVault 레벨 4 | 2.48 | 38.0 | 328 | 1.4 | 264 |
| WSVault 레벨 5 | 2.48 | 35.3 | 330 | 1.1 | 264 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 21.1 | 0.18 | 145 | 0.06 | 312 |
| Parquet zstd | 9.35 | 0.23 | 145 | 0.08 | 310 |
| WSVault 레벨 1 | 67.1 | 0.91 | 247 | 0.55 | 204 |
| WSVault 레벨 2 | 8.05 | 2.7 | 166 | 0.70 | 226 |
| WSVault 레벨 3 | 2.29 | 7.9 | 421 | 1.2 | 290 |
| WSVault 레벨 4 | 1.98 | 21.7 | 399 | 1.1 | 292 |
| WSVault 레벨 5 | 1.92 | 73.0 | 436 | 1.2 | 288 |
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
