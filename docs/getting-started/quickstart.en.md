# Quick start

A typical setup has two steps: the collector packs each closed hour quickly at level 3, and a
storage machine later merges those hours into daily bundles at level 4 or 5.

## 1. At the collector: level 3

```sh
wsvault pack upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -l 3
# -> upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.wsvault
wsvault verify upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.wsvault
```

Delete the JSONL only after `verify` passes. The labels (exchange `upbit`, market `spot`, stream
`trade`) come from the file name and are stored inside the archive.

## 2. At storage: daily bundles at level 4

```sh
wsvault pack incoming/ -o archive/ --group-by day --append -l 4
```

This writes one bundle per exchange, market, stream and day
(`archive/upbit_spot_20261217_trade.wsvault`). Run it again as hours arrive: hours already in a
bundle are skipped, new ones are appended.

## 3. Find data

```sh
wsvault inspect archive/
wsvault inspect archive/ -s BTC-KRW -t trade --from 2026-12-17 --to 2026-12-18 --json
```

`inspect` reads only the catalog at the end of each file.

## 4. Read records

```sh
wsvault read archive/upbit_spot_20261217_trade.wsvault -s XRP-KRW --from 2026-12-17T05:00Z --to 2026-12-17T05:10Z --limit 1
```

```json
{"schema_ver":1,"record_type":"trade","exchange":"upbit","market_type":"spot","symbol":"XRP-KRW","raw_symbol":"KRW-XRP","recv_ts_ns":1797310800154813000,"event_ts_us":1797310800076000,"recv_seq":0,"sub_idx":0,"trade_id":"17973108000760000","price":"1004.00000000","base_qty":"6159.25672028","quote_qty":"6183893.74716112","side":1,"is_snapshot":false,"is_liquidation":null,"raw_contracts":null}
```

The original lines instead: `wsvault read --raw FILE`. The original files:
`wsvault unpack BUNDLE -o out/` (or `--member T05` for one hour).

## 5. Check the parser on new data

```sh
wsvault read --summary FILE
```

`rows_unknown` and `rows_bad` should be 0; see [Canonical schema](../spec/canonical.md#audit-counters).

## 6. Reading without choosing files

Register the folder once, then the exchange, kind, symbol and day are enough:

```sh
wsvault library use catalog/
wsvault library add archive/ --name live
wsvault get upbit trade BTC 2026-12-17
```

More in [Finding and reading data](../guide/reading.md).
