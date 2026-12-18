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
| 수집기 최우선 호가 행 `{"c","a","as","b","bs","t",…}` (스트림 `top`, A1의 bbo 출처) | bbo |
| `!miniTicker@arr` | ticker |
| `!markPrice@arr`, `@markPrice` | derivative (mark_funding) |
| `@forceOrder` | derivative (liquidation) |
| `@kline_*` | candle |
| 위에 없는 이벤트: 전체 `24hrTicker`(`@ticker`), `avgPrice`, 롤링 윈도 티커, 새 `e` 타입. COIN-M `@kline`(거래량이 계약 단위). `!…@arr` 배열 중 `24hrMiniTicker` / `markPriceUpdate`가 아닌 요소. A1 데이터에는 없음. (`@forceOrder` 청산은 derivative로 *변환됩니다*) | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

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
| `o.z`, else `o.q` | liq_base_qty |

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
- 부분 호가 행에는 거래소 시각이 없어 `event_ts_us`는 수신 시각입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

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
