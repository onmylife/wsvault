# bitbank

`bitbank` · `btc_jpy → BTC-JPY`

## 채널과 원본 필드

- `transactions_* → trade`
- `transaction_id / price / amount / side / executed_at`
- `depth_whole_* → orderbook (snapshot, sequenceId)`
- `depth_diff_* → orderbook (delta, b / a / s / t)`
- `ticker_* → ticker`
- `last / buy / sell / open / high / low / vol`
- `candlestick_*` → 변환하지 않음 (원본 보존)

Socket.IO `42`의 room_name과 message.data를 읽습니다. 매수·매도는 테이커 기준이며 차분 호가의 수량 0은 삭제입니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"t":1797476451089090,"v":"bitbank","s":"sio","p":"42[\"message\",{\"room_name\":\"transactions_btc_jpy\",\"message\":{\"data\":{\"transactions\":[{\"transaction_id… (196 characters)"}
```

```json
{"record_type":"trade","exchange":"bitbank","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"btc_jpy","recv_ts_ns":1797476451089090000,"event_ts_us":1797476450578000,"recv_seq":3,"sub_idx":0,"trade_id":"1242515353","price":"7250568","base_qty":"0.0017","quote_qty":"12325.9656","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"t":1797476400137154,"v":"bitbank","s":"sio","p":"42[\"message\",{\"room_name\":\"depth_diff_btc_jpy\",\"message\":{\"data\":{\"a\":[],\"b\":[[\"7248606\",\"0\"],[\"7246… (184 characters)"}
```

```json
{"record_type":"orderbook","exchange":"bitbank","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"btc_jpy","recv_ts_ns":1797476400137154000,"event_ts_us":1797476400128000,"recv_seq":0,"sub_idx":0,"is_snapshot":false,"seq_start":35990063645,"seq_end":35990063645,"bids":[["7248606","0"],["7246825","0"]],"asks":[]}
```

**현물 · ticker**

```json
{"t":1797476400393699,"v":"bitbank","s":"sio","p":"42[\"message\",{\"room_name\":\"ticker_btc_jpy\",\"message\":{\"data\":{\"sell\":\"7250569\",\"buy\":\"7250568\",\"open… (208 characters)"}
```

```json
{"record_type":"ticker","exchange":"bitbank","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"btc_jpy","recv_ts_ns":1797476400393699000,"event_ts_us":1797476398756000,"recv_seq":1,"sub_idx":0,"last_px":"7250568","bid_px":"7250568","ask_px":"7250569","open_24h":"7257462","high_24h":"7349896","low_24h":"6900000","vol_24h_base":"260.6949","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 내장 수집기는 거래 중인 모든 종목의 체결을 받습니다. 호가(`depth_whole`, `depth_diff`)·시세·봉은 `btc_jpy`만 받습니다.
- 구독 수 한도는 거래소 문서에서 찾지 못했습니다. 2026-12-29에 62종목을 연결 하나로 요청했고 거절은 없었습니다.
- Socket.IO 방식입니다. 서버가 `0`을 보내면 `40`으로 답하고, `40`을 받은 뒤에 `join-room`을 보냅니다. 서버의 `2`에는 `3`으로 답해야 합니다.
- 90초 동안 자료가 없으면 수집기가 연결을 다시 엽니다.
- `depth_whole`은 호가 전체, `depth_diff`는 바뀐 가격만입니다. 둘을 잇는 번호는 `sequenceId`와 `s`이며, 레코드에서는 둘 다 `seq_start`·`seq_end`입니다.

수량 단위는 각 종목의 기초 코인입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary bitbank_spot_20261218T030000Z.jsonl
wsvault read bitbank_spot_20261218T030000Z.jsonl --limit 5
```

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->
