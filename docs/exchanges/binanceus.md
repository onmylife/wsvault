# Binance.US

아카이브와 옵션에서 쓰는 거래소 이름: `binanceus` · 시장: 현물 · 심볼: `BTCUSDT` → `BTC-USDT`, `BTCUSD` → `BTC-USD`

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `<종목>@trade` | trade | `t` / `p` / `q` / `m` / `T` → trade_id / price / base_qty / side / event_ts_us |
| `<종목>@depth20` | orderbook (스냅샷) | `bids` / `asks` / `lastUpdateId` → bids / asks / seq_end (`depth_limit` 20) |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798728958098,"us":1798728958098498,"v":"binanceus","c":"spot2","m":{"stream":"ltcusdt@trade","data":{"e":"trade","E":1798728958180,"s":"LTCUSDT","t":4556031,"p":"40.95000000","q":"0.33500000","T":1798728958180,"m":true,"M":true}}}
```

```json
{"record_type":"trade","exchange":"binanceus","market_type":"spot","symbol":"LTC-USDT","raw_symbol":"LTCUSDT","recv_ts_ns":1798728958098498000,"event_ts_us":1798728958180000,"recv_seq":4,"sub_idx":0,"trade_id":"4556031","price":"40.95000000","base_qty":"0.33500000","quote_qty":"13.71825","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798728957189,"us":1798728957189734,"v":"binanceus","c":"spot1","m":{"stream":"achusdt@depth20","data":{"lastUpdateId":103431396,"bids":[["0.00213000","1975.00000000"],["0.00210000","190968.00000000"],"… 2 more"],"asks":[["0.00218000","94872.00000000"],["0.00220000","4361.00000000"],"… 18 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"binanceus","market_type":"spot","symbol":"ACH-USDT","raw_symbol":"ACHUSDT","recv_ts_ns":1798728957189734000,"event_ts_us":1798728957189734,"recv_seq":1,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":103431396,"seq_end":103431396,"bids":[["0.00213000","1975.00000000"],["0.00210000","190968.00000000"],"… 2 more"],"asks":[["0.00218000","94872.00000000"],["0.00220000","4361.00000000"],"… 18 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- [바이낸스](binance.md)와는 다른 거래소이며 주소도 다릅니다. 계정 없이 `wss://stream.binance.us:9443/stream`에 붙어 `{"method":"SUBSCRIBE","params":["btcusdt@trade","btcusdt@depth20"],"id":1}` 꼴로 구독합니다.
- 묶음 스트림 주소(`/stream`)로 받으므로 모든 행이 `{"stream":"<이름>","data":{...}}` 꼴입니다. 호가 행의 종목은 `stream` 이름에만 있습니다.
- 종목 목록은 `GET https://api.binance.us/api/v3/exchangeInfo`로 한 번 읽습니다. 받은 날에는 `status`가 `TRADING`인 262개를 구독했습니다.
- 스트림 한도는 이 거래소의 문서에서 읽지 못했습니다. 수집기는 소켓 하나에 100종목(스트림 200개), 요청 하나에 25종목, 요청 사이 0.5초로 소켓 3개를 썼고 거절이 없었습니다.
- `depth20`은 좋은 쪽부터 한쪽 최대 20단계를 1초마다 통째로 보냅니다. 변경분 스트림(`@depth`)은 쓰지 않습니다.
- 기본 3종목(`BTCUSDT`, `ETHUSDT`, `BTCUSD`) 밖 시장의 호가 행은 저장할 때 간격을 두고 솎습니다. 받는 양은 하루 약 10 GB, 저장하는 양은 약 1.0 GB입니다(95분 동안 잰 값을 하루로 늘림).
- 체결의 `m`이 참이면 매수 쪽이 메이커였다는 뜻이므로 테이커는 매도입니다(`side` −1).

## 알려진 한계

- 호가 행에는 시각이 없습니다. 이 레코드의 `event_ts_us`는 받은 시각입니다. `lastUpdateId`는 `seq_start`와 `seq_end`에 함께 담습니다.
- 체결의 `E`(보낸 시각)와 `M`은 레코드에 담지 않습니다.
- 최우선 호가(`@bookTicker`), 티커, 캔들 스트림은 받지 않으며 이 거래소 이름으로는 파서도 없습니다.

## 압축 크기와 속도

2026-12-31에 받은 표본(162,237행, 100.0 MB, 이어 받은 두 번의 수집 154분 분량)을 코어 하나로 처리한 값입니다. %는 원본(JSONL)을 100으로 본 크기입니다. 레벨 3과 4를 쟀고, 둘 다 복원한 행의 SHA-256이 원본과 같았습니다. 표본은 두 수집의 행을 받은 순서대로 이은 것이라 사이 7분(16:30:54~16:38:06 UTC)이 비어 있고 종목 목록 행이 두 번 들어 있습니다. 이 자료는 레벨 3에서 유난히 큽니다. 체결과 호가를 따로 묶으면 레벨 3이 5.2%로 줄었습니다.

| 레벨 | 크기 (MB) | 원본 대비 | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|---:|
| 3 | 11.31 | 11.3% | 12.3 | 421 | 1.2 | 171 |
| 4 | 4.19 | 4.2% | 35.0 | 421 | 2.9 | 208 |

## 예제

```sh
wsvault read --summary binanceus_spot_20261231T145653Z.jsonl
wsvault read binanceus_spot_20261231T145653Z.jsonl --limit 5
```
