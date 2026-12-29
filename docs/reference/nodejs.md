# Node.js

```js
const w = require('wsvault');
```

패키지는 함께 들어 있는 `wsvault` 실행 파일을 실행하고(다른 실행 파일을 쓰려면 `WSVAULT_BIN`이나
`setBinary(path)`), 선택적인 네이티브 애드온이 로드되면(`w.nativeAvailable()`) 프로세스 안에서 읽습니다. 결과는
CLI와 같습니다. 타입 정의는 `index.d.ts`에 있습니다. 오류는 CLI의 메시지와 함께 reject됩니다.

시각(`from`은 포함, `to`는 제외)은 epoch 초, 밀리초, 마이크로초 또는 `"2026-12-17T05:00:00Z"` 같은 문자열입니다.

## 레코드

```js
for await (const rec of w.read('archive/', { types: 'trade', symbols: 'BTC-KRW',
                                             from: '2026-12-17T05:00Z', to: '2026-12-17T06:00Z' })) {
  console.log(rec.event_ts_us, rec.price, rec.base_qty, rec.side);
}
```

`read(paths, options?) → Records<CanonicalRecord>` (async iterable)

| 옵션 | 의미 |
|---|---|
| `types` | 레코드 타입 하나 또는 목록(`w.RECORD_TYPES`) |
| `symbols` | Canonical(`BTC-KRW`) 또는 거래소(`KRW-BTC`) 심볼 |
| `from`, `to` | 수신 시각 범위 |
| `limit` | 레코드 수 |
| `exchange`, `market` | 모든 입력에 적용할 라벨 |
| `threads`, `batch` | 미리 읽기와 배치 크기. 결과는 같음 |
| `raw` | JSON 줄을 `Buffer`로 돌려줌. CLI와 바이트 단위로 같음 |
| `includeBackfill` | REST 이력에서 복구한 체결도 돌려줌 |

- 소수는 문자열입니다. `recv_ts_ns`는 나노초가 `Number`의 정확한 범위를 넘기 때문에 `bigint`입니다.
  `JSON.stringify`는 bigint에서 예외를 던지므로, JSON 줄이 필요하면 `raw: true`나 replacer를 쓰세요.
- `records.summary()`는 지금까지 읽은 것의 `read --summary` 문서, `records.nextBatch(n)`은 레코드를 최대 `n`개
  돌려줍니다(네이티브 애드온일 때만).
- `sourceRow(path, n) → Promise<Buffer>`: `n`번 행(레코드의 `recv_seq`)의 원래 줄.

## 원본 행

`rows(paths, { symbols, from, to, member, grep, limit, mergeTs, noIndex, threads, batch })`는
`wsvault read --raw`처럼 원래 줄(`Buffer`)을 돌려주는 async iterable입니다. `rows.stats()`는 건너뛴 블록과
디코딩한 블록 수를 알려 줍니다.

## 아카이브

| 함수 | CLI |
|---|---|
| `pack(inputs, dest?, { level, append, copy, replace, inPlace, fast, groupBy, maxBundleSize, threads, catalog, canonical, exchange, market, stream, meta, adapter, codec, blockMib })` | `pack` |
| `unpack(archive, dest?, { members, from, to, threads })` | `unpack` |
| `verify(source)` | `verify` |
| `inspect(source, { members })` | `inspect FILE` |
| `scan(paths, { exchange, market, stream, symbols, types, from, to, cache, threads, members })` | `inspect --json` |
| `explain(source, { deep })` | `explain` |

모두 CLI의 JSON 보고서를 담은 promise를 돌려줍니다.

```js
await w.pack('hour.jsonl.zst', null, { level: 3 });
await w.pack('incoming', 'archive', { groupBy: 'day', append: true });
const hits = await w.scan('archive', { symbols: 'BTC-KRW', types: 'trade', from: '2026-12-17' });
await w.unpack('archive/upbit_spot_20261217_trade.wsvault', 'out', { members: 'T05' });
const { entries = [] } = await w.pack('incoming', 'archive', { groupBy: 'month', append: true });
for (const e of entries) console.log(e.source_path, e.source_sha256, e.bundle_path, e.status);
```

`pack`의 보고서(`PackReport`)는 입력 멤버마다 영수증 `entries: PackEntry[]`(`source_path`, `source_sha256`,
`source_size`, `source_chain`, `bundle_path`, `member_name`, `orig_sha256`, `orig_size`, `status`)를 담고,
`inspect(…, { members: true })`의 `members`는 `CatalogMember[]`(원천 증명 키 포함), `scan(…, { members: true })`는
파일마다 `member_list`를 줍니다. [원천 증명과 영수증](../guide/merging-and-migration.md#source-provenance) 참고.

`wsvault get`, `library`, `table`, `upgrade`에 해당하는 함수는 없습니다. `child_process`로 실행 파일을 부르세요. [자료 찾고
읽기](../guide/reading.md) 참고.
