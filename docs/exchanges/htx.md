# HTX

아카이브와 옵션에서 쓰는 거래소 이름: `htx` · 시장: 현물, USDT 선형 스왑

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `market.*.trade.detail` | trade |
| `market.*.bbo` | bbo |
| `market.*.depth.*`, `market.*.mbp.refresh.N` | orderbook (스냅샷) |
| `market.*.ticker` (spot), `market.*.detail` | ticker |
| `market.*.kline.*` | candle |
| `market.*.mark_price.*`, `market.*.index.*` | derivative (종가가 현재 값) |
| notify `funding_rate`, `liquidation_orders` | derivative |
| `ping`, `subbed`, `op` 응답 | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 51,786행 중 8행 정규화 미변환: 구독 응답(`id`).

## 수집 파일과 봉투(envelope)

- 파일 이름: `htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기는 gzip을 푼 JSON을 저장합니다. 형태는 `{"ch","ts","tick"}`, 스왑 알림은 `{"op":"notify","topic","data"}`입니다. 하이픈이 있는 심볼(`BTC-USDT`)은 스왑입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| spot `amount` / `tradeId` | base_qty / trade_id |
| swap `quantity` / `amount` / `id` | base_qty / raw_contracts / trade_id |
| `direction` | side |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastPrice` 또는 `close`, `bid`, `ask`, `open`, `high`, `low` | ticker 필드 (스왑의 시가·고가·저가는 null, 한계 참고) |
| `amount` / `vol` (swap: `trade_turnover`) | vol_24h_base / turnover_24h_quote |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `funding_rate` / `estimated_rate` / `settlement_time` | funding_rate / next_funding_rate / next_funding_ts_us |
| `direction`, `price`, `amount` | liq_side (sell은 롱 청산), liq_px, liq_base_qty |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `id` / OHLC / `amount` / `vol` / `count` | open_ts_us / OHLC / vol_base / turnover_quote / trade_count |

**bbo** (`market.SYM.bbo`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `bid` / `bidSize`, `ask` / `askSize` | bid / ask |
| 무기한 `bid` / `ask` `[price, contracts]` | bid / ask. 계약 수 × 확인된 계약 크기 |
| 현물 `seqId`, 무기한 `version` | update_id |
| `quoteTime`, else `ts` | event_ts_us |

**orderbook** (`depth.*`, `mbp.refresh.N`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `tick.bids` / `tick.asks` `[price, qty]` | 스냅샷 단계(무기한: 계약 수 × 확인된 계약 크기, 크기를 모르면 계약 수 `qty_contracts`) |
| `mbp.refresh.N` | depth_limit N |
| 현물 `seqNum`, 없으면 `version`. 무기한 `mrid` | seq_start = seq_end |
| `tick.ts`, else `ts` | event_ts_us |

## 알려진 한계

- 사용하는 계약 크기: `BTC-USDT` 0.001, `ETH-USDT` 0.01. 그 밖의 스왑도 체결, 마크 가격, 지수는 레코드가 되고 `depth.*` 호가창은 계약 수로 줍니다. `bbo`, `detail`, `kline`은 레코드를 만들지 않습니다(`rows_bad`로 집계, 원본 무손실 저장).
- 스왑 `detail`의 시가·고가·저가는 최근 24시간이 아니라 16:00 UTC에 시작하는 하루의 값이라 null로 둡니다. 거래량은 최근 24시간입니다.
- 스왑 호가창의 `version`은 초 단위 시각이라 같은 값이 여러 번 나옵니다. 순번으로는 `mrid`를 씁니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 현물 주소는 `wss://api.huobi.pro/ws`, 스왑 주소는 `wss://api.hbdm.com/linear-swap-ws`입니다. 메시지는 gzip으로 눌려 옵니다.
- 내장 수집기는 모든 현물과 스왑의 `trade.detail`을 구독합니다.
- 호가창 `depth.step0`은 매번 150단계 전체가 옵니다. 현물은 BTC·ETH·SOL·XRP, 스왑은 BTC-USDT와 ETH-USDT만 받습니다. 티커와 1분봉은 BTC만 받습니다.
- 연결 하나에 심볼 100개를 넣고 0.05초 간격으로 구독합니다. 문서에서 구독 수 제한은 찾지 못했습니다.
- 서버가 `{"ping":…}`을 보내면 같은 값으로 `pong`을 보내야 합니다. 약 100분 뒤 `1003 "ping check expired"`로 닫힌 적이 있습니다(2026-12-24).
- 75초 동안 아무것도 오지 않으면 죽은 연결로 보고 다시 접속합니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 구독하면 마지막 체결이 한 번 더 옵니다. 이런 체결에는 `is_snapshot: true`를 붙입니다.
- 청산과 펀딩비 알림은 다른 연결이 필요해 내장 수집기는 받지 않습니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월.
- 현물은 기간을 지정해도 무시하고 늘 최신 2,000개만 줍니다. 더 오래된 현물 봉은 이 방법으로 받을 수 없습니다. 스왑은 시작과 끝을 지정할 수 있습니다.
- 현물의 마지막 봉은 아직 끝나지 않은 봉이고, 일봉은 16:00 UTC에 시작합니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 67.1 MB | 36% | 10% | 100% | 9.6% | 7.6% | 4.8% | 4.8% | 7.6배 작음 |
| 현물 호가창 | 35.6 MB | 29% | 5.1% | 100% | 5.0% | 2.6% | 2.2% | 2.2% | 13배 작음 |
| 현물 체결 | 29.1 MB | 27% | 15% | 100% | 15% | 15% | 8.4% | 8.4% | 3.2배 작음 |
| 현물 티커 | 2.41 MB | 13% | 6.6% | 100% | 6.2% | 2.7% | 2.2% | 2.2% | 5.7배 작음 |
| **선물 모든 채널** | 67.1 MB | 21% | 3.1% | 100% | 2.9% | 1.2% | 0.93% | 0.93% | 22배 작음 |
| 선물 호가창 | 65.2 MB | 20% | 2.8% | 100% | 2.6% | 1.1% | 0.80% | 0.80% | 25배 작음 |
| 선물 체결 | 1.58 MB | 24% | 14% | 100% | 13% | 6.1% | 5.3% | 5.3% | 4.6배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 24.4 | 0.29 | 123 | 0.08 | 390 |
| Parquet zstd | 6.97 | 0.25 | 121 | 0.08 | 345 |
| WSVault 레벨 1 | 67.1 | 0.83 | 275 | 0.52 | 204 |
| WSVault 레벨 2 | 6.47 | 2.5 | 209 | 0.62 | 225 |
| WSVault 레벨 3 | 5.10 | 6.8 | 438 | 0.84 | 404 |
| WSVault 레벨 4 | 3.20 | 130.3 | 483 | 1.3 | 375 |
| WSVault 레벨 5 | 3.20 | 133.8 | 483 | 1.2 | 401 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 14.0 | 0.14 | 138 | 0.05 | 254 |
| Parquet zstd | 2.09 | 0.10 | 142 | 0.04 | 286 |
| WSVault 레벨 1 | 67.1 | 0.72 | 224 | 0.50 | 204 |
| WSVault 레벨 2 | 1.97 | 3.1 | 148 | 0.42 | 219 |
| WSVault 레벨 3 | 0.82 | 7.2 | 434 | 0.80 | 391 |
| WSVault 레벨 4 | 0.62 | 72.2 | 458 | 0.89 | 402 |
| WSVault 레벨 5 | 0.62 | 71.9 | 458 | 1.1 | 402 |
<!-- /size-table -->

## 예제

```sh
wsvault pack htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o htx.wsvault
wsvault read --summary htx.wsvault
wsvault read htx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("htx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('htx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
