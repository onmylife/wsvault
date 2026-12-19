# OKX

아카이브와 옵션에서 쓰는 거래소 이름: `okx` · 시장: 현물, USDT 마진 스왑, 코인 마진 스왑(`-USD-SWAP`), 선물

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades` | trade |
| `bbo-tbt` | bbo |
| `books5` | orderbook (스냅샷, 5단계) |
| `books`, `books-l2-tbt`, `books50-l2-tbt` | orderbook (스냅샷 / 업데이트) |
| `tickers` | ticker |
| `mark-price`, `index-tickers`, `funding-rate`, `open-interest` | derivative |
| `liquidation-orders` | derivative (liquidation) |
| `candle*` | candle |
| `event` 응답 | 정규화 미변환 (원본 무손실 저장) |
| 인버스 호가창 | orderbook · `qty_contracts` |

인버스 호가 지원 이전 · A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 80,000행 중 4,854행 정규화 미변환: 코인 마진 스왑(`-USD-SWAP`)의 `books5`(수량이 USD 계약).

## 수집 파일과 봉투(envelope)

- 파일 이름: `okx_deriv_20261216T220000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기 봉투 안의 `{"arg":{"channel","instId"},"action"?,"data":[..]}`. 레코드마다 `instId`로 시장을 정하므로(`-SWAP`이면 무기한, 하이픈 두 개면 선물) 한 파일에 시장이 섞여도 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `px` | price |
| `sz` (spot) | base_qty |
| `sz` (선형 스왑) | raw_contracts, base_qty = sz × 계약 크기 |
| `sz` (`BTC-USD-SWAP`) | raw_contracts, quote_qty = sz × 100 USD |
| `side` | side |
| `tradeId` / `ts` | trade_id / event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` | 호가 레벨 (스왑은 × 계약 크기) |
| `seqId` / `prevSeqId` | seq_start, seq_end / seq_prev |
| `checksum` (전체 호가창만) | checksum |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `last`, `lastSz`, `bidPx` `bidSz`, `askPx` `askSz` | last_px, last_qty, 매수 호가, 매도 호가 |
| `open24h` / `high24h` / `low24h` | 24시간 필드 |
| spot `vol24h` / `volCcy24h` | vol_24h_base / turnover_24h_quote |
| swap `volCcy24h` | vol_24h_base |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `markPx` / `idxPx` | mark_px / index_px |
| `fundingRate` / `nextFundingRate` | funding_rate / next_funding_rate |
| `fundingTime`, `nextFundingTime` | next_funding_ts_us, funding_interval_sec |
| `oiCcy` | open_interest_base |
| `details[].side`, `bkPx`, `sz` | liq_side (sell은 롱 청산), liq_px, liq_base_qty |

**bbo** (`bbo-tbt`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids[0]` / `asks[0]` `[px, sz, …]` | bid / ask. 스왑 수량은 계약 수 × 확인된 계약 크기 |
| `seqId` | update_id |
| `ts` | event_ts_us |

**candle** (`candle1m`, `candle1H`, …)

| 거래소 필드 | Canonical 필드 |
|---|---|
| 채널 이름 | interval / interval_sec |
| `[ts, o, h, l, c, vol, volCcy, volCcyQuote, confirm]` | open_ts_us, open, high, low, close |
| `vol` (spot) / `volCcy` (swaps) | vol_base |
| `volCcyQuote` | turnover_quote |
| `confirm` = `1` | is_closed |

## 알려진 한계

- 사용하는 계약 크기: `BTC-USDT-SWAP` 0.01, `ETH-USDT-SWAP` 0.1(기준 통화), `BTC-USD-SWAP` 100 USD. 그 밖의 스왑은 `raw_contracts`만 남기고 `base_qty: null`입니다.
- `books5`는 checksum 0을 보내므로 null로 기록합니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack okx_deriv_20261216T220000Z_raw_run-1-1.jsonl.zst -o okx.wsvault
wsvault read --summary okx.wsvault
wsvault read okx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("okx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('okx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
