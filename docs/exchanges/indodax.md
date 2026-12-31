# Indodax

아카이브와 옵션에서 쓰는 거래소 이름: `indodax` · 시장: 현물(`btcidr`, `btcusdt` → `BTC-IDR`, `BTC-USDT` 등)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `market:trade-activity-<pair>` | trade |
| `market:order-book-<pair>` | orderbook (스냅샷) |
| 연결·구독 응답(`id`) | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 10:00 UTC): 10,303행, 정규화 미변환 0행.

## 수집 파일과 봉투(envelope)

- 파일 이름: `indodax_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- Centrifugo 형식 `{"result":{"channel","data":{"data":..,"offset"}}}`.
- 웹소켓 프레임 하나에 메시지 두 개가 공백으로 이어져 오면, 수집기는 그 프레임을 한 행(`"m":{..} {..}`)으로 남깁니다. `read`는 두 메시지를 모두 읽고 `sub_idx`를 이어 붙입니다(사흘치 표본 509,446행 중 1,762행).

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `[페어, 시각(초), ID, 테이커 쪽, 가격, 호가통화 금액, 기초자산 수량]` | raw_symbol, event_ts_us, trade_id, side, price, -, base_qty |

**orderbook**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `bid` / `ask`의 `price`와 `<기초자산>_volume`(예: `btc_volume`) | 호가 레벨 |
| `offset` (채널 발행 번호) | seq_start, seq_end |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797437547534,"us":1797437547534435,"v":"indodax","c":"btc","m":{"result":{"channel":"market:trade-activity-btcidr","data":{"data":[["btcidr",1797437546,45775164,"buy",791696000,"148340.00000000","0.00018737"]],"offset":15053709}}}}
```

```json
{"record_type":"trade","exchange":"indodax","market_type":"spot","symbol":"BTC-IDR","raw_symbol":"btcidr","recv_ts_ns":1797437547534435000,"event_ts_us":1797437546000000,"recv_seq":5,"sub_idx":0,"trade_id":"45775164","price":"791696000","base_qty":"0.00018737","quote_qty":"148340.07952","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797437535956,"us":1797437535956596,"v":"indodax","c":"btc","m":{"result":{"channel":"market:order-book-btcidr","data":{"data":{"pair":"btcidr","ask":[{"price":"792106000","btc_volume":"0.07000000","idr_volume":"55447420"},{"idr_volume":"79737998","price":"792206000","btc_volume":"0.10065311"},"… 48 more"],"bid":[{"idr_volume":"87703143","price":"791647000","btc_volume":"0.11078567"},{"price":"791557000","btc_volume":"0.00611049","idr_volume":"4836801"},"… 48 more"]},"offset":80947434}}}}
```

```json
{"record_type":"orderbook","exchange":"indodax","market_type":"spot","symbol":"BTC-IDR","raw_symbol":"btcidr","recv_ts_ns":1797437535956596000,"event_ts_us":1797437535956596,"recv_seq":2,"sub_idx":0,"is_snapshot":true,"seq_start":80947434,"seq_end":80947434,"bids":[["791647000","0.11078567"],["791557000","0.00611049"],"… 48 more"],"asks":[["792106000","0.07000000"],["792206000","0.10065311"],"… 48 more"]}
```
<!-- /samples -->

## 알려진 한계

- `quote_qty`는 가격 × 수량입니다(행의 호가통화 금액은 원 단위로 잘려 있음). 체결 방향은 같은 시각 연속 체결의 가격 방향으로 확인했습니다(473건 중 2건만 반대).
- 시각은 초 단위이고, 호가창 행에는 거래소 시각이 없습니다(수신 시각을 씀).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 내장 수집기는 점검 중이 아닌 모든 종목의 체결을 받습니다. 호가는 `btcidr`와 `btcusdt`만 받습니다.
- **연결 하나에 구독은 128개까지입니다.** 129번째 요청은 `limit exceeded`(코드 106)로 거절됩니다(2026-12-29 확인, 거래소 문서에는 없음). 호가 구독도 이 수에 들어갑니다. 수집기는 연결 하나에 110종목까지 넣고, 411종목을 연결 4개로 나눠 1초 간격으로 붙습니다.
- 연결 뒤 첫 요청에 거래소가 공개한 토큰이 필요합니다. 내장 수집기는 환경 변수 `INDODAX_PUBLIC_TOKEN`에서 읽으며, 연결마다 보냅니다.
- 서버가 `{}`를 보내면 `{}`로 답해야 합니다.
- 45초 동안 자료가 없으면 수집기가 연결을 다시 엽니다. 거래가 드문 종목의 연결은 거래소의 신호가 오는 동안 30분까지 기다립니다.
- 거래소가 코드 3010(`insufficient state`, `reconnect: true`)으로 끊을 때가 있습니다. 다시 연결하면 됩니다. 종료 신호 없이 끊기도 합니다.
- 호가는 매번 전체입니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **모든 채널** | 100.0 MB | 19% | 5.2% | 100% | 4.9% | 4.6% | 1.9% | 1.6% | 10배 작음 |
| 호가창 | 97.6 MB | 19% | 4.6% | 100% | 4.5% | 4.2% | 1.6% | 1.3% | 12배 작음 |
| 체결 | 2.37 MB | 30% | 19% | 100% | 18% | 8.1% | 7.0% | 7.0% | 4.3배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 19.3 | 0.10 | 136 | 0.05 | 335 |
| Parquet zstd | 5.19 | 0.10 | 129 | 0.06 | 294 |
| WSVault 레벨 1 | 100.0 | 0.83 | 190 | 0.49 | 172 |
| WSVault 레벨 2 | 4.94 | 1.2 | 183 | 0.51 | 218 |
| WSVault 레벨 3 | 4.59 | 10.6 | 377 | 0.77 | 300 |
| WSVault 레벨 4 | 1.93 | 62.5 | 431 | 0.74 | 242 |
| WSVault 레벨 5 | 1.55 | 201.3 | 435 | 0.67 | 246 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack indodax_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o indodax.wsvault
wsvault read --summary indodax.wsvault
wsvault read indodax.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("indodax.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('indodax.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
