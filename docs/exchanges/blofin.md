# BloFin

`blofin` · `perp` · 체결과 펀딩은 모든 계약, 나머지는 BTC-USDT

| 채널 | 레코드 | 원본 필드 |
|---|---|---|
| `trades` | `trade` | tradeId, price, size → raw_contracts, side, ts |
| `books5` | `orderbook` | bids/asks, depth_limit=5 |
| `tickers` | `ticker` | last, lastSize, bidPrice/bidSize, askPrice/askSize, volCurrency24h |
| `funding-rate` | `derivative` | fundingRate, fundingTime → next_funding_ts_us |
| `candle1m` | `candle` | [0] open_ts_us, [1–4] OHLC, [6] vol_base, [7] turnover_quote, [8] is_closed |

`trades`와 `funding-rate`는 모든 계약을 읽습니다. `books5`, `tickers`, `candle1m`은 BTC-USDT만 읽습니다. BTC-USDT는 1계약이 0.001 BTC입니다. 캔들의 계약 수와 BTC 거래량을 견주어 확인했습니다. 체결·호가·티커 잔량에 이 값을 곱합니다. 다른 계약은 1계약의 크기를 확인하지 않아, 체결의 `base_qty`를 `null`로 두고 계약 수를 `raw_contracts`에 적습니다. 구독 확인과 pong은 건너뜁니다.

[표준 스키마](../spec/canonical.md) · 변환되지 않은 행도 `read --raw`로 확인할 수 있습니다.

```sh
wsvault read --summary blofin_perp_20261218T030000Z.jsonl
wsvault read blofin_perp_20261218T030000Z.jsonl --limit 5
```

## 수집할 때 알아둘 점

- 주소는 `wss://openapi.blofin.com/ws/public`입니다. 20초마다 글자 `ping`을 보내면 `pong`이 옵니다.
- 내장 수집기는 거래 중인 모든 계약의 `trades`를 받습니다(515개, 연결 5개, 2026-12-29). `books5`, `tickers`, `funding-rate`, `candle1m`은 BTC-USDT만 묻습니다.
- 문서에서 연결과 구독의 한도를 찾지 못했습니다. 수집기는 연결 하나에 130종목, 요청 하나에 50종목을 넣습니다. 이 값은 저희가 정한 것입니다.
- 어떤 나라에서는 연결하면 HTTP 451(이 지역에서는 쓸 수 없음)이 옵니다. 다시 시도해도 풀리지 않습니다.
- `books5`는 변경분이 아니라 매번 다섯 단계 전체입니다.
- `fundingTime`은 지난 지급 시각이 아니라 다음 지급 시각입니다.
- 1분봉이 그 분의 체결과 맞은 비율은 98.5%였습니다(2026-12-24).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 17% | 9.2% | 100% | 8.2% | 4.0% | 3.4% | 3.4% | 5.0배 작음 |
| 호가창 | 31.8 MB | 12% | 5.7% | 100% | 5.5% | 2.2% | 1.8% | 1.8% | 6.6배 작음 |
| 체결 | 26.6 MB | 21% | 12% | 100% | 10% | 5.2% | 4.7% | 4.7% | 4.5배 작음 |
| 티커 | 6.81 MB | 11% | 5.4% | 100% | 5.1% | 2.1% | 1.7% | 1.7% | 6.5배 작음 |
| 캔들 | 1.87 MB | 13% | 6.8% | 100% | 5.9% | 3.8% | 2.5% | 2.5% | 5.1배 작음 |

선물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 11.2 | 0.17 | 124 | 0.07 | 354 |
| Parquet zstd | 6.15 | 0.24 | 123 | 0.10 | 349 |
| WSVault 레벨 1 | 67.1 | 0.94 | 271 | 0.67 | 204 |
| WSVault 레벨 2 | 5.51 | 2.3 | 198 | 0.77 | 224 |
| WSVault 레벨 3 | 2.68 | 9.0 | 362 | 0.89 | 330 |
| WSVault 레벨 4 | 2.26 | 144.2 | 399 | 0.97 | 326 |
| WSVault 레벨 5 | 2.26 | 145.0 | 402 | 1.0 | 326 |
<!-- /size-table -->
