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
| `book.INST.*` (linear) | orderbook |
| `ticker.INST.*` | ticker + derivative + 미결제약정 |
| `chart.trades.INST.N` | candle |
| `deribit_price_index.*` | derivative (index) |
| 인버스 호가창 | orderbook · `qty_quote` (USD) |
| `deribit_volatility_index`, 옵션 티커·호가창, `trades.option_combo.*` | 정규화 미변환 (원본 무손실 저장) |
| JSON-RPC 응답 | 정규화 미변환 (원본 무손실 저장) |

인버스 호가 지원 이전 · A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 38,802행 중 14,647행 정규화 미변환: 인버스 무기한 `book.*` 10,872, `deribit_volatility_index` 3,596, JSON-RPC 응답 179.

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

**orderbook** (`book.INST.*`, 선형 무기한만)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `type` `snapshot` / `change` | is_snapshot |
| `bids` / `asks` `[action, price, amount]` | 단계. `delete` → 수량 0 |
| `change_id` / `prev_change_id` | seq_start = seq_end / seq_prev |
| grouped `book.INST.N.M` (no `type`) | `[가격, 수량]` 스냅샷, depth_limit N |
| `timestamp` | event_ts_us |

## 알려진 한계

- 옵션은 체결만 지원합니다([`option_trade`](../spec/canonical.md#option_trade)). 옵션 티커·호가창과 콤보 상품
  (`trades.option_combo.*`)은 `rows_unsupported`입니다. 블록·콤보 체결의 각 레그는 별도 레코드이고
  `block_trade_id` / `combo_id`로 표시됩니다.
- 무기한의 블록 체결은 일반 `trade` 레코드입니다. 스키마의 trade에는 블록 표시가 없습니다(A1 기준 시간당 0–3행).
- 인버스 최우선 호가에는 기준 수량이 없어 `bid_qty` / `ask_qty`가 null입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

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
