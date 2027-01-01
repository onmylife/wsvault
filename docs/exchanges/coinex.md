# CoinEx

아카이브와 옵션에서 쓰는 거래소 이름: `coinex` · 시장: 현물, 무기한 · 심볼: `BTCUSDT` → `BTC-USDT`

!!! warning "문을 닫은 거래소입니다"
    CoinEx는 2026-12-22에 문을 닫았습니다(거래소 공지). 2026-12-27에 연결했을 때 90초 동안 17행만 왔고, 시세는 없었습니다. 이 페이지는 이미 받아 둔 파일을 읽을 때 쓰세요.

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `deals.update` | trade | `deal_id` / `price` / `amount` / `created_at` → trade_id / price / base_qty / event_ts_us |
| `depth.update` | orderbook (스냅샷, 업데이트) | `is_full` / `depth.bids` / `depth.asks` / `depth.updated_at` / `depth.checksum` → is_snapshot / bids / asks / event_ts_us / checksum |
| 코인 증거금 선물의 `depth.update` | 정규화 미변환 (원본 보존) |  |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798359720275,"us":1798359720275918,"v":"coinex","c":"perp","m":{"method":"deals.update","data":{"market":"BTCUSDT","deal_list":[{"deal_id":2894508603,"created_at":1790047072900,"side":"sell","price":"85618","amount":"0.0070"},{"deal_id":2894508601,"created_at":1790047072900,"side":"sell","price":"85618","amount":"0.0397"},"… 68 more"]},"id":null}}
```

```json
{"record_type":"trade","exchange":"coinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1798359720275918000,"event_ts_us":1790047072900000,"recv_seq":0,"sub_idx":0,"trade_id":"2894508603","price":"85618","base_qty":"0.0070","quote_qty":"599.326","side":0,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1798359720527,"us":1798359720527159,"v":"coinex","c":"perp","m":{"method":"depth.update","data":{"market":"BTCUSDT","is_full":true,"depth":{"asks":[],"bids":[],"last":"86570","updated_at":1798359720490,"checksum":0}},"id":null}}
```

```json
{"record_type":"orderbook","exchange":"coinex","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1798359720527159000,"event_ts_us":1798359720490000,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"checksum":0,"bids":[],"asks":[]}
```

**현물 · trade**

```json
{"r":1798359720204,"us":1798359720204777,"v":"coinex","c":"spot","m":{"method":"deals.update","data":{"market":"BTCUSDT","deal_list":[{"deal_id":7354414404,"created_at":1790648479042,"side":"sell","price":"82796","amount":"0.00000224"},{"deal_id":7354414395,"created_at":1790648470372,"side":"sell","price":"82796","amount":"0.00000234"},"… 68 more"]},"id":null}}
```

```json
{"record_type":"trade","exchange":"coinex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1798359720204777000,"event_ts_us":1790648479042000,"recv_seq":0,"sub_idx":0,"trade_id":"7354414404","price":"82796","base_qty":"0.00000224","quote_qty":"0.18546304","side":0,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798359720556,"us":1798359720556956,"v":"coinex","c":"spot","m":{"method":"depth.update","data":{"market":"BTCUSDT","is_full":true,"depth":{"asks":[],"bids":[],"last":"82796","updated_at":1798359720551,"checksum":0}},"id":null}}
```

```json
{"record_type":"orderbook","exchange":"coinex","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTCUSDT","recv_ts_ns":1798359720556956000,"event_ts_us":1798359720551000,"recv_seq":3,"sub_idx":0,"is_snapshot":true,"checksum":0,"bids":[],"asks":[]}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 거래소가 문을 닫아 내장 수집기는 이제 접속하지 않습니다. 전에는 현물과 선물에서 BTCUSDT만 구독했습니다.
- 메시지는 압축되어 왔고, 수집기가 풀어서 저장했습니다.

## 알려진 한계

- `side`는 항상 0(모름)입니다. 방향을 확인할 만큼 자료가 남아 있지 않습니다.
- 코인 증거금 선물은 수량 단위를 확인하지 못해 `base_qty`가 `null`입니다.

## 예제

```sh
wsvault read --summary coinex_spot_20261228T030000Z.jsonl
wsvault read coinex_spot_20261228T030000Z.jsonl --limit 5
```
