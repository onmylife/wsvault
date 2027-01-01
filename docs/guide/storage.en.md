# Spreading storage over places

For when one disk cannot hold everything. `library shelve` moves finished months to another drive or to Google Drive,
and a collector whose disk fills up can send its pieces away by itself.

!!! warning "A moved file exists once"
    Both move, they do not copy: the file at the old place is deleted afterwards. If you need two copies, make the
    second one yourself.

## 1. Moving finished months: `library shelve`

```sh
wsvault library shelve rules.json --dry-run            # only show what would move
wsvault library shelve rules.json --max-gb 50          # at most 50 GB in one run
wsvault library shelve rules.json --only drive --brief # one place only, result on one line
```

The rules are a JSON file that says where each exchange is kept. An unknown key stops the run.

```json
{
  "from": "live",
  "sub": "ws_live",
  "places": {
    "disk": { "root": "archive-disk", "keep_gb": 100 },
    "drive": { "root": "google-drive", "google": true, "keep_gb": 100 }
  },
  "default": "drive",
  "venues": { "upbit": "disk", "binance": "disk" }
}
```

| Key | Meaning |
|---|---|
| `from` | the folder the months are taken from: not a path but its [registered name](reading.md#folders) |
| `sub` | where in that folder `<exchange>/<market>/` begins |
| `places` | the places. `root` is a registered folder name, `google` says it is a Google Drive for desktop folder, `keep_gb` is the space left free, `buffer` the disk where Google Drive keeps files until they are sent. A place that uploads to Google Drive directly: [`google_api`](#google-api) |
| `default`, `venues` | the place of each exchange, and of those not named |

Register the places with `library add` first, so that `get` still finds the files. The Google Drive check reads what
Google Drive for desktop attaches to a file on Windows.

**What moves:** a part whose month already goes on in the next part. A part that is not at level 4 yet, or whose blocks
were made by older recipes, moves as it is and is packed again later where it is kept (`not_packed_yet` in the result
counts such parts). With `"wait_packed": true` in the rules only fully packed parts move. The last part of a month moves five days after the month ended.

**Order:** the largest first. When one file fails the next is tried; after two failures the run stops.

1. The file is copied to the new place.
2. The bytes there are checked: a drive is read again and its SHA-256 compared; for Google Drive the MD5 that Google
   reports is compared, waiting up to an hour. A [place that uploads directly](#google-api) sends without a copy and
   compares at once.
3. The catalog is changed to the new place first.
4. A note `….partNNN.moved.json` (place, hashes, members) is left at the old place and the original deleted.

Thanks to the note the part numbers go on, and a file sent again is recognised. **A program older than 0.8.0 stops at
such a month with `missing part`.** Update the program that appends first.

With a Hub, the place of each exchange can be set on its Storage & sync screen and followed with `--hub URL`. When the
Hub does not answer, the rules file is used as it is.

### Sending to Google Drive directly: `google_api` {#google-api}

A move into a Google Drive for desktop folder first fills that app's own cache (usually on the system disk), and the
app uploads from there at its own pace. A place with `google_api` reads the file where it lies and uploads it to
Google Drive itself. No copy is made on this computer.

```json
"drive": { "root": "google-drive", "google_api": true, "folder": "wsvault-parts", "keep_gb": 100 }
```

| Key | Meaning |
|---|---|
| `google_api` | `true`: upload to Google Drive directly. Not together with `google` or `buffer`. |
| `folder` | the folder, from the top of the Drive (`a` or `a/b`). Files go to `<exchange>/<market>/<file>` under it. It is made when missing. |
| `root` | the registered name of the folder under which **Google Drive for desktop shows that `folder`**. Used for reading only: uploads work when it is not connected, and when it is not registered yet. |
| `keep_gb` | the space left free in the Drive. Not looked at for a Drive without a limit. |
| `node` | when the login is not in the environment: the name under which the Hub keeps it |

**The login** is the one made in [Connecting Google Drive](#google-drive). It is not written into a file.

- Three environment variables: `WSVAULT_GDRIVE_CLIENT_ID`, `WSVAULT_GDRIVE_CLIENT_SECRET`,
  `WSVAULT_GDRIVE_REFRESH_TOKEN`. All three are needed.
- Without them the Hub is asked. That takes `node` in the rules, `--hub URL`, and that name's token
  (`WSVAULT_EDGE_TOKEN`).
- The values never appear in output or in error texts.

**How a file is sent and checked.**

1. The name is looked up in the folder first. A file of the same size and MD5 counts as already sent and is not sent
   again. A file of the same name with other contents is a failure for this file and **is never replaced**: a person
   has to look at it in the Drive.
2. The file is uploaded in pieces of 32 MiB. Its MD5 and SHA-256 are computed while it is read.
3. After the last piece Google is asked anew for the file's MD5 and size. Only when both equal what was read is the
   note written and the original deleted. Otherwise the original stays.

- **An upload that is cut goes on.** Without an answer, or when Google is busy (5xx, 429), the request is repeated up
  to six times, waiting 2 seconds and then twice as long each time; before anything is sent again Google is asked how
  much it holds. When the run dies, the next run goes on with the same upload (uploads in progress are written to
  `uploads/` in the catalog's folder; Google remembers one for a week). When the file changed in between, it is sent
  from the start. A file appears in the Drive only when it is whole, so no half file is left there.
- **A refusal by Google (403) ends the run.** Google Drive lets one account upload 750 GB a day
  ([limits](https://support.google.com/a/answer/172541)). Trying again does not help against a limit or a missing
  permission, so the files that are left are not tried and `stopped` in the result holds Google's reason. A 403 that
  says requests come too fast is waited out as above, and ends the run when it stays. The next run goes on.
- `--max-gb` bounds one run as before.

**This login sees only what it made.** The permission is `drive.file`: folders and files made by a person, or put
there through Google Drive for desktop, are invisible to it, by name and by id. So:

- `folder` is made by this program. If you write the name of a folder that exists, the files do not go into it:
  **a second folder of the same name appears.** Write a new name.
- There is no way to upload into an existing folder by its id. This permission cannot open that folder.
- Parts that went to the Drive through Google Drive for desktop earlier are not recognised this way. Their notes
  already say they were moved, so they are not sent again.

**Reading.** What was uploaded is an ordinary file of the Drive, so Google Drive for desktop shows it too.

- After the first run, register the `folder` as Google Drive for desktop shows it with `library add`, and write that
  name as `root`. From then on a move points the catalog at that path and `get` reads from it. A file that was just
  uploaded may take a while to appear in the app; until then `get` answers that it is in the catalog but not there.
- A part moved while `root` is not registered leaves the catalog, and its note gives the place as
  `gdrive:/<folder>/…`. Register the folder and run `library sync`, and it is listed again.
- Without Google Drive for desktop, download a part by its note. The file is kept only when its size, MD5 and SHA-256
  equal the note's.

```sh
wsvault google get okx_spot_202612_live.part001.moved.json --out restored/
```

## 2. Joining small files: `library gather`

Candles taken by `backfill` lie in one file per symbol and month. With many symbols that becomes hundreds of thousands
of files of a few KB. `library gather` joins the files of each finished month into one per exchange, market and candle
length, with every symbol as a member of its own.

```sh
wsvault library gather --dry-run          # only count what is left
wsvault library gather --venue upbit      # one exchange only
wsvault library gather --minutes 45       # begin no further month after 45 minutes
wsvault library gather --years            # join the month files of finished years into larger ones
wsvault library gather --years --max-gb 8 # the largest file to make (default 4 GB)
```

**With many month files, `--years` joins further.** Only years before the current one are touched, and the largest unit
whose file stays within `--max-gb` is chosen.

| What fits | The file made | Example name |
|---|---|---|
| Several years | years in a row as one file | `binance_spot_2017-2020_candle_1m.wsvault` |
| One year | that year as one file | `binance_spot_2021_candle_1m.wsvault` |
| A half | the year in two | `binance_spot_2022H1_candle_1m.wsvault` |
| A quarter | the half in two | `binance_spot_2023Q3_candle_1m.wsvault` |
| Not even a quarter | the month files stay | `binance_spot_202405_candle_1m.wsvault` |

Where there are very many members, as with daily candles of thousands of symbols, a smaller unit is chosen although
the bytes would fit: the list of blocks and members of one file has a limit too.

**Daily candles shrink to less than half.** A month of daily candles is some thirty rows, so one member's entry in the
file's list (about 250 bytes) weighs as much as its rows. Where a block holds less than 256 KB of rows on average, `--years`
writes the members anew, several to a block, and the months of a symbol's CSV that follow each other as one member. The bytes of the downloaded CSV files stay as they
are, one month after the other, and the name tells the first and the last month
(`…_20250101T000000Z-20251201T000000Z_candle_1d_BTCUSDT.csv.data`). The SHA-256 of the whole replaces those of the
single months. Binance spot, daily, nine years: 155 MB became 70 MB, and one symbol is read as fast as before.
Daily candles of other exchanges (JSON lines) and hourly candles are written anew by the same rule; a JSON member keeps
its name and bytes. Kraken spot, daily, thirteen years: 217 MB became 126 MB; Binance perpetuals, hourly, six years:
240 MB became 226 MB. Candles of 5 minutes and 1 minute have large blocks and are copied as they are.
Where a candle was downloaded twice with the same values, `get` keeps the copy it reads last. After a join `sub_idx` and
`recv_seq` of such a row (its place in the downloaded reply) may differ; the candle's values do not.

Run `gather` first to make the month files, then `gather --years`. A month taken later goes into its file at the next
run, and a file of several years takes the next year while that fits.

- **Reading stays the same.** `get` decodes only the blocks of the symbol asked for. `recv_seq` of a record is the
  number of the row in its file, so it changes; every other value is the same.
- **Blocks are carried over, not compressed again.** What is saved is the header and index each file had: the smaller
  the files, as with daily candles, the more.
- **A small file is deleted only after a check:** the new file was decoded in full, every member has the same SHA-256
  and the catalog points to the new file. If the run is cut short, run it again; it goes on with what is left.
- The current month is left alone. A symbol downloaded later is added to the same file by the next run.

## 3. A collector that sends by itself

Normally [the storage PC fetches from the collector](../integration/hub.md). When that PC is off or behind and the
collector's disk fills up, the collector sends pieces away itself. The values are on the Hub's Storage & sync screen.

| Value | Default | Meaning |
|---|---|---|
| start | 60% of the disk | pieces go to the first place. If it fails it rests for 10 minutes and the other one is used. |
| both | 80% of the disk | both places are used at once |
| first place | Google Drive | Google Drive or object storage |
| limit of object storage | 300 GB | nothing more is sent while this much is waiting |

- **Google Drive is for good.** Only exchanges whose place is Google Drive are sent. Above 92% of the disk every
  exchange is, so that collecting does not stop.
- **Object storage is a waiting room.** Once the storage PC has fetched, checked and merged a piece, the object is
  overwritten with zero bytes.
- The collector deletes a piece only when the receiver reported the same MD5 and the Hub has it on record. Pieces the
  storage PC has or is fetching are not sent.
- Checked in tests. There is no record yet of it running during live collection past the disk threshold (2026-12-29).

## 3. Connecting Google Drive {#google-drive}

Use an app in Google's **Personal mode**. Only the account that made it can use it, but it needs no app verification,
domain or test users and does not expire after 7 days
([user types](https://support.google.com/cloud/answer/15549945),
[personal mode](https://support.google.com/cloud/answer/15544987)). A project made as External cannot be changed to
Personal; make a new one.

1. Open <https://console.cloud.google.com/auth/overview/personal> with the Google account that will hold the data.
2. Use a new project and choose **Desktop app** as **Application type**.
3. Read the terms and, if you agree, press **Continue**, then **Download JSON**. The file with the secret can be
   downloaded only this once.
4. Enable the Google Drive API for the same project at
   <https://console.cloud.google.com/apis/enableflow;apiid=drive.googleapis.com>.
5. Sign in on a PC with a browser:

```sh
wsvault google login client.json --hub "$HUB_URL" --node station
```

It ends by printing the used and total space of the drive.

- The permission is `drive.file`: only files and folders made by this program are visible to it.
- `library shelve` uses the same login for [direct uploads](#google-api). A collector sends the same way: in pieces
  that can be gone on with, and with the MD5 asked anew at the end.
- The login is kept only in the Hub's database, encrypted. The JSON may be deleted once connected.
- To disconnect, remove the app in the security settings of the Google account. It lapses when unused for 6 months
  ([token expiry](https://developers.google.com/identity/protocols/oauth2)).

| Where it stops | What to do |
|---|---|
| `client_user_mismatch` | not the account that made the app; sign in with that one |
| it asks for a domain or privacy policy | the type is External or Web application; start again from step 1 |
| `Google, space: 403` | the Drive API is off or enabled in another project |
| `not a client file of the type Desktop app` | the type is not Desktop app |

## 4. Connecting object storage

Put a pre-authenticated address of the bucket into the Hub's settings. Make one that can read and write objects but
not list them.

- **The address is itself the key.** Keep it out of screens, logs and repositories. The Hub stores it encrypted.
- No account key is kept on the collector.
- When it expires, sending and fetching both stop. Replace it in time: the date cannot be extended later, but the
  address can be deleted at any moment to block it
  ([Oracle documentation](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usingpreauthenticatedrequests.htm)).
