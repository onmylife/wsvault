# Hyperliquid

아카이브와 옵션에서 쓰는 거래소 이름: `hyperliquid` · 시장: 무기한(USDC), 현물 페어(`PURR/USDC`, `@107`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `trades` | trade |
| `bbo` | bbo |
| `l2Book`, `l2Book_REF` | orderbook (스냅샷) |
| `candle` | candle |
| `activeAssetCtx` (무기한) | derivative (mark_funding, open_interest) |
| 현물 `activeAssetCtx`, `1M` 봉, `l2Book_AGG*`, `subscriptionResponse`, `pong` | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 14,540행 중 4행 정규화 미변환: `subscriptionResponse`.

## 수집 파일과 봉투(envelope)

- 파일 이름: `hyperliquid_perp_20261217T000000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기 봉투 `{"r","us","m":{"channel","data"}}` 또는 레코더 행 `{"stream","ts_utc","raw"}`.
- 무기한 코인(`BTC`)은 `BTC-USDC`가 됩니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `px` / `sz` | price / base_qty |
| `side` (`B` / `A`) | side 1 / -1 |
| `tid` | trade_id |
| `time` | event_ts_us |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `ctx.markPx` / `oraclePx` / `funding` | mark_px / index_px / funding_rate |
| `ctx.openInterest` | open_interest_base |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `t` / `o h l c` / `v` / `n` | open_ts_us / OHLC / vol_base / trade_count |

**bbo** (`bbo`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bbo[0]` / `bbo[1]` `{px, sz}` | bid / ask (`null`이나 0이면 그쪽 `null`) |
| `time` | event_ts_us. update_id `null` |

**orderbook** (`l2Book`, `l2Book_REF`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `levels[0]` / `levels[1]` `{px, sz}` | bids / asks (스냅샷) |
| — | depth_limit = 긴 쪽 단계 수. seq_*, checksum `null` |
| `time` | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797467266334,"us":1797467266334497,"v":"hyperliquid","c":"btc","m":{"channel":"trades","data":[{"coin":"BTC","side":"A","px":"43898.0","sz":"0.00068","time":1797467265842,"hash":"0x68…","tid":600969503440667,"users":["0x65…","0xfc…"]}]}}
```

```json
{"record_type":"trade","exchange":"hyperliquid","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC","recv_ts_ns":1797467266334497000,"event_ts_us":1797467265842000,"recv_seq":6,"sub_idx":0,"trade_id":"600969503440667","price":"43898.0","base_qty":"0.00068","quote_qty":"29.85064","side":-1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1797467283525,"us":1797467283525400,"v":"hyperliquid","c":"btc","m":{"channel":"l2Book","data":{"coin":"BTC","time":1797467283227,"levels":[[{"px":"44041.0","sz":"12.48106","n":54},{"px":"44040.0","sz":"1.78468","n":5},"… 18 more"],[{"px":"44042.0","sz":"2.75727","n":14},{"px":"44043.0","sz":"0.01817","n":1},"… 18 more"]]}}}
```

```json
{"record_type":"orderbook","exchange":"hyperliquid","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC","recv_ts_ns":1797467283525400000,"event_ts_us":1797467283227000,"recv_seq":13,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"bids":[["44041.0","12.48106"],["44040.0","1.78468"],"… 18 more"],"asks":[["44042.0","2.75727"],["44043.0","0.01817"],"… 18 more"]}
```

**무기한 · derivative**

```json
{"r":1797467267419,"us":1797467267419274,"v":"hyperliquid","c":"btc","m":{"channel":"activeAssetCtx","data":{"coin":"BTC","ctx":{"funding":"0.0000125","openInterest":"48754.093","prevDayPx":"44483.0","dayNtlVlm":"4009785384.675154686","premium":"-0.0001935535","oraclePx":"43915.5","markPx":"43898.0","midPx":"43906.5","impactPxs":["43906.0","43907.0"],"dayBaseVlm":"91642.4256899999"}}}}
```

```json
{"record_type":"derivative","exchange":"hyperliquid","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC","recv_ts_ns":1797467267419274000,"event_ts_us":1797467267419274,"recv_seq":11,"sub_idx":0,"sub_event":"mark_funding","mark_px":"43898.0","index_px":"43915.5","funding_rate":"0.0000125"}
```

**무기한 · candle**

```json
{"r":1797467266411,"us":1797467266411534,"v":"hyperliquid","c":"btc","m":{"channel":"candle","data":{"t":1797467220000,"T":1797467279999,"s":"BTC","i":"1m","o":"43906.0","c":"43898.0","h":"43906.0","l":"43889.0","v":"8.2186","n":137}}}
```

```json
{"record_type":"candle","exchange":"hyperliquid","market_type":"perp","symbol":"BTC-USDC","raw_symbol":"BTC","recv_ts_ns":1797467266411534000,"event_ts_us":1797467266411534,"recv_seq":9,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797467220000000,"open":"43906.0","high":"43906.0","low":"43889.0","close":"43898.0","vol_base":"8.2186","trade_count":137}
```
<!-- /samples -->

## 알려진 한계

- 24시간 컨텍스트 필드(`prevDayPx`, `dayBaseVlm`, `dayNtlVlm`)는 집계 구간을 데이터로 확정할 수 없어 매핑하지 않습니다.
- 캔들에는 마감 여부 플래그가 없습니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 주소는 `wss://api.hyperliquid.xyz/ws` 하나입니다. 20초마다 `{"method":"ping"}`을 보냅니다.
- 내장 수집기가 묻는 것:

| 채널 | 종목 |
|---|---|
| `trades` | 상장 중인 무기한 전부(177개, 2026-12-29), 지난 하루 거래가 있던 현물(363개 중 183개, 2026-12-29). 이름에 `#`이 든 현물은 뺍니다 |
| `l2Book` | BTC, ETH, SOL, XRP, HYPE 무기한 |
| `activeAssetCtx`, 1분 `candle` | BTC 무기한 |

- 주소(IP) 하나의 한도는 연결 10개, 1분에 새 연결 30개, 구독 1,000개, 1분에 메시지 2,000개입니다. 수집기는 연결 하나에 250종목까지 넣고, 구독 요청을 0.12초 간격으로 보냅니다.
- 거래소가 연결을 스스로 닫기도 합니다. 약 10,531초 만에 코드 1000 `Expired`로 닫힌 일이 한 번 있었습니다(2026-12-24). 오류가 아니므로 다시 연결하면 됩니다.
- `l2Book`은 변경분이 아니라 매번 호가창 전체입니다.

데이터에서 조심할 점:

- 구독한 뒤 처음 오는 `trades` 메시지는 지난 체결을 다시 보냅니다. 이 체결은 `is_snapshot`이 참입니다. 857,503건 중 580건이 겹쳤지만, 같은 메시지에 처음 보는 체결도 290건 있었습니다. 통째로 버리지 말고 `trade_id`로 중복을 지우십시오.
- `activeAssetCtx` 한 행에서 펀딩과 미결제약정 레코드가 나오며 `sub_idx`가 같습니다. 둘은 `sub_event`로 구분합니다.
- 이름이 보통과 다른 종목이 있습니다. `kPEPE`처럼 소문자로 시작하거나, `cash:TSLA`처럼 쌍점이 들거나, `@107`처럼 번호뿐입니다. 파일 이름에 그대로 쓸 수 없는 것도 있습니다.
- 1분봉이 그 분의 체결과 맞은 비율은 89.7%였습니다(2026-12-24, 한 시간).

## 과거 자료

- 무기한 봉: `POST /info`의 `candleSnapshot`. 1m, 3m, 5m, 15m, 30m, 1h, 4h, 1d, 1w, 1M이 있습니다. WSVault는 2023-06-01부터 요청합니다. 한 번에 봉을 몇 개까지 주는지는 확인 안 됨.
- 시간별 펀딩: `fundingHistory`. 한 번에 500행까지 줍니다. 요청 가중치는 20에 20행마다 1을 더한 값이고, 한도는 주소마다 1분에 1,200입니다.
- 미결제약정의 과거 값은 주지 않습니다. `metaAndAssetCtxs`로 그 순간의 값만 받을 수 있습니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 27% | 14% | 100% | 14% | 9.2% | 6.8% | 6.8% | 4.0배 작음 |
| 현물 호가창 | 4.90 MB | 33% | 21% | 100% | 21% | 9.3% | 8.0% | 8.0% | 4.2배 작음 |
| 현물 체결 | 61.8 MB | 29% | 15% | 100% | 14% | 11% | 8.8% | 8.6% | 3.3배 작음 |
| 현물 펀딩·미결제약정 | 20.2 MB | 18% | 9.9% | 100% | 10% | 4.4% | 3.8% | 3.8% | 4.7배 작음 |
| 현물 캔들 | 12.9 MB | 16% | 9.8% | 100% | 9.5% | 2.8% | 2.3% | 2.3% | 7.0배 작음 |
| **선물 모든 채널** | 66.9 MB | 33% | 17% | 100% | 17% | 13% | 10% | 10.0% | 3.3배 작음 |
| 선물 호가창 | 3.50 MB | 34% | 20% | 100% | 20% | 9.0% | 7.3% | 7.3% | 4.6배 작음 |
| 선물 체결 | 57.8 MB | 34% | 17% | 100% | 16% | 14% | 10% | 9.9% | 3.3배 작음 |
| 선물 펀딩·미결제약정 | 2.98 MB | 19% | 11% | 100% | 11% | 5.0% | 4.3% | 4.3% | 4.4배 작음 |
| 선물 캔들 | 2.30 MB | 17% | 10% | 100% | 9.3% | 3.0% | 2.4% | 2.4% | 7.0배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 26.9 | 0.14 | 130 | 0.05 | 317 |
| Parquet zstd | 13.8 | 0.24 | 133 | 0.07 | 310 |
| WSVault 레벨 1 | 100 | 0.92 | 144 | 0.46 | 140 |
| WSVault 레벨 2 | 13.8 | 2.0 | 132 | 0.63 | 175 |
| WSVault 레벨 3 | 9.18 | 7.0 | 306 | 0.75 | 286 |
| WSVault 레벨 4 | 6.80 | 181.8 | 473 | 1.2 | 236 |
| WSVault 레벨 5 | 6.80 | 186.7 | 473 | 0.79 | 236 |

선물 모든 채널 66.9 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 22.4 | 0.11 | 127 | 0.04 | 315 |
| Parquet zstd | 11.4 | 0.18 | 126 | 0.06 | 307 |
| WSVault 레벨 1 | 66.9 | 0.58 | 229 | 0.31 | 172 |
| WSVault 레벨 2 | 11.1 | 1.2 | 136 | 0.36 | 255 |
| WSVault 레벨 3 | 8.96 | 3.4 | 283 | 0.41 | 151 |
| WSVault 레벨 4 | 6.73 | 43.8 | 308 | 0.58 | 157 |
| WSVault 레벨 5 | 6.67 | 116.8 | 337 | 0.53 | 165 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack hyperliquid_perp_20261217T000000Z_raw_run-1-1.jsonl.zst -o hyperliquid.wsvault
wsvault read --summary hyperliquid.wsvault
wsvault read hyperliquid.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("hyperliquid.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('hyperliquid.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
