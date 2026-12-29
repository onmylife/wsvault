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

인버스 호가 지원 이전 · 실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 80,000행 중 4,854행 정규화 미변환: 코인 마진 스왑(`-USD-SWAP`)의 `books5`(수량이 USD 계약).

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
| `bids` / `asks` | 호가 레벨 (스왑은 × 계약 크기, 크기를 모르면 계약 수 `qty_contracts`) |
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

- 확인된 계약 크기: `BTC-USDT-SWAP` 0.01, `ETH-USDT-SWAP` 0.1(기준 통화), `BTC-USD-SWAP` 100 USD.
- 그 밖의 스왑은 크기를 추측하지 않습니다. 체결은 `raw_contracts`만 있고 `base_qty`는 null, 호가창은 계약 수(`["price", null, {"qty_contracts":"..."}]`), 티커의 체결·호가 수량과 청산 수량은 null입니다. `bbo-tbt`는 레코드를 만들지 않습니다(`rows_bad`로 집계). 원본은 모두 남습니다.
- 인버스 스왑의 `bbo-tbt`는 정규화 미변환입니다.
- `books5`는 checksum 0을 보내므로 null로 기록합니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws.okx.com/ws/v5/public`이고, 봉만 `wss://ws.okx.com/ws/v5/business`입니다.
- 내장 수집기는 거래 중인 모든 현물과 스왑의 `trades`, 모든 스왑의 `funding-rate`와 `open-interest`를 구독합니다.
- 전체 호가창(`books`, 스냅샷 뒤 변경분)은 BTC·ETH·SOL·XRP의 USDT 현물과 스왑, `BTC-USD-SWAP`만 받습니다. 나머지는 5단계 스냅샷 `books5`를 받아 심볼마다 1분에 한 번만 저장합니다.
- `tickers`, `mark-price`, `candle1m`은 BTC만 받습니다. `liquidation-orders`는 스왑, 만기 선물, 마진, 옵션을 받습니다.
- 연결 하나에 심볼 100개, 구독 요청 하나에 50개를 넣고 연결은 0.5초 간격으로 엽니다.
- 문서에 적힌 제한: 접속은 주소당 초당 3번, 구독 요청은 연결당 시간당 480번, 요청 하나는 64 KB까지.
- 연결을 유지하려면 글자 그대로 `ping`을 보냅니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 체크섬은 늘 0으로 와서 호가창 검사에 쓸 수 없습니다. 빠진 메시지는 `seqId`와 `prevSeqId`가 이어지는지로 확인하세요.

## 과거 자료

- 받을 수 있는 봉: 1분, 3분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월(현물과 무기한). 한 번에 100개씩 옵니다. 일·주·월은 UTC 날짜 기준으로 받습니다.
- 응답 안에 심볼이 없습니다.
- 호가창은 하루 한 파일(400단계, tar.gz)로 현물과 무기한을 받을 수 있습니다. 2026-08-05 파일부터 형식이 열이 많은 CSV로 바뀌었습니다.
- 펀딩비는 최근 약 3개월만 줍니다. 문서에 적힌 제한은 2초에 10번입니다.
- BTC 롱·숏 비율은 최근 180일을 줍니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 32% | 19% | 100% | 18% | 8.1% | 5.5% | 5.4% | 5.8배 작음 |
| 현물 호가창 | 47.6 MB | 35% | 21% | 100% | 20% | 9.0% | 6.7% | 6.7% | 5.3배 작음 |
| 현물 체결 | 14.5 MB | 20% | 11% | 100% | 10% | 5.4% | 2.5% | 2.5% | 8.2배 작음 |
| 현물 티커 | 4.76 MB | 12% | 5.9% | 100% | 5.7% | 2.3% | 1.7% | 1.7% | 7.1배 작음 |
| **선물 모든 채널** | 67.1 MB | 26% | 15% | 100% | 14% | 6.9% | 4.0% | 4.0% | 6.6배 작음 |
| 선물 호가창 | 24.6 MB | 34% | 20% | 100% | 20% | 9.9% | 7.4% | 7.4% | 4.7배 작음 |
| 선물 체결 | 29.0 MB | 18% | 8.9% | 100% | 8.6% | 4.2% | 1.7% | 1.7% | 10배 작음 |
| 선물 티커 | 1.35 MB | 14% | 7.3% | 100% | 6.7% | 2.5% | 1.9% | 1.9% | 7.4배 작음 |
| 선물 펀딩·미결제약정 | 12.0 MB | 22% | 10% | 100% | 10% | 4.5% | 2.2% | 2.2% | 10배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 21.4 | 0.22 | 126 | 0.08 | 379 |
| Parquet zstd | 12.5 | 0.36 | 123 | 0.12 | 340 |
| WSVault 레벨 1 | 67.1 | 1.1 | 279 | 1.7 | 205 |
| WSVault 레벨 2 | 12.3 | 2.1 | 189 | 2.0 | 222 |
| WSVault 레벨 3 | 5.42 | 10.9 | 368 | 2.4 | 322 |
| WSVault 레벨 4 | 3.69 | 24.3 | 398 | 2.2 | 339 |
| WSVault 레벨 5 | 3.66 | 53.8 | 397 | 2.2 | 338 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 17.6 | 0.23 | 125 | 0.08 | 317 |
| Parquet zstd | 9.86 | 0.36 | 128 | 0.12 | 305 |
| WSVault 레벨 1 | 67.1 | 1.2 | 261 | 1.9 | 205 |
| WSVault 레벨 2 | 9.50 | 2.1 | 164 | 2.0 | 220 |
| WSVault 레벨 3 | 4.62 | 13.2 | 350 | 2.2 | 308 |
| WSVault 레벨 4 | 2.67 | 30.6 | 363 | 2.3 | 302 |
| WSVault 레벨 5 | 2.65 | 53.8 | 359 | 2.3 | 302 |
<!-- /size-table -->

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
