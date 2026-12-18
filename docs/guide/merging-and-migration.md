# Merging and migration

## Bundles

Several inputs make a **bundle**: each file is a member, restored byte for byte, and its rows are
in blocks of their own. A bundle holds one exchange and one market; streams may differ. Members
must end with a newline.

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
- A bundle that reaches `--max-bundle-size` (default `2G`) or 60,000 members continues in
  `_part02`, `_part03`, ….
- Inputs already in any part (same name and SHA-256) are skipped, so the command can run again
  as new hours arrive.
- Inputs may be JSONL, zstd JSONL or archives, including bundles. Outputs are sorted by member
  name.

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
older cannot read WSA4.

## Commands of 0.5

| 0.5 | 0.6.0 |
|---|---|
| `wrap`, `pack-v3`, `bundle` | `pack` |
| `restore`, `unpack-v3`, `unbundle` | `unpack` |
| `cat` | `read --raw` |
| `normalize` | `read` |
| `info`, `list`, `inspect-v3` | `inspect`, `inspect --members` |
| `verify-v3` | `verify` |
| `recode`, `repack-v3` | `pack ARCHIVE -l N [--fast]` |
| `remux` | `pack ARCHIVE -o NEW --exchange …` (no `-l`) |
| `upgrade`, `convert`, `upgrade-dir` | `pack … --in-place` or `pack DIR -o OUT --group-by …` |
| `search`, `index` | `inspect DIR` with filters (and `--cache`) |
