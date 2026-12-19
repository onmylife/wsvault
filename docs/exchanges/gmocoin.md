# GMO Coin

`gmocoin` · `BTC, BTC_JPY → BTC-JPY`

## 채널과 원본 필드

- `trades → trade`
- `price / size / side / timestamp`
- `orderbooks → orderbook (snapshot)`
- `ticker → ticker`
- `last / bid / ask / high / low / volume`

BTC는 현물, BTC_JPY는 레버리지 상품으로 구분해 후자는 `perp`에 넣습니다. 같은 상품의 연속 체결이 시각·가격·수량이 같고 방향이 반대면 첫 행만 사용합니다. 경계에서 한쪽만 수집되면 짝을 확인할 수 없습니다.

수량 단위는 BTC입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary gmocoin_spot_20261218T030000Z.jsonl
wsvault read gmocoin_spot_20261218T030000Z.jsonl --limit 5
```
