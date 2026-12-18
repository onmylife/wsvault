# Deribit

아카이브와 옵션에서 쓰는 거래소 이름: `deribit` · 시장: 무기한: 인버스(`BTC-PERPETUAL`, USD)와 선형(`BTC_USDC-PERPETUAL`)

## 지원 범위

| 채널 | Canonical 레코드 |
|---|---|
| `trades.INST.*` | trade |
| `quote.INST` | bbo |
| `book.INST.*` (linear) | orderbook |
| `ticker.INST.*` | ticker + derivative + 미결제약정 |
| `chart.trades.INST.N` | candle |
| `deribit_price_index.*` | derivative (index) |
| 인버스 무기한의 `book` | 미지원 (수량이 USD 단위) |
| `deribit_volatility_index`, option channels (`trades.option.*`) | 미지원 |
| JSON-RPC replies | 미지원 |

파서가 알지만 대응하는 Canonical 레코드가 없는 행은 `read --summary`에서 `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계됩니다.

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

## 알려진 한계

- 옵션은 지원하지 않습니다.
- 인버스 최우선 호가에는 기준 수량이 없어 `bid_qty` / `ask_qty`가 null입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack deribit_deriv_20261216T140000Z_raw_run-1-1.jsonl.zst -o deribit.wsvault
wsvault read --summary deribit.wsvault
wsvault read deribit.wsvault -t trade --limit 5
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
