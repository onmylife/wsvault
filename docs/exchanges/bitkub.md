# Bitkub

`bitkub` · `THB_BTC → BTC-THB`

Bitkub `depthchanged`(pairing_id 1)는 수신 시각 기준 BTC-THB 양면 스냅샷입니다. 피드는 매수 내림차순, 매도 오름차순으로 각 100단계를 제공합니다. `price`는 BTC당 THB 가격, `base_volume`은 BTC 수량, `quote_volume`은 THB 금액입니다. 원본 순서를 유지하며 단면 목록과 가격 중복 목록은 계속 제외합니다.

## 채널과 원본 필드

- `market.trade.* → trade`
- `txn / rat / amt / ts`
- `market.ticker.* → ticker`
- `last / highestBid / lowestAsk / baseVolume / quoteVolume`

bid와 sid는 주문 식별자라 방향은 미상(0)입니다. 티커에는 수신 시각을 씁니다. tradeschanged의 반복 내역과 가격이 중복되는 제한 목록, 단면 bidschanged·askschanged는 변환하지 않습니다.

수량 단위는 BTC입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary bitkub_spot_20261218T030000Z.jsonl
wsvault read bitkub_spot_20261218T030000Z.jsonl --limit 5
```
