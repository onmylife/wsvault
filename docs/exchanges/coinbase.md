# Coinbase

아카이브와 옵션에서 쓰는 거래소 이름: `coinbase` · 시장: 현물 (Exchange 피드와 Advanced Trade)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| Exchange 피드 `match`, `last_match` | trade |
| Exchange 피드 `ticker` | ticker |
| Exchange 피드 `snapshot` / `l2update` | orderbook (스냅샷 / 업데이트) |
| Advanced Trade `market_trades` | trade |
| Advanced Trade `ticker`, `ticker_batch` | ticker |
| Advanced Trade `l2_data` | orderbook |
| Advanced Trade `candles` | candle (5분) |
| `heartbeat(s)`, `subscriptions` | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `coinbase_spot_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- Exchange 피드 행은 `{"type",..}`, Advanced Trade 행은 `{"channel","timestamp","events":[..]}`입니다. 시각은 ISO 8601이며 마이크로초까지 보존합니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price` / `size` / `trade_id` / `time` | price / base_qty / trade_id / event_ts_us |
| `side` (메이커 주문) | side는 그 반대 (테이커) |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `price`, `last_size`, `best_bid` `_size`, `best_ask` `_size` | ticker 필드 |
| `open_24h` / `high_24h` / `low_24h` / `volume_24h` | 24시간 필드 (turnover는 null) |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `changes` `[side, price, size]`, `updates[]` | 호가 레벨 |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `start` / OHLC / `volume` | open_ts_us / OHLC / vol_base |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

이 거래소는 접속 버전이 여러 개입니다. 같은 종류의 레코드를 버전마다 나란히 보입니다.

**현물 · trade · Advanced Trade 피드**

```json
{"r":1797432408264,"local_ts_us":1797432408264082,"m":{"channel":"market_trades","timestamp":"2026-12-16T14:46:47.408498973Z","sequence_num":21,"events":[{"type":"update","trades":[{"product_id":"BTC-USD","trade_id":"1189173380","price":"43523.53","size":"0.00059226","time":"2026-12-16T14:46:47.222703Z","side":"BUY"}]}]}}
```

```json
{"record_type":"trade","exchange":"coinbase","market_type":"spot","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1797432408264082000,"event_ts_us":1797432407222703,"recv_seq":11,"sub_idx":0,"trade_id":"1189173380","price":"43523.53","base_qty":"0.00059226","quote_qty":"25.7772458778","side":-1,"is_snapshot":false}
```

**현물 · orderbook · Advanced Trade 피드**

```json
{"r":1797432408263,"local_ts_us":1797432408263963,"m":{"channel":"l2_data","timestamp":"2026-12-16T14:46:47.348437566Z","sequence_num":16,"events":[{"type":"update","product_id":"BTC-USD","updates":[{"side":"bid","event_time":"2026-12-16T14:46:47.333453Z","price_level":"43522.75","new_quantity":"0.00023136"},{"side":"bid","event_time":"2026-12-16T14:46:47.333453Z","price_level":"43507.52","new_quantity":"0"},"… 2 more"]}]}}
```

```json
{"record_type":"orderbook","exchange":"coinbase","market_type":"spot","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1797432408263963000,"event_ts_us":1797432407348437,"recv_seq":10,"sub_idx":0,"is_snapshot":false,"bids":[["43522.75","0.00023136"],["43507.52","0"],["43493.16","0.00114845"]],"asks":[["43549.46","0.00919215"]]}
```

**현물 · ticker · Advanced Trade 피드**

```json
{"r":1797432407361,"local_ts_us":1797432407361571,"m":{"channel":"ticker","timestamp":"2026-12-16T14:46:47.211355372Z","sequence_num":4,"events":[{"type":"snapshot","tickers":[{"type":"ticker","product_id":"ETH-USD","price":"1343.92","volume_24_h":"176041.69385084","low_24_h":"1332.14","high_24_h":"1421.82","low_52_w":"1240.75","high_52_w":"3405.03","price_percent_chg_24_h":"-3.30258594638155","best_bid":"1343.86","best_ask":"1343.87","best_bid_quantity":"2.18467752","best_ask_quantity":"0.0000008"}]}]}}
```

```json
{"record_type":"ticker","exchange":"coinbase","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH-USD","recv_ts_ns":1797432407361571000,"event_ts_us":1797432407211355,"recv_seq":4,"sub_idx":0,"last_px":"1343.92","bid_px":"1343.86","bid_qty":"2.18467752","ask_px":"1343.87","ask_qty":"0.0000008","high_24h":"1421.82","low_24h":"1332.14","vol_24h_base":"176041.69385084","window_type":"rolling_24h"}
```

**현물 · candle · Advanced Trade 피드**

```json
{"r":1797432409832,"local_ts_us":1797432409832536,"m":{"channel":"candles","timestamp":"2026-12-16T14:46:49.738043371Z","sequence_num":166,"events":[{"type":"update","candles":[{"start":"1797432300","high":"43535.99","low":"43403.54","open":"43403.54","close":"43534.76","volume":"18.54387576","product_id":"BTC-USD"}]}]}}
```

```json
{"record_type":"candle","exchange":"coinbase","market_type":"spot","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1797432409832536000,"event_ts_us":1797432409738043,"recv_seq":14,"sub_idx":0,"interval":"5m","interval_sec":300,"open_ts_us":1797432300000000,"open":"43403.54","high":"43535.99","low":"43403.54","close":"43534.76","vol_base":"18.54387576"}
```

**현물 · trade · Exchange 피드**

```json
{"r":1797432408560,"local_ts_us":1797432408560922,"m":{"type":"match","trade_id":863895610,"maker_order_id":"eb6cd3b7-954d-48fe-966c-205442491c9a","taker_order_id":"89ff93ed-8bb8-4bac-ba02-4c5857d93908","side":"sell","size":"0.004488","price":"1344.05","product_id":"ETH-USD","sequence":107138403736,"time":"2026-12-16T14:46:48.463235Z"}}
```

```json
{"record_type":"trade","exchange":"coinbase","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH-USD","recv_ts_ns":1797432408560922000,"event_ts_us":1797432408463235,"recv_seq":22,"sub_idx":0,"trade_id":"863895610","price":"1344.05","base_qty":"0.004488","quote_qty":"6.0320964","side":1,"is_snapshot":false}
```

**현물 · orderbook · Exchange 피드**

```json
{"r":1797432408452,"local_ts_us":1797432408452784,"m":{"type":"l2update","product_id":"ETH-USD","changes":[["buy","1342.29","13.37525535"],["buy","1342.25","0.81862777"],"… 10 more"],"time":"2026-12-16T14:46:47.813381Z"}}
```

```json
{"record_type":"orderbook","exchange":"coinbase","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH-USD","recv_ts_ns":1797432408452784000,"event_ts_us":1797432407813381,"recv_seq":10,"sub_idx":0,"is_snapshot":false,"bids":[["1343.94","0.25731245"],["1343.83","0.88886904"],"… 5 more"],"asks":[["1344.05","0.70831512"],["1344.30","10.00100000"],"… 3 more"]}
```

**현물 · ticker · Exchange 피드**

```json
{"r":1797432408452,"local_ts_us":1797432408452775,"m":{"type":"ticker","sequence":107138402993,"product_id":"ETH-USD","price":"1344.05","open_24h":"1388.68","volume_24h":"173953.73721571","low_24h":"1332.14","high_24h":"1421.82","volume_30d":"5559876.68140073","best_bid":"1343.94","best_bid_size":"0.21000000","best_ask":"1344.05","best_ask_size":"0.70831512","side":"buy","time":"2026-12-16T14:46:47.781632Z","trade_id":863895608,"last_size":"0.02268488"}}
```

```json
{"record_type":"ticker","exchange":"coinbase","market_type":"spot","symbol":"ETH-USD","raw_symbol":"ETH-USD","recv_ts_ns":1797432408452775000,"event_ts_us":1797432407781632,"recv_seq":9,"sub_idx":0,"last_px":"1344.05","last_qty":"0.02268488","bid_px":"1343.94","bid_qty":"0.21000000","ask_px":"1344.05","ask_qty":"0.70831512","open_24h":"1388.68","high_24h":"1421.82","low_24h":"1332.14","vol_24h_base":"173953.73721571","window_type":"rolling_24h"}
```
<!-- /samples -->

## 알려진 한계

- 이 채널들의 호가창에는 시퀀스 번호가 없습니다.
- Advanced Trade 티커는 시가를 보내지 않습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://ws-feed.exchange.coinbase.com`(Exchange 피드)입니다. 내장 수집기는 거래 중인 모든 상품의 `matches`와 `ticker_batch`를 구독합니다. `ticker_batch`는 값이 바뀌었을 때 5초마다 최우선 호가를 줍니다.
- 호가창 `level2_batch`(스냅샷 뒤 변경분)는 BTC-USD, BTC-EUR, BTC-GBP, BTC-USDT, ETH-USD, SOL-USD, XRP-USD만 받습니다. `ticker`는 이 가운데 BTC 네 개만 받습니다.
- 연결 하나에 상품 100개, 구독 요청 하나에 50개를 넣습니다. 모두 7개쯤의 연결을 씁니다.
- 문서에 적힌 제한: 요청은 주소당 초당 8번, 메시지는 초당 100개, 같은 상품과 채널의 구독은 10개.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 체결의 `side`는 먼저 걸려 있던 주문의 방향입니다. 시장가로 거래한 쪽은 그 반대이며 레코드의 `side`는 뒤집어 넣습니다.
- 호가 변경분 한 메시지에 매수와 매도가 섞여 옵니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 5분, 15분, 1시간, 일. 30분, 4시간, 주, 월봉은 없습니다.
- wsvault는 한 번에 봉 290개 길이의 기간을 요청합니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 32% | 18% | 100% | 18% | 9.6% | 8.0% | 7.9% | 4.0배 작음 |
| 호가창 | 68.0 MB | 32% | 18% | 100% | 18% | 10% | 8.5% | 8.5% | 3.7배 작음 |
| 체결 | 18.0 MB | 30% | 18% | 100% | 17% | 12% | 10% | 10% | 3.0배 작음 |
| 티커 | 13.9 MB | 23% | 12% | 100% | 12% | 4.3% | 3.3% | 3.3% | 7.1배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 31.8 | 0.31 | 136 | 0.11 | 307 |
| Parquet zstd | 18.0 | 0.51 | 127 | 0.16 | 270 |
| WSVault 레벨 1 | 100 | 1.3 | 290 | 0.86 | 205 |
| WSVault 레벨 2 | 17.9 | 2.7 | 195 | 1.1 | 222 |
| WSVault 레벨 3 | 9.62 | 7.0 | 476 | 0.79 | 458 |
| WSVault 레벨 4 | 8.03 | 30.8 | 403 | 1.1 | 288 |
| WSVault 레벨 5 | 7.93 | 129.6 | 439 | 0.86 | 287 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack coinbase_spot_20261216T140000Z_raw_run-1-1.jsonl.zst -o coinbase.wsvault
wsvault read --summary coinbase.wsvault
wsvault read coinbase.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("coinbase.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('coinbase.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
