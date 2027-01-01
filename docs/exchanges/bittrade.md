# BitTrade

아카이브와 옵션에서 쓰는 거래소 이름: `bittrade` · 시장: 현물 (엔화) · 심볼: `btcjpy` → `BTC-JPY`

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `market.<종목>.trade.detail` | trade | `tradeId` / `price` / `amount` / `direction` / `ts` → trade_id / price / base_qty / side / event_ts_us |
| `market.<종목>.depth.step0` | orderbook (스냅샷) | `bids` / `asks` / `version` / `ts` → bids / asks / seq_end / event_ts_us |
| `market.<종목>.bbo` | bbo | `bid` / `bidSize` / `ask` / `askSize` / `seqId` / `quoteTime` → bid_px / bid_qty / ask_px / ask_qty / update_id / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798728956689,"us":1798728956689589,"v":"bittrade","c":"spot","m":{"ch":"market.ajpy.trade.detail","ts":1797243584792,"tick":{"id":200026184350,"ts":1797243584787,"data":[{"id":2000261843501679683751511482,"ts":1797243584787,"tradeId":200000000096,"amount":1.0,"price":9.0,"direction":"buy"}]}}}
```

```json
{"record_type":"trade","exchange":"bittrade","market_type":"spot","symbol":"A-JPY","raw_symbol":"ajpy","recv_ts_ns":1798728956689589000,"event_ts_us":1797243584787000,"recv_seq":1,"sub_idx":0,"trade_id":"200000000096","price":"9.0","base_qty":"1.0","quote_qty":"9","side":1,"is_snapshot":false}
```

**현물 · bbo**

```json
{"r":1798728965874,"us":1798728965874570,"v":"bittrade","c":"spot","m":{"ch":"market.ajpy.bbo","ts":1798728949068,"tick":{"seqId":200027645559,"ask":8.63,"askSize":15.2,"bid":8.6,"bidSize":15.2,"quoteTime":1798728949063,"symbol":"ajpy"}}}
```

```json
{"record_type":"bbo","exchange":"bittrade","market_type":"spot","symbol":"A-JPY","raw_symbol":"ajpy","recv_ts_ns":1798728965874570000,"event_ts_us":1798728949063000,"recv_seq":7,"sub_idx":0,"bid_px":"8.6","bid_qty":"15.2","ask_px":"8.63","ask_qty":"15.2","mid_px":"8.615","spread":"0.03","update_id":200027645559}
```

**현물 · orderbook**

```json
{"r":1798728961384,"us":1798728961384691,"v":"bittrade","c":"spot","m":{"ch":"market.aptjpy.depth.step0","ts":1798728959760,"tick":{"bids":[[51.57,0.53],[51.47,0.66],"… 41 more"],"asks":[[52.51,0.41],[52.61,0.53],"… 38 more"],"version":200080451504,"ts":1798728958947}}}
```

```json
{"record_type":"orderbook","exchange":"bittrade","market_type":"spot","symbol":"APT-JPY","raw_symbol":"aptjpy","recv_ts_ns":1798728961384691000,"event_ts_us":1798728958947000,"recv_seq":5,"sub_idx":0,"is_snapshot":true,"seq_start":200080451504,"seq_end":200080451504,"bids":[["51.57","0.53"],["51.47","0.66"],"… 41 more"],"asks":[["52.51","0.41"],["52.61","0.53"],"… 38 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 `wss://api-cloud.bittrade.co.jp/ws`에 붙어 `{"sub":"market.btcjpy.trade.detail","id":"st"}` 꼴로 구독합니다. 주제 이름과 행의 꼴은 [HTX](htx.md) 현물과 같습니다.
- 모든 행이 gzip으로 묶여 옵니다. 수집기가 풀어서 JSON 글자로 저장하므로 아카이브에는 풀린 행이 들어갑니다.
- 서버가 `{"ping":<숫자>}`를 보내면 수집기가 `{"pong":<같은 숫자>}`로 답합니다. 구독 답(`subbed`)은 접속 메시지라 저장하지 않습니다.
- 종목 목록은 `GET https://api-cloud.bittrade.co.jp/v1/common/symbols`로 한 번 읽습니다. 받은 날에는 `state`가 `online`인 45개를 구독했습니다. 모두 엔화 시장입니다.
- 문서에는 웹소켓 연결 수와 구독 수 한도가 적혀 있지 않습니다. 45종목을 소켓 하나(주제 135개)로 받았을 때는 서버가 약 7분마다 연결을 끊었습니다. 소켓 하나에 15종목(주제 45개)씩 소켓 3개로 나눠도 첫 소켓은 48분 동안 세 번 끊겼습니다(28분, 17분, 2분 뒤). 나머지 두 소켓은 끊기지 않았습니다. 끊기면 수집기가 다시 붙어 이어 받습니다.
- `depth.step0`은 호가를 통째로 보냅니다(한쪽 최대 150단계). 기본 3종목에서는 약 1초마다 한 행이 왔습니다. 변경분 주제는 쓰지 않습니다.
- 기본 3종목(`btcjpy`, `ethjpy`, `xrpjpy`) 밖 시장의 호가 행은 저장할 때 간격을 두고 솎습니다. 저장하는 양은 하루 약 1.6 GB입니다(48분 동안 잰 값을 하루로 늘림).
- 가격과 수량이 글자가 아니라 숫자로 옵니다(`122.783`, `30.0`). 레코드에는 행에 적힌 그대로 옮깁니다.

## 알려진 한계

- 구독하면 종목마다 가장 최근 체결이 한 번 옵니다. 거래가 드문 종목은 며칠 전 체결일 수 있고, 다시 붙으면 같은 체결이 또 옵니다. 행에 표시가 없어 `is_snapshot`은 `false`입니다.
- 호가의 `version`은 `seq_start`와 `seq_end`에 함께 담습니다. 이어지는 번호가 아니어서 빠진 행을 가려 주지는 않습니다.
- 체결 행의 긴 `id`와 `tick.id`, 최우선 호가의 `symbol`은 레코드에 담지 않습니다.
- 24시간 요약(`market.<종목>.detail`)과 캔들 주제는 받지 않습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-31 | 52.2 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary bittrade_spot_20261231T152929Z.jsonl
wsvault read bittrade_spot_20261231T152929Z.jsonl --limit 5
```
