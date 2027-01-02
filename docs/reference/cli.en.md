# Command line

`wsvault` provides archive, platform and diagnostic commands. Archive commands read every container
(WSA1–WSA4, told apart by their first bytes) and prints JSON on stdout unless it writes data there
(`read`, `events`); `inspect` of a folder prints a table unless `--json` is given.

| Command | Does |
|---|---|
| `pack` | compress files, folders or archives; change the level; merge into bundles (`--append`, `--group-by`) |
| `unpack` | restore the original bytes (a bundle: one file per member) |
| `read` | Canonical Schema records, or the original lines with `--raw` |
| `verify` | restore to nowhere and check every SHA-256 |
| `inspect` | what an archive or a folder holds, from the file ends |
| `release` | sign a build of the program and hand it to the Hub |
| `events`, `explain`, `diff` | diagnosis, for developing the format |

**Times** (`--from`, `--to`) are epoch seconds, milliseconds or microseconds, or
`YYYY-MM-DD[THH:MM[:SS]][Z]` in UTC; `--from` is inclusive and `--to` exclusive. They select by
receive time.

**Threads** (`-j N`): output is byte-identical for any N.

**Exit codes:** `0` success; `1` an error (the message is on stderr; `verify` fails when any file
fails); `2` a usage error (unknown option, missing argument).

**Protected folders:** output is refused inside any folder that contains a file named
`.wsvault-protect` (or under such a folder), so managed copies are never written to by accident.

## Bundle operations

The default `--max-bundle-size 4G` means 4 GiB. Use `8G` or `unlimited` for larger bundles. This is a rollover threshold at batch boundaries. Block copy can cut only where a member and a block both end. A part can exceed the threshold. A single output is `jan.wsvault`. On the first split, `--append` journals the rename to `jan.part001.wsvault` and publishes `jan.part002.wsvault`. Retry the same command after an interruption. Use the original logical name for subsequent appends. Legacy `_part02` is recognized. Sort by numeric suffix beyond 999.

Omit `-l` and encoding overrides to copy independent WSA3/4 blocks when merging or splitting into a fresh directory. Blocks are decoded for checks and catalog generation. Original member hashes and source history stay intact. Cross-stream references require explicit re-encoding.

`verify` checks the entire archive by default. `--last` selects the last member of the named physical bundle. `--member` takes an exact name. Both validate the footer and available catalog, selected blocks and member SHA-256. The JSON fields `scope` and `members_verified` identify coverage. Metadata scales with the directory. Unselected blocks and the whole-file digest are outside partial verification. Run a full check before retiring originals.

```sh
wsvault pack jan.wsvault jan_part02.wsvault -o merged/jan.wsvault --max-bundle-size 4G
wsvault pack merged/jan.wsvault -o split/jan.wsvault --max-bundle-size 2G
wsvault verify split/jan.part002.wsvault --last --json
wsvault verify merged/jan.wsvault --member day01.data
wsvault verify merged/jan.wsvault
```

This page is generated from `wsvault <command> --help` (`scripts/docs_cli.py`).

## Data commands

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

## Diagnosis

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
