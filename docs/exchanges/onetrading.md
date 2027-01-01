# One Trading

아카이브와 옵션에서 쓰는 거래소 이름: `onetrading` · 시장: 현물, 선물 · 심볼: `BTC_USDC` → `BTC-USDC`, `BTC_USD_P` → `BTC-USD`

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `PRICE_TICKS` | trade | `price` / `amount` / `taker_side` / `time` → price / base_qty / side / event_ts_us |
| `ORDER_BOOK` | orderbook (스냅샷, 그 뒤 변경분) | `bids` / `asks` 또는 `changes` / `unum_bids` → bids / asks / seq_end |
| `BOOK_TICKER` | bbo | `best_bid` / `bid_amount` / `best_ask` / `ask_amount` → bid_px / bid_qty / ask_px / ask_qty |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**만기 선물 · trade**

```json
{"r":1798735673263,"us":1798735673263714,"v":"onetrading","c":"futures","m":{"type":"PRICE_TICK","channel_name":"PRICE_TICKS","time":1798735675392872187,"instrument_code":"SOL_USD_P","price":"59.243","amount":"0.5064","volume":"30.0006552","best_bid":"59.243","best_ask":"59.253","taker_side":"SELL"}}
```

```json
{"record_type":"trade","exchange":"onetrading","market_type":"futures","symbol":"SOL-USD","raw_symbol":"SOL_USD_P","recv_ts_ns":1798735673263714000,"event_ts_us":1798735675392872,"recv_seq":4,"sub_idx":0,"trade_id":"1798735675392872_0","price":"59.243","base_qty":"0.5064","quote_qty":"30.0006552","side":-1,"is_snapshot":false}
```

**만기 선물 · bbo**

```json
{"r":1798735681665,"us":1798735681665910,"v":"onetrading","c":"futures","m":{"type":"BOOK_TICK","time":1798735683794052243,"instrument_code":"ADA_USD_P","data":{"best_bid":"0.12477","bid_amount":"925037.2","best_ask":"0.1249","ask_amount":"60096.9"}}}
```

```json
{"record_type":"bbo","exchange":"onetrading","market_type":"futures","symbol":"ADA-USD","raw_symbol":"ADA_USD_P","recv_ts_ns":1798735681665910000,"event_ts_us":1798735683794052,"recv_seq":8,"sub_idx":0,"bid_px":"0.12477","bid_qty":"925037.2","ask_px":"0.1249","ask_qty":"60096.9","mid_px":"0.124835","spread":"0.00013"}
```

**만기 선물 · orderbook**

```json
{"r":1798735673091,"us":1798735673091508,"v":"onetrading","c":"futures","m":{"type":"ORDER_BOOK_UPDATE","channel_name":"ORDER_BOOK","time":1798735675221000000,"instrument_code":"ADA_USD_P","changes":[["BUY","0.12467","925777.6"],["BUY","0.1246","0"],"… 3 more"],"unum_bids":25307914,"unum_asks":25307914}}
```

```json
{"record_type":"orderbook","exchange":"onetrading","market_type":"futures","symbol":"ADA-USD","raw_symbol":"ADA_USD_P","recv_ts_ns":1798735673091508000,"event_ts_us":1798735675221000,"recv_seq":3,"sub_idx":0,"is_snapshot":false,"seq_start":25307914,"seq_end":25307914,"seq_prev":25307913,"bids":[["0.12467","925777.6"],["0.1246","0"],["0.11","1642.8"]],"asks":[["0.12487","0"],["0.12495","496085"]]}
```

**현물 · trade**

```json
{"r":1798735789379,"us":1798735789379481,"v":"onetrading","c":"spot","m":{"type":"PRICE_TICK","channel_name":"PRICE_TICKS","time":1798735791511707053,"instrument_code":"BTC_USDC","price":"49141.47","amount":"0.00071","volume":"34.8904437","best_bid":"49141.47","best_ask":"49161.14","taker_side":"SELL"}}
```

```json
{"record_type":"trade","exchange":"onetrading","market_type":"spot","symbol":"BTC-USDC","raw_symbol":"BTC_USDC","recv_ts_ns":1798735789379481000,"event_ts_us":1798735791511707,"recv_seq":8,"sub_idx":0,"trade_id":"1798735791511707_0","price":"49141.47","base_qty":"0.00071","quote_qty":"34.8904437","side":-1,"is_snapshot":false}
```

**현물 · bbo**

```json
{"r":1798735667514,"us":1798735667514570,"v":"onetrading","c":"spot","m":{"type":"BOOK_TICK","time":1798735669650765317,"instrument_code":"ETH_USDC","data":{"best_bid":"1583.33","bid_amount":"16.6465","best_ask":"1586.95","ask_amount":"16.652"}}}
```

```json
{"record_type":"bbo","exchange":"onetrading","market_type":"spot","symbol":"ETH-USDC","raw_symbol":"ETH_USDC","recv_ts_ns":1798735667514570000,"event_ts_us":1798735669650765,"recv_seq":7,"sub_idx":0,"bid_px":"1583.33","bid_qty":"16.6465","ask_px":"1586.95","ask_qty":"16.652","mid_px":"1585.14","spread":"3.62"}
```

**현물 · orderbook**

```json
{"r":1798735667513,"us":1798735667513691,"v":"onetrading","c":"spot","m":{"type":"ORDER_BOOK_UPDATE","channel_name":"ORDER_BOOK","time":1798735669650000000,"instrument_code":"ETH_USDC","changes":[["BUY","1584.77","0"],["BUY","1316","0.3845"]],"unum_bids":1450824,"unum_asks":1450824}}
```

```json
{"record_type":"orderbook","exchange":"onetrading","market_type":"spot","symbol":"ETH-USDC","raw_symbol":"ETH_USDC","recv_ts_ns":1798735667513691000,"event_ts_us":1798735669650000,"recv_seq":6,"sub_idx":0,"is_snapshot":false,"seq_start":1450824,"seq_end":1450824,"seq_prev":1450823,"bids":[["1584.77","0"],["1316","0.3845"]],"asks":[]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 `wss://streams.fast.onetrading.com`에 붙습니다. 현물과 선물이 같은 주소이며, 수집기는 시장마다 연결을 하나씩 씁니다.
- `{"type":"SUBSCRIBE","channels":[{"name":"ORDER_BOOK","instrument_codes":["BTC_USD_P"]}]}` 꼴로 구독합니다. 요청 하나에 채널 하나입니다.
- 종목 목록은 `GET https://api.onetrading.com/fast/v1/instruments`로 한 번 읽습니다. 받은 날에는 `state`가 `ACTIVE`인 30개(현물 3, 선물 27)를 구독했습니다. 이름이 `_P`로 끝나는 종목이 선물이며, 코인 선물과 주식·지수 선물이 함께 있습니다.
- 문서에는 공개 웹소켓의 연결 수와 구독 수 한도가 적혀 있지 않고, 받는 쪽이 느리면 서버가 연결을 닫는다고 적혀 있습니다. 95분 동안 끊김이 없었습니다.
- 호가는 구독하면 전체가 한 번 오고 그 뒤로 변경분이 옵니다. 변경분은 `[방향, 가격, 수량]`이며 수량 `0`은 그 가격을 지운다는 뜻입니다. `unum_bids`와 `unum_asks`는 변경분마다 1씩 늘었습니다. 종목이 적어 모든 종목의 호가를 솎지 않고 저장합니다.
- 체결(`PRICE_TICK`)에는 id가 없습니다. 구독하면 종목마다 지난 체결 최대 80건이 `PRICE_TICK_HISTORY` 한 행으로 먼저 옵니다.
- 시각(`time`)은 나노초입니다. 저장하는 양은 하루 약 11 GB이며 거의 모두 선물입니다(95분 동안 잰 값을 하루로 늘림).

## 알려진 한계

- 체결 id가 없어 `trade_id`는 `<체결 시각 µs>_<행 안의 순서>`로 만듭니다. 구독할 때 오는 지난 체결은 `is_snapshot: true`로 표시하며, 다시 붙으면 같은 체결이 또 옵니다.
- 호가의 `unum_bids`를 `seq_start`와 `seq_end`에 담고 변경분의 `seq_prev`는 그보다 1 작은 값입니다. `unum_asks`는 받은 자료에서 언제나 같은 값이었고 레코드에 따로 담지 않습니다.
- 체결 행의 `volume`, `best_bid`, `best_ask`는 레코드에 담지 않습니다.
- 선물은 종류(기한 있는 선물, 주식 선물, 지수 선물)를 가리지 않고 `market_type`을 `futures`로 적습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-31 | 4.45 MB | – | – | – | – | – | – | – | – | – | – | – | – |
| 선물 · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary onetrading_futures_20261231T164743Z.jsonl
wsvault read onetrading_futures_20261231T164743Z.jsonl --limit 5
```
