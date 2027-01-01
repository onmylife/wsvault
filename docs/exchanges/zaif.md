# Zaif

아카이브와 옵션에서 쓰는 거래소 이름: `zaif` · 시장: 현물(엔화, 비트코인 마켓) · 심볼: `btc_jpy` → `BTC-JPY`

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| 소켓 행 (호가) | orderbook (스냅샷) | `bids` / `asks` / `timestamp` → bids / asks / event_ts_us |
| 소켓 행의 `trades` | trade | `tid` / `price` / `amount` / `trade_type` / `date` → trade_id / price / base_qty / side / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798774889952,"us":1798774889952021,"v":"zaif","c":"spot4","m":{"asks":[[1e-08,19416.0],[2e-08,122511.0],"… 18 more"],"last_price":{"action":"bid","price":1e-08},"target_users":["abcdef0123"],"trades":[{"currenty_pair":"xem_btc","trade_type":"bid","price":1e-08,"currency_pair":"xem_btc","date":1798432434,"amount":226.0,"tid":180716045},{"currenty_pair":"xem_btc","trade_type":"bid","price":1e-08,"currency_pair":"xem_btc","date":1797739238,"amount":680.0,"tid":180708808},"… 19 more"],"bids":[],"currency_pair":"xem_btc","timestamp":"2026-12-31 18:40:12.023280","itayose_data":[{},{},"… 18 more"]}}
```

```json
{"record_type":"trade","exchange":"zaif","market_type":"spot","symbol":"XEM-BTC","raw_symbol":"xem_btc","recv_ts_ns":1798774889952021000,"event_ts_us":1779896540000000,"recv_seq":3,"sub_idx":1,"trade_id":"180546877","price":"0.00000002","base_qty":"104.0","quote_qty":"0.00000208","side":1,"is_snapshot":true}
```

**현물 · orderbook**

```json
{"r":1798774889952,"us":1798774889952021,"v":"zaif","c":"spot4","m":{"asks":[[1e-08,19416.0],[2e-08,122511.0],"… 18 more"],"last_price":{"action":"bid","price":1e-08},"target_users":["abcdef0123"],"trades":[{"currenty_pair":"xem_btc","trade_type":"bid","price":1e-08,"currency_pair":"xem_btc","date":1798432434,"amount":226.0,"tid":180716045},{"currenty_pair":"xem_btc","trade_type":"bid","price":1e-08,"currency_pair":"xem_btc","date":1797739238,"amount":680.0,"tid":180708808},"… 19 more"],"bids":[],"currency_pair":"xem_btc","timestamp":"2026-12-31 18:40:12.023280","itayose_data":[{},{},"… 18 more"]}}
```

```json
{"record_type":"orderbook","exchange":"zaif","market_type":"spot","symbol":"XEM-BTC","raw_symbol":"xem_btc","recv_ts_ns":1798774889952021000,"event_ts_us":1798710012023280,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[],"asks":[["0.00000001","19416.0"],["0.00000002","122511.0"],"… 18 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 `wss://ws.zaif.jp/stream?currency_pair=btc_jpy`에 붙습니다. 종목 하나에 연결 하나이고, 구독 요청은 따로 없습니다.
- 종목 목록은 `GET https://api.zaif.jp/api/1/currency_pairs/all`로 읽습니다. 목록 가운데 토큰이 아닌 종목(`is_token`이 거짓)만 받습니다. 받은 날에는 5개였습니다.
- 문서는 새 연결을 1초에 4개쯤, REST를 1초에 10번까지로 부탁합니다. 수집기는 연결을 그보다 천천히 엽니다.
- 행마다 호가 전체(한쪽 20단계)와 마지막 체결 목록이 함께 옵니다. 그래서 같은 체결이 여러 행에 되풀이됩니다. `read`는 종목마다 앞에서 읽은 것보다 번호가 큰 체결만 냅니다.
- 거래가 뜸한 종목은 30분 넘게 행이 오지 않습니다. 수집기는 30분 동안 조용하면 다시 연결하며, 그때 그 종목의 현재 호가가 한 번 옵니다. 10시간 동안 45번 다시 연결했고 모두 이 까닭이었습니다.
- 호가의 한쪽이 비어 있을 수 있습니다(`xem_btc`는 받은 10시간 내내 매수 쪽이 비어 있었습니다).
- `trade_type`은 체결을 일으킨 주문(taker) 쪽입니다. `bid`는 매수, `ask`는 매도입니다. 받은 동안 새로 생긴 체결 166건이 모두 직전 호가의 그쪽 가격과 맞았습니다.
- `target_users`와 `itayose_data`는 문서에 설명이 없는 필드입니다. 원본에는 그대로 남고 레코드에는 담지 않습니다. `target_users`는 같은 값이 되풀이되어 다른 이용자를 가리키는 표시일 수 있으니 받은 행을 공개할 때 주의하세요. 위 예의 값은 지어낸 것입니다.
- 호가의 `timestamp`는 시간대 표시가 없는 일본 시각(UTC+9)입니다. `read`는 UTC로 바꿉니다. 체결의 `date`는 초 단위입니다.
- 받는 양은 하루 약 0.23 GB입니다(10시간 동안 잰 값을 하루로 늘림).
- **이용 조건:** Zaif의 API 이용 약관은 상업적 이용과 재배포를 제한합니다. 받은 자료를 쓰기 전에 약관을 직접 확인하세요. 위의 메시지 예는 형식을 살펴보기 위한 짧은 발췌입니다.

## 알려진 한계

- 연결한 뒤 첫 행에 든 체결은 지난 체결이라 `is_snapshot`이 `true`입니다.
- 행 하나에는 마지막 체결 21건이 들어 있습니다. 두 행 사이에 그보다 많은 체결이 일어나면 그 일부는 오지 않습니다. 받은 10시간 동안 앞뒤 목록이 이어지지 않은 곳이 한 번(`xem_jpy`) 있었습니다.
- 호가에 순번이 없어 `seq_*` 필드는 비어 있습니다.
- 토큰 종목은 받지 않습니다.

## 예제

```sh
wsvault read --summary zaif_spot_20270101T034128Z.jsonl
wsvault read zaif_spot_20270101T034128Z.jsonl --limit 5
```
