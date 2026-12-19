# Bitkub

`bitkub` · `THB_BTC → BTC-THB`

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
