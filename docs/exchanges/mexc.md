# MEXC

아카이브와 옵션에서 쓰는 거래소 이름: `mexc` · 시장: 현물

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `spot@public.aggre.deals.v3.api.pb` (protobuf 314) | trade |
| `spot@public.limit.depth.v3.api.pb@SYM@N` (303) | orderbook (스냅샷) |
| `spot@public.miniTicker(s)` (309 / 310) | ticker |
| REST 백필 행 (`"source":"rest-agg"`) | `is_backfill: true`인 trade (`--include-backfill` 없으면 제외) |
| 수집기 최우선 호가 행 | bbo |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `mexc_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 바이너리 프레임은 봉투 안에 `{"protobufBase64":".."}`로 보관되고 읽을 때 디코딩됩니다.
- 백필 행: `{"r","event_ms","symbol","source":"rest-agg","m":{"p","q","T","m",..}}`.

## 필드 매핑

**trade (deals)**

| 거래소 필드 | Canonical 필드 |
|---|---|
| field 1 / 2 | price / base_qty |
| field 3 (1 buy, 2 sell) | side |
| field 4 | event_ts_us |
| field 5 | trade_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 필드 1 / 2 레벨 | asks / bids |
| field 4 (version) | seq_start / seq_end |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 필드 2 / 5 / 6 | last_px / high_24h / low_24h |
| 필드 8 / 7 | vol_24h_base / turnover_24h_quote |

**백필 trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` | price / base_qty |
| `m` (매수자가 메이커) | side |
| `T` (초 단위로 절삭) | event_ts_us |
| — | trade_id `bf_{event_ts_us}_{recv_seq}_{sub_idx}` |

**bbo** (수집기 최우선 호가 행)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c` | symbol / raw_symbol |
| `b` / `bs` | bid_px / bid_qty (가격이나 수량이 0이면 그쪽 `null`) |
| `a` / `as` | ask_px / ask_qty (같음) |
| (계산) | mid_px / spread, 양쪽이 있을 때 |
| `t` | event_ts_us |
| — | update_id `null` |

## 알려진 한계

- 백필 체결은 같은 시간대의 WebSocket 체결과 겹칠 수 있어 기본으로 제외합니다(요약의 `backfill_excluded`).
- 미니 티커는 시가를 보내지 않아 `open_24h`가 null입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack mexc_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o mexc.wsvault
wsvault read --summary mexc.wsvault
wsvault read mexc.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("mexc.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('mexc.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
