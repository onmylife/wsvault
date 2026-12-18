# Phemex

아카이브와 옵션에서 쓰는 거래소 이름: `phemex` · 시장: 현물(스케일된 정수), USDT 무기한(실수 값, `_p` 채널)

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
| `spot_market24h` | ticker |
| `perp_market24h_pack_p` | ticker + derivative |
| `tick_p` (`.M<SYM>`) | derivative (마크 가격) |
| `result` / `error` 응답 | 정규화 미변환 (원본 무손실 저장) |

## 수집 파일과 봉투(envelope)

- 파일 이름: `phemex_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 현물 값은 스케일된 정수(`Ep`, `Ev`)이며, 스케일은 행(`priceScale`, `qtyScale`, `valueScale`)이나 알려진 심볼 표에서 가져옵니다.
- 24시간 팩은 필드 이름을 스냅샷에서만 보내므로, 읽기는 그 행부터 시작해야 합니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[ts_ns, side, price, qty]` | event_ts_us, side, price, base_qty, trade_id는 `{ts_ns}_{i}` (거래소가 보내지 않음) |

**ticker와 derivative (팩)**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastRp`, `bidRp`, `askRp`, `openRp`, `highRp`, `lowRp`, `volumeRq`, `turnoverRv` | ticker 필드 |
| `markRp`, `indexRp`, `fundingRateRr`, `predFundingRateRr` | derivative 필드 |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[ts, interval, lastClose, open, high, low, close, volume, turnover]` | candle 필드 |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `book` `bids` / `asks` `[priceEp, qtyEv]` | `priceScale` / `qtyScale`로 나눈 단계 |
| 무기한 `orderbook_p` `bids` / `asks` `[price, qty]` | 단계(실제 값) |
| `type` `snapshot` / `incremental`, `depth` | is_snapshot, depth_limit(스냅샷) |
| `sequence` | seq_start = seq_end |
| `timestamp` | event_ts_us |

## 알려진 한계

- 행에도 알려진 표에도 스케일이 없는 현물 심볼(`sBTCUSDT`)은 정규화 미변환입니다(원본 무손실 저장).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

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
