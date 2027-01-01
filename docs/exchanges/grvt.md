# GRVT

아카이브와 옵션에서 쓰는 거래소 이름: `grvt` · 시장: 무기한 · 심볼: `BTC_USDT_Perp` → `BTC-USDT`

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `v1.trade` | trade | `trade_id` / `price` / `size` / `is_taker_buyer` / `event_time` → trade_id / price / base_qty / side / event_ts_us |
| `v1.book.d` | orderbook (스냅샷, 변경분) | `bids` / `asks` (`price`, `size`) / `sequence_number` / `prev_sequence_number` → bids / asks / seq_start, seq_end / seq_prev |
| `v1.ticker.d` | ticker | `last_price` / `last_size` / `best_bid_price` / `best_bid_size` / `best_ask_price` / `best_ask_size` / `open_price` / `high_price` / `low_price` → last_px / last_qty / bid_px / bid_qty / ask_px / ask_qty / open_24h / high_24h / low_24h |
| `v1.ticker.d` | derivative (mark_funding) | `mark_price` / `index_price` / `funding_interval_hours` / `next_funding_time` → mark_px / index_px / funding_interval_sec / next_funding_ts_us |
| `v1.ticker.d` | derivative (open_interest) | `open_interest` → open_interest_base |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798715570639,"us":1798715570639212,"v":"grvt","c":"perp1","m":{"stream":"v1.trade","selector":"AAOI_USDT_Perp@50","sequence_number":"0","feed":{"event_time":"1798704082306288461","instrument":"AAOI_USDT_Perp","is_taker_buyer":true,"size":"27.83","price":"29.71","mark_price":"29.690404496","index_price":"29.66381511","interest_rate":"0.0","forward_price":"0.0","trade_id":"247459181-1","venue":"ORDERBOOK","is_rpi":false},"prev_sequence_number":"0"}}
```

```json
{"record_type":"trade","exchange":"grvt","market_type":"perp","symbol":"AAOI-USDT","raw_symbol":"AAOI_USDT_Perp","recv_ts_ns":1798715570639212000,"event_ts_us":1798704082306288,"recv_seq":1,"sub_idx":0,"trade_id":"247459181-1","price":"29.71","base_qty":"27.83","quote_qty":"826.8293","side":1,"is_snapshot":true}
```

**무기한 · orderbook**

```json
{"r":1798715570868,"us":1798715570868630,"v":"grvt","c":"perp1","m":{"stream":"v1.book.d","selector":"BARD_USDT_Perp@100","sequence_number":"499014","feed":{"event_time":"1798715570900033582","instrument":"BARD_USDT_Perp","bids":[{"price":"0.10135","size":"0.0","num_orders":0}],"asks":[{"price":"0.10196","size":"0.0","num_orders":0}]},"prev_sequence_number":"499013"}}
```

```json
{"record_type":"orderbook","exchange":"grvt","market_type":"perp","symbol":"BARD-USDT","raw_symbol":"BARD_USDT_Perp","recv_ts_ns":1798715570868630000,"event_ts_us":1798715570900033,"recv_seq":4,"sub_idx":0,"is_snapshot":false,"seq_start":499014,"seq_end":499014,"seq_prev":499013,"bids":[["0.10135","0.0"]],"asks":[["0.10196","0.0"]]}
```

**무기한 · ticker**

```json
{"r":1798715571477,"us":1798715571477932,"v":"grvt","c":"perp1","m":{"stream":"v1.ticker.d","selector":"CC_USDT_Perp@500","sequence_number":"237961","feed":{"event_time":"1798715571500001476","instrument":"CC_USDT_Perp","mark_price":"0.105525199","mid_price":"0.10551","best_bid_price":"0.10549","best_bid_size":"98.0"},"prev_sequence_number":"237960"}}
```

```json
{"record_type":"ticker","exchange":"grvt","market_type":"perp","symbol":"CC-USDT","raw_symbol":"CC_USDT_Perp","recv_ts_ns":1798715571477932000,"event_ts_us":1798715571500001,"recv_seq":13,"sub_idx":0,"bid_px":"0.10549","bid_qty":"98.0","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1798715571477,"us":1798715571477956,"v":"grvt","c":"perp1","m":{"stream":"v1.ticker.d","selector":"COPPER_USDT_Perp@500","sequence_number":"193790","feed":{"event_time":"1798715571500001476","instrument":"COPPER_USDT_Perp","index_price":"6.001925533"},"prev_sequence_number":"193789"}}
```

```json
{"record_type":"derivative","exchange":"grvt","market_type":"perp","symbol":"COPPER-USDT","raw_symbol":"COPPER_USDT_Perp","recv_ts_ns":1798715571477956000,"event_ts_us":1798715571500001,"recv_seq":14,"sub_idx":1,"sub_event":"mark_funding","index_px":"6.001925533"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 `wss://market-data.grvt.io/ws/full`에 붙어 JSON-RPC로 구독합니다. 한 요청에 선택자 여러 개를 넣을 수 있습니다. 선택자는 `종목@값` 꼴이며 값의 뜻은 스트림마다 다릅니다: 체결은 구독할 때 보내 주는 지난 체결 수(50), 호가 변경분은 보내는 간격(100 ms), 티커는 간격(500 ms).
- 종목 목록은 `POST https://market-data.grvt.io/full/v1/all_instruments`로 한 번 읽습니다(무기한 184개).
- 문서에는 연결 수, 구독 수, 메시지 속도 한도와 ping 규칙이 적혀 있지 않습니다. 한 소켓에 50종목(선택자 150개, 요청 하나에 50개)씩 소켓 4개로 받았고 거절이 없었습니다.
- 구독하면 번호 0인 행이 먼저 옵니다: 종목마다 지난 체결 50건, 호가 전체 한 번, 티커 전체 한 번. 그 뒤로는 번호가 1씩 늡니다.
- `sequence_number`는 한 연결의 한 구독(스트림과 종목) 안에서만 뜻이 있습니다. 다시 붙으면 번호가 달라집니다.
- 호가 변경분에서 `size`가 `0.0`이면 그 가격 단계가 없어진 것입니다.
- 티커 변경분은 바뀐 필드만 담습니다. 한 행에 필드가 세 개뿐일 수도 있습니다.
- 시각(`event_time`, `next_funding_time`)은 나노초입니다.
- 받는 양은 하루 약 15 GB입니다(30분 동안 잰 값을 하루로 늘림).

## 알려진 한계

- `funding_rate`는 변환하지 않습니다. 문서가 단위를 두 가지로 적고 있어(스트림 설명은 센티빕, REST 설명은 퍼센트포인트) 어느 쪽인지 확인하지 못했습니다. 값은 원본에 그대로 있습니다.
- 24시간 거래량은 테이커 매수와 매도로 나뉘어 오고(`buy_volume_24h_b`, `sell_volume_24h_b`) 변경분에는 한쪽만 올 수 있어 `vol_24h_base`를 채우지 않습니다.
- 티커 레코드는 그 행에 온 필드만 담습니다. 한 시점의 전체 값을 보려면 종목별로 앞의 값을 이어 붙여야 합니다.
- 구독할 때 오는 지난 체결(번호 0)은 `is_snapshot: true`로 표시합니다. 다시 붙으면 같은 체결이 또 옵니다.
- `is_rpi`, `venue`, 체결 행의 `mark_price` · `index_price`는 레코드에 담지 않습니다.
- 캔들, 미니 티커, 스냅샷 방식 스트림(`v1.book.s`, `v1.ticker.s`)은 받지 않으며 파서도 없습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 선물 · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary grvt_perp_20261231T110000Z.jsonl
wsvault read grvt_perp_20261231T110000Z.jsonl --limit 5
```
