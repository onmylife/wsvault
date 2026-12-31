# Merging and migration

## Bundle operations

The default `--max-bundle-size 4G` means 4 GiB. Use `8G` or `unlimited` for larger bundles. This is a rollover threshold at batch boundaries. Block copy can cut only where a member and a block both end. A part can exceed the threshold. A single output is `jan.wsvault`. On the first split, `--append` journals the rename to `jan.part001.wsvault` and publishes `jan.part002.wsvault`. Retry the same command after an interruption. Use the original logical name for subsequent appends. Legacy `_part02` is recognized. Sort by numeric suffix beyond 999.

Omit `-l` and encoding overrides to copy independent WSA3/4 blocks when merging or splitting into a fresh directory, or when adding archives with `--append`. Blocks are decoded for checks and catalog generation. Original member hashes and source history stay intact. The report counts copied blocks as `blocks_copied`. Cross-stream references require explicit re-encoding.

`verify` checks the entire archive by default. `--last` selects the last member of the named physical bundle. `--member` takes an exact name. Both validate the footer and available catalog, selected blocks and member SHA-256. The JSON fields `scope` and `members_verified` identify coverage. Metadata scales with the directory. Unselected blocks and the whole-file digest are outside partial verification. Run a full check before retiring originals.

```sh
wsvault pack jan.wsvault jan_part02.wsvault -o merged/jan.wsvault --max-bundle-size 4G
wsvault pack merged/jan.wsvault -o split/jan.wsvault --max-bundle-size 2G
wsvault verify split/jan.part002.wsvault --last --json
wsvault verify merged/jan.wsvault --member day01.data
wsvault verify merged/jan.wsvault
```

## Compressed inputs

`pack` and `read` stream `.gz`, `.zip` and `.tar.gz` directly. ZIP and TAR use regular
`.jsonl` and `.data` entries in archive order. Each basename must be unique. Gzip uses the
header filename or drops `.gz`. `orig_sha256` covers the decompressed member. The shared
`source_sha256` and `source_size` describe the compressed input. TAR listing requires
another sequential pass. No decompressed input file is written to disk.

Folder grouping uses the date in each member name. A single container must fit one group.
Explicitly set `--exchange` for unlabelled names. A multi-member input uses one venue and market.

```sh
wsvault pack 2023-01-18_BTCUSDT_ob500.data.zip -l 4 -o bybit.wsvault
wsvault read BTC-USDT-L2orderbook-400lv-2023-01-01.tar.gz --summary
wsvault pack downloads/ --group-by month -o monthly/ -l 4
```

## Bundles

Several inputs make a **bundle**: each file is a member, restored byte for byte, and its rows are
in blocks of their own. A bundle holds one exchange and one market; streams may differ. Plain collector files must end with a newline. A .data or compressed member without a final newline ends its own block.

```sh
wsvault pack h00.jsonl h01.jsonl -o day.wsvault
wsvault unpack day.wsvault -o day/                 # every member
wsvault unpack day.wsvault -o day/ --member T01    # members whose name contains T01
wsvault unpack day.wsvault -o day/ --from 2026-12-17T03:00Z --to 2026-12-17T06:00Z
```

Only the blocks of the selected members are decoded.

## Appending

```sh
wsvault pack h02.jsonl -o day.wsvault --append
```

- A member already present with the same name and bytes is skipped; the same name with other
  bytes is an error unless `--replace` is given.
- New members always start a new block; old blocks are never rewritten.
- Without `-l`, the blocks of an archive input are copied as they are, at the level they have;
  `wsvault upgrade` raises them later. Other inputs are packed at level 4.
- **In place, with a journal:** the old catalog and footer at the end of the file are saved
  (bytes, offset, original length, SHA-256) to `ARCHIVE.append-journal` and synced before
  anything is written. The new blocks, catalog and footer follow; the file is synced, reopened
  and the new blocks verified; then the journal is deleted.
- **If a run is cut short**, the next `pack --append` on that archive writes the saved bytes back
  and truncates to the original length first, so the archive is what it was before. `verify`
  and `unpack` refuse an archive that still has a journal.
- `--copy`, `--replace`, a label change or an archive without a catalog write a verified copy
  and rename it over the archive instead.

## Grouping a folder

```sh
wsvault pack collector/ -o archive/ --group-by day --append
wsvault pack archive/ -o yearly/ --group-by year --append -l 5
```

- One bundle per exchange, market, stream and period: `{exchange}_{market}_{period}_{stream}.wsvault`
  (`period` is `YYYYMMDD`, `YYYYMM` or `YYYY`).
- A bundle that reaches `--max-bundle-size` (default `4G`) or 60,000 members continues in
  `.part002`, `.part003`, …. The footer at the end of a file is limited to 8 MiB, so with very many small files the
  next part begins earlier (at some 29,000 one-block members). One step adds at most 4,000 files.
- A collector's side files with lower-case `_meta_` in the name and `*.tmp` files are left out.
- Inputs already in any part (same name and SHA-256) are skipped, so the command can run again
  as new hours arrive.
- Inputs may be JSONL, zstd JSONL or archives, including bundles. Outputs are sorted by member
  name.

## Raising a whole folder: `upgrade` {#upgrade}

`upgrade` finds the archives in a folder that are below a level or were packed by an older method, and packs them again.

```sh
wsvault upgrade archive/ --dry-run --why      # only show what would be done, and why
wsvault upgrade archive/                      # to level 4, -j auto
wsvault upgrade archive/ -l 5 --seconds 3600  # start no archive after an hour
```

- **What is done again:** blocks below the level, and blocks never compared with what this program would try. Each
  block says by which method it was made. Members that are fine already are copied.
- **Checked before replacing.** A new file is written beside the old one, its members and hashes are compared, and only
  then does it take the place. If it is not smaller, the old one stays and is marked as compared.
- **Passed over:** files changed within 24 hours (`--settled-hours`), folders that begin with a dot, and bundles with
  several members without names.
- Run it again to go on. `--limit N` sets the number of archives.

When a new version brings a new method, older archives become candidates again. They can be read just as well if left
as they are.

## Writing archives again without connection messages: `clean-replies` {#clean-replies}

The original of collected data is the market's rows. Messages about the connection (pings, pongs, heartbeats, answers to
a subscription, refusals, greetings, status notices) are no part of it, and the collector does not store them now. This
command takes such rows out of archives collected earlier.

```sh
wsvault clean-replies bybit_spot_202612_live.part002.wsvault --dry-run
wsvault clean-replies D:\ws\gate -o E:\cleaned --report cleaned.jsonl -j 4
```

- The members, their names, order and levels stay, and no other row changes by a byte. Rows are told apart by the same
  rule the collector uses.
- The inputs are only read. A new archive is written under `-o`, decoded in full and compared member by member before it
  gets its name; on failure nothing is left. An archive without such rows is not written again.
- `--dry-run` only says what would go, by member and by shape. `--report` adds one line of JSON for each archive.
- `--bitfinex-names`: Bitfinex before 2026-12-30 (rows carry only a channel number) would lose the meaning of the numbers
  with the answers, so with this option the rows are written as the collector writes them now (`channel:symbol` in the
  envelope's `c`) and the answers and `hb` rows go. Without it such members are left as they are.
- `--drop-empty` allows leaving out a member that holds nothing but such messages; without it such an archive fails.
- A touched member is packed with today's encoder, so a file may shrink by more than the removed rows.

## Source provenance and receipts {#source-provenance}

While `pack` reads an input file, in that same single read, it computes the SHA-256 and size of the
**file's own bytes** (before decompression) and records them for every member that came from it.
This is separate from the hash of the restored rows (`sha256`, which `verify` checks).

| Member key | Meaning |
|---|---|
| `source_name` | the input file's name (no folders) |
| `source_sha256`, `source_size` | SHA-256 and size of the input file's own bytes |
| `source_chain` | the files before that input, oldest first: `[{name, sha256, size}]` |

- **Packing again carries the history.** When an archive is packed again (a higher level, merged
  into a monthly bundle), that archive file becomes the new `source_*` and the source recorded in
  it moves to the end of `source_chain`. For `.jsonl.zst` → L3 `.wsvault` → monthly L4 bundle,
  an L4 member's `source_*` is the L3 file and `source_chain[0]` the first `.jsonl.zst`.
- **Rewriting without a new input keeps it.** The archive's own members in `--append` (in
  place or `--copy`), a relabel (one archive, no level) and `--fast` (lanes re-coded only) leave
  what is recorded. A member replaced with `--replace` takes the new input's values.
- Archives without these keys (written by earlier 0.6.0 builds) read as before; no keys means no
  source was recorded. 0.5.1 and the WASI restorer do not read the catalog and are unaffected.
- WSA1 / WSA2 inputs are read once more for the hash, since the reader of those formats opens
  the file itself.

The JSON report of `pack` holds one receipt per input member in `entries` (`pack` always prints
JSON; `--json` is accepted). The same holds for one file, several inputs, folders, `--append`
and `--group-by` (with part roll-over). A relabel and `--fast` read no new input and have no
`entries`.

| Key | Meaning |
|---|---|
| `source_path` | the input file as given |
| `source_sha256`, `source_size`, `source_chain` | as above |
| `bundle_path` | the archive holding the member; after a roll-over the exact part (`....part002.wsvault`) |
| `member_name` | the member's name in the archive |
| `orig_sha256`, `orig_size` | SHA-256 and size of the member's rows (the bytes `unpack` restores) |
| `status` | `added`, `skipped` (the same rows are there already), `replaced` |

Checking before deleting the originals, without a separate journal:

```sh
wsvault pack incoming/ -o archive/ --group-by month --append --json > receipt.json
```

For each item of `entries`: (1) `source_sha256` and `source_size` equal the file to delete;
(2) `inspect --members` of `bundle_path` lists `member_name` with the same `sha256`
(= `orig_sha256`) and `source_sha256`; (3) `wsvault verify bundle_path` is `ok`. Then that file's
content (its rows) restores from the archive exactly. What restores is the rows
(`orig_sha256`), not the compressed file's bytes: `source_sha256` proves which file was read, not
that the compressed file can be recreated byte for byte.

`inspect FILE --members` shows the values per member; `inspect FOLDER --json --members` shows
them per archive as `member_list`.

## Older archives

Every command reads WSA1, WSA2, WSA3 and WSA4 archives. Archives written before 0.6.0 have no
catalog: `inspect` lists them by format, size and the hour in their name (`"catalog": false`),
and symbol or record-type filters count them as unknown.

```sh
wsvault pack old.wsvault -o new.wsvault           # add a catalog: blocks copied, nothing re-encoded
wsvault pack old.wsvault --in-place -l 4          # re-encode at the current level
wsvault pack old_hours/ -o archive/ --group-by day --append   # move into daily bundles
```

Readers of 0.5.1 and the WASI restorer read archives written by 0.6.0. Readers of 0.4.0 and
older cannot read WSA4. 0.7.0 and 0.8.0 added new methods; earlier versions may not read blocks written by them.

## Commands of 0.5

| 0.5 | Now |
|---|---|
| `pack-v3`, `bundle` | `pack` |
| `wrap` (WSV1 `.wsv` → WSA2 keeping its member list) | no direct counterpart; see [below](#wrap-and-wsv) |
| `restore`, `unpack-v3`, `unbundle` | `unpack` |
| `cat` | `read --raw` |
| `normalize` | `read` |
| `info`, `list`, `inspect-v3` | `inspect`, `inspect --members` |
| `verify-v3` | `verify` |
| `recode`, `repack-v3` | `pack ARCHIVE -l N [--fast]` |
| `remux` | `pack ARCHIVE -o NEW --exchange …` (no `-l`) |
| `upgrade`, `convert`, `upgrade-dir` | [`upgrade`](#upgrade) (0.8.0); `pack … --in-place` for one file |
| `search`, `index` | `inspect DIR` with filters (and `--cache`), or [`library find`](reading.md#folders) |

### `wrap` and `.wsv` {#wrap-and-wsv}

`wrap` in 0.5 put a WSV1 container (`.wsv`, a zstd stream holding several JSONL files) into a WSA2
file that kept its member list. 0.6.0 writes no WSA2, and `pack` **does not split a `.wsv` into its
members.**

| Input | Result of 0.6.0 `pack` |
|---|---|
| a `.wsv` file itself | taken as a zstd file by its first bytes and stored as **one member**: named after the file (`day.wsv`), holding the decompressed WSV1 container bytes. They are not JSONL, so `read` gives no records (catalog `parser_version` 0), and `unpack` returns the decompressed WSV1 bytes, not the `.wsv` file. |
| a folder with `.wsv` files | `.wsv` files are not picked as inputs (`.wsvault`, `.jsonl`, `.jsonl.zst`, `.data`, `.gz` and `.zip` are included). |
| a WSA2 (or WSA1) file written by `wrap` | each WSV1 member becomes a bundle member (a trailing `.zst` dropped from its name), restored and normalized row by row. |

To move a `.wsv` into a per-member bundle, give `pack` the WSA2 file you already have, or make one
from the `.wsv` with 0.5.1's `wrap` and pack that.
