# bitbank

`bitbank` · `btc_jpy → BTC-JPY`

## 채널과 원본 필드

- `transactions_* → trade`
- `transaction_id / price / amount / side / executed_at`
- `depth_whole_* → orderbook (snapshot, sequenceId)`
- `depth_diff_* → orderbook (delta, b / a / s / t)`
- `ticker_* → ticker`
- `last / buy / sell / open / high / low / vol`

Socket.IO `42`의 room_name과 message.data를 읽습니다. 매수·매도는 테이커 기준이며 차분 호가의 수량 0은 삭제입니다.

수량 단위는 BTC입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary bitbank_spot_20261218T030000Z.jsonl
wsvault read bitbank_spot_20261218T030000Z.jsonl --limit 5
```
