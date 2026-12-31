# Hotcoin

아카이브와 옵션에서 쓰는 거래소 이름: `hotcoin` · 시장: 현물 · 심볼: `btc_usdt` → `BTC-USDT`

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `market.<종목>.trade.detail` | trade | `price` / `amount` / `direction` / `ts` → price / base_qty / side / event_ts_us |
| `market.<종목>.trade.depth` | orderbook (스냅샷) | `bids` / `asks` / 바깥 `ts` → bids / asks / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798728663533,"us":1798728663533079,"v":"hotcoin","c":"spot2","m":{"ch":"market.bsb_usdt.trade.detail","code":200,"data":[{"amount":"488.30","direction":"buy","price":"0.05701","tradeId":1901496,"ts":"1798728663569"}],"msg":"SUCCESS","status":"ok","ts":1798728663600}}
```

```json
{"record_type":"trade","exchange":"hotcoin","market_type":"spot","symbol":"BSB-USDT","raw_symbol":"bsb_usdt","recv_ts_ns":1798728663533079000,"event_ts_us":1798728663569000,"recv_seq":1,"sub_idx":0,"trade_id":"1798728663569000_0","price":"0.05701","base_qty":"488.30","quote_qty":"27.837983","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798728667451,"us":1798728667451464,"v":"hotcoin","c":"spot2","m":{"ch":"market.bnb_usdt.trade.depth","code":200,"data":{"asks":[["471.6","910.994"],["472.3","512.984"],"… 98 more"],"bids":[["471.3","1076.179"],["471.1","1122.261"],"… 98 more"],"buyOrSellCnyPrice":"6.7059510000","cny":"3160.51","isFiatConvert":true,"isRiskTip":false,"last":"471.30000000000000000000","open":"460.80000000000000000000","tradeId":900165},"msg":"SUCCESS","status":"ok","ts":1798728667515}}
```

```json
{"record_type":"orderbook","exchange":"hotcoin","market_type":"spot","symbol":"BNB-USDT","raw_symbol":"bnb_usdt","recv_ts_ns":1798728667451464000,"event_ts_us":1798728667515000,"recv_seq":4,"sub_idx":0,"is_snapshot":true,"bids":[["471.3","1076.179"],["471.1","1122.261"],"… 98 more"],"asks":[["471.6","910.994"],["472.3","512.984"],"… 98 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 `wss://wss.hotcoinfin.com/trade/multiple`에 붙어 `{"sub":"market.btc_usdt.trade.detail"}`, `{"sub":"market.btc_usdt.trade.depth"}`로 구독합니다. 요청 하나에 주제 하나입니다.
- 모든 행이 gzip으로 묶여 옵니다. 수집기가 풀어서 JSON 글자로 저장하므로 아카이브에는 풀린 행이 들어갑니다.
- 서버가 `{"ping":"ping"}`을 보내면 수집기가 `{"pong":"pong"}`으로 답합니다. 인사와 구독 답(`data` 없는 `SUCCESS` 행)은 접속 메시지라 저장하지 않습니다.
- 종목 목록은 `GET https://api.hotcoinfin.com/v1/common/symbols`로 한 번 읽습니다. 받은 날에는 `state`가 `enable`인 349개를 구독했습니다.
- 문서에는 웹소켓 연결 수와 구독 수 한도가 적혀 있지 않습니다. 수집기는 소켓 하나에 50종목(주제 100개)씩 소켓 7개로 받았고 거절이 없었습니다.
- `trade.depth`는 호가를 매번 통째로 보냅니다(한쪽 최대 100단계). 변경분 스트림은 쓰지 않습니다. 기본 2종목(`btc_usdt`, `eth_usdt`)에서는 약 0.8초마다 한 행이 왔습니다.
- 기본 2종목 밖 시장의 호가 행은 저장할 때 간격을 두고 솎습니다. 받는 양은 하루 약 53 GB, 저장하는 양은 약 3.8 GB입니다(45분 동안 잰 값을 하루로 늘림).
- 체결은 대부분 한 행에 한 건이고, 한 행에 두세 건이 함께 오기도 합니다. 체결의 `ts`는 밀리초 숫자를 글자로 적은 값입니다.

## 알려진 한계

- 체결의 `tradeId`는 체결마다 다른 번호가 아닙니다. 받은 자료에서 한 종목의 모든 체결이 같은 값을 가졌습니다. 그래서 `trade_id`는 `<체결 시각 µs>_<행 안의 순서>`로 만듭니다.
- 호가 행에는 번호가 없습니다. 빠진 행이 있는지는 행으로 알 수 없습니다. `event_ts_us`는 행 바깥의 `ts`입니다.
- 호가 행의 `last`, `open`, `cny`, `buyOrSellCnyPrice`, `isFiatConvert`, `isRiskTip`, `tradeId`는 레코드에 담지 않습니다.
- 티커(`24h.tickers`)와 최우선 호가(`trade.bbo`) 주제는 받지 않으며 파서도 없습니다.
- 무기한 선물 시장은 받지 않습니다.

## 압축 크기와 속도

2026-12-31에 받은 표본(171,382행, 100.0 MB, 37분 분량)을 코어 하나로 처리한 값입니다. %는 원본(JSONL)을 100으로 본 크기입니다. 레벨 3과 4를 쟀고, 둘 다 복원한 행의 SHA-256이 원본과 같았습니다.

| 레벨 | 크기 (MB) | 원본 대비 | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|---:|
| 3 | 4.96 | 5.0% | 13.8 | 382 | 1.8 | 335 |
| 4 | 3.96 | 4.0% | 71.3 | 706 | 1.9 | 450 |

## 예제

```sh
wsvault read --summary hotcoin_spot_20261231T145101Z.jsonl
wsvault read hotcoin_spot_20261231T145101Z.jsonl --limit 5
```
