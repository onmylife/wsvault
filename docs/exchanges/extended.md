# Extended

아카이브와 옵션에서 쓰는 거래소 이름: `extended` · 시장: 무기한(현물 몇 종목 포함) · 심볼: `BTC-USD` → `BTC-USD`

## 지원 범위

| 스트림 (주소의 끝) | 레코드 (`read`) | 원본 필드 → 표준 필드 |
|---|---|---|
| `publicTrades` | trade | `i` / `p` / `q` / `S` / `tT` / `T` → trade_id / price / base_qty / side / is_liquidation / event_ts_us |
| `orderbooks` | orderbook (스냅샷, 변경분) | `b` / `a` (`p`, 스냅샷은 `q`, 변경분은 `c`) / `seq` / `ts` → bids / asks / seq_start, seq_end / event_ts_us |
| `prices/mark` | derivative (mark_funding) | `p` → mark_px |
| `prices/index` | derivative (mark_funding) | `p` → index_px |
| `funding` | derivative (mark_funding) | `f` / `T` → funding_rate / event_ts_us |

변환하지 않는 메시지도 원본은 그대로 보관되며 `read --raw`로 볼 수 있습니다. 필드의 뜻은 [Canonical 스키마](../spec/canonical.md)에 있습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1798711125899,"us":1798711125899223,"v":"extended","c":"trades","m":{"data":[{"i":2138575581099331585,"m":"SPX500m-USD","S":"BUY","tT":"TRADE","T":1798711126004,"p":"7313.5","q":"0.002"},{"i":2138575581099331586,"m":"SPX500m-USD","S":"BUY","tT":"TRADE","T":1798711126004,"p":"7314.0","q":"0.011"}],"ts":1798711126016,"seq":2}}
```

```json
{"record_type":"trade","exchange":"extended","market_type":"perp","symbol":"SPX500M-USD","raw_symbol":"SPX500m-USD","recv_ts_ns":1798711125899223000,"event_ts_us":1798711126004000,"recv_seq":13,"sub_idx":0,"trade_id":"2138575581099331585","price":"7313.5","base_qty":"0.002","quote_qty":"14.627","side":1,"is_snapshot":false,"is_liquidation":false}
```

**무기한 · orderbook**

```json
{"r":1798711124062,"us":1798711124062934,"v":"extended","c":"book","m":{"type":"DELTA","data":{"t":"DELTA","m":"BTC-USD","b":[{"q":"0.00203","p":"49317","c":"0.00214"}],"a":[],"d":"f"},"ts":1798711086226,"seq":2}}
```

```json
{"record_type":"orderbook","exchange":"extended","market_type":"perp","symbol":"BTC-USD","raw_symbol":"BTC-USD","recv_ts_ns":1798711124062934000,"event_ts_us":1798711086226000,"recv_seq":0,"sub_idx":0,"is_snapshot":false,"seq_start":2,"seq_end":2,"bids":[["49317","0.00214"]],"asks":[]}
```

**무기한 · derivative**

```json
{"r":1798711125475,"us":1798711125475355,"v":"extended","c":"mark","m":{"type":"MP","data":{"m":"FHE-USD","p":"0.02170274","ts":0},"ts":1798711125445,"seq":1}}
```

```json
{"record_type":"derivative","exchange":"extended","market_type":"perp","symbol":"FHE-USD","raw_symbol":"FHE-USD","recv_ts_ns":1798711125475355000,"event_ts_us":1798711125445000,"recv_seq":10,"sub_idx":0,"sub_event":"mark_funding","mark_px":"0.02170274"}
```

**현물 · trade**

```json
{"r":1798711124235,"us":1798711124235087,"v":"extended","c":"trades","m":{"data":[{"i":2138575136494718984,"m":"XTEN-USD","S":"SELL","tT":"TRADE","T":1798711020002,"p":"0.16500","q":"414"},{"i":2138575157264912384,"m":"MU_24_5-USD","S":"BUY","tT":"TRADE","T":1798711024954,"p":"688.16","q":"0.100"},"… 48 more"],"ts":1798711124352,"seq":1}}
```

```json
{"record_type":"trade","exchange":"extended","market_type":"spot","symbol":"XTENSPOT-USD","raw_symbol":"XTENSPOT-USD","recv_ts_ns":1798711124235087000,"event_ts_us":1798711050004000,"recv_seq":6,"sub_idx":9,"trade_id":"2138575262332227586","price":"0.16543","base_qty":"11.000000","quote_qty":"1.81973","side":1,"is_snapshot":false,"is_liquidation":false}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 계정 없이 붙습니다. 구독 메시지가 없고 주소가 스트림을 정합니다. 주소에 종목을 적지 않으면 모든 종목이 한 연결로 옵니다. 그래서 소켓은 호가, 체결, 펀딩, 마크 가격, 지수 가격 다섯 개뿐입니다.
- 요청에 `User-Agent` 머리말이 있어야 합니다. 서버가 15초마다 ping을 보내고 10초 안에 pong을 받아야 합니다(웹소켓의 ping이며 클라이언트가 알아서 답합니다).
- 문서에는 웹소켓 연결 수와 속도 한도가 적혀 있지 않습니다. REST는 주소 하나에 1분 1,000번입니다. 종목 목록을 한 번 읽습니다.
- 호가는 종목마다 처음에 전체를 보내고 그 뒤 0.1초 간격으로 바뀐 단계만 보내며, 전체를 다시 보냅니다. 문서에는 1분마다라고 적혀 있으나 받아 보니 종목마다 30초 또는 60초 간격이었습니다.
- 호가 변경분의 단계에는 값이 둘 있습니다. `q`는 바뀐 양(음수일 수 있음), `c`는 바뀐 뒤 그 단계에 남은 양입니다. `c`가 0이면 그 단계가 없어진 것입니다.
- `seq`는 그 연결에서 보낸 행의 번호로, 모든 종목을 통틀어 1씩 늡니다. 종목별 번호가 아닙니다.
- 마크 가격과 지수 가격은 종목마다 약 2초에 한 번, 펀딩은 종목마다 1분에 한 번쯤 옵니다.
- 받는 양은 하루 약 17 GB입니다(30분 동안 잰 값을 하루로 늘림).

## 알려진 한계

- 호가 레코드의 `seq_start`와 `seq_end`는 연결의 행 번호라서, 한 종목의 레코드만 보면 번호가 건너뜁니다. 빠진 행은 한 연결(`c`가 `book`인 행 전체)의 번호로 확인해야 합니다.
- 마크 가격 행은 자기 시각(`data.ts`)을 0으로 보냅니다. 그때 `event_ts_us`는 행의 `ts`입니다.
- 펀딩 행의 `T`는 그 비율이 계산된 시각입니다. 다음 펀딩 시각과 간격은 스트림에 없습니다.
- 이름의 코인이 `SPOT`으로 끝나는 종목(`BTCSPOT-USD` 등 넷)은 현물로 표시하고 이름은 그대로 둡니다.
- `tT`가 `DELEVERAGE`인 체결은 문서에만 있고 받은 자료에는 없었습니다(`LIQUIDATION`은 30분에 5건). 일반 체결처럼 `is_liquidation: false`로 둡니다.
- 캔들 스트림과 최우선 호가만 보내는 스트림(`depth=1`)은 받지 않으며 파서도 없습니다.

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 선물 · 2026-12-31 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->

## 예제

```sh
wsvault read --summary extended_perp_20261231T100000Z.jsonl
wsvault read extended_perp_20261231T100000Z.jsonl --limit 5
```
