# Pacifica

아카이브와 옵션에서 쓰는 거래소 이름: `pacifica` · 시장: 무기한 · 심볼: `BTC` → `BTC-USD`

## 지원 범위

| 스트림 | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `trades` | trade | `h` / `p` / `a` / `d` / `tc` / `t` → trade_id / price / base_qty / side / is_liquidation / event_ts_us |
| `book` | orderbook (스냅샷) | `l[0]` · `l[1]` (`p`, `a`) / `li` / `t` → bids · asks / seq_start, seq_end / event_ts_us |
| `prices` | derivative (mark_funding) | `mark` / `oracle` / `funding` / `next_funding` / `timestamp` → mark_px / index_px / funding_rate / next_funding_rate / event_ts_us |
| `prices` | derivative (open_interest) | `open_interest` → open_interest_base |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798719717156,"us":1798719717156847,"v":"pacifica","c":"perp","m":{"channel":"trades","data":[{"h":355612820,"s":"SOL","a":"3.05","p":"61.32","d":"open_short","tc":"normal","t":1798719719297,"li":19768633814,"it":0}]}}
```

```json
{"record_type":"trade","exchange":"pacifica","market_type":"perp","symbol":"SOL-USD","raw_symbol":"SOL","recv_ts_ns":1798719717156847000,"event_ts_us":1798719719297000,"recv_seq":10,"sub_idx":0,"trade_id":"355612820","price":"61.32","base_qty":"3.05","quote_qty":"187.026","side":-1,"is_snapshot":false,"is_liquidation":false}
```

**무기한 · orderbook**

```json
{"r":1798719703384,"us":1798719703384398,"v":"pacifica","c":"perp","m":{"channel":"book","data":{"s":"AAVE","l":[[{"p":"96.28","a":"20.77","n":1},{"p":"96.25","a":"6.22","n":1},"… 8 more"],[{"p":"96.31","a":"2.83","n":1},{"p":"96.32","a":"20.05","n":1},"… 8 more"]],"t":1798719705296,"li":19768624303}}}
```

```json
{"record_type":"orderbook","exchange":"pacifica","market_type":"perp","symbol":"AAVE-USD","raw_symbol":"AAVE","recv_ts_ns":1798719703384398000,"event_ts_us":1798719705296000,"recv_seq":8,"sub_idx":0,"is_snapshot":true,"seq_start":19768624303,"seq_end":19768624303,"bids":[["96.28","20.77"],["96.25","6.22"],"… 8 more"],"asks":[["96.31","2.83"],["96.32","20.05"],"… 8 more"]}
```

**무기한 · derivative**

```json
{"r":1798719670450,"us":1798719670450408,"v":"pacifica","c":"perp","m":{"channel":"prices","data":[{"symbol":"kBONK","funding":"0.0000125","next_funding":"0.0000125","oracle":"0.001967","mark":"0.001962","mid":"0.001962","yesterday_price":"0.002","open_interest":"19521590","volume_24h":"2818.520686","timestamp":1798719672192},{"symbol":"BTC","funding":"0.0000125","next_funding":"0.0000125","oracle":"50890.001565","mark":"50875","mid":"50874.5","yesterday_price":"48677","open_interest":"386.78339","volume_24h":"285701150.93292","timestamp":1798719672192},"… 3 more"]}}
```

```json
{"record_type":"derivative","exchange":"pacifica","market_type":"perp","symbol":"KBONK-USD","raw_symbol":"kBONK","recv_ts_ns":1798719670450408000,"event_ts_us":1798719672192000,"recv_seq":0,"sub_idx":0,"sub_event":"mark_funding","mark_px":"0.001962","index_px":"0.001967","funding_rate":"0.0000125","next_funding_rate":"0.0000125"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 `wss://ws.pacifica.fi/ws`에 붙어 `{"method":"subscribe","params":{"source":"trades","symbol":"BTC"}}` 꼴로 구독합니다. `prices`는 종목을 적지 않으며 한 행에 모든 시장이 들어 있습니다.
- 종목 목록은 `GET https://api.pacifica.fi/api/v1/info`로 한 번 읽습니다. 받은 날에는 무기한 80개와 현물 1개(`SOL-USDC`)가 있었고, 무기한만 구독합니다.
- 문서의 한도는 연결 하나에 구독 500개, 구독 요청 1분에 200개, 연결 255개입니다. 60초 동안 아무것도 보내지 않으면 끊기고 연결은 24시간까지 삽니다. 수집기는 소켓 하나에 요청 161개를 0.4초 간격으로 보내고 30초마다 `{"method":"ping"}`을 보냅니다.
- `book`은 한 시장의 호가 전체가 아니라 좋은 쪽부터 한쪽 10단계를 250 ms마다 통째로 보냅니다(`agg_level` 1). 변경분 스트림은 없습니다.
- 기본 3종목(BTC, ETH, SOL) 밖 시장의 호가 행은 저장할 때 간격을 두고 솎습니다. 받는 양은 하루 약 5.7 GB(3분 동안 잰 값을 하루로 늘림), 저장하는 양은 약 1.4 GB입니다(105분 동안 잰 값을 하루로 늘림).
- `li`는 시장마다 따로 늘지만 1씩 늘지는 않습니다.
- 체결의 `d`는 테이커가 포지션에 한 일입니다: `open_long`과 `close_short`는 매수, `open_short`과 `close_long`은 매도로 옮깁니다. 직전 1.5초 안의 호가와 맞춰 보니 체결 2,032건 가운데 1,979건(97%)이 이 대응과 같았습니다.
- `tc`가 `liquidation`으로 끝나면(`market_liquidation` 등) 청산 체결입니다. 그 밖에 `normal`과 `game_settlement`가 왔습니다.
- 시각(`t`, `timestamp`)은 밀리초입니다.

## 알려진 한계

- 호가는 한쪽 10단계뿐이며 언제나 스냅샷입니다. 그 밖의 단계와 단계별 변경은 이 스트림에 없습니다.
- `open_interest`는 코인 수량으로 옮깁니다. 행에는 단위가 적혀 있지 않고 값의 크기로 판단했습니다.
- `prices`의 `mid`, `yesterday_price`, `volume_24h`는 옮기지 않아 ticker 레코드가 없습니다. 값은 원본에 그대로 있습니다.
- 펀딩 주기와 다음 펀딩 시각은 행에 없어 `funding_interval_sec`, `next_funding_ts_us`는 비어 있습니다.
- 현물 시장은 구독하지 않으며, `prices` 행에 섞여 오는 현물 항목은 레코드로 만들지 않습니다.
- 체결의 `li`, `it`와 호가 단계의 주문 수 `n`은 레코드에 담지 않습니다.
- 캔들, 최우선 호가(`bbo`) 스트림은 받지 않으며 파서도 없습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 선물 · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary pacifica_perp_20261231T130000Z.jsonl
wsvault read pacifica_perp_20261231T130000Z.jsonl --limit 5
```
