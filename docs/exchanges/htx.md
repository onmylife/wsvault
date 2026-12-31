# HTX

아카이브와 옵션에서 쓰는 거래소 이름: `htx` · 시장: 현물, USDT 선형 스왑

## 지원 범위

!!! note "모든 원본은 무손실로 보존됩니다. 이 표는 `read` 정규화 범위입니다"
    표의 '정규화 미변환'은 `read` 표준 레코드 변환 대상이 아님을 뜻하며, 모든 원본 메시지는 `pack` 시 100%
    무손실 압축·보존되어 `unpack`과 `read --raw`로 원본 그대로 복원됩니다. `read --summary`에서 이런 행은
    `rows_unsupported`로, 파서가 알아보지 못한 행은 `rows_unknown`으로 집계되며 두 경우 모두 원본은 그대로
    저장됩니다.

| 채널 | Canonical 레코드 (`read`) |
|---|---|
| `market.*.trade.detail` | trade |
| `market.*.bbo` | bbo |
| `market.*.depth.*`, `market.*.mbp.refresh.N` | orderbook (스냅샷) |
| `market.*.ticker` (spot), `market.*.detail` | ticker |
| `market.*.kline.*` | candle |
| `market.*.mark_price.*`, `market.*.index.*` | derivative (종가가 현재 값) |
| notify `funding_rate`, `liquidation_orders` | derivative |
| `ping`, `subbed`, `op` 응답 | 정규화 미변환 (원본 무손실 저장) |

실측(2026-12-18 03:00 UTC, 파일마다 첫 40,000행): 51,786행 중 8행 정규화 미변환: 구독 응답(`id`).

## 수집 파일과 봉투(envelope)

- 파일 이름: `htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst` ([수집기 규격](../guide/collector-spec.md) 참고).
- 수집기는 gzip을 푼 JSON을 저장합니다. 형태는 `{"ch","ts","tick"}`, 스왑 알림은 `{"op":"notify","topic","data"}`입니다. 하이픈이 있는 심볼(`BTC-USDT`)은 스왑입니다.

## 필드 매핑

**trade**

| 거래소 필드 | Canonical 필드 |
|---|---|
| spot `amount` / `tradeId` | base_qty / trade_id |
| swap `quantity` / `amount` / `id` | base_qty / raw_contracts / trade_id |
| `direction` | side |

**ticker**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `lastPrice` 또는 `close`, `bid`, `ask`, `open`, `high`, `low` | ticker 필드 (스왑의 시가·고가·저가는 null, 한계 참고) |
| `amount` / `vol` (swap: `trade_turnover`) | vol_24h_base / turnover_24h_quote |

**derivative**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `funding_rate` / `estimated_rate` / `settlement_time` | funding_rate / next_funding_rate / next_funding_ts_us |
| `direction`, `price`, `amount` | liq_side (sell은 롱 청산), liq_px, liq_base_qty |

**candle**

| 거래소 필드 | Canonical 필드 |
|---|---|
| `id` / OHLC / `amount` / `vol` / `count` | open_ts_us / OHLC / vol_base / turnover_quote / trade_count |

**bbo** (`market.SYM.bbo`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| 현물 `bid` / `bidSize`, `ask` / `askSize` | bid / ask |
| 무기한 `bid` / `ask` `[price, contracts]` | bid / ask. 계약 수 × 확인된 계약 크기 |
| 현물 `seqId`, 무기한 `version` | update_id |
| `quoteTime`, else `ts` | event_ts_us |

**orderbook** (`depth.*`, `mbp.refresh.N`)

| 거래소 필드 | Canonical 필드 |
|---|---|
| `tick.bids` / `tick.asks` `[price, qty]` | 스냅샷 단계(무기한: 계약 수 × 확인된 계약 크기, 크기를 모르면 계약 수 `qty_contracts`) |
| `mbp.refresh.N` | depth_limit N |
| 현물 `seqNum`, 없으면 `version`. 무기한 `mrid` | seq_start = seq_end |
| `tick.ts`, else `ts` | event_ts_us |

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · orderbook**

```json
{"p":"{\"ch\":\"market.BTC-USDT.depth.step0\",\"ts\":1798070401508,\"tick\":{\"mrid\":100138555125819,\"id\":179807040… (4012 characters)","s":"linear","t":1798070401515428,"v":"htx"}
```

```json
{"record_type":"orderbook","exchange":"htx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1798070401515428000,"event_ts_us":1798070401507000,"recv_seq":18,"sub_idx":0,"is_snapshot":true,"seq_start":100138555125819,"seq_end":100138555125819,"bids":[["47029.9","0.498"],["47026.6","0.001"],"… 148 more"],"asks":[["47030","0.67"],["47033.1","0.086"],"… 148 more"]}
```

**무기한 · ticker**

```json
{"p":"{\"ch\":\"market.BTC-USDT.detail\",\"ts\":1798070400003,\"tick\":{\"id\":1798070400,\"mrid\":100138555124121,\"op… (275 characters)","s":"linear","t":1798070400106408,"v":"htx"}
```

```json
{"record_type":"ticker","exchange":"htx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1798070400106408000,"event_ts_us":1798070400003000,"recv_seq":2,"sub_idx":0,"last_px":"47023.8","bid_px":"47029.9","bid_qty":"2.172","ask_px":"47030","ask_qty":"0.669","vol_24h_base":"6873.754","turnover_24h_quote":"323357229.3326","window_type":"rolling_24h"}
```

**무기한 · candle**

```json
{"p":"{\"ch\":\"market.BTC-USDT.kline.1min\",\"ts\":1798070400003,\"tick\":{\"id\":1798070400,\"mrid\":100138555124121… (214 characters)","s":"linear","t":1798070400106394,"v":"htx"}
```

```json
{"record_type":"candle","exchange":"htx","market_type":"perp","symbol":"BTC-USDT","raw_symbol":"BTC-USDT","recv_ts_ns":1798070400106394000,"event_ts_us":1798070400003000,"recv_seq":1,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1798070400000000,"open":"47023.8","high":"47023.8","low":"47023.8","close":"47023.8","vol_base":"0.0","turnover_quote":"0.0","trade_count":0}
```

**무기한 · trade**

```json
{"r":1797432407012,"local_ts_us":1797432407012947,"m":{"ch":"market.ETH-USDT.trade.detail","ts":1797432407007,"tick":{"id":100122541229431,"ts":1797432407004,"data":[{"amount":4,"quantity":0.04,"trade_turnover":53.8,"ts":1797432407004,"id":1001225412294310000,"price":1345.0,"direction":"buy","is_rpi_trade":false}]}}}
```

```json
{"record_type":"trade","exchange":"htx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407012947000,"event_ts_us":1797432407004000,"recv_seq":21,"sub_idx":0,"trade_id":"1001225412294310000","price":"1345.0","base_qty":"0.04","quote_qty":"53.8","side":1,"is_snapshot":false,"raw_contracts":"4"}
```

**무기한 · bbo**

```json
{"r":1797432406895,"local_ts_us":1797432406895884,"m":{"ch":"market.ETH-USDT.bbo","ts":1797432406883,"tick":{"mrid":100122541229252,"id":1797432406,"bid":[1344.99,18923],"ask":[1345,258],"ts":1797432406882,"version":100122541229252,"ch":"market.ETH-USDT.bbo"}}}
```

```json
{"record_type":"bbo","exchange":"htx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432406895884000,"event_ts_us":1797432406882000,"recv_seq":13,"sub_idx":0,"bid_px":"1344.99","bid_qty":"189.23","ask_px":"1345","ask_qty":"2.58","mid_px":"1344.995","spread":"0.01","update_id":100122541229252}
```

**무기한 · derivative**

```json
{"r":1797432407654,"local_ts_us":1797432407654005,"m":{"ch":"market.ETH-USDT.index.1min","tick":{"id":1797432360,"open":"1343.065","close":"1345.206","high":"1345.206","low":"1342.8925","amount":"0","vol":"0","count":0},"ts":1797432407648}}
```

```json
{"record_type":"derivative","exchange":"htx","market_type":"perp","symbol":"ETH-USDT","raw_symbol":"ETH-USDT","recv_ts_ns":1797432407654005000,"event_ts_us":1797432407648000,"recv_seq":9,"sub_idx":0,"sub_event":"mark_funding","index_px":"1345.206"}
```

**현물 · trade**

```json
{"r":1797432407041,"local_ts_us":1797432407041277,"m":{"ch":"market.ethusdt.trade.detail","ts":1797432407034,"tick":{"id":178208392714,"ts":1797432407033,"data":[{"id":1782083927141757377973458460,"ts":1797432407033,"tradeId":102512876673,"amount":0.8063,"price":1345.99,"direction":"buy","isRpiTrade":false}]}}}
```

```json
{"record_type":"trade","exchange":"htx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ethusdt","recv_ts_ns":1797432407041277000,"event_ts_us":1797432407033000,"recv_seq":24,"sub_idx":0,"trade_id":"102512876673","price":"1345.99","base_qty":"0.8063","quote_qty":"1085.271737","side":1,"is_snapshot":false}
```

**현물 · bbo**

```json
{"r":1797432406904,"local_ts_us":1797432406904567,"m":{"ch":"market.ethusdt.bbo","ts":1797432406896,"tick":{"seqId":178208392614,"ask":1345.85,"askSize":1.8226,"bid":1345.83,"bidSize":0.9661,"quoteTime":1797432406895,"symbol":"ethusdt"}}}
```

```json
{"record_type":"bbo","exchange":"htx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ethusdt","recv_ts_ns":1797432406904567000,"event_ts_us":1797432406895000,"recv_seq":15,"sub_idx":0,"bid_px":"1345.83","bid_qty":"0.9661","ask_px":"1345.85","ask_qty":"1.8226","mid_px":"1345.84","spread":"0.02","update_id":178208392614}
```

**현물 · orderbook**

```json
{"r":1797432406895,"local_ts_us":1797432406895419,"m":{"ch":"market.ethusdt.mbp.refresh.20","ts":1797432406844,"tick":{"seqNum":178208392579,"bids":[[1345.81,11.6705],[1345.66,9.712],"… 18 more"],"asks":[[1345.82,1.8226],[1345.83,1.8226],"… 18 more"]}}}
```

```json
{"record_type":"orderbook","exchange":"htx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ethusdt","recv_ts_ns":1797432406895419000,"event_ts_us":1797432406844000,"recv_seq":11,"sub_idx":0,"is_snapshot":true,"depth_limit":20,"seq_start":178208392579,"seq_end":178208392579,"bids":[["1345.81","11.6705"],["1345.66","9.712"],"… 18 more"],"asks":[["1345.82","1.8226"],["1345.83","1.8226"],"… 18 more"]}
```

**현물 · ticker**

```json
{"r":1797432406966,"local_ts_us":1797432406966709,"m":{"ch":"market.ethusdt.ticker","ts":1797432406957,"tick":{"open":1391.92,"high":1422.71,"low":1334.25,"close":1345.11,"amount":54957.48640672246,"vol":7.609545141451128E7,"count":17041,"bid":1345.97,"bidSize":9.712,"ask":1345.98,"askSize":1.8226,"lastPrice":1345.11,"lastSize":38.1203}}}
```

```json
{"record_type":"ticker","exchange":"htx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ethusdt","recv_ts_ns":1797432406966709000,"event_ts_us":1797432406957000,"recv_seq":18,"sub_idx":0,"last_px":"1345.11","last_qty":"38.1203","bid_px":"1345.97","bid_qty":"9.712","ask_px":"1345.98","ask_qty":"1.8226","open_24h":"1391.92","high_24h":"1422.71","low_24h":"1334.25","vol_24h_base":"54957.48640672246","turnover_24h_quote":"76095451.41451128","window_type":"rolling_24h"}
```

**현물 · candle**

```json
{"r":1797432406895,"local_ts_us":1797432406895468,"m":{"ch":"market.ethusdt.kline.1min","ts":1797432399204,"tick":{"id":1797432360,"open":1343.78,"close":1345.11,"low":1343.78,"high":1345.11,"amount":20.4454,"vol":27499.313552,"count":16}}}
```

```json
{"record_type":"candle","exchange":"htx","market_type":"spot","symbol":"ETH-USDT","raw_symbol":"ethusdt","recv_ts_ns":1797432406895468000,"event_ts_us":1797432399204000,"recv_seq":12,"sub_idx":0,"interval":"1m","interval_sec":60,"open_ts_us":1797432360000000,"open":"1343.78","high":"1345.11","low":"1343.78","close":"1345.11","vol_base":"20.4454","turnover_quote":"27499.313552","trade_count":16}
```
<!-- /samples -->

## 알려진 한계

- 사용하는 계약 크기: `BTC-USDT` 0.001, `ETH-USDT` 0.01. 그 밖의 스왑도 체결, 마크 가격, 지수는 레코드가 되고 `depth.*` 호가창은 계약 수로 줍니다. `bbo`, `detail`, `kline`은 레코드를 만들지 않습니다(`rows_bad`로 집계, 원본 무손실 저장).
- 스왑 `detail`의 시가·고가·저가는 최근 24시간이 아니라 16:00 UTC에 시작하는 하루의 값이라 null로 둡니다. 거래량은 최근 24시간입니다.
- 스왑 호가창의 `version`은 초 단위 시각이라 같은 값이 여러 번 나옵니다. 순번으로는 `mrid`를 씁니다.
- 데이터로 확정할 수 없는 필드는 추측하지 않고 `null`로 둡니다. [Canonical 스키마](../spec/canonical.md) 참고.

## 수집할 때 알아둘 점

- 현물 주소는 `wss://api.huobi.pro/ws`, 스왑 주소는 `wss://api.hbdm.com/linear-swap-ws`입니다. 메시지는 gzip으로 눌려 옵니다.
- 내장 수집기는 모든 현물과 스왑의 `trade.detail`을 구독합니다.
- 호가창 `depth.step0`은 매번 150단계 전체가 옵니다. 현물은 BTC·ETH·SOL·XRP, 스왑은 BTC-USDT와 ETH-USDT만 받습니다. 티커와 1분봉은 BTC만 받습니다.
- 연결 하나에 심볼 100개를 넣고 0.05초 간격으로 구독합니다. 문서에서 구독 수 제한은 찾지 못했습니다.
- 서버가 `{"ping":…}`을 보내면 같은 값으로 `pong`을 보내야 합니다. 약 100분 뒤 `1003 "ping check expired"`로 닫힌 적이 있습니다(2026-12-24).
- 75초 동안 아무것도 오지 않으면 죽은 연결로 보고 다시 접속합니다.
- 연결이 끊기면 1초, 2초, 4초로 늘려 최대 5분까지 기다렸다가 다시 붙습니다. 거절(429 등)을 받으면 최소 60초 쉽니다.
- 구독하면 마지막 체결이 한 번 더 옵니다. 이런 체결에는 `is_snapshot: true`를 붙입니다.
- 청산과 펀딩비 알림은 다른 연결이 필요해 내장 수집기는 받지 않습니다.

## 과거 자료

- 받을 수 있는 봉: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월.
- 현물은 기간을 지정해도 무시하고 늘 최신 2,000개만 줍니다. 더 오래된 현물 봉은 이 방법으로 받을 수 없습니다. 스왑은 시작과 끝을 지정할 수 있습니다.
- 현물의 마지막 봉은 아직 끝나지 않은 봉이고, 일봉은 16:00 UTC에 시작합니다.

<!-- size-table: written by scripts/bench/venue_pages.py -->
## 압축 크기와 속도

실시간으로 받은 메시지를 2026-12-31에 같은 내용으로 저장해 비교했습니다. 표의 %는 원본(JSONL)을 100으로 본 크기이고, 작을수록 좋습니다. 재는 방법과 다른 거래소는 [벤치마크](../reference/benchmarks.md#parquet)에 있습니다.

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **현물 모든 채널** | 100.0 MB | 36% | 10% | 100% | 9.4% | 4.4% | 3.2% | 3.2% | 11배 작음 |
| 현물 호가창 | 56.4 MB | 29% | 5.0% | 100% | 4.9% | 2.5% | 2.1% | 2.1% | 14배 작음 |
| 현물 체결 | 41.5 MB | 27% | 15% | 100% | 14% | 6.2% | 4.2% | 4.2% | 6.3배 작음 |
| 현물 티커 | 2.03 MB | 13% | 6.5% | 100% | 5.8% | 2.5% | 2.1% | 2.1% | 6.0배 작음 |
| **선물 모든 채널** | 100.0 MB | 22% | 3.8% | 100% | 3.6% | 1.5% | 1.1% | 1.1% | 19배 작음 |
| 선물 호가창 | 97.0 MB | 21% | 3.3% | 100% | 3.2% | 1.4% | 1.0% | 1.0% | 21배 작음 |
| 선물 체결 | 2.83 MB | 24% | 13% | 100% | 13% | 5.4% | 4.0% | 4.0% | 5.9배 작음 |

현물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 35.9 | 0.19 | 124 | 0.06 | 318 |
| Parquet zstd | 10.0 | 0.18 | 124 | 0.06 | 242 |
| WSVault 레벨 1 | 100.0 | 0.77 | 222 | 0.46 | 203 |
| WSVault 레벨 2 | 9.37 | 1.6 | 170 | 0.46 | 223 |
| WSVault 레벨 3 | 4.43 | 5.2 | 464 | 0.72 | 420 |
| WSVault 레벨 4 | 3.20 | 60.4 | 567 | 0.83 | 425 |
| WSVault 레벨 5 | 3.20 | 56.1 | 573 | 1.0 | 425 |

선물 모든 채널 100.0 MB를 코어 하나로 처리한 시간과 메모리:

| 방식 | 크기 (MB) | 압축 (초) | 압축 메모리 (MB) | 전체 읽기 (초) | 읽기 메모리 (MB) |
|---|---:|---:|---:|---:|---:|
| Parquet 기본 (snappy) | 21.7 | 0.11 | 134 | 0.04 | 305 |
| Parquet zstd | 3.75 | 0.09 | 126 | 0.04 | 245 |
| WSVault 레벨 1 | 100.0 | 0.61 | 227 | 0.42 | 203 |
| WSVault 레벨 2 | 3.56 | 2.3 | 147 | 0.40 | 221 |
| WSVault 레벨 3 | 1.52 | 7.3 | 923 | 0.92 | 655 |
| WSVault 레벨 4 | 1.11 | 27.0 | 782 | 1.1 | 659 |
| WSVault 레벨 5 | 1.11 | 25.8 | 802 | 1.0 | 659 |

크기와 시간은 [기준 자료](../reference/samples.md)의 앞 64 MiB로 잰 값을 지금 파일 크기에 맞춰 비례로 고친 것입니다. 비율과 메모리는 잰 그대로입니다.
<!-- /size-table -->

## 예제

```sh
wsvault pack htx_perp_20261216T140000Z_raw_run-1-1.jsonl.zst -o htx.wsvault
wsvault read --summary htx.wsvault
wsvault read htx.wsvault -t trade --limit 5
```

```python
import wsvault
for rec in wsvault.read("htx.wsvault", types="trade", limit=5):
    print(rec["symbol"], rec["price"], rec["base_qty"], rec["side"])
```

```js
const w = require('wsvault');
for await (const rec of w.read('htx.wsvault', { types: 'trade', limit: 5 })) console.log(rec.symbol, rec.price);
```
