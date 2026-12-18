# Bithumb

아카이브와 옵션에서 쓰는 거래소 이름: `bithumb` · 시장: 현물 (KRW 마켓, BTC 마켓)

!!! info "업비트와 같은 프로토콜·스키마"
    빗썸 공개 WebSocket은 업비트와 같은 SIMPLE 형식(`ty`, `cd`, `tp`, `tv`, …)을 쓰고, wsvault도 같은 파서로
    읽습니다. 다만 이 페이지는 빗썸만으로 완결되도록 채널, 필드, 단위, 예외를 모두 따로 적습니다. 업비트와
    다른 점(거래일 시작 시각, 호가창 시각 단위 등)은 [알려진 한계](#known-limits)에 있습니다.

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 (`ty`) / 수집 스트림 | Canonical 레코드 (`read`) |
|---|---|
| `trade` (스트림 `trade`) | trade |
| `ticker` (스트림 `ticker`) | ticker |
| `orderbook` (스트림 `orderbook`) | orderbook (스냅샷) |
| 수집기 최우선 호가 행 `{"c","a","as","b","bs","t",…}` (스트림 `top`) | bbo |
| 위 네 가지 외의 `ty` 값 | 정규화 미변환 (원본 무손실 저장). A1 데이터에는 없음 |
| `candle.*` | 수집하지 않음 (A1에 데이터 없음, 검증 안 됨) |

A1 실측(2026-12-18 03:00 UTC 한 시간, 파일 전체): `trade` 34,292행 → trade 34,292, `ticker` 9,358행 →
ticker 9,358, `orderbook` 237,475행 → orderbook 237,475, `top` 790,572행 → bbo 790,572. 정규화 미변환·미인식·
불량 행은 모두 0입니다.

## 수집 파일과 봉투(envelope)

- 파일 이름: 스트림마다 한 시간 파일 하나.
  `bithumb_spot_20261218T030000Z_trade_run-1-1.jsonl.zst`, `…_ticker_…`, `…_orderbook_…`, `…_top_…`
  ([수집기 규격](../guide/collector-spec.md) 참고). 접두어 `bithumb_spot`에서 거래소 `bithumb`, 시장 `spot`이
  정해집니다.
- 행 형태: 수집기 봉투 `{"r":수신시각_ms,"m":{…}}`. `m`이 빗썸이 보낸 메시지 그대로입니다
  (`us` / `local_ts_us`가 있으면 그쪽이 수신 시각으로 쓰입니다).
- 메시지 형식: SIMPLE 축약 키. 예: `{"ty":"trade","cd":"KRW-BTC","tp":…,"tv":…,"ab":"BID","sid":…,"ttms":…,"tms":…,"st":"REALTIME"}`.
- `top` 스트림은 빗썸 메시지가 아니라 수집기가 쓰는 최우선 호가 행입니다:
  `{"c":"KRW-PUNDIX","b":85.74,"bs":5832.5169,"a":86,"as":161.1286,"t":1797562799955318,"tas":…,"tbs":…}`.
- 심볼: `cd`(또는 `c`)가 `호가통화-기준통화`로 오며 `기준통화-호가통화`로 바뀝니다. `KRW-BTC` → `BTC-KRW`,
  `BTC-ETH` → `ETH-BTC`. `raw_symbol`에는 보낸 그대로 남습니다.

## 필드 매핑

모든 수치는 빗썸이 보낸 자릿수 그대로의 문자열(decimal)입니다. 가격은 호가통화(KRW 마켓은 KRW, BTC 마켓은
BTC), 수량은 기준통화 단위입니다.

**trade**

| 거래소 필드 | Canonical 필드 | 단위·규칙 |
|---|---|---|
| `cd` | symbol / raw_symbol | `KRW-BTC` → `BTC-KRW` |
| `tp` | price | 호가통화 |
| `tv` | base_qty | 기준통화 |
| (계산) | quote_qty | `tp × tv`, 정확한 고정소수점 |
| `ab` (`BID` / `ASK`) | side `1` / `-1` | 테이커 방향(`BID` = 매수 테이커) |
| `sid` | trade_id | 없으면 `{event_ts_us}_0` |
| `ttms` (ms), 없으면 `tms` | event_ts_us | µs로 변환 |
| `st` = `SNAPSHOT` | is_snapshot | A1의 체결은 모두 `REALTIME` |
| — | is_liquidation, raw_contracts | 현물이므로 `null` |
| `pcp`, `c`, `cp`, `td`, `ttm` | (쓰지 않음) | 전일 종가·변동 정보, 원본에만 보존 |

**ticker**

| 거래소 필드 | Canonical 필드 | 단위·규칙 |
|---|---|---|
| `tp` / `tv` | last_px / last_qty | 0인 가격은 `null` |
| `op` / `hp` / `lp` | open_24h / high_24h / low_24h | 빗썸 거래일(00:00 KST = 15:00 UTC 시작) 기준, 0이면 `null` |
| `atv24h` | vol_24h_base | 롤링 24시간, 기준통화 |
| `atp24h` | turnover_24h_quote | 롤링 24시간, 호가통화 |
| `tms` (ms), 없으면 `ttms` | event_ts_us | |
| — | bid_px, bid_qty, ask_px, ask_qty | 티커에 최우선 호가가 없어 `null` |
| — | window_type | `rolling_24h` |
| `atv`, `atp`, `pcp`, `c`, `cp`, `scp`, `cr`, `scr`, `aav`, `abv`, `h52wp`, `h52wdt`, `l52wp`, `l52wdt`, `ms`, `its`, `dd`, `mw`, `tdt`, `ttm`, `ttms`, `ab` | (쓰지 않음) | 원본에만 보존 |

**orderbook**

| 거래소 필드 | Canonical 필드 | 단위·규칙 |
|---|---|---|
| `obu[].bp` / `obu[].bs` | bids `[가격, 수량]` | 가격 내림차순 |
| `obu[].ap` / `obu[].as` | asks `[가격, 수량]` | 가격 오름차순 |
| `obu` 개수 | depth_limit | A1은 15 |
| `tms` (**µs**) | event_ts_us | 빗썸 호가창은 µs로 보냄(체결·티커는 ms) |
| — | is_snapshot | 항상 `true`(매 메시지가 전체 스냅샷) |
| — | seq_start, seq_end, seq_prev, checksum | 보내지 않아 `null` |
| 가격 또는 수량이 0인 단계 | (버림) | 빈 자리 채움값. 예: 1단계 `as: 0.0000` |
| `tas`, `tbs`, `lv`, `st` | (쓰지 않음) | 총 잔량·묶음 단위, 원본에만 보존 |

**bbo** (수집기 최우선 호가 행, 스트림 `top`)

| 행 필드 | Canonical 필드 | 단위·규칙 |
|---|---|---|
| `c` | symbol / raw_symbol | `KRW-PUNDIX` → `PUNDIX-KRW` |
| `b` / `bs` | bid_px / bid_qty | 가격이나 수량이 0이면 그쪽 호가는 `null` |
| `a` / `as` | ask_px / ask_qty | 같음 |
| (계산) | mid_px / spread | 양쪽이 있을 때만 |
| `t` (µs) | event_ts_us | |
| — | update_id | `null` |
| `tas`, `tbs` | (쓰지 않음) | 원본에만 보존 |

## 알려진 한계 {#known-limits}

- **티커 시가·고가·저가는 빗썸 거래일 기준**입니다. 거래일은 00:00 KST(15:00 UTC)에 시작하며(업비트는
  00:00 UTC), 그날 첫 틱은 `op` = `lp` = 0을 보냅니다. 0인 가격은 `null`로 기록합니다. 거래량(`atv24h`,
  `atp24h`)은 롤링 24시간이라 `window_type`은 `rolling_24h`입니다.
- **시각 단위가 채널마다 다릅니다.** 호가창 `tms`는 µs, 체결·티커 `tms` / `ttms`는 ms입니다. 크기로 판별해
  모두 µs로 맞춥니다.
- **호가창은 매번 전체 스냅샷**이고 순번·체크섬이 없어 연속성 검증은 할 수 없습니다.
- **티커에는 최우선 호가가 없습니다.** 최우선 호가는 `top` 스트림의 bbo 레코드로 보세요.
- 정규화 미변환 행도 원본은 모두 아카이브에 그대로 있습니다(`read --raw`).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 예제

```sh
# 압축(원본 100% 무손실) 후 검증
wsvault pack bithumb_spot_20261218T030000Z_trade_run-1-1.jsonl.zst -o bithumb_trade.wsvault
wsvault verify bithumb_trade.wsvault

# 행 수와 레코드 종류별 집계
wsvault read --summary bithumb_trade.wsvault

# 표준 레코드: 체결 5건, 특정 심볼(표준 표기나 빗썸 표기 모두 가능)
wsvault read bithumb_trade.wsvault -t trade --limit 5
wsvault read bithumb_trade.wsvault -s KRW-BTC --limit 5

# 원본 행 그대로, 레코드의 원본 행 찾기, 원래 파일로 복원
wsvault read --raw bithumb_trade.wsvault --limit 3
wsvault read bithumb_trade.wsvault --source-row 0
wsvault unpack bithumb_trade.wsvault -o restored.jsonl
```

```python
import wsvault
for rec in wsvault.read("bithumb_trade.wsvault", types="trade", symbols="BTC-KRW", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["quote_qty"], rec["side"])

for rec in wsvault.read("bithumb_top.wsvault", types="bbo", limit=3):
    print(rec["symbol"], rec["bid_px"], rec["ask_px"], rec["spread"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bithumb_trade.wsvault', { types: 'trade', symbols: 'BTC-KRW', limit: 5 }))
  console.log(rec.symbol, rec.price, rec.base_qty, rec.side);
for await (const rec of w.read('bithumb_orderbook.wsvault', { types: 'orderbook', limit: 1 }))
  console.log(rec.symbol, rec.depth_limit, rec.bids[0], rec.asks[0]);
```
