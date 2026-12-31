# Poloniex

아카이브와 옵션에서 쓰는 거래소 이름: `poloniex` · 시장: 현물 · 심볼: `BTC_USDT` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `trades` | trade | `id` / `price` / `quantity` / `takerSide` / `createTime` → trade_id / price / base_qty / side / event_ts_us |
| `book` | orderbook (스냅샷, 5단계) | `bids` / `asks` / `id` / `createTime` → bids / asks / seq_start, seq_end / event_ts_us |
| `ticker` | ticker | `close` / `open` / `high` / `low` / `quantity` / `amount` / `ts` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798359631444,"us":1798359631444837,"v":"poloniex","c":"spot2","m":{"channel":"trades","data":[{"symbol":"DASH_USDT","amount":"71.365045","quantity":"2.37725","takerSide":"buy","createTime":1798359631428,"price":"30.02","id":"140809609","ts":1798359631438}]}}
```

```json
{"record_type":"trade","exchange":"poloniex","market_type":"spot","symbol":"DASH-USDT","raw_symbol":"DASH_USDT","recv_ts_ns":1798359631444837000,"event_ts_us":1798359631428000,"recv_seq":3,"sub_idx":0,"trade_id":"140809609","price":"30.02","base_qty":"2.37725","quote_qty":"71.365045","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798359631581,"us":1798359631581253,"v":"poloniex","c":"spot1","m":{"channel":"book","data":[{"symbol":"ASTEROIDETH_USDT","createTime":1798359297653,"asks":[["0.00107","4627.22"],["0.003333","1088.42"],"… 3 more"],"bids":[],"id":23694924,"ts":1798359297690}]}}
```

```json
{"record_type":"orderbook","exchange":"poloniex","market_type":"spot","symbol":"ASTEROIDETH-USDT","raw_symbol":"ASTEROIDETH_USDT","recv_ts_ns":1798359631581253000,"event_ts_us":1798359297653000,"recv_seq":5,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"seq_start":23694924,"seq_end":23694924,"bids":[],"asks":[["0.00107","4627.22"],["0.003333","1088.42"],"… 3 more"]}
```

**현물 · ticker**

```json
{"r":1798359632616,"us":1798359632616019,"v":"poloniex","c":"spot3","m":{"channel":"ticker","data":[{"symbol":"MANTRA_USDT","startTime":1798272060000,"open":"0.00114","high":"0.00114","low":"0.00114","close":"0.00114","quantity":"0","amount":"0","tradeCount":0,"dailyChange":"0","markPrice":"0.0012","closeTime":1798358479278,"ts":1798359632606}]}}
```

```json
{"record_type":"ticker","exchange":"poloniex","market_type":"spot","symbol":"MANTRA-USDT","raw_symbol":"MANTRA_USDT","recv_ts_ns":1798359632616019000,"event_ts_us":1798359632606000,"recv_seq":10,"sub_idx":0,"last_px":"0.00114","open_24h":"0.00114","high_24h":"0.00114","low_24h":"0.00114","vol_24h_base":"0","turnover_24h_quote":"0","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다.
- 소켓 하나에 200종목까지, 세 채널씩 싣고 요청 하나에 채널 하나와 100종목을 적습니다. 문서상 한도는 주소당 연결 2,000개, 연결당 초당 요청 500번입니다. 종목 수 한도는 적혀 있지 않습니다.
- 20초마다 `{"event":"ping"}`을 보냅니다. 75초 동안 조용하면 다시 연결합니다.
- `book`은 5단계 호가를 매번 통째로 보냅니다. 바뀐 값만 보내는 채널은 `book_lv2`이며 내장 수집기는 쓰지 않습니다.
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 티커는 BTC-USDT까지 모든 종목을 10초에 하나만 남깁니다. 체결은 줄이지 않습니다.
- 전 종목을 줄이지 않고 받으면 원문이 하루 약 45 GB입니다(2026-12-27, 90초 동안 잰 값을 하루로 늘림).

## 알려진 한계

- 체결의 `ts`는 보낸 시각이라 같은 체결도 연결마다 다릅니다. 두 파일을 견줄 때는 `id`나 `createTime`을 쓰세요. `event_ts_us`는 `createTime`입니다.
- `book_lv2`는 정규화 대상이 아니며 `rows_unknown`으로 셉니다(원본 보존).

## 과거 자료

- REST(`/markets/{symbol}/candles`)로 일봉을 받을 수 있습니다. 내장 출처 목록은 LTC, XRP, DOGE, DASH, XMR, XLM, ETH, ETC, ZEC의 BTC 가격 일봉을 한 번에 최대 500개씩 요청합니다. 가장 오래된 날짜는 확인 안 됨.
- 문서상 한도는 한 종목 요청이 초당 200번, 전 종목 요청이 초당 30번입니다. 캔들 요청의 한도는 따로 적혀 있지 않아 1초에 한 번만 묻습니다.
- 체결과 호가의 과거 자료를 받는 길은 확인 안 됨.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 26% | 12% | 100% | 11% | 3.5% | 2.9% | 2.8% | 8.9배 작음 |
| 호가창 | 41.3 MB | 25% | 12% | 100% | 12% | 4.1% | 3.5% | 3.5% | 7.2배 작음 |
| 체결 | 22.3 MB | 24% | 13% | 100% | 13% | 3.2% | 2.4% | 2.4% | 9.8배 작음 |
| 티커 | 35.8 MB | 22% | 6.4% | 100% | 5.1% | 1.3% | 1.0% | 1.0% | 21배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 25.8 | 0.16 | 123 | 0.06 | 334 |
| Parquet zstd | 12.2 | 0.23 | 123 | 0.08 | 331 |
| WSVault 레벨 1 | 100 | 0.82 | 225 | 0.40 | 172 |
| WSVault 레벨 2 | 10.9 | 1.2 | 127 | 0.54 | 220 |
| WSVault 레벨 3 | 3.54 | 6.1 | 309 | 0.63 | 310 |
| WSVault 레벨 4 | 2.90 | 9.3 | 244 | 0.61 | 187 |
| WSVault 레벨 5 | 2.85 | 27.2 | 217 | 0.54 | 202 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary poloniex_spot_20261228T030000Z.jsonl
wsvault read poloniex_spot_20261228T030000Z.jsonl --limit 5
```
