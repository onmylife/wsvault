# Python

```python
import wsvault
```

패키지는 아카이브 명령에는 함께 들어 있는 `wsvault` 실행 파일을 쓰고, 네이티브 확장이 로드되면
(`wsvault.native_available()`) 프로세스 안에서 읽습니다. 두 경로 모두 CLI와 같은 결과를 냅니다. 오류는 CLI의
메시지를 담은 `wsvault.ArchiveError`로 발생합니다.

시각(`start`는 포함, `end`는 제외)은 epoch 초, 밀리초, 마이크로초 또는 `"2026-12-17T05:00:00Z"` 같은 문자열입니다.
`paths`는 파일이나 폴더, 또는 그 목록입니다.

## 레코드

```python
for rec in wsvault.read("archive/", types="trade", symbols="BTC-KRW",
                        start="2026-12-17T05:00Z", end="2026-12-17T06:00Z"):
    print(rec["event_ts_us"], rec["price"], rec["base_qty"], rec["side"])
```

`read(paths, *, types=None, symbols=None, start=None, end=None, limit=None, exchange=None,
market=None, threads=1, batch=4096, raw=False, include_backfill=False) -> Records`

- 레코드는 [Canonical 스키마](../spec/canonical.md)의 `dict`이며 소수는 `str` 그대로입니다. `raw=True`면 JSON 줄을
  `bytes`로 돌려주며, `wsvault read`와 바이트 단위로 같습니다.
- `types`: 레코드 타입 하나 또는 목록(`wsvault.RECORD_TYPES`). `symbols`: Canonical 심볼(`"BTC-KRW"`) 또는
  거래소 심볼(`"KRW-BTC"`). `limit`: 레코드 수.
- `exchange` / `market`: 모든 입력에 적용할 라벨. 아카이브와 파일 이름의 라벨보다 우선합니다.
- `include_backfill`: REST 이력에서 복구한 체결도 돌려줍니다.
- `Records.next_batch(n)`은 레코드를 최대 `n`개 돌려줍니다(끝이면 빈 목록). `Records.summary()`는 지금까지 읽은
  것에 대한 `read --summary` 문서를 돌려줍니다(네이티브 확장일 때만, 아니면 `None`).

`source_row(path, n) -> bytes`: `n`번 행(레코드의 `recv_seq`)의 원래 줄.

## 원본 행

`rows(paths, *, symbols=None, start=None, end=None, member=None, grep=None, limit=None,
merge_ts=False, no_index=False, batch=4096, threads=1)`는 `wsvault read --raw`처럼 원래 줄(`bytes`, 줄바꿈 포함)을
차례로 돌려줍니다. 조건에 맞을 수 없는 블록은 디코딩하지 않고 건너뜁니다. `member`: 번들 멤버 이름의 일부,
`merge_ts`: 여러 입력을 수신 시각순으로 병합.

## 아카이브

| 함수 | CLI | 반환 |
|---|---|---|
| `pack(inputs, dest=None, *, level=None, append=False, copy=False, replace=False, in_place=False, fast=False, group_by=None, max_bundle_size=None, threads=1, catalog=None, canonical=False, exchange=None, market=None, stream=None, meta=None, adapter=None, codec=None, block_mib=None)` | `pack` | 보고서 `dict`(`entries`: `PackEntry` 목록) |
| `unpack(archive, dest=None, *, members=None, start=None, end=None, threads=1)` | `unpack` | 보고서 `dict` |
| `verify(source, *, threads=1)` | `verify` | 보고서 `dict` (`ok`) |
| `inspect(source, *, members=False)` | `inspect FILE` | `catalog`가 든 `dict`(`members`: `CatalogMember` 목록) |
| `scan(paths, *, exchange=None, market=None, stream=None, symbols=None, types=None, start=None, end=None, cache=None, threads=None, members=False)` | `inspect --json` | `groups`와 `files`가 든 `dict`(`members=True`면 파일마다 `member_list`) |
| `explain(source, *, deep=False)` | `explain` | `dict` |

`meta`는 추가 라벨 `dict`(`{"host": "edge1"}`), `group_by`는 `"day"`, `"month"`, `"year"`, `max_bundle_size`는
`"4G"` 같은 크기입니다.

```python
wsvault.pack("hour.jsonl.zst", level=3)
wsvault.pack("incoming", "archive", group_by="day", append=True)
info = wsvault.inspect("archive/upbit_spot_20261217_trade.wsvault", members=True)
hits = wsvault.scan("archive", symbols="BTC-KRW", types="trade", start="2026-12-17")
wsvault.unpack("archive/upbit_spot_20261217_trade.wsvault", "out", members="T05")
receipt = wsvault.pack("incoming", "archive", group_by="month", append=True)
for e in receipt["entries"]:   # PackEntry: source_path, source_sha256, bundle_path, member_name, status ...
    print(e["source_path"], e["source_sha256"], e["bundle_path"], e["status"])
assert wsvault.verify("archive/upbit_spot_20261217_trade.wsvault")["ok"]
```

## 진단

`events(paths, …, exact=False)`는 JSON 파싱 없이 `(kind, ts_us, recv_us, symbol, price, qty, side, bid0,
bid0_qty, ask0, ask0_qty)` 튜플(`wsvault.EVENT_FIELDS`)을 돌려줍니다. 숫자는 `float`이며, `exact=True`면 정확한
`str`입니다.

`wsvault get`, `library`, `table`, `upgrade`에 해당하는 함수는 없습니다. 그때는 실행 파일을 부르세요.

```python
import json, subprocess
cmd = ["wsvault", "get", "upbit", "trade", "BTC", "2026-12-24"]
with subprocess.Popen(cmd, stdout=subprocess.PIPE, text=True, encoding="utf-8") as p:
    for line in p.stdout:
        rec = json.loads(line)
```
