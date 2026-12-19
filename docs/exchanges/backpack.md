# Backpack

아카이브와 옵션에서 쓰는 거래소 이름: `backpack` · 시장: 현물(`BTC_USDC`), 무기한(`BTC_USDC_PERP`, USDC 정산). 한 연결에 둘 다 담기며 시장은 심볼의 `_PERP`로 정합니다.

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade.<symbol>` | trade |
| `bookTicker.<symbol>` | bbo |
| `depth.200ms.<symbol>` | orderbook (업데이트) |
| `markPrice.<symbol>` | derivative (`mark_funding`) |
| `openInterest.<symbol>` | derivative (`open_interest`) |
| `kline.1m.<symbol>` | candle |

A1 실측(2026-12-18 10:00 UTC): 무기한 파일 142,959행, 현물 파일 70,978행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `backpack_perp_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"stream":"<채널>.<심볼>","data":{"e",..}}`. 시각은 µs입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` / `t` | price / base_qty / trade_id |
| `m` (매수자가 메이커): true → sell, false → buy | side |
| `T` | event_ts_us |

**bbo**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `b`, `B`, `a`, `A` / `u` | bid_px, bid_qty, ask_px, ask_qty / update_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `U` / `u` | seq_start / seq_end |
| `b` / `a` (수량 0은 그 가격 삭제) | 호가 레벨 |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `markPrice`: `p` / `i` / `f` / `n` | mark_px / index_px / funding_rate / next_funding_ts_us |
| `openInterest`: `o` | open_interest_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 스트림의 `1m` | interval |
| `t` (ISO, UTC) | open_ts_us |
| `o`, `h`, `l`, `c` / `v` / `n` / `X` | open, high, low, close / vol_base / trade_count / is_closed |

## 알려진 한계

- `m`이 체결 방향을 정한다는 것은 직전 최우선 호가와의 비교로 확인했습니다(현물·무기한 2시간, 2,265건 중 반대 쪽 9건). 1분 캔들의 `v`·`n`은 그 분의 체결 합계·건수와 같습니다(마감된 717분 중 715분).
- 미결제약정 `o`는 기초자산 수량입니다(BTC 무기한이 197 안팎: USD 금액일 수 없음).
- 펀딩 주기와 캔들 거래대금은 행에 없어 `null`입니다. 거래가 없던 분의 캔들은 가격이 `null`이고 `trade_count` 0입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack backpack_perp_20261218T100000Z_raw_run-1-1.jsonl.zst -o backpack.wsvault
wsvault read --summary backpack.wsvault
wsvault read backpack.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("backpack.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('backpack.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
