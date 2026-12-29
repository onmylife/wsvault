# Deribit

아카이브와 옵션에서 쓰는 거래소 이름: `deribit` · 시장: 무기한: 인버스(`BTC-PERPETUAL`, USD)와 선형(`BTC_USDC-PERPETUAL`). 옵션 체결: 인버스(`BTC-26FEB27-56000-C`, 프리미엄 BTC)와 리니어(`ETH_USDC-…`, USDC)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades.INST.*` (무기한) | trade |
| `trades.option.CCY.*`, `trades.OPTION.*` | option_trade |
| `quote.INST` | bbo |
| `book.INST.*` (선형) | orderbook |
| `ticker.INST.*` | ticker + derivative + 미결제약정 |
| `chart.trades.INST.N` | candle |
| `deribit_price_index.*` | derivative (index) |
| 인버스 호가창 | orderbook · `qty_quote` (USD) |
| `perpetual.INST.*`, `deribit_volatility_index`, 옵션 티커·호가창, `trades.option_combo.*` | 정규화 미변환 (원본 무손실 저장) |
| JSON-RPC 응답 | 정규화 미변환 (원본 무손실 저장) |

인버스 호가 지원 이전 · 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 38,802행 중 14,647행 정규화 미변환: 인버스 무기한 `book.*` 10,872, `deribit_volatility_index` 3,596, JSON-RPC 응답 179.

## 수집 파일과 봉투(envelope)

- 파일 이름: `deribit_deriv_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"method":"subscription","params":{"channel","data"}}`.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `amount` (inverse) | quote_qty; `contracts` → raw_contracts |
| `amount` (linear) | base_qty |
| `direction` / `trade_id` / `timestamp` | side / trade_id / event_ts_us |
| `liquidation` 있음 | is_liquidation true |

**option_trade** (`trades.option.CCY.*`, `trades.OPTION.*`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `instrument_name` | symbol (`BTC-26FEB27-56000-C` → `BTC-USD-270226-56000-C`), underlying, strike, option_type, expiry_ts_us (만기일 08:00 UTC), price_ccy (인버스: 코인, `_USDC`: USDC) |
| `price` / `amount` / `contracts` | price (price_ccy 단위) / base_qty / raw_contracts; premium = price × base_qty |
| `iv` | iv_pct (백분율. 0과 999 이상 → null) |
| `index_price` / `mark_price` | index_px / mark_px |
| `block_trade_id`, `block_trade_leg_count` | block_trade_id, block_trade_leg_count |
| `combo_id`, `combo_trade_id` | combo_id, combo_trade_id |
| `direction` / `trade_id` / `timestamp` / `liquidation` | side / trade_id / event_ts_us / is_liquidation |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `last_price`, `best_bid_price`, `best_ask_price` (수량은 선형만) | ticker 필드 |
| `stats.high` / `low` / `volume` / `volume_usd` | 24시간 필드 |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `mark_price` / `index_price` / `funding_8h` | mark_px / index_px / funding_rate (interval 28,800 s) |
| `open_interest` | open_interest_quote (inverse) / open_interest_base (linear) |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `tick` / OHLC / `volume` / `cost` | open_ts_us / OHLC / vol_base / turnover_quote |

**bbo** (`quote.INST`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `best_bid_price` / `best_bid_amount` | bid_px / bid_qty (수량은 선형만. 인버스는 USD라 `null`) |
| `best_ask_price` / `best_ask_amount` | ask_px / ask_qty (같음) |
| `timestamp` | event_ts_us. update_id `null` |

**orderbook** (`book.INST.*`, 무기한)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `type` `snapshot` / `change` | is_snapshot |
| `bids` / `asks` `[action, price, amount]` | 단계. `delete` → 수량 0. 수량은 선형이 `qty_base`, 인버스가 `qty_quote`(USD) |
| `change_id` / `prev_change_id` | seq_start = seq_end / seq_prev |
| grouped `book.INST.N.M` (no `type`) | `[가격, 수량]` 스냅샷, depth_limit N |
| `timestamp` | event_ts_us |

## 알려진 한계

- 옵션은 체결만 지원합니다([`option_trade`](../spec/canonical.md#option_trade)). 옵션 티커·호가창과 콤보 상품
  (`trades.option_combo.*`)은 `rows_unsupported`입니다. 블록·콤보 체결의 각 레그는 별도 레코드이고
  `block_trade_id` / `combo_id`로 표시됩니다.
- 무기한의 블록 체결은 일반 `trade` 레코드입니다. 스키마의 trade에는 블록 표시가 없습니다(실측에서 시간당 0–3행).
- 인버스 최우선 호가에는 기준 수량이 없어 `bid_qty` / `ask_qty`가 null입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://www.deribit.com/ws/api/v2`입니다. 20초마다 `public/test`를 보냅니다.
- 내장 수집기는 비트코인만 묻고, 모두 요청 하나에 넣습니다: `BTC-PERPETUAL`의 `trades`, `book`, `ticker`, `perpetual`(모두 `100ms`), 1분 `chart.trades`, `trades.option.BTC.100ms`, `deribit_price_index.btc_usd`, `deribit_volatility_index.btc_usd`.
- 요청 한도는 문서에 계정 기준 1초에 20번으로 적혀 있습니다. 계정 없이 쓸 때의 한도는 적혀 있지 않습니다.

데이터에서 조심할 점:

- 호가는 처음 한 번만 전체이고 그 뒤는 변경분입니다. `prev_change_id`가 바로 앞 행의 `change_id`와 다르면 빠진 행이 있는 것입니다.
- 인버스 계약의 수량은 USD, 선형 계약의 수량은 코인입니다. 두 시장의 수량을 그대로 더하면 안 됩니다.
- 옵션 체결의 `iv`에서 0과 999는 "계산하지 못함"이라는 뜻입니다.
- `ticker` 한 행에서 펀딩과 미결제약정 레코드가 나오며 `sub_idx`가 같습니다. 둘은 `sub_event`로 구분합니다.

## 과거 자료

- 무기한 봉: `get_tradingview_chart_data`. 1m, 3m, 5m, 15m, 30m, 1h, 4h, 1d가 있습니다. WSVault는 2018-08-01부터 요청합니다. 한 번에 봉을 몇 개까지 주는지는 확인 안 됨.
- 일봉의 하루는 08:00 UTC에 시작합니다. 다른 거래소의 일봉과 바로 비교하면 안 됩니다.
- 응답에 종목 이름이 없습니다. 이름은 파일 이름으로만 알 수 있습니다.
- 변동성 지수(DVOL)의 과거 값: `get_volatility_index_data`. BTC와 ETH가 있습니다.
- 옵션 요약(`get_book_summary_by_currency`)은 그 순간의 값뿐입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 23% | 13% | 100% | 13% | 7.6% | 6.2% | 6.1% | 3.8배 작음 |
| 호가창 | 29.8 MB | 29% | 18% | 100% | 18% | 11% | 9.0% | 9.0% | 3.2배 작음 |
| 체결 | 14.6 MB | 16% | 9.0% | 100% | 8.9% | 3.4% | 2.5% | 2.5% | 6.6배 작음 |
| 티커 | 16.2 MB | 13% | 5.9% | 100% | 5.8% | 2.0% | 1.5% | 1.5% | 8.9배 작음 |
| 펀딩·미결제약정 | 1.39 MB | 17% | 9.5% | 100% | 8.3% | 2.2% | 1.6% | 1.6% | 11배 작음 |
| 캔들 | 2.12 MB | 18% | 10% | 100% | 9.5% | 4.0% | 3.1% | 3.1% | 5.7배 작음 |
| 변환하지 않는 메시지 | 2.78 MB | 18% | 10% | 100% | 9.7% | 4.5% | 3.2% | 3.2% | 5.6배 작음 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 15.7 | 0.17 | 125 | 0.06 | 314 |
| Parquet zstd | 8.57 | 0.28 | 125 | 0.10 | 273 |
| WSVault 레벨 1 | 67.1 | 1.3 | 221 | 1.3 | 202 |
| WSVault 레벨 2 | 8.58 | 1.9 | 208 | 1.6 | 225 |
| WSVault 레벨 3 | 5.08 | 10.9 | 313 | 1.8 | 263 |
| WSVault 레벨 4 | 4.16 | 28.1 | 363 | 2.3 | 246 |
| WSVault 레벨 5 | 4.11 | 102.6 | 369 | 2.1 | 250 |
<!-- /size-table -->

## 예제

```sh
wsvault pack deribit_deriv_20261216T140000Z_raw_run-1-1.jsonl.zst -o deribit.wsvault
wsvault read --summary deribit.wsvault
wsvault read deribit.wsvault -t trade --limit 5
wsvault read deribit.wsvault -t option_trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("deribit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('deribit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
