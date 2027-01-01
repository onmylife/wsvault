# Bullish

아카이브와 옵션에서 쓰는 거래소 이름: `bullish` · 시장: 현물, 무기한 · 심볼: `BTCUSDC` → `BTC-USDC`, `BTC-USDC-PERP` → `BTC-USDC`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `anonymousTrades` | trade | `tradeId` / `price` / `quantity` / `side` + `isTaker` / `createdAtTimestamp` → trade_id / price / base_qty / side / event_ts_us |
| `l2Orderbook` | orderbook (스냅샷) | `bids` / `asks` (가격과 수량이 번갈아 놓인 목록) / `sequenceNumberRange` / `timestamp` → bids / asks / seq_start, seq_end / event_ts_us |
| `tick` | ticker | `last` / `bestBid` / `bidVolume` / `bestAsk` / `askVolume` / `open` / `high` / `low` / `baseVolume` / `quoteVolume` → last_px / bid_px / bid_qty / ask_px / ask_qty / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| `tick` (무기한) | derivative (mark_funding) | `markPrice` / `fundingRate` → mark_px / funding_rate |
| `tick` (무기한) | derivative (open_interest) | `openInterest` / `openInterestUSD` → open_interest_base / open_interest_quote |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798704439421,"us":1798704439421484,"v":"bullish","c":"perp_trades","m":{"type":"snapshot","dataType":"V1TAAnonymousTradeUpdate","data":{"symbol":"ADA-USDC-PERP","createdAtTimestamp":"1796807529276","publishedAtTimestamp":"1798704439412","trades":[{"symbol":"ADA-USDC-PERP","tradeId":"100139000151753478","price":"0.1286","quantity":"284.77602","side":"SELL","isTaker":true,"createdAtTimestamp":"1796807529276","publishedAtTimestamp":"1796807529276","lastUpdatedTimestamp":"1796807529276","createdAtDatetime":"2026-12-09T09:12:09.276Z"}]}}}
```

```json
{"record_type":"trade","exchange":"bullish","market_type":"perp","symbol":"ADA-USDC","raw_symbol":"ADA-USDC-PERP","recv_ts_ns":1798704439421484000,"event_ts_us":1796807529276000,"recv_seq":0,"sub_idx":0,"trade_id":"100139000151753478","price":"0.1286","base_qty":"284.77602","quote_qty":"36.622196172","side":-1,"is_snapshot":true}
```

**무기한 · orderbook**

```json
{"r":1798704439708,"us":1798704439708865,"v":"bullish","c":"perp_book","m":{"type":"snapshot","dataType":"V1TALevel2","data":{"symbol":"AVAX-USDC-PERP","bids":[],"asks":[],"sequenceNumberRange":[429406047,429406047],"datetime":"2026-12-31T08:07:19.026Z","timestamp":"1798704439026","publishedAtTimestamp":"1798704439430"}}}
```

```json
{"record_type":"orderbook","exchange":"bullish","market_type":"perp","symbol":"AVAX-USDC","raw_symbol":"AVAX-USDC-PERP","recv_ts_ns":1798704439708865000,"event_ts_us":1798704439026000,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"seq_start":429406047,"seq_end":429406047,"bids":[],"asks":[]}
```

**무기한 · ticker**

```json
{"r":1798704440581,"us":1798704440581455,"v":"bullish","c":"perp_tick","m":{"type":"update","dataType":"V1TATickerResponse","data":{"askVolume":null,"average":null,"baseVolume":"0.00000000","change":"0.0000","close":null,"createdAtTimestamp":"1798704440572","publishedAtTimestamp":"1798704440572","high":null,"last":"7.5328","lastTradeDatetime":null,"lastTradeSize":"0","low":null,"open":null,"percentage":"0.00","quoteVolume":"0.0000","symbol":"AVAX-USDC-PERP","type":"ticker","vwap":null,"currentPrice":"19.1735","ammData":[{"feeTierId":"1","tierPrice":"19.1735","currentPrice":"19.1735","bidSpreadFee":"0.00000000","askSpreadFee":"0.00000000"},{"feeTierId":"2","tierPrice":"19.1773347","currentPrice":"19.1773","bidSpreadFee":"0.00020000","askSpreadFee":"0.00020000"},"… 20 more"],"createdAtDatetime":"2026-12-31T08:07:20.572Z","markPrice":"5.7243","fundingRate":"0.000000","openInterest":"19.37705851","openInterestUSD":"110.8968","otcBaseVolume":"0.00000000"}}}
```

```json
{"record_type":"ticker","exchange":"bullish","market_type":"perp","symbol":"AVAX-USDC","raw_symbol":"AVAX-USDC-PERP","recv_ts_ns":1798704440581455000,"event_ts_us":1798704440572000,"recv_seq":12,"sub_idx":0,"last_px":"7.5328","vol_24h_base":"0.00000000","turnover_24h_quote":"0.0000","window_type":"rolling_24h"}
```

**무기한 · derivative**

```json
{"r":1798704440581,"us":1798704440581455,"v":"bullish","c":"perp_tick","m":{"type":"update","dataType":"V1TATickerResponse","data":{"askVolume":null,"average":null,"baseVolume":"0.00000000","change":"0.0000","close":null,"createdAtTimestamp":"1798704440572","publishedAtTimestamp":"1798704440572","high":null,"last":"7.5328","lastTradeDatetime":null,"lastTradeSize":"0","low":null,"open":null,"percentage":"0.00","quoteVolume":"0.0000","symbol":"AVAX-USDC-PERP","type":"ticker","vwap":null,"currentPrice":"19.1735","ammData":[{"feeTierId":"1","tierPrice":"19.1735","currentPrice":"19.1735","bidSpreadFee":"0.00000000","askSpreadFee":"0.00000000"},{"feeTierId":"2","tierPrice":"19.1773347","currentPrice":"19.1773","bidSpreadFee":"0.00020000","askSpreadFee":"0.00020000"},"… 20 more"],"createdAtDatetime":"2026-12-31T08:07:20.572Z","markPrice":"5.7243","fundingRate":"0.000000","openInterest":"19.37705851","openInterestUSD":"110.8968","otcBaseVolume":"0.00000000"}}}
```

```json
{"record_type":"derivative","exchange":"bullish","market_type":"perp","symbol":"AVAX-USDC","raw_symbol":"AVAX-USDC-PERP","recv_ts_ns":1798704440581455000,"event_ts_us":1798704440572000,"recv_seq":12,"sub_idx":1,"sub_event":"mark_funding","mark_px":"5.7243","funding_rate":"0.000000"}
```

**현물 · trade**

```json
{"r":1798704438127,"us":1798704438127757,"v":"bullish","c":"spot_trades4","m":{"type":"update","dataType":"V1TAAnonymousTradeUpdate","data":{"symbol":"USDCVUSDC","createdAtTimestamp":"1798704438102","publishedAtTimestamp":"1798704438102","trades":[{"symbol":"USDCVUSDC","tradeId":"100141000021770522","price":"0.9996","quantity":"30.975345","side":"SELL","isTaker":false,"createdAtTimestamp":"1798704438102","publishedAtTimestamp":"1798704438102","lastUpdatedTimestamp":"1798704438102","createdAtDatetime":"2026-12-31T08:07:18.102Z"}]}}}
```

```json
{"record_type":"trade","exchange":"bullish","market_type":"spot","symbol":"USDCV-USDC","raw_symbol":"USDCVUSDC","recv_ts_ns":1798704438127757000,"event_ts_us":1798704438102000,"recv_seq":11,"sub_idx":0,"trade_id":"100141000021770522","price":"0.9996","base_qty":"30.975345","quote_qty":"30.962954862","side":0,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798704435551,"us":1798704435551478,"v":"bullish","c":"spot_book1","m":{"type":"snapshot","dataType":"V1TALevel2","data":{"symbol":"AAVEAUSD","bids":[],"asks":[],"sequenceNumberRange":[8509427,8509427],"datetime":"2026-12-31T08:07:15.026Z","timestamp":"1798704435026","publishedAtTimestamp":"1798704435535"}}}
```

```json
{"record_type":"orderbook","exchange":"bullish","market_type":"spot","symbol":"AAVEAUSD","raw_symbol":"AAVEAUSD","recv_ts_ns":1798704435551478000,"event_ts_us":1798704435026000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"seq_start":8509427,"seq_end":8509427,"bids":[],"asks":[]}
```

**현물 · ticker**

```json
{"r":1798704438024,"us":1798704438024620,"v":"bullish","c":"spot_tick1","m":{"type":"snapshot","dataType":"V1TATickerResponse","data":{"askVolume":null,"average":null,"baseVolume":"0.00000000","change":"0.0000","close":null,"createdAtTimestamp":"1798597683869","publishedAtTimestamp":"1798704438012","high":null,"last":"79.0000","lastTradeDatetime":null,"lastTradeSize":"0","low":null,"open":null,"percentage":"0.00","quoteVolume":"0.0000","symbol":"AAVEUSD","type":"ticker","vwap":null,"currentPrice":"79.0000","ammData":[{"feeTierId":"1","tierPrice":"79","currentPrice":"79.0000","bidSpreadFee":"0.00000000","askSpreadFee":"0.00000000"},{"feeTierId":"2","tierPrice":"79","currentPrice":"79.0000","bidSpreadFee":"0.00020000","askSpreadFee":"0.00020000"},"… 20 more"],"createdAtDatetime":"2026-12-30T02:28:03.869Z","otcBaseVolume":"0.00000000"}}}
```

```json
{"record_type":"ticker","exchange":"bullish","market_type":"spot","symbol":"AAVE-USD","raw_symbol":"AAVEUSD","recv_ts_ns":1798704438024620000,"event_ts_us":1798597683869000,"recv_seq":9,"sub_idx":0,"last_px":"79.0000","vol_24h_base":"0.00000000","turnover_24h_quote":"0.0000","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 붙습니다. 호가, 체결, 틱이 서로 다른 주소라서 한 종목을 받는 데 소켓 세 종류가 필요합니다. 구독은 JSON-RPC 요청 하나에 종목 하나입니다.
- 문서의 한도는 "키 없는 연결은 주소 하나에 100개"뿐이고, 소켓당 구독 수와 요청 속도는 적혀 있지 않습니다. 소켓 하나에 50종목, 0.1초에 요청 하나를 보냅니다. 현물 180종목과 무기한 13종목에 소켓 15개를 썼습니다. 그 가운데 호가를 받는 종목이 들지 않은 호가 소켓은 아무것도 구독하지 않았고, 지금은 그런 소켓을 열지 않습니다(2026-12-31).
- 5분 동안 조용한 연결은 서버가 닫습니다. 60초마다 `keepalivePing`을 보냅니다.
- `l2Orderbook`은 바뀔 때마다 호가창 전체(한쪽에 200단계까지)를 보내며 변경분만 보내는 채널은 없습니다. 현물 전 종목을 구독하면 1초에 약 3.7 MB가 오고, 50종목씩 실은 소켓은 2분쯤 뒤 서버가 끊었습니다. 그래서 호가는 기본 종목(현물 BTCUSD, ETHUSD, BTCUSDC, 무기한 BTC-USDC-PERP, ETH-USDC-PERP)만 받습니다. 체결과 틱은 모든 종목을 받습니다.
- 이 설정으로 받는 양은 하루 약 41 GB입니다(호가 35, 체결 4.4, 틱 2.2; 15분 동안 잰 값을 하루로 늘림). 호가 소켓 하나가 14분 뒤 한 번 끊겼다가 바로 다시 붙었습니다.
- 체결과 틱 채널은 구독하자마자 스냅샷을 한 번 보냅니다(체결은 최근 체결 묶음, 레코드의 `is_snapshot`).
- 종목 목록은 공개 REST에서 읽고 6시간마다 다시 읽습니다. 옵션과 만기 선물은 받지 않습니다.

## 알려진 한계

- 체결의 `side`는 그 쪽이 받는 쪽(`isTaker: true`)일 때만 채웁니다. `isTaker: false`인 체결(현물 표본에서 58%, 무기한 표본에서는 없음)은 `side`가 0입니다. 그때 `side`가 무엇을 뜻하는지 문서에 없고, 호가와 견주어도 한쪽으로 정해지지 않았습니다(64% 대 36%).
- 현물 종목 이름은 코인과 돈을 붙여 쓴 것이라(`GALAUSD`), 아는 돈 이름 둘 이상으로 끝나는 이름은 나누지 않고 그대로 둡니다(`GALAUSD`, `AAVEAUSD`, `BTT1MUSD` 등). 새 돈 이름이 생기면 그 종목도 나뉘지 않은 채로 나옵니다.
- 틱의 기간은 거래소가 정한 것입니다. 정확히 지난 24시간인지는 확인하지 않았습니다.
- 다음 펀딩 시각과 펀딩 간격은 틱에 없어 레코드에 없습니다.
- 틱의 `ammData`(수수료 단계별 가격), `vwap`, `average`, `currentPrice`는 레코드에 옮기지 않습니다.
- 지수 가격(`indexPrice`)과 경매 채널은 받지 않으며 파서도 없습니다.

## 압축 크기와 속도

2026-12-31에 받은 현물 4분 26초 분량(32,516행, 100.0 MB; 호가 76%, 체결 15%, 틱 6%)을 코어 하나로 처리한 값입니다. %는 원본(JSONL)을 100으로 본 크기입니다. 다섯 레벨 모두 복원한 행의 SHA-256이 원본과 같았습니다. 다른 측정이 함께 돌고 있었으므로 시간은 대략의 값입니다.

| 레벨 | 크기 (MB) | 원본 대비 | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 100.0 | 100% | 4.9 | 197 | 1.3 | 168 |
| 2 | 7.18 | 7.2% | 6.3 | 195 | 1.4 | 249 |
| 3 | 6.42 | 6.4% | 14.1 | 395 | 1.6 | 236 |
| 4 | 3.66 | 3.7% | 124 | 502 | 1.9 | 254 |
| 5 | 3.34 | 3.3% | 332 | 595 | 2.0 | 254 |

무기한 15분 49초 분량(10,978행, 100.0 MB; 두 종목의 호가가 대부분)을 같은 방법으로 처리한 값입니다. 무기한 호가는 한 번에 단계의 17~18%만 바뀌고 현물 호가는 31~46%가 바뀌어, 현물이 덜 줄어듭니다.

| 레벨 | 크기 (MB) | 원본 대비 | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 100.0 | 100% | 5.5 | 197 | 1.4 | 168 |
| 2 | 3.64 | 3.6% | 7.5 | 170 | 1.6 | 248 |
| 3 | 2.00 | 2.0% | 14.9 | 391 | 2.6 | 174 |
| 4 | 1.54 | 1.5% | 60.7 | 525 | 3.1 | 143 |
| 5 | 1.51 | 1.5% | 243 | 535 | 2.3 | 166 |

## 예제

```sh
wsvault read --summary bullish_spot_20261231T080000Z.jsonl
wsvault read bullish_perp_20261231T080000Z.jsonl --limit 5
```
