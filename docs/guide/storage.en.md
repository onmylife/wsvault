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
| `places` | the places. `root` is a registered folder name, `google` says it is a Google Drive for desktop folder, `keep_gb` is the space left free, `buffer` the disk where Google Drive keeps files until they are sent |
| `default`, `venues` | the place of each exchange, and of those not named |

Register the places with `library add` first, so that `get` still finds the files. The Google Drive check reads what
Google Drive for desktop attaches to a file on Windows.

**What moves:** a part whose month already goes on in the next part, that is at level 4 and whose blocks were made by
the current recipes. The last part of a month moves five days after the month ended.

**Order:** the largest first. When one file fails the next is tried; after two failures the run stops.

1. The file is copied to the new place.
2. The bytes there are checked: a drive is read again and its SHA-256 compared; for Google Drive the MD5 that Google
   reports is compared, waiting up to an hour.
3. The catalog is changed to the new place first.
4. A note `….partNNN.moved.json` (place, hashes, members) is left at the old place and the original deleted.

Thanks to the note the part numbers go on, and a file sent again is recognised. **A program older than 0.8.0 stops at
such a month with `missing part`.** Update the program that appends first.

With a Hub, the place of each exchange can be set on its Storage & sync screen and followed with `--hub URL`. When the
Hub does not answer, the rules file is used as it is.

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

- The permission is `drive.file`: only files made by this program are visible to it.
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
