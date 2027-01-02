# 명령줄

`wsvault`에는 데이터·플랫폼·진단 명령이 있습니다. 아카이브 명령은 모든 컨테이너(첫 바이트로
구분하는 WSA1–WSA4)를 읽으며, 표준 출력으로 데이터를 쓰는 경우(`read`, `events`)가 아니면 JSON을 출력합니다.
폴더에 대한 `inspect`는 `--json`을 주지 않으면 표를 출력합니다.

| 명령 | 하는 일 |
|---|---|
| `pack` | 파일, 폴더, 아카이브 압축. 레벨 변경. 번들로 병합(`--append`, `--group-by`) |
| `unpack` | 원본 바이트 복원(번들은 멤버마다 파일 하나) |
| `read` | Canonical 스키마 레코드, `--raw`면 원래 행 |
| `verify` | 버리면서 복원해 모든 SHA-256 확인 |
| `inspect` | 아카이브나 폴더에 무엇이 있는지, 파일 끝만 읽고 알려 줌 |
| `release` | 프로그램 빌드에 서명하고 Hub에 올림 |
| `events`, `explain`, `diff` | 형식 개발용 진단 |

**시각**(`--from`, `--to`)은 epoch 초, 밀리초, 마이크로초 또는 UTC `YYYY-MM-DD[THH:MM[:SS]][Z]`입니다.
`--from`은 포함, `--to`는 제외이며, 수신 시각으로 고릅니다.

**스레드**(`-j N`): N과 관계없이 출력은 바이트 단위로 같습니다.

**종료 코드:** `0` 성공, `1` 오류(메시지는 stderr, `verify`는 파일 하나라도 실패하면 실패), `2` 사용법
오류(모르는 옵션, 인자 누락).

**보호 폴더:** `.wsvault-protect`라는 파일이 있는 폴더(와 그 아래)에는 출력하지 않으므로, 관리되는 사본에 실수로
쓰는 일이 없습니다.

## 번들 관리

`--max-bundle-size` 기본값 `4G`는 4 GiB입니다. 더 큰 번들은 `8G` 또는 `unlimited`를 지정합니다. 배치 경계에서 분할하며 블록 복사 시 멤버와 블록이 함께 끝나는 지점에서만 나눕니다. 실제 크기는 기준을 넘을 수 있습니다. 단일 출력은 `jan.wsvault`입니다. 첫 분할 시 `--append`는 저널을 남기고 `jan.part001.wsvault`로 이름을 바꾼 뒤 `jan.part002.wsvault`를 공개합니다. 중단되면 같은 명령을 다시 실행합니다. 이후에도 원래 이름을 지정하면 마지막 파트를 이어 쓰며 구형 `_part02`도 인식합니다. 999 이후에는 번호를 숫자로 정렬합니다.

새 폴더로 합치거나 재분할할 때 `-l`과 인코딩 옵션을 생략하면 독립된 WSA3/4 블록을 그대로 복사합니다. 검증과 목차 생성을 위해 복원하며 원본 멤버 해시와 출처 이력은 유지합니다. 스트림 간 참조가 있는 파일은 압축 단계를 명시해 다시 인코딩해야 합니다.

기본 `verify`는 전체를 검사합니다. `--last`는 지정한 실제 파일의 마지막 멤버를, `--member`는 정확히 일치하는 이름을 선택합니다. 푸터와 저장된 목차, 해당 블록과 멤버 SHA-256을 확인합니다. JSON의 `scope`, `members_verified`로 범위를 확인합니다. 메타데이터 비용은 목차 크기에 비례합니다. 부분 검증은 다른 블록과 파일 전체 해시를 검사하지 않으므로 원본 정리 전에는 전체 검증을 실행합니다.

```sh
wsvault pack jan.wsvault jan_part02.wsvault -o merged/jan.wsvault --max-bundle-size 4G
wsvault pack merged/jan.wsvault -o split/jan.wsvault --max-bundle-size 2G
wsvault verify split/jan.part002.wsvault --last --json
wsvault verify merged/jan.wsvault --member day01.data
wsvault verify merged/jan.wsvault
```

이 페이지는 `wsvault <command> --help`로 생성합니다(`scripts/docs_cli.py`). 아래 도움말은 프로그램이 출력하는
그대로(영어)입니다.

## 데이터 명령

### `pack`

```text
Compress JSONL, zstd, gzip, ZIP, tar.gz or WSVault inputs into a .wsvault archive.

One input of one file makes a plain archive; several make a bundle (each file a member, restored byte for byte by `unpack`). Folders are read recursively. An archive given alone is converted: with -l it is re-encoded at that level (--fast: only its lanes re-coded); without -l its blocks are kept and only labels and catalog are rewritten.

Usage: wsvault pack [OPTIONS] <INPUTS>...

Arguments:
  <INPUTS>...


Options:
  -o, --out <OUT>
          Output archive (with --group-by: output folder). Default for one file input: its name with .wsvault, next to it

  -l, --level <LEVEL>
          1 raw (stored as received: plain rows uncompressed, a .jsonl.zst input as the file it is, so nothing is compressed and `upgrade` packs it later), 2 fast, 3 edge (zstd 3), 4 archive (default), 5 cold (LZMA2 / brotli per lane)

      --append
          Add the inputs to an existing archive (-o, else the first input). Members of the same name and bytes are skipped; the same name with other bytes is an error. Without -l the blocks of an archive input are copied as they are (`upgrade` raises them later); other inputs are packed at level 4

      --copy
          With --append: write a new copy (verified, renamed) instead of appending in place. What the archive holds is packed again

      --replace
          With --append: replace members of the same name that have other bytes

      --in-place
          Replace the one archive input by the result (written to .tmp, verified, renamed)

      --fast
          Archive input with -l: re-code its lanes with the level's codec only (no re-parsing; larger than a full re-encode)

      --group-by <day|month|year>
          One archive per exchange, market, stream and period: {exchange}_{market}_{period}_{stream}.wsvault in -o

      --max-bundle-size <SIZE>
          Start a new part (.part001, .part002, ...) once an archive reaches this size. Use unlimited to disable size splitting

          [default: 4G]

  -j, --threads <THREADS>
          Encode up to N blocks at once (the archive is the same for any N). `auto` or `auto:N`: as many as the machine has to spare right now, up to N

          [default: 1]

      --catalog <CATALOG>
          Catalog: full (symbols and record kinds from the parsers) or basic (rows and receive times). Default: full; basic at level 1, which takes files in without parsing their rows (`upgrade` writes the full catalog later)

      --canonical
          Leave the source file name out of the metadata (same input, same bytes)

      --exchange <EXCHANGE>
          Exchange of the rows (e.g. binance, okx, bybit)

      --market <MARKET>
          Market: spot, perp, futures, or deriv (rows may name their own market)

      --stream <STREAM>
          Stream (e.g. trade, orderbook, ticker, raw)

      --meta <KEY=VALUE>
          Further metadata, KEY=VALUE (repeatable)

      --adapter <ADAPTER>
          Expert: adapter instead of the level's choice

      --codec <CODEC>
          Expert: codec instead of the level's choice (raw, zstd3, zstd19, zstd22, lzma2, lzma2_text, brotli, lzma2_brotli, cm)

      --block-mib <BLOCK_MIB>
          Expert: block size in MiB instead of the stream's default

      --keep-replies
          Collected websocket files: store the messages about the connection too (signs of life, answers to a subscription, refusals, greetings, status). Without this they are left out and the archive says how many; files that are not the collector's are never touched

      --keep-old-form
          Bitfinex files from before 2026-12-30 (rows carry a channel number): leave such a member in its old form, with its subscription answers. Without this its rows are written as the collector writes them now, the channel named in each row

      --keep-lists
          Leave the market lists the collector kept among the rows (answers of the exchange's REST address that names its markets) where they are. Without this `upgrade` moves them into an archive of their own beside the archive (`..._meta...`); `pack` writes one archive only and leaves them for `upgrade`

      --kinds
          Try other codings for each kind of mixed rows also below level 4 (levels 4 and 5 do): smaller files for about a third more time

      --json
          The report is JSON either way (with `entries`: one receipt per input member); the flag is accepted for scripts that ask for it

  -h, --help
          Print help (see a summary with '-h')
```

### `unpack`

```text
Restore an archive's original bytes (a bundle: one file per member into a folder)

Usage: wsvault unpack [OPTIONS] <ARCHIVE>

Arguments:
  <ARCHIVE>

Options:
      --allow-derived-mismatch  Keep an unverified single file only on a derived-amount block SHA mismatch. CRC, decoding and all other checks remain strict. Uses one thread
      --as-is                   Members taken in as they are (pack -l 1 of a .jsonl.zst): write the .zst files they came from, byte for byte (checked against the recorded SHA-256), instead of their rows. -o: folder
  -o, --out <OUT>               Output file (a bundle: folder). Default: the archive name without .wsvault
      --member <MEMBER>         Bundle members to restore: exact names or name parts (repeatable)
      --from <FROM>             Bundle members whose rows reach this receive time or later (epoch or YYYY-MM-DD[THH:MM])
      --to <TO>                 Bundle members with rows before this receive time
  -j, --threads <THREADS>       Decode up to N blocks in parallel (plain archives); `auto` or `auto:N` as for pack [default: 1]
  -h, --help                    Print help
```

### `read`

```text
Rows of archives, JSONL, zstd, gzip, ZIP or tar.gz files: Canonical Schema v1 records (trade, bbo, ticker, orderbook, derivative, candle, option_trade) with exact decimals, or the original lines with --raw

Usage: wsvault read [OPTIONS] <FILES>...

Arguments:
  <FILES>...

Options:
      --raw                      The original JSONL lines instead of records
  -t, --type <TYPES>             Record types (repeat or comma-separate): trade, bbo, ticker, orderbook, derivative, candle, option_trade
  -s, --symbol <SYMBOLS>         Symbols: canonical (BTC-KRW) or the exchange's (KRW-BTC); repeat or comma-separate
      --from <FROM>              Inclusive start of the receive time: epoch s/ms/us or YYYY-MM-DD[THH:MM[:SS]][Z] (UTC)
      --to <TO>                  Exclusive end
      --member <MEMBER>          Bundle members whose name contains this (--raw)
      --exchange <EXCHANGE>      Exchange of every input (default: the archive's labels or file name)
      --market <MARKET>          Market of every input: spot, perp, futures
      --limit <LIMIT>            Stop after this many records (rows with --raw)
  -j, --threads <THREADS>        Decode threads (read-ahead); output is the same for any N [default: 1]
      --summary                  Record and row counts per file as JSON instead of the records
      --source-row <SOURCE_ROW>  Print the original line of row N (0-based, the records' recv_seq) of one input
      --include-backfill         Also write trades recovered from REST history (is_backfill)
      --grep <GREP>              --raw: keep only lines containing this text
      --merge-ts                 --raw: merge the rows of all inputs by receive time
      --no-index                 --raw: decode every block (no index skipping)
      --stats                    --raw: skip / decode statistics as JSON on stderr
  -h, --help                     Print help
```

### `verify`

```text
Verify whole archives by default, or just one bundle member with --last or --member

Usage: wsvault verify [OPTIONS] <FILES>...

Arguments:
  <FILES>...

Options:
      --last               Check only the last bundle member, including the footer and any catalog
      --member <NAME>      Check only the bundle member with this exact name
      --json               Print JSON (also the default)
  -j, --threads <THREADS>  Decode up to N blocks in parallel; `auto` or `auto:N` as for pack [default: 1]
  -h, --help               Print help
```

### `inspect`

```text
What an archive or a folder holds: format, labels, members, symbols, record kinds, time range and coverage, read from the file ends without decoding. A folder (or several paths) gives a table per exchange, market and stream; filters pick files

Usage: wsvault inspect [OPTIONS] <PATHS>...

Arguments:
  <PATHS>...

Options:
      --json                 The scan as JSON (groups and every file's entry), also for one file. Without it one file gives its full detail (JSON) and folders a table
      --members              Also list members from the catalog (name, hashes, rows, source provenance): one archive in its detail, with --json every archive's as `member_list`
      --exchange <EXCHANGE>
      --market <MARKET>
      --stream <STREAM>
  -s, --symbol <SYMBOLS>     Files holding any of these symbols (needs a catalog)
  -t, --type <TYPES>         Files holding records of any of these types (needs a catalog)
      --from <FROM>          Files with rows at or after this receive time
      --to <TO>              Files with rows before this receive time
      --cache <CACHE>        Keep entries in this file between runs (outside protected folders); unchanged files are not opened again
  -j, --threads <THREADS>    Files read at once
  -h, --help                 Print help
```

### `catalog`

```text
Usage: catalog [OPTIONS] <COMMAND>

Commands:
  scan
  read            One kind of data of one exchange as Canonical Schema records, whatever file it sits in: collected archives and downloaded history alike. With --fetch, history the exchange offers and the catalog does not hold yet is downloaded first, then read
  query
  migrate
  backfill
  store-parts     Store the months whose download can no longer be finished, marked with the time they reach
  import-raw
  import-derived  Values taken out of another program's database, shaped like the exchange's pages (`{venue}_{market}_{YYYYMMDD}T000000Z_{kind}_{SYMBOL}.jsonl`): kept apart from downloads under `archives/derived_db/<source>/`, and read by `get` like them
  verify
  venues
  help            Print this message or the help of the given subcommand(s)

Options:
      --home <HOME>  The catalog's folder (default: WSVAULT_HOME, else the one `library use` chose, else .wsvault)
  -h, --help         Print help
  -V, --version      Print version
```

### `hub`

```text
Local control plane and embedded console

Usage: hub [OPTIONS] [COMMAND]

Commands:
  backup
  help    Print this message or the help of the given subcommand(s)

Options:
      --offline
      --home <HOME>  [default: .wsvault]
      --port <PORT>  [default: 8050]
  -h, --help         Print help
```

### `edge`

```text
Run an outbound market collector

Usage: edge [OPTIONS]

Options:
      --home <HOME>                      [default: .edge]
      --hub <HUB>                        [default: http://127.0.0.1:8050]
      --rotate-seconds <ROTATE_SECONDS>  [default: 3600]
      --node <NODE>                      [default: local]
  -h, --help                             Print help
```

### `agent`

```text
Usage: agent [OPTIONS]

Options:
      --settings <SETTINGS>  One agent for the whole computer: its settings file (TOML). The Hub chooses what it does; the other options are for the older way, one node for each role
      --home <HOME>          [default: .agent]
      --hub <HUB>            [default: http://127.0.0.1:8050]
      --node <NODE>
      --roles <ROLES>        [default: pull]
      --volume <VOLUME>
      --endpoint <ENDPOINT>
      --backfill <BACKFILL>
      --once
  -h, --help                 Print help
```

### `release`

```text
Sign a build and hand it to the Hub, from where the computers that know the public key are given it

Usage: release <COMMAND>

Commands:
  key     Make a key pair: the private half goes into a new file, the public half is printed
  sign    Sign a build; the note with the signature is written beside it (`<build>.release.json`)
  upload  Hand a signed build to the Hub, which checks the signature for itself
  verify  Check a build and the note beside it
  help    Print this message or the help of the given subcommand(s)

Options:
  -h, --help  Print help

Examples:
  wsvault release key ~/keys/wsvault-release
  wsvault release sign --key ~/keys/wsvault-release --version 0.8.0 ./wsvault
  wsvault release upload ./wsvault --hub http://127.0.0.1:8050
  wsvault release verify ./wsvault --public <64 hex digits>
```

## 진단

### `events`

```text
Diagnosis: market events of matching rows (trade / ticker price, qty, side; order-book best bid / ask) as TSV; --summary prints totals per kind

Usage: wsvault events [OPTIONS] <FILES>...

Arguments:
  <FILES>...

Options:
  -s, --symbol <SYMBOLS>
      --from <FROM>
      --to <TO>
      --member <MEMBER>    Bundle members whose name contains this
      --limit <LIMIT>
      --merge-ts
      --no-index
  -j, --threads <THREADS>  [default: 1]
      --summary
  -h, --help               Print help
```

### `explain`

```text
Diagnosis: where the bytes of an archive go (adapter, codec, ratio and lane groups per block)

Usage: wsvault explain [OPTIONS] <FILE>

Arguments:
  <FILE>

Options:
      --json
      --deep  Also split lane group 3 (fallback / sparse-correction / cross-stream lanes)
  -h, --help  Print help
```

### `diff`

```text
Diagnosis: compare two archives (ratio, adapter mix, fast-path rate, lane shares, field templates)

Usage: wsvault diff [OPTIONS] <A> <B>

Arguments:
  <A>
  <B>

Options:
      --json
      --sample <SAMPLE>  Rows sampled per member (or adapter) for the field-template comparison [default: 10000]
  -h, --help             Print help
```
