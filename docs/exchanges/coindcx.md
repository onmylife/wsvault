# CoinDCX

`coindcx` · `I-BTC_INR, BTCINR → BTC-INR · B-BTC_USDT, BTCUSDT → BTC-USDT`

## 채널과 원본 필드

- `new-trade → trade`
- `p / q / m / T`
- `depth-snapshot → orderbook (snapshot)`
- `depth-update → orderbook (delta)`
- `bids / asks / vs / ts`

Socket.IO `42` 안의 data 문자열을 다시 해석합니다. m=0은 매수, 1은 매도입니다. 가격을 키로 한 잔량 객체를 읽고 vs를 시퀀스로 기록합니다. `pr`이 `spot`인 메시지만 변환합니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"t":1797476400228358,"v":"coindcx","s":"sio","p":"42[\"new-trade\",{\"event\":\"new-trade\",\"data\":\"{\\\"T\\\":1797476400072,\\\"p\\\":\\\"44770.43000000\\\",\\\"q\\\":\\\"0.00463000\\\",\\\"m\\\":0,\\\"s\\\":\\\"B-BTC_USDT\\\",\\\"pr\\\":\\\"spot\\\"}\"}]"}
```

```json
{"record_type":"trade","exchange":"coindcx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"B-BTC_USDT","recv_ts_ns":1797476400228358000,"event_ts_us":1797476400072000,"recv_seq":1,"sub_idx":0,"trade_id":"1797476400072000_0","price":"44770.43000000","base_qty":"0.00463000","quote_qty":"207.2870909","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"t":1797476400182509,"v":"coindcx","s":"sio","p":"42[\"depth-update\",{\"event\":\"depth-update\",\"data\":\"{\\\"vs\\\":78046,\\\"ts\\\":1797476400014,\\\"asks\\\":{\\\"447… (311 characters)"}
```

```json
{"record_type":"orderbook","exchange":"coindcx","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1797476400182509000,"event_ts_us":1797476400014000,"recv_seq":0,"sub_idx":0,"is_snapshot":false,"seq_start":78046,"seq_end":78046,"bids":[["44770.42","3.61656"],["44770.41","0.00012"]],"asks":[["44770.43","0.05137"],["44771.06","0.0067"]]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 종목 이름의 앞 글자가 시장을 알려 줍니다. `I-`는 CoinDCX의 루피 시장이고, `B-`, `KC-`, `G-`는 각각 바이낸스, KuCoin, Gate의 시장입니다.
- 내장 수집기는 거래 중인 모든 `I-` 종목과 `B-BTC_USDT`의 체결을 받습니다. 호가는 `I-BTC_INR`과 `B-BTC_USDT`의 20단계(`@orderbook@20`)만 받습니다. 시세 채널은 받지 않습니다.
- 구독 수 한도는 거래소 문서에서 찾지 못했습니다. 2026-12-29에 331종목을 연결 하나로 요청했고 거절은 없었습니다.
- Socket.IO 방식입니다. 서버의 `0`에 `40`으로 답하고, `40`을 받은 뒤에 `join`을 보냅니다. 서버의 `2`에는 `3`으로 답해야 합니다.
- 90초 동안 자료가 없으면 수집기가 연결을 다시 엽니다.
- 체결 번호가 없습니다. `trade_id`는 `{체결 시각 µs}_{같은 시각의 순번}`으로 만든 값입니다. 같은 시각의 체결이 많습니다. 시각만으로 중복을 지우면 표본(2026-12-25)에서 체결의 약 69%가 사라졌습니다.

수량 단위는 각 종목의 기초 코인입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary coindcx_spot_20261218T030000Z.jsonl
wsvault read coindcx_spot_20261218T030000Z.jsonl --limit 5
```

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-30에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 16% | 7.8% | 100% | 7.6% | 6.3% | 4.4% | 3.9% | 3.7배 작음 |
| 호가창 | 31.2 MB | 19% | 9.5% | 100% | 9.3% | 8.5% | 5.2% | 5.2% | 3.6배 작음 |
| 체결 | 35.9 MB | 12% | 5.5% | 100% | 5.4% | 3.8% | 2.7% | 2.3% | 4.3배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 10.9 | 0.10 | 130 | 0.05 | 348 |
| Parquet zstd | 5.24 | 0.16 | 126 | 0.07 | 283 |
| WSVault 레벨 1 | 67.1 | 0.78 | 149 | 0.44 | 141 |
| WSVault 레벨 2 | 5.13 | 1.7 | 167 | 0.52 | 173 |
| WSVault 레벨 3 | 4.25 | 3.0 | 257 | 0.58 | 218 |
| WSVault 레벨 4 | 2.94 | 52.8 | 286 | 0.78 | 221 |
| WSVault 레벨 5 | 2.59 | 158.8 | 335 | 0.55 | 222 |
<!-- /size-table -->
