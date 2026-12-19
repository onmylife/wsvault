# Foxbit

`foxbit` · `spot` · btcbrl → BTC-BRL

| 채널 | 레코드 | 원본 필드 |
|---|---|---|
| `SubscribeTrades / TradeDataUpdateEvent` | `trade` | [0] trade_id, [2] base_qty, [3] price, [6] event_ts_us, [8] side |
| `SubscribeLevel1 / Level1UpdateEvent` | `ticker` | LastTradedPx, LastTradedQty, BestBid, BestOffer, Rolling24HrVolume |
| `SubscribeLevel2 / Level2UpdateEvent` | `orderbook` | [0] seq, [2] event_ts_us, [3] action, [6] price, [8] qty_base, [9] side |

n으로 채널을 구분하고 o 문자열을 JSON으로 읽습니다. 확인한 상품은 InstrumentId 1입니다. 배열 인덱스는 0부터 셉니다. 체결 [8]은 0 매수, 1 매도입니다. 호가 [9]는 0 매수호가, 1 매도호가입니다. 구독 응답은 스냅샷으로 묶고 변경은 원래 순서대로 내보냅니다. 삭제는 action=2와 수량 0을 확인합니다. 세션 고저는 24시간 값으로 쓰지 않습니다.

[표준 스키마](../spec/canonical.md) · 변환되지 않은 행도 `read --raw`로 확인할 수 있습니다.

```sh
wsvault read --summary foxbit_spot_20261218T030000Z.jsonl
wsvault read foxbit_spot_20261218T030000Z.jsonl --limit 5
```
