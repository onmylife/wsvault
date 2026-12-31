# dYdX v4

아카이브와 옵션에서 쓰는 거래소 이름: `dydx` · 시장: 무기한

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `v4_trades` | trade |
| `v4_orderbook` | orderbook (스냅샷 / 업데이트) |
| `v4_candles` | candle |
| `v4_markets` | derivative (오라클 가격을 인덱스로, 다음 펀딩, 미결제약정) |
| `connected`, `unsubscribed`, `error` 등 `subscribed` / `channel_data`가 아닌 모든 타입 | 정규화 미변환 (원본 무손실 저장) |

## 수집 파일과 봉투(envelope)

- 파일 이름: `dydx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- Indexer 행 `{"type":"subscribed"|"channel_data","channel","id","contents"}`. `subscribed` 행은 스냅샷입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `size` / `side` / `id` / `createdAt` | price / base_qty / side / trade_id / event_ts_us |
| `type` (`LIQUIDATED`) | is_liquidation |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `oraclePrice` / `nextFundingRate` / `openInterest` | index_px / next_funding_rate / open_interest_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `startedAt` / `resolution` / OHLC / `baseTokenVolume` / `usdVolume` / `trades` | candle 필드 |

**orderbook** (`v4_orderbook`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `subscribed` `contents.bids` / `asks` `{price, size}` | 스냅샷 |
| `channel_data` `contents.bids` / `asks` `[price, size]` | 업데이트(수량 0은 삭제) |
| — | seq_*, checksum `null`. 거래소 시각이 없어 event_ts_us = 수신 시각 |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797432483016,"local_ts_us":1797432483016649,"m":{"type":"channel_data","connection_id":"ed8b2358-3f06-429c-a124-3250932306b9","message_id":38108,"id":"ETH-USD","channel":"v4_trades","version":"2.1.0","contents":{"trades":[{"id":"070c3d890000000200000002","size":"7.462","price":"1340","side":"SELL","createdAt":"2026-12-16T14:48:02.168Z","type":"LIMIT"}]}}}
```

```json
{"record_type":"trade","exchange":"dydx","market_type":"perp","symbol":"ETH-USD","raw_symbol":"ETH-USD","recv_ts_ns":1797432483016649000,"event_ts_us":1797432482168000,"recv_seq":22,"sub_idx":0,"trade_id":"070c3d890000000200000002","price":"1340","base_qty":"7.462","quote_qty":"9999.08","side":-1,"is_snapshot":false,"is_liquidation":false}
```

**무기한 · orderbook**

```json
{"r":1797432406938,"local_ts_us":1797432406938851,"m":{"type":"channel_data","connection_id":"ed8b2358-3f06-429c-a124-3250932306b9","message_id":8,"id":"BTC-USD","channel":"v4_orderbook","version":"1.0.0","contents":{"bids":[["43492","0"]]}}}
```

```json
{"record_type":"orderbook","exchange":"dydx","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1797432406938851000,"event_ts_us":1797432406938851,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"bids":[["43492","0"]],"asks":[]}
```

**무기한 · derivative**

```json
{"r":1797432408788,"local_ts_us":1797432408788064,"m":{"type":"channel_data","connection_id":"ed8b2358-3f06-429c-a124-3250932306b9","message_id":986,"channel":"v4_markets","version":"1.0.0","contents":{"oraclePrices":{"TIA-USD":{"oraclePrice":"0.22755912","effectiveAt":"2026-12-16T14:46:48.043Z","effectiveAtHeight":"118242568","marketId":33}}}}}
```

```json
{"record_type":"derivative","exchange":"dydx","market_type":"perp","symbol":"TIA-USD","raw_symbol":"TIA-USD","recv_ts_ns":1797432408788064000,"event_ts_us":1797432408043000,"recv_seq":10,"sub_idx":0,"sub_event":"mark_funding","index_px":"0.22755912"}
```

**무기한 · candle**

```json
{"r":1797432421821,"local_ts_us":1797432421821022,"m":{"type":"channel_data","connection_id":"ed8b2358-3f06-429c-a124-3250932306b9","message_id":7311,"id":"BTC-USD/1MIN","channel":"v4_candles","version":"1.0.0","contents":{"startedAt":"2026-12-16T14:46:00.000Z","ticker":"BTC-USD","resolution":"1MIN","low":"43470","high":"43470","open":"43470","close":"43470","baseTokenVolume":"0","usdVolume":"0","trades":0,"startingOpenInterest":"134.5858","orderbookMidPriceOpen":"43465.5","orderbookMidPriceClose":"43504.25"}}}
```

```json
{"record_type":"candle","exchange":"dydx","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1797432421821022000,"event_ts_us":1797432421821022,"recv_seq":12,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"43470","high":"43470","low":"43470","close":"43470","vol_base":"0","turnover_quote":"0","trade_count":0}
```
<!-- /samples -->

## 알려진 한계

- 호가창 행에는 거래소 시각도 시퀀스도 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://indexer.dydx.trade/v4/ws`입니다. 내장 수집기는 BTC-USD의 `v4_trades`와 `v4_orderbook`만 묻습니다. `v4_candles`와 `v4_markets`는 읽을 수 있지만 묻지 않습니다.
- 연결과 구독의 한도는 확인 안 됨.

데이터에서 조심할 점:

- 첫 응답 `subscribed`에는 지난 체결과 호가창 전체가 들어 있습니다. 그 체결은 `is_snapshot`이 참입니다. 다시 연결하면 또 오므로 `trade_id`로 중복을 지우십시오.
- 그 뒤의 호가는 변경분입니다. 시퀀스가 없어 빠진 행이 있는지 알 수 없습니다.
- 가격 단계의 모양이 두 가지입니다. 첫 응답은 `{price, size}`, 변경분은 `[price, size]`입니다.
- 거래소는 오라클 가격만 보냅니다. 그래서 `mark_px`는 `null`입니다.

## 과거 자료

- WSVault에는 이 거래소의 과거 봉이나 체결을 내려받는 기능이 없습니다.
- `/v4/perpetualMarkets`는 오라클 가격, 미결제약정, 거래량, 다음 펀딩의 그 순간 값만 줍니다. 지난 값은 이 주소로 받을 수 없습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 62.0 MB | 12% | 6.2% | 100% | 6.3% | 1.9% | 1.5% | 1.5% | 8.0배 작음 |
| 호가창 | 61.7 MB | 12% | 6.2% | 100% | 6.3% | 1.7% | 1.4% | 1.3% | 8.7배 작음 |

선물 모든 채널 62.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 7.47 | 0.09 | 122 | 0.04 | 318 |
| Parquet zstd | 3.84 | 0.16 | 122 | 0.05 | 314 |
| WSVault 레벨 1 | 62.0 | 0.72 | 207 | 0.39 | 134 |
| WSVault 레벨 2 | 3.93 | 0.98 | 129 | 0.50 | 178 |
| WSVault 레벨 3 | 1.16 | 2.3 | 223 | 0.34 | 143 |
| WSVault 레벨 4 | 0.94 | 8.5 | 266 | 0.48 | 137 |
| WSVault 레벨 5 | 0.92 | 25.4 | 255 | 0.39 | 137 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack dydx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o dydx.wsvault
wsvault read --summary dydx.wsvault
wsvault read dydx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("dydx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('dydx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
