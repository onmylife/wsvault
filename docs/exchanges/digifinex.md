# DigiFinex

아카이브와 옵션에서 쓰는 거래소 이름: `digifinex` · 시장: 현물 · 심볼: `BTC_USDT` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `trades.update` | trade | `id` / `price` / `amount` / `type` / `time` → trade_id / price / base_qty / side / event_ts_us |
| `depth.update` | orderbook (스냅샷, 업데이트) | `params[0]` / `bids` / `asks` → is_snapshot / bids / asks |
| `ticker.update` | ticker | `last` / `last_qty` / `best_bid` / `best_bid_size` / `best_ask` / `best_ask_size` / `open_24h` / `high_24h` / `low_24h` / `base_volume_24h` / `quote_volume_24h` |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798462800121,"us":1798462800121708,"v":"digifinex","c":"spot31","m":{"method":"trades.update","params":[false,[{"id":38915097147,"time":1798462799,"amount":"1.5","price":"0.28348","type":"buy"}],"TRX_USDT"],"id":null}}
```

```json
{"record_type":"trade","exchange":"digifinex","market_type":"spot","symbol":"TRX-USDT","raw_symbol":"TRX_USDT","recv_ts_ns":1798462800121708000,"event_ts_us":1798462799000000,"recv_seq":0,"sub_idx":0,"trade_id":"38915097147","price":"0.28348","base_qty":"1.5","quote_qty":"0.42522","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798462800135,"us":1798462800135227,"v":"digifinex","c":"spot17","m":{"method":"depth.update","params":[false,{"asks":[["7.6276","29.56"],["7.6245","0.86"],"… 10 more"],"bids":[["7.2843","0.18"],["7.2817","18.35"],"… 2 more"]},"LINK_USDT"],"id":null}}
```

```json
{"record_type":"orderbook","exchange":"digifinex","market_type":"spot","symbol":"LINK-USDT","raw_symbol":"LINK_USDT","recv_ts_ns":1798462800135227000,"event_ts_us":1798462800135227,"recv_seq":2,"sub_idx":0,"is_snapshot":false,"bids":[["7.4094","0"],["7.3917","0"],"… 2 more"],"asks":[["7.4577","0"],["7.4587","0"],"… 10 more"]}
```

**현물 · ticker**

```json
{"r":1798462800554,"us":1798462800554572,"v":"digifinex","c":"spot25","m":{"method":"ticker.update","params":[{"symbol":"QTUM_USDT","open_24h":"0.5592","low_24h":"0.5439","high_24h":"0.563","base_volume_24h":"21535.3","quote_volume_24h":"11958.0356","last":"0.5462","last_qty":"50","best_bid":"0.5459","best_bid_size":"915.8","best_ask":"0.5467","best_ask_size":"43.7","timestamp":1798462799727}],"id":null}}
```

```json
{"record_type":"ticker","exchange":"digifinex","market_type":"spot","symbol":"QTUM-USDT","raw_symbol":"QTUM_USDT","recv_ts_ns":1798462800554572000,"event_ts_us":1798462799727000,"recv_seq":6,"sub_idx":0,"last_px":"0.5462","last_qty":"50","bid_px":"0.5459","bid_qty":"915.8","ask_px":"0.5467","ask_qty":"43.7","open_24h":"0.5592","high_24h":"0.563","low_24h":"0.5439","vol_24h_base":"21535.3","turnover_24h_quote":"11958.0356","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다. 목록에는 `btc_usdt`, 구독에는 `BTC_USDT`로 씁니다.
- **한 연결에서 보낸 요청이 합쳐 512바이트를 넘으면 서버가 연결을 닫습니다.** 문서에는 없는 한도입니다. 512바이트는 받아 주고 514바이트는 끊었습니다(2026-12-27). 그래서 소켓 하나에 8종목, 세 채널(약 400바이트)만 싣습니다. 2026-12-28에는 소켓 37개로 전 종목을 받았습니다.
- **매 정각에 모든 연결을 끊습니다.** 10초에 10개쯤 넘게 다시 붙으면 401로 거절합니다. 1.2초에 하나씩 열면 약 1분 안에 모두 돌아옵니다.
- 접속하는 곳에 따라 451로 막힐 수 있습니다(2026-12-27, 한 곳에서 확인).
- 메시지는 압축되어 옵니다. 20초마다 `server.ping`을 보냅니다.
- 호가는 처음 한 번 전체가 오고 그 뒤로 바뀐 값만 옵니다. 중간 행을 빼면 되살릴 수 없으므로, 따로 정하지 않으면 BTC-USDT만 호가를 구독합니다. 나머지는 체결과 티커를 받고, 티커에 최우선 호가가 들어 있습니다. 티커는 모든 종목을 10초에 하나만 남깁니다.

## 알려진 한계

- `params[0]`이 `true`인 체결은 구독 직후에 오는 지난 체결입니다. 다시 연결할 때마다 되풀이될 수 있고 `is_snapshot`이 `true`입니다.
- 체결 시각은 초 단위입니다.
- 호가에는 거래소 시각이 없어 `event_ts_us`는 수신 시각입니다.
- 호가 업데이트에서 수량 0은 그 가격이 없어졌다는 뜻입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 36% | 19% | 100% | 18% | 9.9% | 8.1% | 8.0% | 4.5배 작음 |
| 호가창 | 44.5 MB | 44% | 25% | 100% | 25% | 18% | 15% | 15% | 3.0배 작음 |
| 체결 | 21.5 MB | 19% | 12% | 100% | 11% | 3.2% | 2.5% | 2.5% | 7.8배 작음 |
| 티커 | 33.0 MB | 32% | 10% | 100% | 9.2% | 3.2% | 2.6% | 2.6% | 12배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 36.5 | 0.34 | 126 | 0.11 | 310 |
| Parquet zstd | 18.8 | 0.49 | 128 | 0.14 | 277 |
| WSVault 레벨 1 | 100 | 1.3 | 221 | 0.72 | 205 |
| WSVault 레벨 2 | 18.0 | 2.5 | 159 | 0.82 | 222 |
| WSVault 레벨 3 | 9.86 | 9.5 | 438 | 0.75 | 427 |
| WSVault 레벨 4 | 8.11 | 33.5 | 396 | 1.4 | 283 |
| WSVault 레벨 5 | 7.99 | 120.8 | 415 | 0.82 | 284 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary digifinex_spot_20261228T030000Z.jsonl
wsvault read digifinex_spot_20261228T030000Z.jsonl --limit 5
```
