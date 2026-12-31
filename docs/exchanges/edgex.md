# edgeX

아카이브와 옵션에서 쓰는 거래소 이름: `edgex` · 시장: 무기한 · 심볼: `BTCUSDC` → `BTC-USDC`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `trades.{contractId}` | trade | `ticketId` / `price` / `size` / `value` / `isBuyerMaker` / `time` → trade_id / price / base_qty / quote_qty / side / event_ts_us |
| `depth.{contractId}.200` | orderbook (스냅샷, 변경분) | `bids` / `asks` (`price`, `size`) / `startVersion` / `endVersion` / `level` → bids / asks / seq_start / seq_end / depth_limit |
| `ticker.all.1s`, `ticker.{contractId}` | ticker | `lastPrice` / `bestBidPrice` / `bestAskPrice` / `open` / `high` / `low` / `size` / `value` → last_px / bid_px / ask_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| 같은 행 | derivative (mark_funding) | `markPrice` / `indexPrice` / `fundingRate` / `nextFundingTime` → mark_px / index_px / funding_rate / next_funding_ts_us |
| 같은 행 | derivative (open_interest) | `openInterest` → open_interest_base |
| `fundingRate.all`, `fundingRate.{contractId}` | 정규화 미변환 | 종목을 번호로만 적습니다 |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798698890442,"us":1798698890442210,"v":"edgex","c":"perp_all","m":{"type":"quote-event","channel":"trades.30000003","content":{"channel":"trades.30000003","data":[{"contractId":"30000003","contractName":"SOLUSDC","isBestMatch":true,"isBuyerMaker":false,"makerOrderId":"833403558001903511","price":"61.32","size":"6.0","takerOrderId":"833403568152118176","ticketId":"fedd86bf-cdd9-437e-8252-acee5d52307e","time":"1798698894539","value":"367.920"}],"dataType":"changed"}}}
```

```json
{"record_type":"trade","exchange":"edgex","market_type":"perp","symbol":"SOL-USDC","raw_symbol":"SOLUSDC","recv_ts_ns":1798698890442210000,"event_ts_us":1798698894539000,"recv_seq":13,"sub_idx":0,"trade_id":"fedd86bf-cdd9-437e-8252-acee5d52307e","price":"61.32","base_qty":"6.0","quote_qty":"367.920","side":1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1798698889427,"us":1798698889427636,"v":"edgex","c":"perp_all","m":{"type":"quote-event","channel":"depth.30000001.200","content":{"channel":"depth.30000001.200","data":[{"asks":[{"price":"51144.6","size":"1.389"},{"price":"51145.6","size":"0"},"… 6 more"],"bids":[{"price":"51142.8","size":"1.639"}],"contractId":"30000001","contractName":"BTCUSDC","depthType":"CHANGED","endVersion":"3963086287","level":200,"startVersion":"3963086278"}],"dataType":"changed"}}}
```

```json
{"record_type":"orderbook","exchange":"edgex","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTCUSDC","recv_ts_ns":1798698889427636000,"event_ts_us":1798698889427636,"recv_seq":8,"sub_idx":0,"is_snapshot":false,"depth_limit":200,"seq_start":3963086278,"seq_end":3963086287,"bids":[["51142.8","1.639"]],"asks":[["51144.6","1.389"],["51145.6","0"],"… 6 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 공개 주소 하나에 계정 없이 붙습니다. 종목은 번호(`contractId`)로 구독하고, 번호와 이름은 공개 메타데이터 목록에서 읽습니다. 목록은 6시간마다 다시 읽습니다.
- 기본은 화면에 보이고 거래 중인 모든 종목의 체결, 전 종목 티커(`ticker.all.1s`), 전 종목 펀딩(`fundingRate.all`)입니다. 호가(`depth.{contractId}.200`)는 따로 정하지 않으면 BTC, ETH, SOL 세 종목만 받습니다.
- 서버가 약 10초마다 `{"type":"ping","time":".."}`을 보내고, 같은 `time`으로 `{"type":"pong","time":".."}`이라고 답해야 합니다. 45초 동안 조용하면 다시 연결합니다.
- 문서에는 소켓 하나의 구독 수나 요청 속도 한도가 숫자로 적혀 있지 않습니다. 소켓 하나에 50종목까지, 요청 하나에 한 채널을 적고 0.2초에 하나씩 보냅니다. 이 설정으로 131종목을 35분 동안 받는 동안 끊김과 거절이 없었습니다(2026-12-31).
- 호가는 처음에 200단계를 통째로 보내고 그 뒤로는 바뀐 단계만 보냅니다. 행마다 `startVersion`과 `endVersion`이 있고, 이어지는 행의 `startVersion`은 앞 행의 `endVersion`과 같습니다(변경 3,718행에서 어긋남 없음).
- 체결 채널은 구독하자마자 최근 체결 묶음을 한 번 보냅니다(`dataType: Snapshot`, 레코드의 `is_snapshot`).
- `ticker.all.1s`는 1초마다 모든 종목을 한 행에 담아 보내며 행 하나가 약 129 KB입니다(보이지 않는 종목까지 204종목). 받은 바이트의 대부분이 이 채널입니다(35분 기준 하루 약 11.6 GB, 호가 세 종목 1.2 GB, 체결 0.6 GB; 합쳐 약 13 GB).

## 알려진 한계

- 호가 행에는 자기 시각이 없습니다. `event_ts_us`는 받은 시각입니다. 티커 레코드도 같습니다.
- `side`는 `isBuyerMaker`에서 정합니다(true면 받는 쪽이 판 것, −1). 거래소 문서의 뜻을 따랐습니다. 1초 티커의 최우선 호가와 견주면 매도 호가 이상이나 매수 호가 이하에서 난 체결 3,373건 중 78%가 이 뜻과 맞았습니다(호가가 1초 묵은 값이라 전부 맞지는 않습니다).
- 티커의 기간은 거래소가 정한 것(`startTime`~`endTime`)이며 정확히 지난 24시간이 아닙니다.
- 펀딩 채널 행은 종목 번호만 있어 레코드를 만들지 않습니다. 마크, 지수, 펀딩 비율은 티커 행에서 나옵니다. 예상 펀딩 비율(`predictedFundingRate`)과 펀딩 간격(`fundingRateIntervalMin`)은 펀딩 채널에만 있어 레코드에 없습니다.
- 한 종목 채널(`ticker.{contractId}` 등)에 다른 종목의 행이 실리면 그 행은 모르는 행으로 둡니다.
- 캔들(`kline.*`)과 15단계 호가(`depth.{contractId}.15`)는 기본으로 받지 않으며 파서도 없습니다.

## 압축 크기와 속도

2026-12-31에 받은 10분 47초 분량(13,928행, 99.9 MB; 131종목의 체결·티커·펀딩과 세 종목의 호가)을 코어 하나로 처리한 값입니다. %는 원본(JSONL)을 100으로 본 크기입니다. 다섯 레벨 모두 복원한 행의 SHA-256이 원본과 같았습니다. 다른 측정이 함께 돌고 있었으므로 시간은 대략의 값입니다.

| 레벨 | 크기 (MB) | 원본 대비 | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 99.9 | 100% | 4.0 | 283 | 1.7 | 168 |
| 2 | 4.94 | 4.9% | 5.3 | 164 | 1.7 | 249 |
| 3 | 3.28 | 3.3% | 13.5 | 328 | 2.4 | 148 |
| 4 | 3.02 | 3.0% | 104 | 477 | 2.2 | 229 |
| 5 | 2.77 | 2.8% | 213 | 438 | 2.3 | 227 |

이 자료는 바이트의 84%가 티커 행입니다. 티커 행만 모으면 레벨 4에서 0.93%, 나머지 행만 모으면 5.0%입니다.

## 예제

```sh
wsvault read --summary edgex_perp_20261231T060000Z.jsonl
wsvault read edgex_perp_20261231T060000Z.jsonl --limit 5
```
