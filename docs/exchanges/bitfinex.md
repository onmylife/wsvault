# Bitfinex

아카이브와 옵션에서 쓰는 거래소 이름: `bitfinex` · 시장: 현물, 무기한(`F0`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades` (`te`, snapshots) | trade |
| `trades` `tu` | 정규화 미변환 (원본 무손실 저장) · 같은 체결의 반복 |
| `ticker` | ticker |
| `book` | orderbook (스냅샷 / 업데이트) |
| `candles` | candle |
| `status` `deriv:*` | derivative (마크 가격, 미결제약정) |
| `status` `liq:global` | derivative (liquidation) |
| `hb`(하트비트), `cs`(체크섬), `event` 행 | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 80,000행 중 1,233행 정규화 미변환: 체결 업데이트 `tu` 713, 하트비트 `hb` 453, `pong` 50, `subscribed` 17.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bitfinex_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 데이터 행은 `[chanId, payload]`이고, 채널은 `{"event":"subscribed","chanId",..}` 행으로만 알 수 있습니다. **수집기는 파일마다 시작 부분에 구독 응답을 다시 써야 합니다.** 그렇지 않으면 그 파일의 행은 `unknown`이 됩니다.
- `tBTCUSD`는 `BTC-USD`가 되고, `UST`(테더)는 `USDT`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[ID, MTS, AMOUNT, PRICE]` | trade_id, event_ts_us, base_qty = abs(AMOUNT), side = 부호, price |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[BID, BID_SIZE, ASK, ASK_SIZE, CHANGE, _, LAST, VOLUME, HIGH, LOW]` | ticker 필드, open_24h = LAST − CHANGE |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[PRICE, COUNT, AMOUNT]` | 호가 레벨, AMOUNT > 0이면 매수, < 0이면 매도, COUNT 0이면 삭제 |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| status `[14]` / `[7]` / `[17]` | mark_px / next_funding_ts_us / open_interest_base |
| 청산 `[5]` / `[11]` | liq_side와 liq_base_qty / liq_px |

**candle** (`candles`, key `trade:1m:tBTCUSD`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| key `trade:INTERVAL:SYMBOL` | interval / interval_sec, symbol |
| `[MTS, OPEN, CLOSE, HIGH, LOW, VOLUME]` | open_ts_us, open, close, high, low, vol_base |
| — | turnover_quote, trade_count, is_closed `null`. 스냅샷 배열은 캔들마다 레코드 하나 |

## 알려진 한계

- `status`의 펀딩 필드(누적인지 현재 값인지)는 데이터로 확정할 수 없어 매핑하지 않습니다.
- 티커에는 거래소 시각이 없어 `event_ts_us`는 수신 시각입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack bitfinex_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o bitfinex.wsvault
wsvault read --summary bitfinex.wsvault
wsvault read bitfinex.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bitfinex.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bitfinex.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
