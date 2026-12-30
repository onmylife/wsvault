# LBank

아카이브와 옵션에서 쓰는 거래소 이름: `lbank` · 시장: 현물 · 심볼: `btc_usdt` → `BTC-USDT`

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| V3 `trade` | trade | `i` / `p` / `z` / `t` → trade_id / price / base_qty / event_ts_us |
| V3 `depth` | orderbook (스냅샷) | `b` / `a` / `l` / `t` → bids / asks / depth_limit / event_ts_us |
| V3 `tick` | ticker | `p` / `o` / `h` / `l` / `v` / `tv` → last_px / open_24h / high_24h / low_24h / vol_24h_base / turnover_24h_quote |
| `trade` | trade | `price` / `volume` / `direction` / `TS` → price / base_qty / side / event_ts_us |
| `rest_trades` | trade | `price` / `amount` / `type` / `date_ms` → price / base_qty / side / event_ts_us |
| `depth` | orderbook (스냅샷) | `bids` / `asks` / `count` / `TS` → bids / asks / depth_limit / event_ts_us |
| `tick` | ticker | `latest` / `high` / `low` / `vol` / `turnover` → last_px / high_24h / low_24h / vol_24h_base / turnover_24h_quote |

V3 표시가 없는 행은 2027년 1월에 끝나는 V2 소켓의 것입니다. `rest_trades`는 거래소 채널이 아니라, 수집기가 V2 REST 체결 목록에서 새 체결만 모아 쓴 행입니다.

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

## 수집할 때 알아둘 점

- 기본은 거래 중인 모든 종목입니다. 종목 목록은 6시간마다 다시 읽습니다.
- 주소는 `wss://openapi.lbank.com/wss/openapi/public`(V3), 채널은 `spot`입니다. 종목은 `btc_usdt`로 씁니다. 문서에 나온 `BTCUSDT`로 물으면 `symbol not found`로 거절합니다.
- 소켓 하나에 90종목을 싣고, 종목마다 `trade`, `depth`(25단계), `tick`을 구독합니다. 요청 하나에는 30종목까지 넣습니다. 50초 시험에서 이런 소켓이 0.4초 넘게 조용한 적은 없었습니다(2026-12-30).
- 50초 동안 V3 소켓은 REST 목록에 있는 BTC와 ETH 체결 114건을 모두 보냈습니다(2026-12-30). V2 소켓은 절반쯤만 보내 REST로 채워야 했지만, V3에서는 수집기가 REST를 묻지 않습니다. REST에 더 있는 정보도 없습니다. 견준 체결 116건에서 `tid`와 `type`이 소켓의 `i`, `d`와 모두 같았습니다(2026-12-30).
- 구독하면 종목마다 마지막 체결 50건이 먼저 옵니다.
- 20초마다 `{"op":"ping","ts":…}`을 보냅니다. 서버가 보내는 `{"op":"ping"}`에는 `{"op":"pong"}`으로 답합니다.
- 소켓이 75초 동안 조용하면 다시 연결합니다. 연결은 1초에 하나씩 엽니다.
- 호가는 매번 통째로 옵니다. 따로 정하지 않으면 BTC-USDT 호가는 모두 남기고, 나머지 종목은 1분에 하나만 남깁니다. 티커는 BTC-USDT까지 모든 종목을 10초에 하나만 남깁니다. 체결은 줄이지 않습니다.

## 알려진 한계

- V3 체결의 `side`는 늘 0(모름)입니다. 체결 266건에서 `d`(`b` / `s`)는 호가와 관계가 없었고(2026-12-30), 문서에도 누구의 방향인지 적혀 있지 않습니다.
- V3 호가의 `q`는 겹치거나 건너뛸 수 있어 순번으로 내지 않습니다.
- 아래는 V2 행에 대한 설명입니다.
- `side`는 `buy_market`, `sell_ioc`, `buy_fok`처럼 뒤에 말이 붙은 주문만 채웁니다. 그냥 `buy`나 `sell`은 가격과 관계가 없어 0(모름)입니다.
- 시각 글자(`TS`)는 시간대 표시가 없는 중국 시각(UTC+8)입니다. `read`는 UTC로 바꿉니다. REST의 `date_ms`는 그대로 씁니다.
- 같은 체결이 소켓과 REST에 모두 있으면 한 번만 냅니다. 파일마다 따로 세므로 파일이 이어지는 자리에서는 같은 체결이 다시 나올 수 있습니다.
- `trade_id`는 `{event_ts_us}_{같은 시각 안 순서}`로 만듭니다. REST의 `tid`는 뜻 없는 긴 값이라 수집기가 저장하지 않습니다.
- 작은 가격은 `9.579E-4`처럼 옵니다. `read`는 `0.0009579`로 냅니다.
- 호가 한쪽이 비면 그쪽 칸이 아예 오지 않습니다.

## 과거 자료

- REST 체결 목록은 마지막 600건만 줍니다. BTC라면 12분쯤입니다. 가격이 크게 움직이면 더 빨리 지나가므로 나중에 채울 수 없습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-29에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 67.1 MB | 28% | 16% | 100% | 16% | 9.9% | 3.8% | 3.7% | 7.5배 작음 |
| 호가창 | 11.6 MB | 34% | 19% | 100% | 18% | 9.8% | 6.0% | 6.0% | 5.8배 작음 |
| 체결 | 43.8 MB | 24% | 15% | 100% | 15% | 9.5% | 3.2% | 3.2% | 7.6배 작음 |
| 티커 | 9.69 MB | 30% | 14% | 100% | 13% | 11% | 3.4% | 3.4% | 8.8배 작음 |
| 변환하지 않는 메시지 | 2.05 MB | 25% | 15% | 100% | 15% | 10% | 4.3% | 4.3% | 5.7배 작음 |

현물 모든 채널 67.1 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 18.9 | 0.21 | 144 | 0.08 | 369 |
| Parquet zstd | 11.0 | 0.40 | 125 | 0.10 | 335 |
| WSVault 레벨 1 | 67.1 | 1.0 | 227 | 1.4 | 205 |
| WSVault 레벨 2 | 11.0 | 2.1 | 172 | 1.4 | 220 |
| WSVault 레벨 3 | 6.63 | 10.0 | 476 | 1.7 | 352 |
| WSVault 레벨 4 | 2.52 | 46.9 | 495 | 1.4 | 253 |
| WSVault 레벨 5 | 2.49 | 69.8 | 495 | 1.5 | 240 |
<!-- /size-table -->

## 예제

```sh
wsvault read --summary lbank_spot_20261228T030000Z.jsonl
wsvault read lbank_spot_20261228T030000Z.jsonl --limit 5
```
