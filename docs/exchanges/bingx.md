# BingX

아카이브와 옵션에서 쓰는 거래소 이름: `bingx` · 시장: 현물, USDT-M 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `SYM@trade` | trade |
| `SYM@bookTicker` | bbo |
| `SYM@depthN` | orderbook (스냅샷) |
| `SYM@ticker` | ticker |
| `SYM@markPrice` | derivative |
| `SYM@kline_*` | candle |
| `SYM@lastPrice`, `ping`, 응답 | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `bingx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기는 gzip을 푼 JSON `{"code","dataType":"SYM@kind","data"}`을 저장합니다. 시장은 파일 이름에서 정해집니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` / `q` / `t` / `T` | price / base_qty / trade_id / event_ts_us |
| `m` (매수자가 메이커) | 무기한은 side, 현물은 0 |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `c`, `L`, `B` `b`, `A` `a`, `h`, `l`, `v`, `q` | ticker 필드 |
| `o` | open_24h. `O`가 `E`보다 하루 앞일 때만 채우고, 아니면 `null` |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 무기한 `[{o,h,l,c,v,T}]`, 현물 `K{t,o,h,l,c,v,q,n}` | candle 필드 |

**bbo** (`SYM@bookTicker`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `b` / `B`, `a` / `A` | bid / ask |
| `u` | update_id |
| `T`, else `E` | event_ts_us |

**orderbook** (`SYM@depthN`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks` `[price, qty]` | 스냅샷, depth_limit N |
| `ts`, else `timestamp` | event_ts_us |

**derivative** (`SYM@markPrice`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `p` | mark_px |
| `E` | event_ts_us |

## 알려진 한계

- 현물 체결 방향: 현물에서 `m`의 의미를 데이터로 확정할 수 없어 `side`는 0입니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 내장 수집기는 무기한만 받습니다. 주소는 `wss://open-api-swap.bingx.com/swap-market`입니다. 메시지는 gzip으로 압축되어 옵니다.
- 거래소가 ping을 보내면 답해야 합니다. 수집기가 먼저 보내지는 않습니다.

| 채널 | 종목 |
|---|---|
| `@trade` | 거래 중인 계약 전부(1,310개, 연결 15개, 2026-12-29) |
| `@depth20@500ms` | BTC, ETH, SOL, XRP의 USDT 계약 |
| `@ticker`, `@kline_1m` | BTC-USDT |

- 문서에서 연결과 구독의 한도를 찾지 못했습니다. 수집기는 연결 하나에 100종목을 넣고, 구독은 0.05초, 새 연결은 1초 간격으로 보냅니다. 이 값은 저희가 정한 것입니다.
- `depth20`은 변경분이 아니라 매번 상위 20단계 전체입니다.

데이터에서 조심할 점:

- 무기한 `ticker`의 `o`는 24시간 전 가격이 아니라 1–3분 전 가격입니다. 그래서 `open_24h`를 비워 둡니다.
- 1분봉이 그 분의 체결과 맞은 비율은 38.17%뿐이었습니다(2026-12-24). 이 봉으로 체결이 빠졌는지 판단하지 마십시오.

## 과거 자료

- 무기한 봉: 1m, 3m, 5m, 15m, 30m, 1h, 4h, 1d, 1w, 1M이 있습니다. 한 번에 1,000개를 주며, 끝에서부터 거꾸로 받아 갑니다. WSVault는 2020-01-01부터 요청합니다.
- 응답에 종목 이름이 없습니다. 이름은 파일 이름으로만 알 수 있습니다.
- 현물 봉은 WSVault가 내려받지 않습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 26% | 13% | 100% | 12% | 8.2% | 5.3% | 5.3% | 4.9배 작음 |
| 호가창 | 13.6 MB | 19% | 8.1% | 100% | 7.8% | 4.6% | 3.8% | 3.8% | 5.2배 작음 |
| 체결 | 52.6 MB | 24% | 14% | 100% | 12% | 3.6% | 3.1% | 3.0% | 7.8배 작음 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 17.3 | 0.27 | 123 | 0.08 | 318 |
| Parquet zstd | 8.61 | 0.31 | 124 | 0.11 | 308 |
| WSVault 레벨 1 | 67.1 | 0.84 | 305 | 0.58 | 204 |
| WSVault 레벨 2 | 7.93 | 1.7 | 169 | 0.69 | 226 |
| WSVault 레벨 3 | 5.53 | 5.4 | 452 | 1.1 | 419 |
| WSVault 레벨 4 | 3.57 | 175.1 | 476 | 1.2 | 431 |
| WSVault 레벨 5 | 3.57 | 183.1 | 514 | 1.4 | 431 |
<!-- /size-table -->

## 예제

```sh
wsvault pack bingx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o bingx.wsvault
wsvault read --summary bingx.wsvault
wsvault read bingx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("bingx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('bingx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
