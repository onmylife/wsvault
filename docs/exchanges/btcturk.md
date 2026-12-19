# BtcTurk

`btcturk` · `spot` · BTCTRY → BTC-TRY · BTCUSDT → BTC-USDT

| 채널 | 레코드 | 원본 필드 |
|---|---|---|
| `421 / 422` | `trade` | I → trade_id, P → price, A → base_qty, D → event_ts_us, S → side |
| `402` | `ticker` | LA, B/BA, A/AA, O/H/L, V |
| `431` | `orderbook` | BO/AO → bids/asks, P/A → price/qty_base |

숫자 코드와 객체의 type을 대조합니다. 421은 체결 이력, 422는 실시간 체결입니다. S=0은 매수, 1은 매도입니다. 431은 가격별 BTC 잔량 스냅샷입니다. 티커의 D는 가격 변화량이므로 시각으로 읽지 않습니다. 티커·호가는 수신 시각을 씁니다. 100과 991은 제어 메시지입니다.

[표준 스키마](../spec/canonical.md) · 변환되지 않은 행도 `read --raw`로 확인할 수 있습니다.

```sh
wsvault read --summary btcturk_spot_20261218T030000Z.jsonl
wsvault read btcturk_spot_20261218T030000Z.jsonl --limit 5
```
