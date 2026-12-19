# BTC Markets

`btcmarkets` · `BTC-AUD → BTC-AUD`

## 채널과 원본 필드

- `trade → trade`
- `tradeId / price / volume / side / timestamp`
- `orderbookUpdate → orderbook`
- `snapshot / snapshotId / checksum`
- `tick → ticker`
- `lastPrice / bestBid / bestAsk / high24h / low24h / volume24h / volumeQte24h`

Bid는 매수, Ask는 매도입니다. snapshot이 참일 때만 스냅샷입니다. 그 외에는 가격별 잔량 변경으로 읽습니다. heartbeat는 건너뜁니다.

수량 단위는 BTC입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary btcmarkets_spot_20261218T030000Z.jsonl
wsvault read btcmarkets_spot_20261218T030000Z.jsonl --limit 5
```
