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
| 인버스 호가창과 청산 | 정규화 미변환 (원본 무손실 저장) · 수량이 USD 단위 |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 80,000행 중 15,497행 정규화 미변환: 인버스 `orderbook.50`(수량 USD) 15,432, `op: ping` 응답 65.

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

## 알려진 한계

- 인버스 계약은 USD 단위로 세므로, 인버스 호가창은 정규화 미변환입니다(원본 무손실 저장).
- 월봉은 간격이 고정되지 않아 `interval_sec`가 null입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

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
