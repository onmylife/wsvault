# HTX

아카이브와 옵션에서 쓰는 거래소 이름: `htx` · 시장: 현물, USDT 선형 스왑

## 지원 범위

| 채널 | Canonical 레코드 |
|---|---|
| `market.*.trade.detail` | trade |
| `market.*.bbo` | bbo |
| `market.*.depth.*`, `market.*.mbp.refresh.N` | orderbook (스냅샷) |
| `market.*.ticker` (spot), `market.*.detail` | ticker |
| `market.*.kline.*` | candle |
| `market.*.mark_price.*`, `market.*.index.*` | derivative (종가가 현재 값) |
| notify `funding_rate`, `liquidation_orders` | derivative |
| `ping`, `subbed`, `op` replies | 미지원 |

파서가 알지만 대응하는 Canonical 레코드가 없는 행은 `read --summary`에서 `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계됩니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: `htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기는 gzip을 푼 JSON을 저장합니다. 형태는 `{"ch","ts","tick"}`, 스왑 알림은 `{"op":"notify","topic","data"}`입니다. 하이픈이 있는 심볼(`BTC-USDT`)은 스왑입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| spot `amount` / `tradeId` | base_qty / trade_id |
| swap `quantity` / `amount` / `id` | base_qty / raw_contracts / trade_id |
| `direction` | side |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastPrice` 또는 `close`, `bid`, `ask`, `open`, `high`, `low` | ticker 필드 |
| `amount` / `vol` (swap: `trade_turnover`) | vol_24h_base / turnover_24h_quote |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `funding_rate` / `estimated_rate` / `settlement_time` | funding_rate / next_funding_rate / next_funding_ts_us |
| `direction`, `price`, `amount` | liq_side (sell은 롱 청산), liq_px, liq_base_qty |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `id` / OHLC / `amount` / `vol` / `count` | open_ts_us / OHLC / vol_base / turnover_quote / trade_count |

## 알려진 한계

- 사용하는 계약 크기: `BTC-USDT` 0.001, `ETH-USDT` 0.01. 그 밖의 스왑은 계약 크기가 필요한 채널에서 레코드를 만들지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o htx.wsvault
wsvault read --summary htx.wsvault
wsvault read htx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("htx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('htx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
