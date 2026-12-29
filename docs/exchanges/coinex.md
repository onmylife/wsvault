# CoinEx

아카이브와 옵션에서 쓰는 거래소 이름: `coinex` · 시장: 현물, 무기한 · 심볼: `BTCUSDT` → `BTC-USDT`

!!! warning "문을 닫은 거래소입니다"
    CoinEx는 2026년에 문을 닫았습니다. 정확한 날은 확인 안 됨. 2026-12-27에 연결했을 때 90초 동안 17행만 왔고, 시세는 없었습니다. 이 페이지는 이미 받아 둔 파일을 읽을 때 쓰세요.

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `deals.update` | trade | `deal_id` / `price` / `amount` / `created_at` → trade_id / price / base_qty / event_ts_us |
| `depth.update` | orderbook (스냅샷, 업데이트) | `is_full` / `depth.bids` / `depth.asks` / `depth.updated_at` / `depth.checksum` → is_snapshot / bids / asks / event_ts_us / checksum |
| 코인 증거금 선물의 `depth.update` | 정규화 미변환 (원본 보존) |  |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

## 수집할 때 알아둘 점

- 내장 수집기는 현물과 선물에서 BTCUSDT만 구독합니다. 종목 목록은 읽지 않습니다.
- 메시지는 압축되어 옵니다. 20초마다 `server.ping`을 보냅니다.

## 알려진 한계

- `side`는 항상 0(모름)입니다. 방향을 확인할 만큼 자료가 남아 있지 않습니다.
- 코인 증거금 선물은 수량 단위를 확인하지 못해 `base_qty`가 `null`입니다.

## 예제

```sh
wsvault read --summary coinex_spot_20261228T030000Z.jsonl
wsvault read coinex_spot_20261228T030000Z.jsonl --limit 5
```
