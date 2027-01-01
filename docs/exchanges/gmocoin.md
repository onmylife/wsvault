# GMO Coin

`gmocoin` · `BTC, BTC_JPY → BTC-JPY` · `SOL, SOL_JPY → SOL-JPY`

## 채널과 원본 필드

- `trades → trade`
- `price / size / side / timestamp`
- `orderbooks → orderbook (snapshot)`
- `ticker → ticker`
- `last / bid / ask / high / low / volume`

`BTC`처럼 코인 이름만 있으면 현물, `BTC_JPY`처럼 `_JPY`가 붙으면 레버리지 상품이며 `perp`에 넣습니다. 같은 상품의 연속 체결이 시각·가격·수량이 같고 방향이 반대면 첫 행만 사용합니다. 경계에서 한쪽만 수집되면 짝을 확인할 수 없습니다.

<!-- samples -->
## 실제 메시지 예

수집기가 저장한 행과, 그 행에서 `wsvault read`가 내는 첫 레코드입니다. 긴 목록은 잘랐고(`… N more`), 레코드에서 `null`인 필드는 뺐습니다.

**무기한 · trade**

```json
{"r":1797476410746,"us":1797476410746391,"v":"gmocoin","c":"btc","m":{"channel":"trades","price":"7240133","side":"SELL","size":"0.004","symbol":"BTC_JPY","timestamp":"2026-12-17T03:00:10.737Z"}}
```

```json
{"record_type":"trade","exchange":"gmocoin","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476410746391000,"event_ts_us":1797476410737000,"recv_seq":5,"sub_idx":0,"trade_id":"1797476410737000_0","price":"7240133","base_qty":"0.004","quote_qty":"28960.532","side":-1,"is_snapshot":false}
```

**무기한 · orderbook**

```json
{"r":1797476400261,"us":1797476400261177,"v":"gmocoin","c":"btc","m":{"channel":"orderbooks","asks":[{"price":"7242852","size":"0.01"},{"price":"7242853","size":"0.002"}],"bids":[{"price":"7240267","size":"0.01"},{"price":"7240266","size":"0.012"}],"symbol":"BTC_JPY","timestamp":"2026-12-17T03:00:00.119Z","grouping":"1"}}
```

```json
{"record_type":"orderbook","exchange":"gmocoin","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476400261177000,"event_ts_us":1797476400119000,"recv_seq":0,"sub_idx":0,"is_snapshot":true,"bids":[["7240267","0.01"],["7240266","0.012"]],"asks":[["7242852","0.01"],["7242853","0.002"]]}
```

**무기한 · ticker**

```json
{"r":1797476410747,"us":1797476410747251,"v":"gmocoin","c":"btc","m":{"channel":"ticker","ask":"7241945","bid":"7240133","high":"7337884","last":"7240133","low":"7081306","symbol":"BTC_JPY","timestamp":"2026-12-17T03:00:10.737Z","volume":"2450.917"}}
```

```json
{"record_type":"ticker","exchange":"gmocoin","market_type":"perp","symbol":"BTC-JPY","raw_symbol":"BTC_JPY","recv_ts_ns":1797476410747251000,"event_ts_us":1797476410737000,"recv_seq":7,"sub_idx":0,"last_px":"7240133","bid_px":"7240133","ask_px":"7241945","high_24h":"7337884","low_24h":"7081306","vol_24h_base":"2450.917","window_type":"rolling_24h"}
```

**현물 · trade**

```json
{"r":1797476401547,"us":1797476401547092,"v":"gmocoin","c":"btc","m":{"channel":"trades","price":"7249099","side":"BUY","size":"0.00055","symbol":"BTC","timestamp":"2026-12-17T03:00:01.535Z"}}
```

```json
{"record_type":"trade","exchange":"gmocoin","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC","recv_ts_ns":1797476401547092000,"event_ts_us":1797476401535000,"recv_seq":2,"sub_idx":0,"trade_id":"1797476401535000_0","price":"7249099","base_qty":"0.00055","quote_qty":"3987.00445","side":1,"is_snapshot":false}
```

**현물 · orderbook**

```json
{"r":1797476400362,"us":1797476400362458,"v":"gmocoin","c":"btc","m":{"channel":"orderbooks","asks":[{"price":"7249099","size":"0.005"},{"price":"7249100","size":"0.004"}],"bids":[{"price":"7246924","size":"0.07155"},{"price":"7246923","size":"0.06979"}],"symbol":"BTC","timestamp":"2026-12-17T03:00:00.356Z","grouping":"1"}}
```

```json
{"record_type":"orderbook","exchange":"gmocoin","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC","recv_ts_ns":1797476400362458000,"event_ts_us":1797476400356000,"recv_seq":1,"sub_idx":0,"is_snapshot":true,"bids":[["7246924","0.07155"],["7246923","0.06979"]],"asks":[["7249099","0.005"],["7249100","0.004"]]}
```

**현물 · ticker**

```json
{"r":1797476401548,"us":1797476401548906,"v":"gmocoin","c":"btc","m":{"channel":"ticker","ask":"7249099","bid":"7246924","high":"7340000","last":"7249099","low":"7090218","symbol":"BTC","timestamp":"2026-12-17T03:00:01.535Z","volume":"546.69888"}}
```

```json
{"record_type":"ticker","exchange":"gmocoin","market_type":"spot","symbol":"BTC-JPY","raw_symbol":"BTC","recv_ts_ns":1797476401548906000,"event_ts_us":1797476401535000,"recv_seq":4,"sub_idx":0,"last_px":"7249099","bid_px":"7246924","ask_px":"7249099","high_24h":"7340000","low_24h":"7090218","vol_24h_base":"546.69888","window_type":"rolling_24h"}
```
<!-- /samples -->

## 수집할 때 알아둘 점

- 내장 수집기는 거래 중인 모든 종목의 체결을 받습니다. 호가와 시세는 `BTC`와 `BTC_JPY`만 받습니다. 2026-12-29에는 33종목이었습니다.
- 구독 요청은 IP당 1초에 1번까지입니다(거래소 문서). 수집기는 연결 하나에서 1.6초 간격으로 보냅니다. 그래서 연결 뒤 모든 종목이 들어오기까지 1분쯤 걸립니다.
- 75초 동안 자료가 없으면 수집기가 연결을 다시 엽니다.
- `orderbooks`는 매번 호가 전체입니다.
- 체결 번호가 없습니다. `trade_id`는 `{체결 시각 µs}_{같은 시각의 순번}`으로 만든 값입니다. 거래소 번호가 아니므로 따로 모은 두 파일의 체결을 이 번호로 맞추지 마세요.

수량 단위는 각 종목의 기초 코인입니다. 변환하지 않은 메시지도 `read --raw`로 확인할 수 있습니다. [표준 스키마](../spec/canonical.md)

```sh
wsvault read --summary gmocoin_spot_20261218T030000Z.jsonl
wsvault read gmocoin_spot_20261218T030000Z.jsonl --limit 5
```

<!-- bench-auto: written by scripts/bench/auto.py -->
## 압축 크기와 속도 {#measured}

[기준 자료](../reference/samples.md) 파일 하나를 통째로 저장하고, 다시 읽어 원본과 같은지 확인한 값입니다. %는 원본(JSONL)을 100으로 본 크기이고 작을수록 좋습니다. 속도는 CPU 1초에 처리한 원본의 MB입니다. 이 표는 예약 작업이 스스로 고칩니다. `–`는 아직 재지 않은 칸이고 그 작업이 채웁니다. 프로그램이 바뀌어 크기가 달라지는 줄만 다시 재므로 줄마다 잰 버전이 다를 수 있습니다. [재는 방법과 다른 거래소](../reference/benchmarks.md#auto)

| 자료 | 원본 | Parquet 기본 (snappy) | Parquet zstd | 레벨 1 | 레벨 2 | 레벨 3 | 레벨 4 | 레벨 5 | 레벨 4와 기본 Parquet | 레벨 4 압축 (MB/초) | 레벨 4 읽기 (MB/초) | 잰 버전 (빌드 날짜) | 잰 날 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 현물 · 2026-12-29 | 100.0 MB | – | – | – | – | – | – | – | – | – | – | – | – |
<!-- /bench-auto -->
