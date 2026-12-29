# 빠른 시작

보통은 두 단계로 씁니다. 수집기는 끝난 시간 파일을 레벨 3으로 빠르게 압축하고, 보관 서버가 나중에
그 시간 파일들을 레벨 4나 5의 일 단위 번들로 합칩니다.

## 1. 수집기에서: 레벨 3

```sh
wsvault pack upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -l 3
# -> upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.wsvault
wsvault verify upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.wsvault
```

JSONL은 `verify`가 통과한 뒤에만 지우세요. 라벨(거래소 `upbit`, 시장 `spot`, 스트림 `trade`)은
파일 이름에서 정해져 아카이브 안에 저장됩니다.

## 2. 보관 서버에서: 레벨 4 일 단위 번들

```sh
wsvault pack incoming/ -o archive/ --group-by day --append -l 4
```

거래소·시장·스트림·날짜마다 번들 하나를 씁니다(`archive/upbit_spot_20261217_trade.wsvault`).
시간 파일이 들어올 때마다 다시 실행하면 됩니다. 이미 번들에 있는 시간은 건너뛰고 새 시간만
덧붙입니다.

## 3. 데이터 찾기

```sh
wsvault inspect archive/
wsvault inspect archive/ -s BTC-KRW -t trade --from 2026-12-17 --to 2026-12-18 --json
```

`inspect`는 각 파일 끝의 카탈로그만 읽습니다.

## 4. 레코드 읽기

```sh
wsvault read archive/upbit_spot_20261217_trade.wsvault -s XRP-KRW --from 2026-12-17T05:00Z --to 2026-12-17T05:10Z --limit 1
```

```json
{"schema_ver":1,"record_type":"trade","exchange":"upbit","market_type":"spot","symbol":"XRP-KRW","raw_symbol":"KRW-XRP","recv_ts_ns":1797310800154813000,"event_ts_us":1797310800076000,"recv_seq":0,"sub_idx":0,"trade_id":"17973108000760000","price":"1004.00000000","base_qty":"6159.25672028","quote_qty":"6183893.74716112","side":1,"is_snapshot":false,"is_liquidation":null,"raw_contracts":null}
```

원래 행이 필요하면 `wsvault read --raw FILE`, 원래 파일이 필요하면
`wsvault unpack BUNDLE -o out/`(한 시간만이면 `--member T05`)를 씁니다.

## 5. 새 데이터에서 파서 확인

```sh
wsvault read --summary FILE
```

`rows_unknown`과 `rows_bad`는 0이어야 합니다. [Canonical 스키마](../spec/canonical.md#audit-counters) 참고.

## 6. 파일을 고르지 않고 읽기

폴더를 한 번 등록하면 거래소, 종류, 종목, 날짜만으로 읽습니다.

```sh
wsvault library use catalog/
wsvault library add archive/ --name live
wsvault get upbit trade BTC 2026-12-17
```

[자료 찾고 읽기](../guide/reading.md)에 자세히 있습니다.
