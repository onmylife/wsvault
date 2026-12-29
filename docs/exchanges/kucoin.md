# KuCoin

아카이브와 옵션에서 쓰는 거래소 이름: `kucoin` · 시장: 현물, USDT-M 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `/market/match`, `/contractMarket/execution` | trade |
| `/market/ticker`, `/contractMarket/tickerV2` | bbo |
| `/spotMarket/level2Depth5`, `50`, `/contractMarket/level2Depth5`, `50` | orderbook (스냅샷) |
| `/market/level2`, `/contractMarket/level2` | orderbook (업데이트) |
| `/market/snapshot`, `/contractMarket/snapshot` | ticker |
| `/contract/instrument` (`mark.index.price`, `funding.rate`) | derivative |
| `/market/candles`, `/contractMarket/limitCandle` | candle |
| `welcome`, `ack`, `pong` | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 80,000행 중 169행 정규화 미변환: `pong`.

## 수집 파일과 봉투(envelope)

- 파일 이름: `kucoin_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"topic","type":"message","subject","data"}`. `/contract…` 토픽은 무기한입니다. `XBTUSDTM`은 `BTC-USDT`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `size` / `side` / `tradeId` | price / base_qty (무기한: raw_contracts, × 계약 크기) / side / trade_id |

**bbo**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bestBid` / `bestBidPrice`, `bestBidSize`, `bestAsk…`, `sequence` | bid / ask / update_id |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bids` / `asks`, `changes`, `change` ("price,side,size") | 호가 레벨 (무기한은 × 계약 크기, 크기를 모르면 계약 수 `qty_contracts`) |
| `sequence`, `sequenceStart` / `sequenceEnd` | seq_start / seq_end |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `lastTradedPrice`, `buy`, `sell`, `open`, `high`, `low`, `vol`, `volValue` | ticker 필드 |
| 무기한 `lastPrice`, `price24HoursBefore`, `highPrice`, `lowPrice`, `volume`, `turnover` | ticker 필드 |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `[t, o, c, h, l, volume, turnover]` | OHLC, vol_base, turnover_quote |
| perp `[t, o, c, h, l, turnover, lots]` | vol_base = lots × size |

**derivative** (`/contract/instrument`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| subject `mark.index.price`: `markPrice` / `indexPrice` | mark_px / index_px |
| subject `funding.rate`: `fundingRate` | funding_rate |
| `timestamp` | event_ts_us |

## 알려진 한계

- 확인된 계약 크기: `XBTUSDTM` 0.001, `ETHUSDTM` 0.01.
- 그 밖의 계약은 크기를 추측하지 않습니다. 체결은 `raw_contracts`만 있고 `level2Depth` 호가창은 계약 수로 줍니다. `tickerV2`, `limitCandle`, `/contractMarket/level2`는 레코드를 만들지 않습니다(`rows_bad`로 집계). 원본은 모두 남습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 정해진 WebSocket 주소가 없습니다. 접속할 때마다 `/api/v1/bullet-public`에 POST로 요청해 주소와 임시 토큰을 받습니다.
- 내장 수집기는 모든 현물의 `/market/match`와 모든 무기한의 `/contractMarket/execution`을 구독합니다.
- 호가창(`level2Depth50`)은 BTC·ETH·SOL·XRP만 받습니다. 티커, 봉, 마크 가격은 BTC만 받습니다.
- 연결 하나에 심볼 200개를 넣고, 토픽을 하나씩 0.12초 간격으로 구독합니다.
- 문서에 적힌 제한: 연결은 주소당 800개, 메시지는 10초에 100개, 현물 토픽은 연결당 400개.
- 75초 동안 아무것도 오지 않으면 죽은 연결로 보고 다시 접속합니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 무기한 메시지의 `sn`은 시각이 아니라 순번입니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주(현물과 무기한).
- 요청을 0.35초 간격으로 보내면 429가 옵니다. wsvault는 0.7초 간격으로 보냅니다.
- 응답 안에 심볼이 없습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 16% | 3.7% | 100% | 3.4% | 1.4% | 1.1% | 1.1% | 14배 작음 |
| 현물 호가창 | 58.2 MB | 14% | 2.3% | 100% | 2.0% | 0.80% | 0.64% | 0.64% | 21배 작음 |
| 현물 체결 | 6.95 MB | 21% | 12% | 100% | 12% | 6.2% | 4.8% | 4.8% | 4.4배 작음 |
| 현물 최우선 호가 | 1.85 MB | 9.9% | 4.2% | 100% | 3.8% | 1.5% | 1.3% | 1.3% | 7.6배 작음 |
| **선물 모든 채널** | 67.1 MB | 12% | 5.9% | 100% | 5.9% | 1.9% | 1.5% | 1.5% | 8.2배 작음 |
| 선물 호가창 | 25.8 MB | 12% | 5.8% | 100% | 5.7% | 2.2% | 1.8% | 1.8% | 6.7배 작음 |
| 선물 체결 | 2.36 MB | 15% | 8.1% | 100% | 7.8% | 2.6% | 2.1% | 2.1% | 7.1배 작음 |
| 선물 최우선 호가 | 38.4 MB | 11% | 5.5% | 100% | 5.6% | 1.4% | 1.2% | 1.1% | 9.5배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 10.7 | 0.08 | 118 | 0.03 | 348 |
| Parquet zstd | 2.51 | 0.08 | 116 | 0.03 | 302 |
| WSVault 레벨 1 | 67.1 | 0.70 | 269 | 0.58 | 204 |
| WSVault 레벨 2 | 2.26 | 1.7 | 168 | 0.56 | 221 |
| WSVault 레벨 3 | 0.96 | 7.7 | 378 | 0.75 | 356 |
| WSVault 레벨 4 | 0.75 | 71.6 | 387 | 0.95 | 364 |
| WSVault 레벨 5 | 0.75 | 72.8 | 387 | 0.97 | 364 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 8.36 | 0.12 | 130 | 0.06 | 258 |
| Parquet zstd | 3.98 | 0.21 | 130 | 0.08 | 254 |
| WSVault 레벨 1 | 67.1 | 0.89 | 257 | 0.62 | 202 |
| WSVault 레벨 2 | 3.94 | 2.1 | 155 | 0.67 | 223 |
| WSVault 레벨 3 | 1.27 | 8.3 | 331 | 1.2 | 307 |
| WSVault 레벨 4 | 1.02 | 117.0 | 396 | 1.1 | 340 |
| WSVault 레벨 5 | 1.02 | 113.2 | 392 | 1.1 | 340 |
<!-- /size-table -->

## 예제

```sh
wsvault pack kucoin_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o kucoin.wsvault
wsvault read --summary kucoin.wsvault
wsvault read kucoin.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("kucoin.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('kucoin.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
