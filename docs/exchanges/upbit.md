# Upbit

아카이브와 옵션에서 쓰는 거래소 이름: `upbit` · 시장: 현물 (KRW, BTC, USDT 마켓)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trade` (`ty`) | trade |
| `ticker` | ticker |
| `orderbook` | orderbook (스냅샷) |
| `candle.1s`, `candle.1m` | candle |
| 수집기 최우선 호가 행 (`c`, `a`/`b`) | bbo |
| 위에 없는 `ty` 값(A1 데이터에는 없음) | 정규화 미변환 (원본 무손실 저장) |

A1 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 행은 수집기 봉투 `{"r":ms,"m":{..}}`(또는 `us` / `local_ts_us`)이며, 페이로드는 축약(`SIMPLE`) 형식 `ty`, `cd`, `tp`, `tv`, …입니다.
- 심볼은 `KRW-BTC`로 들어와 `BTC-KRW`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `cd` | symbol / raw_symbol |
| `tp` | price |
| `tv` | base_qty |
| `ab` (`BID`/`ASK`) | side 1 / -1 |
| `sid` | trade_id (else `{event_ts_us}_0`) |
| `ttms` or `tms` | event_ts_us |
| `st` = `SNAPSHOT` | is_snapshot |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `tp` / `tv` | last_px / last_qty |
| `op` / `hp` / `lp` | open_24h / high_24h / low_24h (한계 참고) |
| `atv24h` / `atp24h` | vol_24h_base / turnover_24h_quote |
| `tms` | event_ts_us |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `obu[].bp` / `bs` | bids |
| `obu[].ap` / `as` | asks |
| `obu` 개수 | depth_limit |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `cdttmu` | open_ts_us |
| `op` / `hp` / `lp` / `tp` | open / high / low / close |
| `catv` / `catp` | vol_base / turnover_quote |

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

- `open_24h`, `high_24h`, `low_24h`는 최근 24시간이 아니라 00:00 UTC에 시작하는 거래소 거래일 기준입니다. 거래량은 최근 24시간 기준이며, `window_type`은 `rolling_24h`입니다.
- 호가창은 매번 전체 스냅샷이고 시퀀스 번호는 오지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
wsvault pack upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -o upbit.wsvault
wsvault read --summary upbit.wsvault
wsvault read upbit.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("upbit.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('upbit.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
