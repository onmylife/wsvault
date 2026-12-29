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

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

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

## 수집할 때 알아둘 점

- 주소는 `wss://ws.bitget.com/v2/ws/public`입니다. 내장 수집기는 거래 중인 모든 현물과 USDT 무기한의 `trade`를 구독합니다.
- `books15`와 `ticker`는 BTC·ETH·SOL·XRPUSDT만, `candle1m`은 무기한 BTCUSDT만 받습니다. 모든 심볼로 넓히면 `books15`는 초당 약 12,000행, `ticker`는 초당 약 17,000행이 됩니다(2026-12-28).
- 연결 하나에 심볼 100개, 구독 요청 하나에 40개를 넣고 연결은 1초 간격으로 엽니다.
- 문서에 적힌 제한: 채널은 연결당 1,000개(50개 미만 권장), 구독 요청은 시간당 240번, 요청 하나는 4,096바이트, 연결은 주소당 100개.
- 연결을 유지하려면 글자 그대로 `ping`을 보냅니다. 거래가 드문 심볼만 모인 연결은 오래 조용할 수 있습니다. `pong`이 오면 살아 있는 연결입니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- UTC 18:00과 21:00에 여러 거래소의 연결이 같은 순간에 끊기는 일을 이틀 연속 보았습니다(2026-12-28, 29). 대개 1~2초 안에 다시 붙습니다.
- 심볼에 한자가 들어 있는 것도 있습니다(`哈基米USDT`). 이 심볼은 봉 요청에 `invalid symbol`로 답했습니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월(현물과 무기한). 한 번에 200개씩 옵니다.
- 요청을 0.35초 간격으로 보내면 거절 표시 없이 연결이 끊깁니다. wsvault는 0.5초 간격으로 보냅니다.
- 현물 일봉은 16:00 UTC에 시작하고, 무기한 일봉은 00:00 UTC에 시작하는 것으로 받습니다. 둘을 날짜로 맞대면 안 됩니다.
- 거래소에 지난 체결을 내려받는 화면이 있습니다. 자동으로 받을 수 있는지는 확인 안 됨.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 17% | 7.5% | 100% | 7.8% | 3.3% | 2.3% | 2.3% | 7.4배 작음 |
| 현물 호가창 | 44.1 MB | 15% | 6.3% | 100% | 6.3% | 2.3% | 1.8% | 1.8% | 8.1배 작음 |
| 현물 체결 | 12.6 MB | 20% | 12% | 100% | 11% | 4.5% | 3.8% | 3.8% | 5.4배 작음 |
| 현물 티커 | 10.1 MB | 13% | 6.2% | 100% | 5.6% | 3.5% | 1.5% | 1.5% | 8.5배 작음 |
| **선물 모든 채널** | 67.1 MB | 17% | 7.5% | 100% | 7.7% | 2.7% | 2.2% | 2.2% | 7.5배 작음 |
| 선물 호가창 | 26.3 MB | 16% | 7.3% | 100% | 7.2% | 2.6% | 2.0% | 2.0% | 8.0배 작음 |
| 선물 체결 | 19.5 MB | 18% | 10% | 100% | 10.0% | 3.8% | 3.4% | 3.4% | 5.2배 작음 |
| 선물 티커 | 21.1 MB | 10% | 4.0% | 100% | 3.6% | 1.1% | 0.85% | 0.85% | 12배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 11.5 | 0.14 | 123 | 0.05 | 346 |
| Parquet zstd | 5.07 | 0.16 | 125 | 0.07 | 351 |
| WSVault 레벨 1 | 67.1 | 0.77 | 290 | 1.5 | 203 |
| WSVault 레벨 2 | 5.24 | 1.5 | 149 | 1.6 | 222 |
| WSVault 레벨 3 | 2.23 | 6.7 | 317 | 1.5 | 282 |
| WSVault 레벨 4 | 1.56 | 21.1 | 337 | 2.0 | 282 |
| WSVault 레벨 5 | 1.53 | 74.7 | 343 | 1.6 | 282 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 11.2 | 0.17 | 126 | 0.06 | 327 |
| Parquet zstd | 5.03 | 0.25 | 124 | 0.09 | 334 |
| WSVault 레벨 1 | 67.1 | 1.1 | 254 | 1.6 | 205 |
| WSVault 레벨 2 | 5.18 | 2.1 | 210 | 1.7 | 224 |
| WSVault 레벨 3 | 1.84 | 11.2 | 329 | 1.9 | 239 |
| WSVault 레벨 4 | 1.50 | 27.9 | 335 | 1.5 | 256 |
| WSVault 레벨 5 | 1.49 | 109.8 | 348 | 1.9 | 254 |
<!-- /size-table -->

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
