# Bitrue

아카이브와 옵션에서 쓰는 거래소 이름: `bitrue` · 시장: 현물 · 심볼: `btcusdt` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `market_{symbol}_trade_ticker` | trade | `id` / `price` / `vol` / `ts` → trade_id / price / base_qty / event_ts_us |
| `market_{symbol}_depth_step0` | orderbook (스냅샷) | `buys` / `asks` / `ts` → bids / asks / event_ts_us |
| `market_{symbol}_ticker`, 그리고 체결 채널에 섞여 오는 시세 | ticker | `close` / `open` / `high` / `low` / `vol` / `amount` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798428018676,"us":1798428018676773,"v":"bitrue","c":"spot2","m":{"channel":"market_bnbusd1_trade_ticker","tick":{"data":[{"id":73161405,"price":460.81,"amount":17.510,"side":"SELL","vol":0.038,"ts":1798428017842,"ds":"2026-12-28 11:20:17"}]},"ts":1798428018576}}
```

```json
{"record_type":"trade","exchange":"bitrue","market_type":"spot","symbol":"BNB-USD1","raw_symbol":"bnbusd1","recv_ts_ns":1798428018676773000,"event_ts_us":1798428017842000,"recv_seq":1,"sub_idx":0,"trade_id":"73161405","price":"460.81","base_qty":"0.038","quote_qty":"17.51078","side":0,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798428021850,"us":1798428021850404,"v":"bitrue","c":"spot10","m":{"channel":"market_xanusdt_depth_step0","tick":{"buys":[["0.00089",1200,1200,1.068,0.00089,1.068]],"asks":[["0.01274",11035,11035,140.585,0.01274,140.585],["0.01819",220,11255,4.001,0.01285,144.586],"… 4 more"]},"ts":1798428021361}}
```

```json
{"record_type":"orderbook","exchange":"bitrue","market_type":"spot","symbol":"XAN-USDT","raw_symbol":"xanusdt","recv_ts_ns":1798428021850404000,"event_ts_us":1798428021361000,"recv_seq":4,"sub_idx":0,"is_snapshot":true,"bids":[["0.00089","1200"]],"asks":[["0.01274","11035"],["0.01819","220"],"… 4 more"]}
```

**현물 · ticker**

```json
{"r":1798397787303,"us":1798397787303456,"v":"bitrue","c":"spot11","m":{"tick":{"amount":225088.895,"rose":-0.0032,"close":0.8054,"vol":279967.8,"high":0.8099,"low":0.7955,"open":0.808},"channel":"market_xrpusdc_ticker","ts":1798397787269}}
```

```json
{"record_type":"ticker","exchange":"bitrue","market_type":"spot","symbol":"XRP-USDC","raw_symbol":"xrpusdc","recv_ts_ns":1798397787303456000,"event_ts_us":1798397787269000,"recv_seq":0,"sub_idx":0,"last_px":"0.8054","open_24h":"0.808","high_24h":"0.8099","low_24h":"0.7955","vol_24h_base":"279967.8","turnover_24h_quote":"225088.895","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다.
- 소켓 하나에 150종목, 두 채널(`depth_step0`, `trade_ticker`)씩 싣고 요청은 0.1초에 하나씩 보냅니다. 이 주소의 한도는 문서에 없습니다. 위 숫자는 내장 수집기가 정한 값입니다.
- 메시지는 압축되어 옵니다. 서버의 `{"ping":…}`에 `{"pong":…}`으로 답합니다.
- 체결은 한 메시지에 최대 50건입니다. 연결마다 오는 묶음이 달라, 두 연결을 견주면 5,355건 중 1건이 한쪽에 없었습니다(2026-12-27).
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 체결은 줄이지 않습니다.
- 전 종목을 줄이지 않고 받으면 원문이 하루 약 333 GB입니다(2026-12-27, 90초 동안 잰 값을 하루로 늘림). 거의 전부 호가입니다.

## 알려진 한계

- `side`는 항상 0(모름)입니다. BTC-USDT에서는 `BUY`가 대부분 매수 호가 쪽에, `SELL`이 매도 호가 쪽에 있어 뜻이 거꾸로였고, 다른 종목에서는 가격과 관계가 없었습니다. 문서에도 누구의 방향인지 적혀 있지 않습니다.
- 호가 한 단계는 `[가격, 수량, 누적 수량, 금액, 평균가, 누적 금액]`입니다. 뒤의 네 값은 앞의 두 값에서 계산되므로 레코드에는 가격과 수량만 넣습니다.
- 체결의 `amount`(금액)는 소수 셋째 자리에서 반올림된 값이라 쓰지 않습니다.
- 끝 화폐가 여러 가지입니다. `XRP`, `BTR`, `XDC`, `ADA`, `SOL`도 끝 화폐로 쓰입니다(`solxdc` → `SOL-XDC`).

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 57% | 32% | 100% | 31% | 3.5% | 3.1% | 3.0% | 19배 작음 |
| 호가창 | 71.7 MB | 68% | 37% | 100% | 37% | 3.4% | 2.9% | 2.9% | 23배 작음 |
| 체결 | 28.2 MB | 26% | 14% | 100% | 13% | 3.9% | 3.2% | 3.2% | 8.2배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 56.9 | 0.40 | 126 | 0.11 | 344 |
| Parquet zstd | 32.0 | 0.63 | 125 | 0.17 | 323 |
| WSVault 레벨 1 | 100 | 1.1 | 238 | 0.58 | 204 |
| WSVault 레벨 2 | 31.4 | 2.2 | 193 | 0.70 | 225 |
| WSVault 레벨 3 | 3.52 | 9.3 | 575 | 1.0 | 509 |
| WSVault 레벨 4 | 3.06 | 12.4 | 433 | 1.1 | 362 |
| WSVault 레벨 5 | 3.01 | 35.8 | 425 | 1.0 | 362 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary bitrue_spot_20261228T030000Z.jsonl
wsvault read bitrue_spot_20261228T030000Z.jsonl --limit 5
```
