# BitMart

아카이브와 옵션에서 쓰는 거래소 이름: `bitmart` · 시장: 현물 · 심볼: `BTC_USDT` → `BTC-USDT`

!!! warning "문을 닫은 거래소입니다"
    BitMart는 거래소 공지에 따라 2026-08-26에 거래를 끝냈습니다. 그 뒤에도 소켓은 시장을 따라 움직이는 가격을 보냈지만(2026-12-27~28 확인), 고객의 실제 거래로 볼 수 없습니다. 이 페이지는 이미 받아 둔 파일을 읽을 때 쓰세요.

## 지원 범위

| 채널 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `spot/trade` | trade | `price` / `size` / `side` / `ms_t` → price / base_qty / side / event_ts_us |
| `spot/depth5` | orderbook (스냅샷, 5단계) | `bids` / `asks` / `ms_t` → bids / asks / event_ts_us |
| `spot/ticker` | ticker | `last_price` / `bid_px` / `bid_sz` / `ask_px` / `ask_sz` / `open_24h` / `high_24h` / `low_24h` / `base_volume_24h` / `quote_volume_24h` |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1798359766993,"us":1798359766993294,"v":"bitmart","c":"spot","m":{"data":[{"ms_t":1798359766979,"price":"49675.32","s_t":1798359766,"side":"buy","size":"0.02651","symbol":"BTC_USDT"}],"table":"spot/trade"}}
```

```json
{"record_type":"trade","exchange":"bitmart","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1798359766993294000,"event_ts_us":1798359766979000,"recv_seq":5,"sub_idx":0,"trade_id":"1798359766979000_0","price":"49675.32","base_qty":"0.02651","quote_qty":"1316.8927332","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1798359766859,"us":1798359766859387,"v":"bitmart","c":"spot","m":{"data":[{"asks":[["49675.34","2.97759"],["49675.35","0.37292"],"… 3 more"],"bids":[["49675.31","2.66070"],["49675.30","0.20091"],"… 3 more"],"ms_t":1798359766852,"symbol":"BTC_USDT"}],"table":"spot/depth5"}}
```

```json
{"record_type":"orderbook","exchange":"bitmart","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1798359766859387000,"event_ts_us":1798359766852000,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"depth_limit":5,"bids":[["49675.31","2.66070"],["49675.30","0.20091"],"… 3 more"],"asks":[["49675.34","2.97759"],["49675.35","0.37292"],"… 3 more"]}
```

**현물 · ticker**

```json
{"r":1798359766859,"us":1798359766859394,"v":"bitmart","c":"spot","m":{"data":[{"ask_px":"49675.34","ask_sz":"3.23497","base_volume_24h":"3959.41308","bid_px":"49675.31","bid_sz":"3.27762","fluctuation":"+0.0097","high_24h":"49733.95","last_price":"49675.33","low_24h":"48688.02","ms_t":1798359765691,"open_24h":"49198.48","quote_volume_24h":"195289968.00","s_t":1798359765,"symbol":"BTC_USDT"}],"table":"spot/ticker"}}
```

```json
{"record_type":"ticker","exchange":"bitmart","market_type":"spot","symbol":"BTC-USDT","raw_symbol":"BTC_USDT","recv_ts_ns":1798359766859394000,"event_ts_us":1798359765691000,"recv_seq":4,"sub_idx":0,"last_px":"49675.33","bid_px":"49675.31","bid_qty":"3.27762","ask_px":"49675.34","ask_qty":"3.23497","open_24h":"49198.48","high_24h":"49733.95","low_24h":"48688.02","vol_24h_base":"3959.41308","turnover_24h_quote":"195289968.00","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 종목 목록 주소(`api-cloud.bitmart.com`)는 공개 DNS에서 찾을 수 없습니다(2026-12-27). 그래서 내장 수집기는 BTC-USDT 한 종목만 구독합니다.
- 문서상 한도는 연결당 채널 115개, 요청 하나에 20개, 주소당 연결 20개, 1분에 연결 30번입니다.
- 메시지는 압축되어 옵니다. 15초마다 글자 `ping`을 보냅니다.

## 알려진 한계

- 체결 번호를 보내지 않아 `trade_id`는 `{event_ts_us}_{메시지 안 순서}`로 만듭니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 13.5 MB | 24% | 13% | 100% | 13% | 4.9% | 4.0% | 3.7% | 5.9배 작음 |
| 호가창 | 8.26 MB | 25% | 13% | 100% | 13% | 5.1% | 4.2% | 4.2% | 5.8배 작음 |
| 체결 | 4.34 MB | 21% | 13% | 100% | 11% | 3.2% | 2.3% | 2.3% | 9.1배 작음 |

현물 모든 채널 13.5 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 3.20 | 0.03 | 79 | 0.01 | 148 |
| Parquet zstd | 1.74 | 0.05 | 77 | 0.02 | 128 |
| WSVault 레벨 1 | 13.5 | 0.27 | 77 | 0.08 | 63 |
| WSVault 레벨 2 | 1.76 | 0.36 | 64 | 0.09 | 52 |
| WSVault 레벨 3 | 0.65 | 0.80 | 124 | 0.14 | 76 |
| WSVault 레벨 4 | 0.54 | 2.2 | 128 | 0.11 | 78 |
| WSVault 레벨 5 | 0.50 | 7.8 | 127 | 0.09 | 65 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault read --summary bitmart_spot_20261228T030000Z.jsonl
wsvault read bitmart_spot_20261228T030000Z.jsonl --limit 5
```
