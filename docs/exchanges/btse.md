# BTSE

아카이브와 옵션에서 쓰는 거래소 이름: `btse` · 시장: 현물, 무기한 · 심볼: `BTC-USD` → `BTC-USD`, `BTCPFC` → `BTC-USD`(무기한)

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `tradeHistoryApi` (현물) | trade | `tradeId` / `price` / `size` / `side` / `timestamp` → trade_id / price / base_qty / side / event_ts_us |
| `tradeHistoryApi` (무기한) | trade | `tradeId` / `price` / `size` / `side` / `timestamp` → trade_id / price / raw_contracts / side / event_ts_us |
| `update:<종목>_0` | orderbook (스냅샷, 변경분) | `bids` / `asks` / `seqNum` / `prevSeqNum` / `timestamp` → bids / asks / seq_start, seq_end / seq_prev / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798720543239,"us":1798720543239035,"v":"btse","c":"perp_trades2","m":{"topic":"tradeHistoryApi","data":[{"price":135.84,"size":8,"side":"SELL","symbol":"NVDAPFC","tradeId":49467890,"timestamp":1798720545428}]}}
```

```json
{"record_type":"trade","exchange":"btse","market_type":"perp","symbol":"NVDA-USD","raw_symbol":"NVDAPFC","recv_ts_ns":1798720543239035000,"event_ts_us":1798720545428000,"recv_seq":4,"sub_idx":0,"trade_id":"49467890","price":"135.84","side":-1,"is_snapshot":false,"raw_contracts":"8"}
```

**무기한 · orderbook**

```json
{"r":1798720543674,"us":1798720543674933,"v":"btse","c":"perp_book1","m":{"topic":"update:BTCPFC_0","data":{"bids":[["50962.2","700"]],"asks":[["51004.7","343150"],["50978.3","0"]],"seqNum":7362707,"prevSeqNum":7362706,"type":"delta","symbol":"BTCPFC","timestamp":1798720545864}}}
```

```json
{"record_type":"orderbook","exchange":"btse","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTCPFC","recv_ts_ns":1798720543674933000,"event_ts_us":1798720545864000,"recv_seq":5,"sub_idx":0,"is_snapshot":false,"seq_start":7362707,"seq_end":7362707,"seq_prev":7362706,"bids":[["50962.2",null,{"qty_contracts":"700"}]],"asks":[["50978.3",null,{"qty_contracts":"0"}],["51004.7",null,{"qty_contracts":"343150"}]]}
```

**현물 · trade**

```json
{"r":1798720536458,"us":1798720536458086,"v":"btse","c":"spot_trades1","m":{"topic":"tradeHistoryApi:ADA-ETH","data":[{"symbol":"ADA-ETH","side":"SELL","size":12.08,"price":0.0000837,"tradeId":59468933,"timestamp":1798167611977}]}}
```

```json
{"record_type":"trade","exchange":"btse","market_type":"spot","symbol":"ADA-ETH","raw_symbol":"ADA-ETH","recv_ts_ns":1798720536458086000,"event_ts_us":1798167611977000,"recv_seq":2,"sub_idx":0,"trade_id":"59468933","price":"0.0000837","base_qty":"12.08","quote_qty":"0.001011096","side":-1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798720539611,"us":1798720539611167,"v":"btse","c":"spot_book2","m":{"topic":"update:BTC-USD_0","data":{"bids":[["50947.9","0.01955"],["50947.8","0.06205"],"… 48 more"],"asks":[["50956.6","0.03550"],["50956.5","0.08800"],"… 48 more"],"seqNum":15221180,"prevSeqNum":15221179,"type":"snapshot","symbol":"BTC-USD","timestamp":1798720541698}}}
```

```json
{"record_type":"orderbook","exchange":"btse","market_type":"spot","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1798720539611167000,"event_ts_us":1798720541698000,"recv_seq":6,"sub_idx":0,"is_snapshot":true,"seq_start":15221180,"seq_end":15221180,"seq_prev":15221179,"bids":[["50947.9","0.01955"],["50947.8","0.06205"],"… 48 more"],"asks":[["50950.2","0.00200"],["50950.5","0.00600"],"… 48 more"]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 주소 네 개에 붙습니다. 체결은 `wss://ws.btse.com/ws/spot`과 `.../ws/futures`, 호가는 `wss://ws.btse.com/ws/oss/spot`과 `.../ws/oss/futures`입니다. `{"op":"subscribe","args":["tradeHistoryApi:BTC-USD"]}`, `{"op":"subscribe","args":["update:BTC-USD_0"]}` 꼴로 구독합니다.
- 종목 목록은 `GET https://api.btse.com/spot/api/v3.2/market_summary`와 `GET https://api.btse.com/futures/api/v2.1/market_summary`로 한 번씩 읽습니다. 받은 날에는 거래 중인 현물 935개와 무기한 241개가 있었습니다. 만기가 있는 선물 4개는 받지 않습니다.
- 문서에는 웹소켓 연결 수와 토픽 수 한도가 적혀 있지 않습니다(REST는 1초에 15회). 수집기는 소켓 하나에 100종목, 요청 하나에 토픽 20개씩 소켓 26개, 요청 64개로 받았고 거절이 없었습니다. 그 가운데 호가 소켓 9개는 호가를 받는 종목이 들지 않아 아무것도 구독하지 않았고, 지금은 그런 소켓을 열지 않습니다(소켓 17개). 30초마다 글자 `ping`을 보내면 `pong`이 옵니다.
- 체결은 모든 종목을 받고, 호가는 시장 종류마다 기본 3종목만 받습니다(현물 `BTC-USD`, `ETH-USD`, `BTC-USDT`, 무기한 `BTCPFC`, `ETHPFC`, `SOLPFC`). 모든 종목의 호가를 2분 30초 동안 받아 보니 하루로 늘려 현물 약 230 GB, 무기한 약 32 GB였습니다.
- 호가는 구독하면 한쪽 50단계 스냅샷이 오고 그 뒤로 변경분이 옵니다. 변경분의 `prevSeqNum`은 같은 종목 앞 행의 `seqNum`과 같습니다(받은 94,460행 모두). 수량이 `0`이면 그 가격 단계가 없어진 것이고, `bids`와 `asks`가 모두 빈 변경분도 옵니다.
- 무기한의 체결 토픽에는 종목이 붙지 않습니다(`"topic":"tradeHistoryApi"`). 종목은 체결마다 `symbol`에 있습니다.
- 무기한의 수량은 계약 수입니다. 계약 하나의 크기는 종목 목록의 `contractSize`에 있습니다(받은 날 `BTCPFC`는 0.00001 BTC).
- 체결의 `price`와 `size`는 JSON 숫자로 옵니다. 시각은 밀리초입니다.
- 받는 양은 하루 약 6.9 GB입니다(30분 동안 잰 값을 하루로 늘림).

## 알려진 한계

- 구독한 직후에 오는 지난 체결은 따로 표시가 없어 `is_snapshot`이 `false`입니다. 현물과 무기한 모두 종목마다 최대 50건이 오며(현물에서 체결이 없던 종목은 빈 목록) 며칠 전 것일 수 있습니다. `trade_id`나 시각으로 가려내야 합니다.
- 무기한 체결은 `base_qty`가 비어 있고 계약 수가 `raw_contracts`에 있습니다. 무기한 호가의 수량도 계약 수(`qty_contracts`)입니다. 코인 수량은 계약 수에 `contractSize`를 곱해 구합니다.
- 기본 3종목 밖의 호가는 받지 않습니다.
- 티커, 펀딩, 미결제약정 스트림은 받지 않아 ticker와 derivative 레코드가 없습니다.
- 묶음 단위가 다른 호가(`update:<종목>_1` 이상)와 캔들은 받지 않습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
| 선물 · 2027-01-01 | 59.2 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary btse_spot_20261231T131400Z.jsonl
wsvault read btse_perp_20261231T131400Z.jsonl --limit 5
```
