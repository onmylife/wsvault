# Aevo

아카이브와 옵션에서 쓰는 거래소 이름: `aevo` · 시장: 무기한 선물, 옵션 · 심볼: `BTC-PERP` → `BTC-USDC`, 옵션은 `BTC-08JAN27-50000-C` 그대로

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `trades:<종목>` | trade | `price` / `amount` / `side` / `trade_id` / `created_timestamp` → price / base_qty / side / trade_id / event_ts_us |
| `orderbook-100ms:<종목>` | orderbook (스냅샷, 그 뒤 변경분) | `bids` / `asks` / `checksum` / `last_updated` → bids / asks / checksum / event_ts_us |
| `book-ticker:<자산>:OPTION` | bbo (옵션마다 하나) | `bid.price` / `bid.amount` / `ask.price` / `ask.amount` / `timestamp` → bid_px / bid_qty / ask_px / ask_qty / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**옵션 · bbo**

```json
{"r":1798769279404,"us":1798769279404457,"v":"aevo","c":"option","m":{"channel":"book-ticker:SOL:OPTION","data":{"timestamp":"1798769279405566388","tickers":[{"instrument_id":"159939","instrument_name":"SOL-01JAN27-61-C","instrument_type":"OPTION","bid":{},"ask":{}}]}}}
```

```json
{"record_type":"bbo","exchange":"aevo","market_type":"option","symbol":"SOL-01JAN27-61-C","raw_symbol":"SOL-01JAN27-61-C","recv_ts_ns":1798769279404457000,"event_ts_us":1798769279405566,"recv_seq":0,"sub_idx":0}
```

**무기한 · trade**

```json
{"r":1798764179529,"us":1798764179529774,"v":"aevo","c":"perp1","m":{"channel":"trades:BTC-PERP","data":{"trade_id":"4ZHnhJG2Ep4eQcKEjYCnzscrBrWjBadPudTuuTT75Hd9","instrument_id":"3396","instrument_name":"BTC-PERP","instrument_type":"PERPETUAL","side":"sell","price":"49172.9","amount":"0.065","created_timestamp":"1798764179665169496"}}}
```

```json
{"record_type":"trade","exchange":"aevo","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC-PERP","recv_ts_ns":1798764179529774000,"event_ts_us":1798764179665169,"recv_seq":8,"sub_idx":0,"trade_id":"4ZHnhJG2Ep4eQcKEjYCnzscrBrWjBadPudTuuTT75Hd9","price":"49172.9","base_qty":"0.065","quote_qty":"3196.2385","side":-1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1798760703009,"us":1798760703009111,"v":"aevo","c":"perp1","m":{"channel":"orderbook-100ms:AMD-PERP","data":{"type":"update","instrument_id":"106501","instrument_name":"AMD-PERP","instrument_type":"PERPETUAL","bids":[["464.7","0"],["464.667","9.85"]],"asks":[],"last_updated":"1798760702917185861"}}}
```

```json
{"record_type":"orderbook","exchange":"aevo","market_type":"perp","symbol":"AMD-USDC","raw_symbol":"AMD-PERP","recv_ts_ns":1798760703009111000,"event_ts_us":1798760702917185,"recv_seq":2,"sub_idx":0,"is_snapshot":false,"bids":[["464.7","0"],["464.667","9.85"]],"asks":[]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 `wss://ws.aevo.xyz`에 붙어 `{"op":"subscribe","data":["trades:BTC-PERP","orderbook-100ms:BTC-PERP"]}`로 구독합니다.
- 종목 목록은 `GET https://api.aevo.xyz/markets`로 한 번 읽습니다. 받은 날에는 무기한 선물 103개(코인과 주식·원자재·환율 종목)를 연결 2개로 구독했습니다.
- 문서에는 한도의 숫자가 없습니다(한도는 주소별이고 구독 요청 수에 제한이 있다고만 적혀 있습니다). 수집기는 연결 하나에 60종목, 요청 하나에 10종목(채널 20개), 요청 사이 1초로 둡니다.
- 60초마다 `{"id":1,"op":"ping"}`을 보냅니다. 문서에는 15분 동안 조용하면 연결이 닫힌다고 적혀 있습니다. 110분 동안 끊김이 없었습니다.
- 호가는 구독하면 전체가 한 번 오고(`type`이 `snapshot`, `checksum` 있음) 그 뒤로 변경분(`update`)이 옵니다. 수량 `0`은 그 가격을 지운다는 뜻입니다. 순번은 없고 변경분에는 `checksum`도 없습니다.
- 체결은 아주 드뭅니다. 110분 동안 103종목에서 2건이었습니다. 체결 id는 거래의 해시입니다.
- 시각은 나노초입니다. 저장하는 양은 하루 약 1.5 GB입니다(110분 동안 잰 값을 하루로 늘림). 모든 종목의 호가를 솎지 않고 저장합니다.
- 옵션(받은 날 2,500종목)은 종목마다 구독하지 않고 자산별 채널로 받습니다: BTC, ETH, SOL, HYPE의 `trades:<자산>`과 `book-ticker:<자산>:OPTION`을 연결 하나로 구독합니다. 옵션의 최우선 매수·매도 호가가 바뀔 때마다 오며, 한 행에 옵션 여럿이 실리기도 합니다(구독 직후의 첫 행에는 그 자산의 모든 옵션). 종목별 옵션 호가창(`orderbook-100ms`)은 받지 않습니다.
- 옵션 쪽 저장량은 하루 약 1.6 GB입니다(40분 동안 잰 값을 하루로 늘림). 40분 동안 옵션 체결은 한 건도 없었습니다.

## 알려진 한계

- 호가에 순번이 없어 `seq_*` 필드는 비어 있고, 변경분이 빠졌는지는 레코드만으로 알 수 없습니다. 스냅샷의 `checksum`은 그대로 담지만 계산 방법이 문서에 없어 검증하지 않습니다.
- 옵션은 최우선 호가(bbo)만 있고 호가창은 없습니다. 호가와 함께 오는 그릭스와 내재 변동성(`greeks`)은 레코드에 담지 않습니다. 한쪽 호가가 없으면(`{}`) 그쪽 필드는 비어 있습니다.
- 옵션 체결은 받은 적이 없어, 무기한 선물 체결과 같은 모양이라고 보고 `trade` 레코드(시장 `option`)로 읽습니다. 행사가·만기 같은 옵션 전용 필드는 채우지 않습니다.
- `BTC-PERP`의 결제 통화는 종목 목록의 `quote_asset`(USDC)을 따라 `BTC-USDC`로 적습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 옵션 · 2027-01-01 | 44.9 MB | – | – | – | – | – | – | – | – | – | – | – | – |
| 선물 · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

무기한 표본은 두 번의 수집에서 받은 행을 받은 순서대로 이은 것이라 사이 2분(00:30:01~00:31:50 UTC)이 비어 있고 종목 목록 행이 두 번 들어 있습니다.

## 예제

```sh
wsvault read --summary aevo_perp_20261231T234502Z.jsonl
wsvault read aevo_perp_20261231T234502Z.jsonl --limit 5
```
