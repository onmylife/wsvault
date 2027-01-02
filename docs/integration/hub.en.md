# Central Hub and direct Pull

Run a single Hub against one dedicated PostgreSQL database on the always-on host. The console listens on loopback port 8050. Use a local tunnel for administration. Only authenticated machine routes listen on the optional tailnet address. Never expose the plaintext HTTP service outside loopback or an encrypted tailnet.

## Provisioning

1. Create a dedicated database owned by the service role. Set `PGUSER`, `PGPASSWORD`, `PGDATABASE` and `PGPORT` (default 5432). PostgreSQL must accept TCP on IPv4 loopback. Start `wsvault hub --home vault --port 8050`. Embedded migrations install the tables. A session advisory lock rejects a second writer service.
2. Provide a random 32-byte key as 64 hex digits in `WSVAULT_MASTER_KEY` or a service-owned mode 0600 file named by `WSVAULT_MASTER_KEY_FILE`. Exchange credentials are AES-256-GCM ciphertext with a fresh nonce and node, venue and tier as associated data. Store credential fields as JSON. Keep the master key outside the database and separately backed up. For each node configure a distinct `WSVAULT_TOKEN_station` on the Hub and the same random value in `WSVAULT_EDGE_TOKEN` on station. Replace station with the chosen identifier.
3. Run `wsvault hub backup catalog.dump` with pg_dump in PATH and the same database environment. Supply a new path each day. Use a restricted directory and test pg_restore into an isolated database. The dump does not contain archive files or the master key.
4. Set `WSVAULT_TAILSCALE_IP` to the Hub tailnet address. Give only authorized agents access to the machine API and restrict the file endpoint to storage PCs. Set `WSVAULT_PULL_TOKEN` on the source and PC to a separate random transfer secret at least 32 characters long. Protect service environments from other users.

## Agent workflow

```sh
wsvault agent --roles collect,serve --node station --home spool --hub "$HUB_URL" --endpoint "$EDGE_URL"
wsvault agent --roles pull,backfill --node storage --home client --hub "$HUB_URL" --volume "$ARCHIVE_ROOT"
```

Use explicit HTTP URLs with a numeric loopback or tailnet IPv4 address and port. Reserve a distinct file port such as 8051. Use a dedicated empty spool. Pre-create each archive directory and repeat `--volume` for additional roots. Combine roles as needed. `--once` drains current work. The storage PC connects directly to the source and validates the byte count, SHA-256 and L3 archive. The Hub carries metadata only. WebSocket hints supplement polling and catch-up after downtime.

Under `Settings` choose the collector and exchange and set streams and connections, then switch it on under `Collect`. The destination of its storage rule is chosen under `Settings` too. Use level 4, month and immediate or an HH:MM UTC minute. The worker separates provenance and license, uses a 4 GiB soft threshold and .part001/.part002 names, verifies the last member, then reports its relative path and receipt. A pending receipt permits retry after a lost ACK. The rule of each venue decides when the collector deletes its files. With deleting (`roll`) on and the disk above the rule's `threshold` (default 85%), files confirmed as stored go, oldest first. A threshold of 0 deletes each file as soon as it is confirmed. Unconfirmed files are never deleted. Writes pause at 95%. Keep a second independent verified copy.

The storage PC copies the collector's blocks into the monthly bundle without packing them again. A fresh bundle therefore holds level 2 and 3 blocks and is somewhat larger. With `WSVAULT_UPGRADE=4` it is raised to level 4 when the PC is idle. Parts of these months end at 512 MiB, and closed parts are raised first.

| Environment variable | Meaning |
|---|---|
| `WSVAULT_PULL_JOBS` | pieces fetched at once, 1–8 (default 3) |
| `WSVAULT_UPGRADE`, `WSVAULT_UPGRADE_DIRS` | level to raise to when idle, and other folders to raise as well |
| `WSVAULT_PACE` | `auto` or `auto:N`: how much is done at once [follows the machine](../guide/compression-levels.md#threads) |

How a collector with a full disk sends pieces away itself, and how finished months are moved elsewhere, is in [Spreading storage over places](../guide/storage.md).

Past data an exchange publishes is [registered as a job](#download) under `Download` and fetched by agents with the `backfill` role. A local JSON request via `--backfill` takes venue, market, kind, symbol, start and end. Downloads use separate official archive and license directories.

## Screens {#screens}

| Menu | What it shows and does |
|---|---|
| Overview | what needs you and what is late; how much is missing and can be had; what is held of each asset class (crypto, bonds, currencies, ...); the exchanges being collected |
| Find data | **Held and missing**: for each exchange, market, quote currency (KRW, USDT, BTC) and kind, the coins held of those listed, first and last day, empty stretches between them, and whether they can be had. **Sizes and files**: size by year, files, packing levels. Also market data (notices, listings, yields, trends) and rows to look at |
| Download | the jobs at work, what is missing and can be had and how it is fetched (bulk files, REST API), what cannot be had and why |
| Collect | **Live**: what of which coins is growing now, and every exchange the collector knows, on or off, with its switch. **Move collection**: an exchange's collection to [another computer](#move). **At set times**: every [source](../guide/collector-spec.md#rest-sources) asked over REST, how often, its state and when it last came |
| Store | **What is where**: sizes by kind, place or exchange, where each exchange is kept, disks. **Moving**: which files go from where to where. **Packing**: choose what to pack at which level, and start |
| Work and settings | streams, connections, credentials and storage rule of an exchange; the works and the program of [each computer](#computers), and its hardware binding; the measuring of the [benchmark samples](../reference/samples.md), which can be paused and let go on |

The screens carry the name QuantBunker. The program, its commands and the file extension are still `wsvault`.

Every screen has an address (`#/data?venue=coinone`) that holds its filter and sort order, so a bookmark or a link opens the
same view. Old addresses lead to the new screens. A button that changes something on a server says what will change and
asks first.

The light theme is the default; the button at the top right switches to the dark one. Tables sort by a click on a column
header, and rows that open carry a chevron. The left menu shrinks to icons on a narrow window and opens from a button on
a narrower one.

### Switching collection on and off {#switch}

The switch on `Collect` says what changes on that node and what to expect in rows a second and bytes a day, judged from
when the exchange last ran there, and asks for confirmation. The collector takes the changed settings the next time it
asks the Hub and opens or closes the connections of that exchange only; until then the line says "waiting for the
collector". A reason given when switching off stays on the line. Streams and connections are chosen under `Settings`.
Live data of the time an exchange is off cannot be had later.

### Moving to another computer {#move}

With several collectors, an exchange can be moved from one computer to another. In `Move collection`, choose the
exchanges and the two computers; the screen first says what can be moved and what cannot, and why, and asks. Then:

1. The new computer opens the exchange too, with the streams, thinning, storage rule and key of the old one.
2. When all its connections are open and data arrives it is ready, and both collect for the time chosen (60 seconds
   unless changed, 30 to 600). If it stops being ready meanwhile, the time starts again.
3. The old computer closes. If the new one reconnected in the last ten seconds, this waits a little longer.
4. The new computer is watched for another minute.

- If anything goes wrong before the old computer closes, only the new one is switched off again and nothing has changed.
  The same when it is not ready within ten minutes.
- If the new computer receives nothing for over 30 seconds in the minute after, the old one is switched on again and
  the move is noted as having a gap.
- An exchange can be taken over from a computer that is no longer connected; that is noted as a gap. When such a
  computer returns, it gets the changed settings and closes the exchange.
- A computer takes part in one move at a time; several exchanges are moved in turn. A move can be cancelled until the
  old computer closes.
- Nothing is moved to a computer that is not connected or whose disk is 85% full or more.
- The pieces of both go into the same month file, whole. See [Overlapping rows](#overlap-rows).

### A computer's works and its program {#computers}

`Work and settings` → `Computers` has one row a computer, with its three works as switches: live collection, past data, and keeping
(gathering and packing). Switching one leaves the others running. A work the computer cannot do shows the reason instead of a switch.
Before live collection is switched off, the screen names the exchanges collected there and asks. What is missed meanwhile cannot be
fetched later; to go on collecting, [move them](#move) first.

`Replace the program` shows the version each computer runs and the newest one. Pick one or more computers and a version: the screen
says which computer goes from which version to which, and what pauses meanwhile, and asks. A change can be cancelled until it begins.
Going back to an older version is asked a second time. A computer that cannot be replaced from here shows the reason. Past changes
stay in the list below.

### One filter {#filter}

The same filter stands at the top of every screen. Type a word such as "upbit" and it offers what fits among exchanges,
markets, quote currencies, coins and kinds of data; what you pick stays as a tag. It goes along to the other screens, and
`Clear filter` removes it at once. A block that cannot follow a condition says so in one line (a list of files does not name
coins).

### Held and missing {#held}

`Find data` opens with a table grouped into live originals, trades, order books, candles (1 minute to 1 year), derivatives
and notices, indicators, economy. Groups fold, and a column header sorts inside each group.

- **In the strip** a full cell is a month held, a low one a month partly held, a hatched one an empty month. Blank is before
  the listing.
- **Days missing** are days the coin traded and nothing of it is held, summed over coins. Days the exchange said it has
  nothing for are left out.
- **Cannot be had** comes with the reason. Days gone by of data that is only sent live cannot be had again.
- A click on a line gives the same table by coin. Narrow it to those that miss days, tick coins and fetch: `Download` opens
  with those coins and the missing period filled in.

Notices, indicators and economic data have no known set of days, so the table says that gaps are not known.

Size by year under `Sizes and files` is written as a number; the dot beside it stands on a scale where each step is ten
times. Where a file holds several years its size is spread evenly over them, and how much is such an estimate is said
below. Data that is not of an exchange stands under a class only where its list carries a `label`; without one it is "Not
classified yet".

Broken and unplaced rows are shown only where there are any.

### Where the figures come from {#counted}

Sizes, rows, periods and places on `Find data` and `Overview` come from the catalog. Every file in each
[registered folder](../guide/reading.md) is counted once. A file that was moved or joined is counted in its new place after the
next `library sync`.

- **Files with the same content** count once. How many others there are, and their size, is said in the opened line.
- **Files whose rows are not counted yet** are named by number. `library report` reads the rows from the file ends, with the
  levels and original sizes.
- **Days before trading** are not taken for the first day. Where an exchange gives candles from before it traded (the past
  prices of the shares behind stock tokens), the first day of trading is shown with the mark "earlier values". The file stays
  as received.
- **Old lists.** A list another program made is believed for three days. An older one stands apart as "Old lists (date)" and is
  in no sum, until that program makes it anew.

Where the catalog is on another computer than the Hub, run this there as a scheduled job. The agent sends the result every ten
minutes.

```sh
wsvault library sync --brief
wsvault library report --out <agent home> --brief   # reads for --minutes (10) at most; the next run goes on
```

A folder the agent reports itself as a storage location is not counted again from the catalog.

**Size by month.** The size of a file that holds several months is shared out over them: by the number of days where the
catalog knows which days the members are of, else evenly over its period. That is a share and not a measurement, so
`month_bytes_estimated` of the item says how many bytes were shared out. A file of one month counts as it is.

### What is held and what is missing {#coverage}

`wsvault library coverage` sums up, for every exchange, market, kind and quote currency, what is held, what is missing and
what of that can be fetched. Run it as a scheduled job on the computer with the catalog; the agent sends the Hub only the
parts that changed. A Hub that works alone makes the summary from its own catalog.

```sh
wsvault library coverage --out <agent home> --brief
wsvault library coverage --out <agent home> --with <home of another catalog>   # its downloads and "nothing there" answers count too; only read
```

| Address | Answer |
|---|---|
| `GET /api/v1/catalog/coverage/sets` | one line an exchange, market, kind, quote currency and group |
| `GET /api/v1/catalog/coverage/symbols?venue=&market=&kind=&quote=&group=` | one line a symbol of such a line |

- **Group.** `history` is past data an exchange gave, `live` what was collected here, `table` the tables taken over from a
  database. The same days can stand in more than one, so groups are not added up.
- **Missing days** are days on which the symbol traded that are not held and for which the exchange never answered that it
  has nothing. Those it did answer so for are listed apart as `empty`. Today is not over and is not counted; weekly,
  monthly and yearly candles count up to the last one that has closed.
- **Whether it can be fetched** (`fetch`, `why_not`): `no_source` the exchange gives no past data of this kind,
  `before_source` and `after_source` outside the period it gives, `asked_empty` asked and not there, `live_only_forward`
  the past cannot be had, it only grows from now on, `not_listed_known` the trading period is not known.
- **Mixed files.** Live files that hold trades and order books together name their symbols once. A symbol named there counts
  as held for every kind in the file (`shared`), and sizes are shares by rows (`bytes_estimated`). Days of which less than
  23 hours were collected are counted in `part_days`. Files whose kinds have not been read yet stand in `unsorted`.
- **What is not known is `null`.** A line that has only files without symbol names has `held: null`.

The first run reads the tables taken over once and takes longer. Tables never change, so later runs use what was kept. The
summary may take 3 MB a file and 64 MB in all; above that the command stops and says so, it never cuts anything off.

### What is being moved {#moves}

`GET /api/v1/catalog/jobs/moves` answers in four parts: `now`, the pieces on their way; `waiting`, those whose turn has not
come (number and size by exchange, market and destination); `done`, the pieces that arrived last; and `away`, the month files
that went to their final place once the month was over. `library coverage` makes `away` from the notes `library shelve`
leaves: exchange, market, month, size, from where to where, when, and how the past runs went.

### Files on the move {#files-moving}

The `Moving` screen has four groups: **on the way now**, **waiting**, **month over, gone to its place**, and **arrived from the
collecting computer**. Each line says which exchange and market, which day or month, how large, from where to where, and when. For
what waits, the time is that of the piece that waited longest; it also says when the receiving computer is away. What went to its
place shows once the job that sends finished months away has run. Below, `Month files filling up` lists the files being filled now and
where each goes when its month is over.


### Downloading past data {#download}

1. Press `Fetch` in `Missing, and can be had` on `Download`, or come from `Find data`. The exchange, market, kind, the coins
   that miss days and their period are filled in. Everything the exchanges offer, with the request limits they state, is in
   the folded list at the bottom.
2. Check coins and period and press `Start the download`. Where a job may span only so many days, the latest of the missing
   ones are filled in first. Nodes and pace are under a fold. The preview says what is fetched where; the command each node
   will run opens there too.
   With several nodes the symbols are divided by name, so that no two fetch the same (`--shard`).
   The number of requests is for **each node**. Nodes that go out by one public address divide the limit of that address
   equally; there a new node begins 12 seconds after the others have confirmed a lower pace, so the limit is never passed.
   The number can be changed in the job's details while it runs; nothing is started again. Where a job together with other registered
   jobs would pass the limit of an address, the Hub refuses it. An exchange may count by something else than the address:
   lower the number if it refuses. A job that hands out its coins one after the other asks for more months side by side while the
   allowed pace is not reached (up to four times the number set, 32 at most), and takes the next coins that much earlier. A node that came to share an address after the job was made
   waits until the other's part is over. The Hub neither stores nor shows an address and says only which nodes share one.
   The address of a node connected through a relay cannot be known, and the form says so.
   With a day (the first of a month) in `Before this day`, the time before it is cut into stretches of three months. A
   node that has finished its own part takes the latest stretch nobody has. A stretch belongs to the node that began it,
   so no month is fetched by two nodes.
   With `How the nodes divide it` set to `one coin after the other`, the symbols are finished one by one in the order
   given. A coin is taken from its first trade to the last day, as many of its months side by side as `At once` says. When
   fewer are left, the next coin is begun so that the pace is used. A coin belongs to the node that began it. The screen
   shows the finished coins, those at work with their finished months, and the order of those waiting. A month
   takes its time, so the requests of the last ten seconds, the bytes a minute and the sum received are shown for each
   node. The closed line of every job shows its **speed and the time left**. Opened, it shows when the job is expected to end,
   the speed of each node, and how far each coin at work is, with its speed and its end. The speed is the mean of the last twenty
   minutes and is there about a minute after the start. For trades of LBank the nodes also look at eight moments of each
   coin that is waiting and estimate how many requests it needs, within the same pace; the end of the whole is told once
   fifty of them are known and gets better with each. For other data it follows from the files of a day or a month that
   are done. A node that has just begun, or waits for its turn on a busy computer, says "starting". Write the names as
   the exchange does (`BTC_USDT`); `wsvault catalog backfill --venue lbank --market spot --kind trade --list-symbols`
   lists all of them.
   With `How the nodes divide it` set to a month or three months at a time, the whole period is cut that way. Each node
   takes the latest free stretch with every symbol, so a faster node does more. Nodes can be added to a job of stretches or coins
   while it runs (`Add a node`) and taken out again (`Take out of the job`). The next node goes on with what the one
   that left had begun and does not fetch again what was finished.
3. The job is stored in the Hub. An agent with the `backfill` role asks for its part every 20 seconds or so, runs
   `wsvault catalog backfill` on its computer and reports every five seconds. It goes on after a restart of the Hub or
   the node. Ending the agent (on Linux and macOS with `kill` or a service stop) ends the program it runs as well; a month
   it had begun goes on at the next start.

| Button | What happens |
|---|---|
| Pause | the node ends the program at its next report; what was stored stays, and a month in progress goes on later |
| Resume | the paused parts wait to be taken again; only what is missing is fetched |
| Cancel | ends the job; files already downloaded are kept |
| Clear refusal | when an exchange refuses one node, all nodes of the job stop and do not start again by themselves; someone who has looked at the reason presses this |

A failure such as a lost connection is tried again after ten minutes, five times at most. The data goes to the node's
`WSVAULT_DOWNLOAD_HOME`, or else to the home `wsvault catalog` uses. Update the Hub before the agents. An older agent
does not know the question and takes no part: the job stays "queued" and the agent's other work is unchanged. A job with
a total pace or stretches is given only to versions that know them. A node at such a job stops by itself when it has not
reached the Hub for five minutes, and goes on once it does.

The details of a job show what each node received from the exchange, counted as it came, compressed; the few percent that
encryption and the line add are not in it.

### Gathering downloaded months on another computer {#carry}

Where the downloading computer has a small disk, another one can take the finished months, pack them at level 4 and have
them [moved to Google Drive](../guide/storage.md).

| Environment variable | Where | Meaning |
|---|---|---|
| `WSVAULT_CARRY_OFFER=lbank:spot:trade` | the computer that downloads | offers the finished months of this data (`exchange:market:kind`, several with commas); the agent needs `--endpoint` |
| `WSVAULT_CARRY_TO=<library folder>` | the computer that packs | learns from the Hub which nodes offer and takes their files; one program only may write to this folder |
| `WSVAULT_PULL_TOKEN` | both | the secret also used for collected pieces |

Both agents run with the `backfill` role. A second agent on a computer where a collector or puller already runs takes `WSVAULT_NODE_BESIDE=1`, a `--node` name and a `--home` of its own; otherwise the Hub takes one computer as one node only. If the packing computer downloads too, set `WSVAULT_CARRY_OFFER` there as well; it needs no `--endpoint` for that.

1. Files of months before the present one are offered ten minutes after they were written.
2. When 1 GB or 500 files of one month have come together they are packed into one new part, and after six hours in any
   case. Nothing is added to an existing part. Parts lie under `official_archive/<license>/<exchange>/<market>/`.
3. The new part is decoded in full and every member is compared with the hash of its original.
4. `library shelve` moves the part to Google Drive. In its rules `from` is this folder and `sub` is
   `official_archive/<license>`. Run it as a scheduled job.
5. Only when the note of the move says that Google Drive has the part is the downloader told. It reads its file again,
   deletes it only if it is the one that was taken, and writes a line in `carried.jsonl`. The days stay known in the
   catalog and are not downloaded again.

A file of the same name with other content is neither packed nor deleted; the agent's log says so. While the packing
computer is off the files pile up: with `Keep free on the disk` (`--free-gb`) the job begins no new month when less is
free, and goes on by itself once files have been taken. To keep more free on one computer, give its `WSVAULT_DOWNLOAD_FREE_GB` a number of GB: the larger of the two counts. The details of the job show how many files wait, and their size.

### Downloading by a phone's line {#tethering}

A laptop that shares its public address at home with another node can download too while it has another line, by USB
tethering or a hotspot. With Wi-Fi and USB tethering both on, **only the requests to the exchange** go by the phone; the
Hub, gathering files and Google Drive stay on Wi-Fi. For now this works on Windows nodes only.

In a job of stretches or coins, choose the node and tick `only by a line whose public address no other node has`. For a job that
is running, open its details, tick the same box and use `Add a node`. Such a node takes one stretch or coin at a time.

- **The Hub approves the line.** The node finds the public address of each network that has a gateway, and the Hub
  approves one whose address no other node of the job has. If the address of any other node is not known, nothing is
  downloaded and the screen says why.
- **Public addresses are asked outside.** Only in a job with such a node, every node of that job sends a small UDP
  question to `stun.cloudflare.com` (or `stun.l.google.com` if that does not answer) every two minutes. The Hub gets a
  hash and not the address. The key of the hash is made anew each time the Hub starts and is stored nowhere.
- **Rule out the line at home yourself.** The Hub compares public addresses only. When no other node of the job is at home,
  the Wi-Fi at home is "another line" too and is approved. To download by the phone alone, set
  `WSVAULT_APART_NOT_BY=<hardware address of the router at home>` on the node (`aa-bb-cc-dd-ee-ff`, several with commas).
  Lines through that router, by Wi-Fi or cable, are then not offered. If the value cannot be read, nothing is
  downloaded by any line. `arp -a` shows the address on the gateway's row.
- **Every request is checked.** Right before each one, retries and the list of markets included, the node compares the
  network (adapter, own address, gateway and its hardware address) with the approved one. If it differs or cannot be
  read, nothing is sent and the download pauses. The sockets are bound to that line's address as well: if the cable is
  pulled just after the check, the request fails and does not leave by another line. Such jobs use IPv4 only.
- **A cut is no failure.** It counts as no retry and is noted as no refusal. The state becomes "waiting for tethering",
  and the download goes on by itself from the last whole page when the line is back.
- When the node has sent nothing for a day, the stretch or coin it had begun is free again. The next node skips the months
  already finished, and the first one drops its unfinished months when it returns.
- The DNS question for the exchange's name may go by the computer's default line. It does not go to the exchange.

**If everything else goes by the phone too.** Windows often prefers a newly plugged network card to Wi-Fi. The program
does not change this setting; it only says so on the screen. Correct it once:

1. With tethering on, press `Win`+`R` and run `ncpa.cpl`.
2. Right-click the USB tethering card (usually "Remote NDIS based Internet Sharing Device") and open `Properties`.
3. `Internet Protocol Version 4 (TCP/IPv4)` → `Properties` → `Advanced`: clear `Automatic metric` and enter `500` as
   `Interface metric`.
4. Do the same for `Internet Protocol Version 6 (TCP/IPv6)`.

In an administrator's PowerShell: find the name with `Get-NetIPInterface`, then run
`Set-NetIPInterface -InterfaceAlias "Ethernet 3" -InterfaceMetric 500`. Another phone or USB port can appear as a new
card and needs the same again.

If new connections still go by the phone, Windows may be keeping simultaneous connections to a minimum. USB tethering
counts as a cable, and with a cable this feature does not use Wi-Fi for new connections. Set the group policy `Minimize
the number of simultaneous connections to the Internet or a Windows Domain` to `0` (allow simultaneous connections), and
switch tethering off and on. In the registry it is `fMinimizeConnections` (DWORD) `0` in
`HKLM\SOFTWARE\Policies\Microsoft\Windows\WcmSvc\GroupPolicy`. If only the phone has IPv6, also run
`Set-NetIPInterface -InterfaceAlias "Ethernet 3" -AddressFamily IPv6 -IgnoreDefaultRoutes Enabled`.

While the computer's default line is the phone (also when there is no Wi-Fi), [gathering files](#carry) rests and the
files wait. To gather anyway, set `WSVAULT_CARRY_BY_PHONE=1` on the packing computer.

### Packing and measuring

**The level summary on the packing view of `Store`** lists L1 to L5, then other codecs (zstd), the old format, and data
not packed yet. **Old format (level not recorded)** is data that is compressed but whose blocks carry no level number
(made before levels were recorded, or with a codec chosen by hand). Packing it again at level 4 or 5 gives it a number.

**Compressing from the screen.** The pack button on the row of an archive dataset under `Data` shows the dataset, its place, its size and
levels now and the target level (4 or 5), and asks for confirmation. The `pull` agent of the computer that holds the
place does the work one file at a time, by the same path as `wsvault upgrade`: the new file is written beside the old
one, decoded in full and compared with the original, and only then put in its place. A file already at the level, one
being written, and one changed within the last hour are passed over. On a place that is not connected, on a protected
folder of originals, and where the agent is an older one that does not know this work, the button is off and says why.

Several rows can be chosen at once. `POST /api/v1/catalog/jobs/compress/preview` with a selection changes nothing and answers
how many files and bytes would be packed and where, and why the others cannot be. The same message to `jobs/compress` starts it.

```json
{"level": 4, "select": {"venue": "upbit", "market": "spot", "kind": "trade", "from": "2026-12-01", "to": "2026-12-31"}}
```

Any one of the five fields of `select` is enough. Reasons: `level` (at that level already), `no_volume` (a list of files that
cannot be rewritten), `away` (not connected), `protected` (a folder of originals), `does_not_ask` (an agent that does not
know this work), `queued` (waiting already), `not_listed` (small files the report does not name), `too_many` (2,000 at a
time, the largest first).

**Market data** shows summaries, not the originals. Run `wsvault sources views --out <agent's home>` on the PC that
holds the data; the `pull` agent with that home sends them to the Hub every ten minutes, at most 900 KB a screen and
7 MB in all. Each summary says when every source was last received, so missing data is shown with its reason. Update the
Hub before the agent: an older Hub refuses this message. How the data is collected: [Collector
spec](../guide/collector-spec.md#rest-sources).

**Packing by conditions.** `Store` → `Packing` takes the filter at the top (exchange, market, kind) and a stretch of days. Choose
level 4 or 5: without changing anything the screen says how many files and bytes would be packed and where, and why the others are
left out (at that level already, not connected, a protected folder, over 2,000 at a time ...). `Start packing` asks once more. The
table below it still takes datasets one by one.

**Measuring** (Work and settings) shows what a scheduled job measured on the PC that holds the benchmark samples (`scripts/bench/auto.py` in the repository, [how](../reference/benchmarks.md#how)). The job leaves its summary in `<agent's home>/views/bench.json`, and the `pull` agent sends it like the summaries of Market data. A request made on the screen waits in the Hub until the agent of the measuring PC fetches it with its report (every ten minutes); the job measures it at its next start. Chosen samples are measured again; asking for all measures every level of every sample again, the oldest measurement first. Levels 1 to 4 of everything come before level 5, which is measured one or two samples a run, so level 5 fills in over days.

**Pause** makes the job end the sample it is measuring and start nothing more. A pause is a request and travels the same way: up to ten minutes to reach the measuring PC, then until the unit ends (tens of minutes at level 5), then up to ten minutes until the screen says "Paused"; meanwhile it says "Asked to pause". The pause is written in the job's work folder on the measuring PC, so it outlasts a restart of the Hub or of that PC, and only **Go on** ends it. After that the next run (hourly) goes on with what is left, oldest first. When a run that said it was measuring has been silent past the time it named itself, the screen shows it as cut off instead of "Measuring".

## Whole lists and thinning {#thinning}

With `all_markets` in a venue's settings the collector reads the venue's list of symbols and takes them all. The list is
read again every six hours (`WSVAULT_DISCOVER_REFRESH_SECS`); when that fails, the last list kept on disk is used.

Every order book of every symbol is a great deal of data, so the interval to keep can be set per symbol:

| Setting | Meaning |
|---|---|
| `ob_ms` | interval at which an order book is kept (ms); 0 keeps all |
| `ob_ms_by_code` | interval by the exchange's symbol |
| `ob_ms_by_base` | interval by coin, for example `{"BTC":0,"ADA":1000}` |
| `ticker_s` | interval at which a ticker is kept (seconds) |
| `all_markets` | whether to take every symbol |
| `books` | `false` asks no order book of the venue at all |

- The first that fits is used: symbol, then coin, then the common value.
- **Trades, liquidations, funding, mark prices and candles are never thinned.**
- A book sent as changes cannot be put together once a row is missing. It is not thinned but asked only for symbols
  whose interval is 0.
- With whole lists and no interval set at all, the books of the default symbols are kept whole and those of the others
  once a minute. A ticker is kept every ten seconds for every symbol; only tickers that carry the mark price are kept
  whole for the default symbols.
- No screen sets these yet. Saving other settings on a screen leaves them as they are.

## Hardware identity and recovery

Windows combines MachineGuid and a usable SMBIOS UUID. Linux uses machine-id and available DMI UUID. macOS uses the IOPlatformUUID that `/usr/sbin/ioreg` gives. It goes only into the hash and appears on no screen and in no log; if it cannot be read, the agent says why and does not start. The optional Tailscale identifier is hashed separately. A stable explicit node name is recommended. To replace hardware take the old node offline, check the new fingerprint printed on the replacement machine and bind the name to it on the computers view of `Settings` after the offline timeout. Rotate the node token separately.

Windows reads GPT partition GUID and filesystem serial. Linux uses PARTUUID and filesystem UUID. NTFS serials are normalized to the Windows low 32 bits. macOS uses the GPT partition GUID and the volume UUID that `/usr/sbin/diskutil` gives. Only APFS and Mac OS Extended volumes can be used there: of exFAT, FAT and NTFS macOS does not tell the serial number, so the drive would look like another volume than on other computers, and it is refused. Preserve the same root relative path and case when moving a disk. Unsupported or missing IDs are rejected. A cloned disk can duplicate both identifiers. Never connect clones concurrently. Wait at least 30 seconds after detaching an offline host. Detached locations stay listed as away under `Store`. Resolve paths only against currently mounted roots.

## Offline compatibility

Use `wsvault hub --offline` only for the legacy local SQLite console and local catalog experiments. Its settings do not replicate to PostgreSQL. The following scan and legacy examples apply only to that mode.

```sh
wsvault hub --offline --home vault --port 8050
wsvault edge --node station
wsvault catalog venues --home vault
wsvault catalog scan captures --home vault --node station --provenance ws_live
wsvault catalog scan archives --home vault --node local --provenance official_archive
```

## First scan and console

1. Scan reads sources without changing them. `indexed` means discovered, `verified` means full verification succeeded and `unreadable` indicates a read error. Raw zstd files start with name and size metadata. Unknown symbols, rows or hashes are missing values, never zero by implication.
2. `Overview` shows the exchanges being collected, the size held, what needs you, and the nodes.
3. The table by day at the bottom of `Data` covers 14 UTC days. A blank means no matching entry. Missing symbol metadata or an unsupported stream can also leave gaps. Click a gap to fill in a download job for that day. Confirm the market and native symbol before submitting it.
4. `Settings` stores connections and streams for each node. Supply `WSVAULT_MASTER_KEY` before startup as 64 hex digits representing 32 random bytes from a secret manager. Without it, writes are locked. AES-256-GCM uses a fresh nonce per write and binds the venue and access tier. Keep the master key separate from SQLite. Losing it makes previous ciphertext unrecoverable. Enter a JSON string for compound credentials. Values are never returned to the UI.
5. Storage rules are under `Settings`, the place of each exchange under `Store`.

## L4

```sh
wsvault catalog migrate captures/mexc_spot_20261211T150000Z_ticker_run-1-1.jsonl.zst --home vault
wsvault catalog verify vault/archives/ws_live/exchange-tos/mexc/spot/ticker/all/mexc_spot_202612_ticker.wsvault --home vault
```

Scan first. WSA2 member checksums are validated during extraction to scratch space. Pass explicit files with known member names and dates. Start with a small sample. Separate multi-period inputs before migration. Monthly output separates provenance, license, venue, market and type. Each append verifies the last member and closing a job verifies every affected part. The 4 GiB threshold applies at member boundaries. Continue appending under the logical name after `.part001.wsvault` appears. Check failed job logs and rerun the same input. This workflow does not write new WSV1 wrappers.

## Past data by command

```sh
wsvault catalog backfill --home vault --venue bybit --market perp --kind trade --symbol DOTUSDT --start 2023-01-18 --end 2023-01-19
wsvault catalog backfill --home vault --venue okx --market spot --kind orderbook --symbol BTC-USDT --start 2022-12-31 --end 2022-12-31
wsvault catalog backfill --home vault --venue binance --market spot --kind trade --symbol DOTUSDT --start 2023-01-18 --end 2023-01-18
wsvault catalog backfill --home vault --venue gate --market spot --kind candle --symbol BTC_USDT --start 2023-01-01 --end 2023-01-01
```

Both UTC endpoints are inclusive, with 1–367 days per request. `--missing-only` fetches only what is not held. Estimated bytes use the mean of past downloads and are unknown without samples. The runner checks path, length and modification time. Indexed official bundles are checked by member before skipping. `holdings` records source URLs and compressed download hashes. Order books stream from their containers. CSV products use scratch `.csv.data` files with unchanged rows. Gate downloads a compressed month and selects the requested UTC day. Allow scratch space for the archive and the daily CSV. Scratch folders are released on success and ordinary errors. Check scratch files after forced termination. CSV preservation is raw only. Use Canonical for supported order books.

## Running an Edge

1. Generate at least 32 random bytes per node. Provision the same secret via the Hub environment variable `WSVAULT_TOKEN_station` and the Edge variable `WSVAULT_EDGE_TOKEN`. Replace station with the node ID. Keep secrets out of arguments and logs.
2. Use separate, dedicated homes. For remote operation, set `WSVAULT_TAILSCALE_IP` on the Hub to its own tailnet IPv4 address. Supply its HTTP URL and port to the Edge via `--hub`. Only the node API binds there. Restrict access with tailnet ACLs. The console stays on loopback. The Edge initiates outbound requests about every two seconds.
3. Select a node and exchange under `Settings`, save connections and streams, and switch it on under `Collect`. An empty list selects the whole profile. Only changed venues connect again. Binance separates spot and perpetual markets and caps shards by subscription count. Bitkub uses separate trade, ticker and book sockets. Select depthchanged for books alone. The default profiles focus on BTC. For every symbol turn on [`all_markets`](#thinning), or name the venues in `WSVAULT_DISCOVER`, separated by commas.
4. Credentials are bound to the node, venue and tier. For Polymarket supply an `asset_ids` array in the JSON field. For Chainlink use `feed_ids`, `CHAINLINK_API_KEY` and `CHAINLINK_API_SECRET`. For PolyBolt set provider to polybolt and provide `POLYMARKET_API_KEY`, `POLYMARKET_API_SECRET`, `POLYMARKET_PASSPHRASE` and `CHAINLINK_API_KEY`. These raw capture profiles are disabled by default. Supply the public Indodax connection token through the Edge variable `INDODAX_PUBLIC_TOKEN`.
5. The Edge encrypts its last configuration in `desired_state.toml` using a key derived from its token. Collection continues during Hub outages. Archive the cache and reconnect to the Hub when changing the token. Authentication failure prevents startup.

## Collection and recovery

- Files rotate at UTC hour boundaries or around 48 MiB of raw data. Use `--rotate-seconds 90` for tests. See `quality.ndjson` for L3 verification and quality. Rows include control traffic. Check unsupported and record counts alongside unknown and bad.
- Select monthly level 4 in the storage rule. Set the schedule to `immediate` or a UTC minute such as `02:00 UTC`. A scheduled transfer needs a poll during that minute. Configure absolute paths with `WSVAULT_HOT_ROOT` and `WSVAULT_COLD_ROOT` on the Hub. Defaults are hot and archives under the Hub home.
- The Hub verifies each L3 file and appends to a 4 GiB monthly set per provenance and license. Acknowledgment requires last-member and full verification and matching original hashes. Rolling removes acknowledged files oldest first. Uncollected files stay on disk. Disk warnings start at 85%. New capture writes pause at 95% and resume when space is available. Volume alarms compare the last complete UTC hour to the same hour yesterday and trigger below half.
- Destination `r2` also uploads verified L3 objects. Set `WSVAULT_R2_BUCKET_URL` to the HTTPS endpoint including the bucket and provision `WSVAULT_R2_ACCESS_KEY_ID` and `WSVAULT_R2_SECRET_ACCESS_KEY`. Setting `WSVAULT_R2_DRY_RUN=1` prepares the signed request and withholds deletion approval.
- Optional supervised updates use binaries named linux-aarch64, linux-x86_64, windows-x86_64 or windows-aarch64 under the Hub builds directory. Put independently verified SHA-256 digests on the Edge's allow list. Written one a line into the file named by `WSVAULT_APPROVED_FILE`, a new build can be approved without stopping collection; the comma-separated `WSVAULT_APPROVED_SHA256` is read only when the supervisor starts. Press `Deploy` on the computers view of `Settings`. Updates wait for disk utilization below 85%.

## One agent for a computer {#one-agent}

A computer is registered once, with one name, one token, one address and one installation. What it does is chosen at the Hub:

| Work | Does |
|---|---|
| `collect` | live collection |
| `download` | past data, as the jobs on `Download` say |
| `store` | fetches finished files into its volumes, joins months and packs |

The installed program is a small supervisor. Each work is a program of its own beneath it, so that one that fails or is switched
disturbs no other. A work that ends by itself is started again after 5 seconds, then 10, 20 and so on up to ten minutes. While the
Hub is away the works go on, and the setting is kept for a restart. When the supervisor ends, its works end too.
If it was killed and a work is left running, the next supervisor waits up to 10 seconds for it, ends it, and then starts its own. It
ends a process only if its number, the time it began and its program file all match.

Everything a computer needs is in one settings file:

```toml
node = "station"
hub = "http://<hub>:8050"
home = "/var/lib/wsvault"            # a whole path; <hub> and <station> are IPv4 addresses
address = "http://<station>:8051"   # by which other computers fetch its files

[keys]                               # on Linux and macOS: chmod 600
node = "…"                           # the token the Hub knows it by
pull = "…"                           # the secret files are fetched with
release = "…"                        # public half of the key programs are signed with

[collect]                            # leave out what this computer shall never do
[download]
free_gb = 50
[store]
volumes = ["/mnt/archive"]

[env]                                # further WSVAULT_ settings, for every work
WSVAULT_PACE = "auto"
```

`wsvault agent --settings /etc/wsvault/agent.toml` is the whole command for the service. Each section may also have a `folder`
(otherwise `collect`, `download` and `store` within `home`) and an `env` of its own (`[store.env]`); `[download]` knows `offer` and
`[store]` knows `gather`, for [downloaded months](#carry). Keys may also come from the environment, as before.

- A new agent does nothing until the Hub switches a work on: `POST /api/v1/catalog/agents/works` with `{"node","work","on"}`.
  A work the computer cannot do is refused with the reason, such as `no volume is given`. `store` is not started either when a
  volume cannot be told from others, and the reason is given: on Linux without `findmnt`, `the program findmnt is not there`.
- An exchange that is moved or switched on there switches `collect` on, and a download job switches `download` on.
- `collect` is not switched off while exchanges are on there, unless the request has `"force": true`. Switched off, a work first
  finishes what it has in hand: the collector closes every exchange and packs, a download ends at the next page, and `store`
  completes its files.
- `GET /api/v1/catalog/programs` has one line for each computer with its works, why it cannot do one, and how each stands.

### Changing over from one node for each role {#change-over}

Nodes started with `--roles` go on as before. To bring a computer to one agent without losing anything:

1. Give the new agent a name and token of its own, a new `home` and a free port, and start it beside the old nodes.
2. Move each exchange from the old collector to it ([move](#move)). `collect` is switched on by that.
3. Leave the old collector running until its files are fetched, then end it.
4. End the old download program, name its folder as `folder` under `[download]`, and start the agent again. End an old storage
   node the same way; its volumes and folder go under `[store]`. A volume changes hands 30 seconds after the old node is silent.
5. `POST /api/v1/catalog/agents/takeover` with `{"from","to"}` for each old node. Exchange settings, storage rules, keys and begun
   downloads go on under the new name, and the old node is no longer shown. It is refused while the old node still collects or
   downloads, or while files of it are not stored; `/takeover/preview` says so without changing anything.

## Signed builds {#release}

A Hub that is broken into must not be able to run a program of its own on your computers. So a build is signed by its owner,
and a computer takes from the Hub only what a key it was given beforehand has signed. The signature covers the version, the
platform and the SHA-256: it is good for no other version, platform or file.

1. Make the key once, on your own computer: `wsvault release key <new file>`. The private half goes into that file, and only the
   public half (64 hex digits) is printed. Keep the file off every server and out of every repository, and keep a copy
   somewhere safe: without it a new key has to be given to every computer by hand.
2. Give the public half to the Hub as `WSVAULT_RELEASE_KEY` and to each computer. While a key is being replaced, name both with a comma.
3. Sign each build: `wsvault release sign --key <file> --version 0.8.0 ./wsvault`. The platform is read from the program itself. The
   note with the signature is written beside it as `wsvault.release.json`.
4. Hand it over: `wsvault release upload ./wsvault --hub http://127.0.0.1:8050`. The Hub checks the signature before it reads the
   file, and the file against the signature. It refuses a second, different file of the same version and platform. The newest
   five of each platform are kept.

`wsvault release verify ./wsvault --public <public half>` checks a build without a Hub.

### Replacing the program from the Hub {#replace}

The works of an [agent](#one-agent) are replaced from the Hub by a signed build. Its settings file must have the public half
(`release` under `[keys]`).

`POST /api/v1/catalog/programs/change` with `{"nodes":["station"],"version":"0.8.0"}` asks for it, and the answer names each
computer that is refused and why: not connected, no release key there, no signed build for its platform, older than what runs,
another change or a move under way. Then, on the computer:

1. The build is downloaded and its signature and SHA-256 are checked. It must start and say the version that was signed.
   Before each later start it is checked again.
2. Each work finishes what it has in hand and is started as the new program, which has to reach the Hub within two minutes. This
   may wait as long as the piece, the page or the archive in hand takes.
3. When these have run for a minute, the collector hands its exchanges over [without a gap](#handover), at its own good time.
   It is watched for another minute, and the change is done.

If the new program ends, does not reach the Hub or is not ready for every exchange, all works go back to the one before by
themselves, and the change is noted as undone with the reason. The same when the agent is started anew in the middle.

- To go back on purpose, ask for the older version with `"back": true`. Its build must be signed too. Without it an older
  version is refused.
- `POST /api/v1/catalog/programs/cancel` with `{"id"}` calls a change off until the first work runs the new program.
- `GET /api/v1/catalog/programs` shows the builds, the state of each computer and the last 50 changes.
- The supervisor itself stays the program that was installed, and its version is given as `supervisor`. It is replaced by hand,
  which is needed only when a build says it cannot be run as a work of this agent. An installed program that was replaced counts at
  once, and the builds taken from the Hub before are no longer used.
- Each build is a file of its own in `program` within the agent's `home`. A firewall rule for the agent should name the port and not
  the program.
- Nodes started with `--roles` are not replaced this way. A collector among them still takes approved digests, as below.

## Replacing a collector without a gap {#handover}

When a collector is replaced by a new build, the new process connects and starts receiving first, and then the old one
closes. Venues are handed over a few at a time; one such group is called a wave.

**For this to leave no gap:**

- The venue must accept two sets of connections from one IP. WEEX does not, so the old side closes first; about 20
  seconds were missing.
- The server needs the CPU, bandwidth and disk for two sets at once. Nothing starts at 85% disk use or more.
- The SHA-256 of the new build must be on the allow list.

MEXC needs too many connections for two full sets, so its symbols are split into ten shares that go over one by one. Such
a wave may take three times as long.

Keep the old image and approval. Supervised updates verify the download SHA-256 and launch one new process with its own session directory, which takes the venues over wave by wave. The generation following `-g` distinguishes simultaneous files.

1. Set `WSVAULT_WAVE_SIZE=6` and `WSVAULT_SINGLETONS=binance,binancef,bithumb,mexc,upbit` to use the default batch and isolated venues (those that limit connections by IP). A venue in `WSVAULT_EXCLUSIVE` (default `weex`, which refuses a second set of connections) is closed by the old process before the new one opens it, with a gap as long as its connection takes. Starts are deferred during minutes 02 through 16 UTC each hour. Override with `WSVAULT_AVOID_PACK=0` or `WSVAULT_FORCE_UPDATE=1`.
2. Check socket activity, expected book snapshots and unknown or malformed rows. Where trades are rare, 100 rows of a known shape are enough (5 where there is no parser); a venue taken with its whole list needs three whole books. Readiness defaults to `WSVAULT_READY_TIMEOUT=120` seconds. Override `WSVAULT_OVERLAP_SECONDS=30` per venue with e.g. `WSVAULT_OVERLAP_binance=45`. The longest interval in a batch wins. After a socket reconnects during the overlap, the switch waits for `WSVAULT_QUIET_SECONDS=10` seconds without another one; a venue the old process reports as not ready is not waited for.
3. Drain and seal old L3 buffers only for successful waves. If one venue fails, the old side keeps collecting it and the handover goes on. If two fail, everything is taken back; groups already handed over return once the old side is ready. The active pointer switches after the final wave, and the new process is the only collector left. On Linux the supervisor becomes the new build too. The rules used are those of the supervisor that was running.

### Overlapping rows {#overlap-rows}

During a handover both processes receive the same rows. The storage PC keeps both pieces whole. The same record is
given once when read; order books and tickers that differ in any value come twice. The rules are in
[Reading data](../guide/reading.en.md#while-two-collectors-receive-at-once).

### Overlap splice of the offline catalog

This applies to `catalog migrate` only. Keep originals separately. Import legacy JSONL.zst or single-member archives before Edge L3 in chronological order with matching venue, market, stream, provenance and license. Automatic splice covers the last monthly member and one incoming segment, up to 512 MiB raw each. Inspect nested ranges, reversed input, ambiguous batches and unclassified rows before retrying.

- Switch at the overlap midpoint, using the new side from that instant. For each book switch at receipt of the first two-sided new snapshot inside the overlap. Timestamp fallback for delta feeds is flagged and cannot certify state continuity.
- Prefer exchange time for trades. Rescue unmatched trades within two seconds either side using ID or time, price, quantity and side. Tickers, derivatives and candles use instrument, kind, time and subtype keys. Selected lines stay byte identical.
- Check recent results on the moving view of `Store`. `splice_audit` retains both input hashes, output SHA-256, cuts in microseconds, excluded rows, duplicate trades and per-symbol snapshot alignment. Compare originals and fully verify before retiring a collector. Events missed by both sockets are undetectable here.
