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
| 위에 없는 `ty` 값(실측 데이터에는 없음) | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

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

## 수집할 때 알아둘 점

내장 수집기(`wsvault-crawler`)가 하는 일과 실제로 본 동작입니다.

- 주소는 `wss://api.upbit.com/websocket/v1`입니다. 연결 세 개가 각각 KRW·BTC·USDT 전체 마켓을 구독합니다: `trade`와 `orderbook`, `ticker`, `candle.1s`.
- 짧은 시간에 여러 번 접속하면 429로 거절됩니다(2026-12-25, 27에 확인).
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 구독해도 지난 체결은 보내지 않습니다. 끊긴 동안의 체결은 실시간 연결로 메울 수 없습니다.
- 마켓 목록은 `/v1/market/all`에서 읽습니다. 2026-12-26에 941개였습니다(KRW 308, BTC 356, USDT 277).
- 받은 체결의 합은 거래소가 알려 주는 하루 거래량의 99.88%(12-15), 99.93%(12-20)였습니다. 나머지 차이의 원인은 확인 안 됨.

## 과거 자료

- 받을 수 있는 봉: 1분, 3분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월, 년. 한 번에 200개씩 옵니다.
- 요청 제한은 IP 단위이고, 문서에는 봉 요청이 초당 10번으로 적혀 있습니다. 남은 횟수는 응답 헤더 `Remaining-Req`에 옵니다.
- 거래가 없던 분은 봉이 아예 없습니다. 빈 시간이 곧 누락은 아닙니다.
- 상장 폐지된 마켓은 404입니다. 이름이 바뀐 코인은 옛 이름이 404가 되고 옛 봉은 새 이름에 들어 있습니다(`MATIC`→`POL`, `EOS`→`A`, `TON`→`TOKAMAK`).
- 1:1이 아닌 교체는 가격과 수량의 기준이 달라집니다: `NPXS`→`PUNDIX` 1000:1, `MKR`→`SKY` 1:24000, `OM`→`MANTRA` 1:4.
- 다른 코인으로 합쳐진 경우(`OGV`→`OGN`, `STG`→`ZRO`, `AQT`→`HPP`)에는 옛 봉이 없을 수 있습니다.
- 숫자가 `1E-8`, `0E-8`처럼 지수 표기로 오기도 합니다.
- 봉의 `timestamp`가 그 봉이 끝난 시각보다 조금 늦을 수 있습니다(BTC 봉의 5.5%, 최대 66 ms).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 34% | 11% | 100% | 10% | 2.3% | 1.9% | 1.9% | 18배 작음 |
| 호가창 | 59.7 MB | 34% | 10% | 100% | 9.6% | 1.7% | 1.5% | 1.4% | 23배 작음 |
| 체결 | 3.72 MB | 20% | 11% | 100% | 10% | 4.5% | 4.1% | 4.1% | 4.9배 작음 |
| 티커 | 2.55 MB | 39% | 13% | 100% | 12% | 12% | 7.9% | 7.9% | 4.9배 작음 |
| 캔들 | 1.18 MB | 24% | 13% | 100% | 12% | 7.3% | 5.8% | 5.8% | 4.2배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 23.1 | 0.18 | 122 | 0.07 | 452 |
| Parquet zstd | 7.47 | 0.22 | 123 | 0.07 | 381 |
| WSVault 레벨 1 | 67.1 | 0.98 | 298 | 0.45 | 204 |
| WSVault 레벨 2 | 6.95 | 2.6 | 185 | 0.56 | 225 |
| WSVault 레벨 3 | 1.56 | 5.8 | 328 | 1.1 | 353 |
| WSVault 레벨 4 | 1.30 | 14.7 | 381 | 1.2 | 310 |
| WSVault 레벨 5 | 1.28 | 40.6 | 396 | 1.2 | 373 |
<!-- /size-table -->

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
