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

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 24% | 12% | 100% | 12% | 4.9% | 4.2% | 4.2% | 5.8배 작음 |
| 호가창 | 83.8 MB | 25% | 12% | 100% | 12% | 5.4% | 4.6% | 4.6% | 5.4배 작음 |
| 체결 | 4.28 MB | 17% | 9.9% | 100% | 9.3% | 3.4% | 2.9% | 2.9% | 5.8배 작음 |
| 티커 | 11.9 MB | 11% | 5.6% | 100% | 5.7% | 1.9% | 1.6% | 1.6% | 7.0배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 24.4 | 0.17 | 111 | 0.07 | 323 |
| Parquet zstd | 11.9 | 0.23 | 112 | 0.09 | 301 |
| WSVault 레벨 1 | 100 | 0.77 | 202 | 0.46 | 184 |
| WSVault 레벨 2 | 11.6 | 2.1 | 163 | 0.54 | 184 |
| WSVault 레벨 3 | 4.94 | 6.7 | 459 | 0.73 | 382 |
| WSVault 레벨 4 | 4.21 | 43.2 | 464 | 0.87 | 383 |
| WSVault 레벨 5 | 4.21 | 49.0 | 492 | 1.00 | 383 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->
