# Lighter

`lighter` · `perp` · 체결은 모든 무기한, 호가는 BTC · `BTC` → `BTC-USD`

| 채널 | 레코드 | 원본 필드 |
|---|---|---|
| `trade` | `trade` | trade_id, price, size, usd_amount, is_maker_ask, timestamp |
| `order_book` | `orderbook` | price, size, begin_nonce, nonce, last_updated_at |
| `market_stats` | `derivative` | mark_price, index_price, open_interest_usd → open_interest_quote |

체결은 모든 무기한을 읽습니다. 행에 종목 이름(`market_symbol`)이 있기 때문입니다. 호가 행에는 시장 번호만 있어 1번(BTC)만 읽습니다. subscribed는 스냅샷이고 update는 변경입니다. is_maker_ask가 참이면 테이커 매수입니다. liquidation_trades는 청산 플래그를 붙여 체결로 기록합니다. 같은 청산이 `trades`에도 있으면 한 번만 냅니다. 수량은 코인 단위이며 USD 금액은 원문을 사용합니다. 통계에서 마크·지수 가격과 USD 미결제약정을 별도 레코드로 냅니다. 펀딩 단위와 다음 지급 시각은 표본에서 확정되지 않아 비워 둡니다.

[표준 스키마](../spec/canonical.md) · 변환되지 않은 행도 `read --raw`로 확인할 수 있습니다.

```sh
wsvault read --summary lighter_perp_20261218T030000Z.jsonl
wsvault read lighter_perp_20261218T030000Z.jsonl --limit 5
```

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · orderbook**

```json
{"p":"{\"channel\":\"order_book:1\",\"last_updated_at\":1798027312215734,\"offset\":1660422,\"order_book\":{\"code\":0… (346 characters)","s":"perp","t":1798027312236009,"v":"lighter"}
```

```json
{"record_type":"orderbook","exchange":"lighter","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC","recv_ts_ns":1798027312236009000,"event_ts_us":1798027312215734,"recv_seq":11,"sub_idx":0,"is_snapshot":false,"seq_start":32558159202,"seq_end":32558159272,"bids":[],"asks":[["47200.0","0.00000"],["47200.1","0.00000"]]}
```

**무기한 · trade**

```json
{"t":1797476400336986,"v":"lighter","s":"perp","p":"{\"channel\":\"trade:1\",\"liquidation_trades\":[],\"nonce\":31685697115,\"trades\":[{\"trade_id\":43058176123,\"… (302 characters)"}
```

```json
{"record_type":"trade","exchange":"lighter","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC","recv_ts_ns":1797476400336986000,"event_ts_us":1797476400132000,"recv_seq":5,"sub_idx":0,"trade_id":"43058176123","price":"44756.7","base_qty":"0.00100","quote_qty":"44.756700","side":1,"is_snapshot":false,"is_liquidation":false}
```

**무기한 · derivative**

```json
{"t":1797476400321830,"v":"lighter","s":"perp","p":"{\"channel\":\"market_stats:1\",\"market_stats\":{\"symbol\":\"BTC\",\"market_id\":1,\"index_price\":\"44770.0\",\"ma… (787 characters)"}
```

```json
{"record_type":"derivative","exchange":"lighter","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC","recv_ts_ns":1797476400321830000,"event_ts_us":1797476400090000,"recv_seq":4,"sub_idx":0,"sub_event":"mark_funding","mark_px":"44754.9","index_px":"44770.0"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 주소는 `wss://mainnet.zklighter.elliot.ai/stream`입니다. 거래소의 ping에는 `{"type":"pong"}`으로 답해야 합니다. 수집기도 25초마다 ping을 보냅니다.
- 주소(IP) 하나의 한도는 연결 50개, 구독 1,000개, 1분에 보내는 메시지 200개입니다. 그래서 수집기는 구독 요청을 0.35초 간격으로 보냅니다.
- 내장 수집기는 거래 중인 모든 무기한의 `trade`를 받습니다(215개, 연결 2개, 2026-12-29). `order_book`과 `market_stats`는 BTC만 묻습니다.
- 구독 요청이 하나씩 나가므로, 연결하고 약 76초가 지나서야 호가가 오기도 합니다.
- 호가는 처음 한 번만 전체이고 그 뒤는 변경분입니다. `begin_nonce`가 바로 앞 행의 `nonce`와 이어지는지 보면 빠진 행을 알 수 있습니다.

데이터에서 조심할 점:

- 구독한 뒤 첫 응답에는 지난 체결이 들어 있습니다. 이 체결은 `is_snapshot`이 참입니다.
- `open_interest_usd`는 확인한 행마다 `open_interest`의 꼭 두 배였습니다. 까닭은 확인 안 됨.
- 펀딩 값은 백분율로 보이지만 확정하지 못해 변환하지 않습니다. 원문은 `read --raw`로 볼 수 있습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 26% | 13% | 100% | 13% | 7.6% | 6.4% | 6.1% | 4.0배 작음 |
| 호가창 | 63.4 MB | 22% | 12% | 100% | 12% | 5.5% | 5.0% | 5.0% | 4.4배 작음 |
| 체결 | 34.1 MB | 26% | 13% | 100% | 13% | 9.7% | 8.2% | 8.2% | 3.2배 작음 |
| 펀딩·미결제약정 | 2.57 MB | 12% | 5.4% | 100% | 4.9% | 2.1% | 1.5% | 1.5% | 8.2배 작음 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 25.6 | 0.14 | 142 | 0.04 | 258 |
| Parquet zstd | 13.0 | 0.21 | 141 | 0.10 | 247 |
| WSVault 레벨 1 | 100 | 0.98 | 306 | 0.51 | 203 |
| WSVault 레벨 2 | 12.9 | 1.8 | 244 | 0.63 | 225 |
| WSVault 레벨 3 | 7.57 | 7.2 | 435 | 0.88 | 405 |
| WSVault 레벨 4 | 6.41 | 13.9 | 341 | 0.67 | 306 |
| WSVault 레벨 5 | 6.07 | 27.0 | 382 | 0.70 | 294 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->
