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

## Collected files are stored without connection messages {#connection-messages}

Since 0.8.0 `pack` and `upgrade` **leave the messages about the connection out of files the collector wrote from a
websocket, without being asked.** The original of collected data is the market's rows; connection messages are no part of
it.

- **What is left out:** pings, pongs, heartbeats, answers to a subscription, refusals and error answers, greetings,
  status notices. They are told apart by the same rule that keeps the collector from storing them. A row the rule does
  not know stays, and every row that stays keeps its bytes and its place.
- **It is said.** `pack` states on standard error and in its JSON (`cleaned`) how many rows it left out.
- **It is recorded in the archive.** The catalog keeps a `content` record for each member. A block's stamp says how rows
  were encoded; this record says which rows are there. Its `replies` entry holds the revision of the rule (`rev`, and
  `venue_rev` for the rules of that exchange alone), how many rows went and of what kind (`removed`, `kinds`), the rows as
  given (`given`: SHA-256, bytes, rows) and as stored (`stored`). A member with nothing to leave out gets the record too,
  with `removed: 0`: it was read and is as it was given, and that is what spares `upgrade` another reading.
  **What is due is decided by `content.id` alone.** Like a block's recipe stamp it is one short value (16 hex digits)
  for the steps that were done and the revision of each, options that kept something included; what a value means is
  written in one table of the program. A value the program does not know makes every step due. The rest (`removed`,
  `given`, `stored`, ...) is the member's history and is not read to decide. The archive's
  `orig_sha256` and `verify` are about the stored rows. `source_sha256` is the hash of the input file itself, as before.
- **With no such row** nothing is said, and every block is byte for byte the block `--keep-replies` makes. Only this
  record in the catalog differs.
- **To keep everything** give `--keep-replies`: every row is stored as given, and the record says it was kept so
  (`kept: true`). A member stored this way is left alone by a later `pack` or `upgrade` as well; `clean-replies` takes its
  connection messages out when asked.
- **Archives made earlier stay as they are** until they are packed or upgraded again, or `clean-replies` is run on them.

```sh
wsvault pack bybit_spot_20261230T010000Z_live.jsonl.zst -l 4      # stored without connection messages
wsvault pack bybit_spot_20261230T010000Z_live.jsonl.zst -l 4 --keep-replies
wsvault upgrade archive/ --dry-run                                  # only show what would be done
```

**Only collected files are touched.** Downloaded candles, archives an exchange publishes, tables and files of unknown
origin lose no row, and nothing is said about them. Whether a file is collected is decided as follows; when anything
fails, it is left alone.

1. An archive whose label carries a `provenance` other than `ws_live` is not collected data (the same goes for a value
   given with `pack --meta provenance=...`).
2. The first row of the file, and of each member, must read whole as one of the collector's two envelopes
   (`{"r":..,"us":..,"v":..,"c":..,"m":..}` or `{"p":..,"s":..,"t":..,"v":..}`), and its `v` must be an exchange the
   collector or a parser knows. A file name or `--exchange` alone does not make a file a collected one.
3. Inside such a file, a row in neither envelope and a row whose envelope does not read whole stay.

**Where it is not done.** Level 1 (`pack -l 1`) stores what it is given. Work that moves blocks as they are (merging or
appending archives without a level, `--fast`, `--in-place`) and WSA1 / WSA2 inputs do not read rows, so nothing is left
out there. `upgrade` takes care of such archives later.

**In `upgrade`** the ends of a file say all that is due: the blocks' stamps tell the level and the method, the
catalog's `content.id` tells what was done to the rows.

- **No archive is read or written again only to tidy its rows.** What is due for the rows (leaving connection messages
  out, writing old Bitfinex rows anew, moving market lists) is done in an archive that is packed again anyway, in that
  one pass. The new file is written beside the old one, each member's remaining rows are compared by count and hash,
  it is decoded in full, and only then does it take the archive's place. No file is replaced twice.
- **The order.** Archives in the old containers (WSA1, WSA2, WSA3) first of all, then the lowest level (1, 2, 3, ...), then
  archives packed by an older method; in each group the
  largest file first. Before it starts, `upgrade` states each group by count and bytes, the old containers by WSA1, WSA2
  and WSA3 apart (`--dry-run` stops there;
  `--why` gives the reasons by file). `--limit` and `--seconds` take from the front of that order.
- **No archive stays in an old container.** Every WSA1, WSA2 and WSA3 archive is written as the present container
  (WSA4, with labels and a catalog). The new file is decoded in full and compared with the old one, what is due for
  the rows (connection messages, old Bitfinex rows, market lists) is done before anything is put in place, and one
  file takes the old one's place once.
    - **WSA3:** blocks that are at the level with nothing more to try **are not encoded again; they go over as they
      are** (the same header and bytes). Only blocks below the level are encoded again, as in any raise. Blocks
      chosen by hand go over as they are too. A WSA3 archive packed by an older method (its stamps are old, or it
      has none) is written whole at the level asked for, as any such archive is, and its blocks go over as they are
      only where that is no smaller. Where those blocks do not say their level, rows cannot be left out of them: the
      rows stay and the result says so in `rows_not_seen_to`. Either way the container becomes WSA4.
    - **WSA1, WSA2:** the members keep their names and order, are packed at the level asked for and compared by hash.
      The new file takes the old one's place when it is smaller, or larger by no more than what the present
      container adds (labels, catalog, its two ends): that is, when its blocks alone are no larger than the old file.
      An archive of hundreds of very small members can grow as a file while its blocks shrink: the list that names
      every member with its hash is larger than the packed rows (512 members with 1.5 MB of rows: 92 KB of blocks,
      147 KB of list and catalog).
    - Only a WSA1 / WSA2 archive whose rows themselves came out larger stays. It is noted once among the
      [rows to look at](#unknown-rows) as `old_container_grew` (path, old and new size, and for every block written
      its adapter, codec and size), and is not tried again until what this program tries when it packs has changed.
    - A WSA1 / WSA2 archive whose several members cannot keep their names (nameless, or two of one name) is left and
      reported too.
- An archive at the level, packed by the present method, that carries no `content.id` is **left as it is.** Only their
  number and bytes are reported (counted from the files' ends).
- To tidy those now as well, give `upgrade --content <paths>`. Each is read through once: if it holds such rows, those
  members are written again at their own level; if not, its blocks are copied as they are into a file whose catalog
  carries the record (every block is compared with the original, header and bytes), and that file takes its place. An
  archive that carries the record is not read again. For named files there is also `clean-replies`.

Archives that are not collected data, members stored with `--keep-replies` and blocks whose method was chosen by hand
are left alone. Archives with level 5 (codec 9) blocks take long to read: at the level they are not read for this alone,
their number is reported, and `clean-replies` does them when asked. An old archive without a catalog has nowhere to keep
the record and is left out of this work. WSA1 and WSA2 files become the present format when raised and are read at the
next run.

When the rule changes (a new revision), the `content.id` of recorded archives is an old one. The same holds then: the
rows are seen to when the archive is packed again, or when `--content` asks. A revision that changes the rules of one
exchange concerns only that exchange's archives.

The hub's raising (its idle `upgrade` and the data screen's compress) works the same way and in the same order (a
closed part first, then the lowest level, then an older method, the largest file first). The hub never tidies rows on
its own.

**Old Bitfinex.** Bitfinex files from before 2026-12-30 carry only a channel number in their rows; what a number means
is said only in the answers to the subscriptions. Such a member is written as the collector writes it now
(`channel:symbol` in the envelope's `c`) and its answers and `hb` rows go.

When one connection runs over several hourly files, the answers are in the first hour only. **A later hour of the same
connection** takes over the names the member before it ended with and is written anew with it. "The same connection"
is told as the reader tells it: the names differ only in the hour (equal up to and including `..._run-…`), the hour is
later, and the file is the next member of the same archive or the next input of the same `pack`. Where a connection
opens anew inside a member (its greeting), its numbers mean only what answers after that name; nothing is guessed
across a reconnect. The record of a member written anew (`bitfinex_form.channels`) keeps the names it ended with.

A later hour that comes alone, without its first hour, has numbers nobody in sight names: it stays **whole in its old
form** and is noted among the [rows to look at](#unknown-rows) as `bitfinex_channel_unknown`; given again together with
its first hour it is written anew. Apart from that, if a numbered row has no answer, or a single
row is not one the old collector wrote, the member stays **whole in its old form** and the reason is said; no member is
converted by half. `--keep-old-form` leaves such members in the old form, answers and all, and the record (`bitfinex_form`) says they were
kept so, so they are not asked again.

### Market lists are kept apart {#market-lists}

The collector wrote the market list it read from the exchange's REST address into the same file as the market's rows
(rows with `"c":"rest_meta"`: usually the first row of a file and one every six hours; one row can be several MB). They
did not come over the websocket, so they do not stay in the archive of market rows: they **move into an archive of
market lists beside it.**

```text
bybit_spot_202612_live.wsvault          market rows
bybit_spot_202612_meta.wsvault    market lists (stream label meta; the same exchange and market labels)
```

- `upgrade` (in an archive it packs again, or with `--content`) and `clean-replies` move them. The rows go as they are, byte for byte and in their order, member by member
  (a member's name changes only in its stream word, to `meta`). They are read like any archive:
  `wsvault read --raw bybit_spot_202612_meta.wsvault`. One row is
  `{"r":ms received,"us":µs received,"v":"exchange","c":"rest_meta","m":{"url":address,"sha256":hash of the bytes as they came,"body":answer}}`.
- Before anything is replaced both archives are decoded in full. For every member, rows given = rows that stay + rows
  left out + rows moved, and the rows that stay and the rows that moved must have the SHA-256 the first reading
  measured. If the archive of lists cannot be written, nothing changes. The archive of lists is put in place first, then
  the archive of market rows; if a run ends between the two, both hold the lists, and the next run checks that they are
  the same rows and finishes.
- An archive of lists that is there already keeps its members, blocks and all, and gets the new ones after them. A
  member of the same name with other rows stops the run, and nothing changes.
- The member's `content` record gets `lists_out`: `{rev, moved, bytes, sha256, to}`, or `{rev, moved: 0}` for a member
  without lists.
- **To leave them where they are** give `--keep-lists`: the record says `kept: true` and the member is not asked again.
- `pack` writes one archive, so it does not move lists. A member that holds any is stored with this step not done;
  they move when that archive is packed again, or by `upgrade --content` or `clean-replies` (`--why` shows
  `content_due: ["lists_out"]`). A member without lists is
  recorded by `pack` at once.
- An old Bitfinex member left whole in its old form, and a member stored with `--keep-replies`, keep their lists too.
- An archive of market lists is itself neither read for this nor changed.

Other rows the collector reads over REST (Bitso's book snapshots `rest_snap`, LBank's trades `rest_trades`) are market
data and are not moved.

### Rows to look at {#unknown-rows}

A row that fits nowhere **is stored as it is** and noted, so that it can be looked at later.

| Why | Meaning |
|---|---|
| `no_envelope` | a row of a collected file that is in neither of the collector's envelopes |
| `envelope_not_whole` | begins as the envelope does and looks like a connection message, but does not read whole |
| `bitfinex_channel_unknown` | an old Bitfinex row whose channel number nothing in sight names: the first hour of its connection is stored elsewhere (its member stays in the old form; given together with that hour it is written anew) |
| `old_container_grew` | not a row but a file: an archive in an old container (WSA1, WSA2) whose rows came out larger in the present one. The old file stays; the sample lists the blocks that were written, with adapter, codec and size |
| `bitfinex_old_form` | an old Bitfinex row that could not be written in the present form (its member stays in the old one) |
| `looks_like_reply` | a short message that calls itself an answer, an error or a heartbeat and that the rule does not know (it stayed) |

Rows of one kind collapse: with the same exchange, market, reason and make (a short hash of the message's names and
types) only the count grows, with the first and last time seen, the file names (no folders) and three sample rows (2,000
bytes each at most). Every sample is **a row that was stored**; a connection message that was left out is never a sample.
Samples of `looks_like_reply` may carry an address or the number of a connection, so every digit in them is masked as 0.
Sixty kinds are kept; rows of further kinds are only counted.

```sh
wsvault library unknown-rows            # the list
wsvault library unknown-rows --clear    # empty it
```

The notes are kept in the catalog's folder (the one `library use` chose); without such a folder the rows are only counted.
A pull agent sends the notes of its folder to the hub with its regular report, and the hub console shows them under
"Rows to look at" on the storage screen. `--dry-run` notes nothing and shows them in its JSON only.

## Writing archives again without connection messages: `clean-replies` {#clean-replies}

The original of collected data is the market's rows. Messages about the connection (pings, pongs, heartbeats, answers to
a subscription, refusals, greetings, status notices) are no part of it, and the collector does not store them now.
`upgrade` takes such rows out of archives collected earlier while it raises them ([above](#connection-messages)); this
command does it without changing a level, into a place of its own. What counts as collected is decided as above.

```sh
wsvault clean-replies bybit_spot_202612_live.part002.wsvault --dry-run
wsvault clean-replies D:\ws\gate -o E:\cleaned --report cleaned.jsonl -j 4
```

- The members, their names, order and levels stay, and no other row changes by a byte. Rows are told apart by the same
  rule the collector uses.
- The inputs are only read. A new archive is written under `-o`, decoded in full and compared member by member before it
  gets its name; on failure nothing is left. An archive without such rows is not written again.
- `--dry-run` only says what would go, by member and by shape. `--report` adds one line of JSON for each archive.
- Bitfinex before 2026-12-30 (rows carry only a channel number) would lose the meaning of the numbers with the answers,
  so its rows are written as the collector writes them now (`channel:symbol` in the envelope's `c`) and the answers and
  `hb` rows go. A later hour of the same connection takes over the names of the member before it. A member with a single row that cannot be converted is left whole as it is. `--keep-old-form` leaves all
  such members as they are. (`--bitfinex-names`, which used to ask for the conversion, is still accepted and does nothing.)
- A member that was read gets the catalog's `content` record (this command reads members stored with `--keep-replies`
  too), and rows that fit nowhere are noted under
  [Rows to look at](#unknown-rows).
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
