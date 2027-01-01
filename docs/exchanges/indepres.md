# Independent Reserve

아카이브와 옵션에서 쓰는 거래소 이름: `indepres` · 시장: 현물(`xbt-aud`, `xbt-sgd` 등 → `BTC-AUD`, `BTC-SGD`)

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `ticker-*` `Trade` | trade |
| 같은 체결의 두 번째 사본(아래 참고) | 정규화 미변환 (원본 무손실 저장) |
| `orderbook-*` `NewOrder` / `OrderChanged` / `OrderCanceled` | 정규화 미변환 (원본 무손실 저장) · 주문 하나하나의 변화이며 적용할 스냅샷이 없음 |
| `Subscriptions` | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 10:00 UTC): 487,378행 중 체결 46건이 레코드, 나머지(주문 이벤트와 체결의 두 번째 사본)는 정규화 미변환.

## 수집 파일과 봉투(envelope)

- 파일 이름: `indepres_spot_20261218T100000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- `{"Channel","Nonce","Data","Time","Event"}`.
- 체결은 구독한 ticker 채널마다 한 번씩, 연달아 옵니다(구독하지 않은 `xbt-usd`, `xbt-nzd` 체결도). 직전 체결과 `TradeGuid`가 같은 사본은 건너뜁니다. 사흘치 표본 2,739건이 모두 두 번, 항상 연달아 왔습니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `TradeGuid` / `Price` / `Volume` | trade_id / price / base_qty |
| `Side` (테이커 쪽) | side |
| `Pair` (채널 이름이 아님) | raw_symbol |
| `TradeDate` (현지 오프셋 포함) | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**현물 · trade**

```json
{"r":1797443503011,"us":1797443503011235,"v":"indepres","c":"btc","m":{"Channel":"ticker-xbt-aud","Nonce":20,"Data":{"TradeGuid":"e879d78f-513c-47ef-b498-7a1318f6513d","Pair":"xbt-usd","TradeDate":"2026-12-17T04:51:42.9178727+11:00","Price":42900,"Volume":0.02,"BidGuid":"4d9bc947-a418-4a92-86f0-c7623092b77a","OfferGuid":"d82cd28e-99c4-4e79-bce3-56a567ec97ad","Side":"Sell"},"Time":1797443502947,"Event":"Trade"}}
```

```json
{"record_type":"trade","exchange":"indepres","market_type":"spot","symbol":"BTC-USD","raw_symbol":"xbt-usd","recv_ts_ns":1797443503011235000,"event_ts_us":1797443502917872,"recv_seq":23,"sub_idx":0,"trade_id":"e879d78f-513c-47ef-b498-7a1318f6513d","price":"42900","base_qty":"0.02","quote_qty":"858","side":-1,"is_snapshot":false}
```
<!-- /samples -->

## 알려진 한계

- `Side`가 테이커 쪽이라는 것은 두 주문 중 먼저 들어와 있던 쪽으로 확인했습니다(64건 중 61건).
- 호가창은 정규화하지 않습니다(주문 단위 이벤트뿐, 스냅샷 없음).
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 구독 메시지가 없습니다. 받을 채널을 주소의 `subscribe=`에 적습니다.
- 내장 수집기는 모든 코인의 `ticker-<코인>-aud`를 받습니다. 코인의 티커 채널 하나가 그 코인의 모든 통화 체결을 가져오므로 코인마다 채널 하나면 됩니다. 두 개를 구독하면 같은 체결이 두 번 옵니다.
- 주문 이벤트(`orderbook-*`)는 `xbt-aud`와 `xbt-sgd`만 받습니다.
- 채널 수 한도는 거래소 문서에서 찾지 못했습니다. 2026-12-29에 코인 74개를 주소 하나에 적어 요청했고 거절은 없었습니다.
- 주문 이벤트는 계속 오지만 체결은 몇 분에 한 번뿐일 때가 많습니다. 체결이 없다고 연결이 끊긴 것은 아닙니다. 수집기는 75초 동안 아무 자료도 없을 때 다시 연결합니다.
- 비트코인은 `xbt`로 적습니다. `symbol`에서는 `BTC`입니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault pack indepres_spot_20261218T100000Z_raw_run-1-1.jsonl.zst -o indepres.wsvault
wsvault read --summary indepres.wsvault
wsvault read indepres.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("indepres.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('indepres.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
