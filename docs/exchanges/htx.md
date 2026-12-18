# HTX

아카이브와 옵션에서 쓰는 거래소 이름: `htx` · 시장: 현물, USDT 선형 스왑

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `market.*.trade.detail` | trade |
| `market.*.bbo` | bbo |
| `market.*.depth.*`, `market.*.mbp.refresh.N` | orderbook (스냅샷) |
| `market.*.ticker` (spot), `market.*.detail` | ticker |
| `market.*.kline.*` | candle |
| `market.*.mark_price.*`, `market.*.index.*` | derivative (종가가 현재 값) |
| notify `funding_rate`, `liquidation_orders` | derivative |
| `ping`, `subbed`, `op` 응답 | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 51,786행 중 8행 정규화 미변환: 구독 응답(`id`).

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

**bbo** (`market.SYM.bbo`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `bid` / `bidSize`, `ask` / `askSize` | bid / ask |
| 무기한 `bid` / `ask` `[price, contracts]` | bid / ask. 계약 수 × 확인된 계약 크기 |
| 현물 `seqId`, 무기한 `version` | update_id |
| `quoteTime`, else `ts` | event_ts_us |

**orderbook** (`depth.*`, `mbp.refresh.N`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `tick.bids` / `tick.asks` `[price, qty]` | 스냅샷 단계(무기한: 계약 수 × 확인된 계약 크기) |
| `mbp.refresh.N` | depth_limit N |
| `seqNum`, else `version` | seq_start = seq_end |
| `tick.ts`, else `ts` | event_ts_us |

## 알려진 한계

- 사용하는 계약 크기: `BTC-USDT` 0.001, `ETH-USDT` 0.01. 그 밖의 스왑은 계약 크기가 필요한 채널에서 레코드를 만들지 않습니다(`rows_bad`로 집계, 원본 무손실 저장).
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
