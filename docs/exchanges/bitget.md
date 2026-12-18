# Bitget

아카이브와 옵션에서 쓰는 거래소 이름: `bitget` · 시장: 현물, USDT-M 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade` | trade |
| `books1` | bbo |
| `books5`, `books15` | orderbook (스냅샷) |
| `books` | orderbook (스냅샷 / 업데이트) |
| `ticker` | ticker (무기한은 derivative와 미결제약정 추가) |
| `candle*` | candle |
| 구독 응답, `pong` | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bitget_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"action","arg":{"instType","channel","instId"},"data":[..],"ts"}`. `instType`이 `SPOT`이면 현물, 그 외는 무기한입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `size` / `side` / `tradeId` / `ts` | price / base_qty / side / trade_id / event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` | 호가 레벨 |
| `seq` / `pseq` | seq_start, seq_end / seq_prev |
| `checksum` (`books`만) | checksum |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastPr`, `bidPr` `bidSz`, `askPr` `askSz`, `open24h`, `high24h`, `low24h` | ticker 필드 |
| `baseVolume` / `quoteVolume` | vol_24h_base / turnover_24h_quote |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `markPrice` / `indexPrice` / `fundingRate` / `nextFundingTime` | mark_funding 필드 |
| `holdingAmount` | open_interest_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[ts, o, h, l, c, baseVol, quoteVol]` | open_ts_us, OHLC, vol_base, turnover_quote |

**bbo** (`books1`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids[0]` / `asks[0]` `[price, size]` | bid / ask (0이면 그쪽 `null`) |
| `seq` | update_id |
| `ts` | event_ts_us |

## 알려진 한계

- 코인 마진(`BTCUSD`) 계약은 지원하지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack bitget_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitget.wsvault
wsvault read --summary bitget.wsvault
wsvault read bitget.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitget.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitget.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
