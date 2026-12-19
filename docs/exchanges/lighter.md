# Lighter

`lighter` · `perp` · BTC → BTC-USD

| 채널 | 레코드 | 원본 필드 |
|---|---|---|
| `trade` | `trade` | trade_id, price, size, usd_amount, is_maker_ask, timestamp |
| `order_book` | `orderbook` | price, size, begin_nonce, nonce, last_updated_at |
| `market_stats` | `derivative` | mark_price, index_price, open_interest_usd → open_interest_quote |

시장 1의 BTC 무기한을 지원합니다. subscribed는 스냅샷이고 update는 변경입니다. is_maker_ask가 참이면 테이커 매수입니다. liquidation_trades는 청산 플래그를 붙여 체결로 기록합니다. 수량은 BTC이며 USD 금액은 원문을 사용합니다. 통계에서 마크·지수 가격과 USD 미결제약정을 별도 레코드로 냅니다. 펀딩 단위와 다음 지급 시각은 표본에서 확정되지 않아 비워 둡니다.

[표준 스키마](../spec/canonical.md) · 변환되지 않은 행도 `read --raw`로 확인할 수 있습니다.

```sh
wsvault read --summary lighter_perp_20261218T030000Z.jsonl
wsvault read lighter_perp_20261218T030000Z.jsonl --limit 5
```
