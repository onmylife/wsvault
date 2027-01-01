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

In Fleet choose the collector and venue. Set channels and socket count. In Storage & Sync copy the volume ID into Destination for that collector and venue. Use level 4, month and immediate or an HH:MM UTC minute. The worker separates provenance and license, uses a 4 GiB soft threshold and .part001/.part002 names, verifies the last member, then reports its relative path and receipt. A pending receipt permits retry after a lost ACK. The rule of each venue decides when the collector deletes its files. With deleting (`roll`) on and the disk above the rule's `threshold` (default 85%), files confirmed as stored go, oldest first. A threshold of 0 deletes each file as soon as it is confirmed. Unconfirmed files are never deleted. Writes pause at 95%. Keep a second independent verified copy.

The storage PC copies the collector's blocks into the monthly bundle without packing them again. A fresh bundle therefore holds level 2 and 3 blocks and is somewhat larger. With `WSVAULT_UPGRADE=4` it is raised to level 4 when the PC is idle. Parts of these months end at 512 MiB, and closed parts are raised first.

| Environment variable | Meaning |
|---|---|
| `WSVAULT_PULL_JOBS` | pieces fetched at once, 1–8 (default 3) |
| `WSVAULT_UPGRADE`, `WSVAULT_UPGRADE_DIRS` | level to raise to when idle, and other folders to raise as well |
| `WSVAULT_PACE` | `auto` or `auto:N`: how much is done at once [follows the machine](../guide/compression-levels.md#threads) |

How a collector with a full disk sends pieces away itself, and how finished months are moved elsewhere, is in [Spreading storage over places](../guide/storage.md).

Web Backfill Studio queues daily selections for a mounted volume. Run the backfill role on its owner. A local JSON request via `--backfill` takes venue, market, kind, symbol, start and end. Check the displayed destination before scheduling. Downloads use separate official archive and license directories.

## Screens {#screens}

| Screen | What it shows |
|---|---|
| Fleet monitor | state of nodes and venues, sockets, disk, pieces waiting; settings and deployment |
| Market data | notices, listings, warnings, yields, exchanges, markets, market trends, and the list of what is collected |
| Data management | original size, size now, compression level and period of every dataset; a summary by level; compress a chosen dataset to level 4 or 5 |
| Data inventory | which data of which period is held at what size (three charts); data and gaps by day |
| Venues & keys | the live streams each collector receives and over how many connections; credentials |
| Storage & sync | where each venue is kept, transfer rules, thresholds for direct sending |
| Benchmarks | sizes and speeds of every [benchmark sample](../reference/samples.md) at levels 1 to 5, the Parquet sizes, the version and day they were measured; a mark on what is due or failed, the state of the measuring job, pausing it and letting it go on, and a request to measure chosen samples or all again |
| Web backfill | the exchanges' published files of past days: choose → preview (counts, downloads nothing) → queue (starts downloading) |

The light theme is the default; the button at the top right switches to the dark one. Tables sort by a click on a column
header, and rows that open carry a chevron. The left menu shrinks to icons on a narrow window and opens from a button on
a narrower one.

**The level summary of Data management** lists L1 to L5, then other codecs (zstd), the old format, and data not packed
yet. **Old format (level not recorded)** is data that is compressed but whose blocks carry no level number (made before
levels were recorded, or with a codec chosen by hand). Packing it again at level 4 or 5 gives it a number.

**Compressing from the screen.** `Compress` on the row of an archive dataset shows the dataset, its place, its size and
levels now and the target level (4 or 5), and asks for confirmation. The `pull` agent of the computer that holds the
place does the work one file at a time, by the same path as `wsvault upgrade`: the new file is written beside the old
one, decoded in full and compared with the original, and only then put in its place. A file already at the level, one
being written, and one changed within the last hour are passed over. On a place that is not connected, on a protected
folder of originals, and where the agent is an older one that does not know this work, the button is off and says why.

**Market data** shows summaries, not the originals. Run `wsvault sources views --out <agent's home>` on the PC that
holds the data; the `pull` agent with that home sends them to the Hub every ten minutes, at most 900 KB a screen and
7 MB in all. Each summary says when every source was last received, so missing data is shown with its reason. Update the
Hub before the agent: an older Hub refuses this message. How the data is collected: [Collector
spec](../guide/collector-spec.md#rest-sources).

**Benchmarks** shows what a scheduled job measured on the PC that holds the benchmark samples (`scripts/bench/auto.py` in the repository, [how](../reference/benchmarks.md#how)). The job leaves its summary in `<agent's home>/views/bench.json`, and the `pull` agent sends it like the summaries of Market data. A request made on the screen waits in the Hub until the agent of the measuring PC fetches it with its report (every ten minutes); the job measures it at its next start. Chosen samples are measured again; asking for all measures every level of every sample again, the oldest measurement first. Levels 1 to 4 of everything come before level 5, which is measured one or two samples a run, so level 5 fills in over days.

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

Windows combines MachineGuid and a usable SMBIOS UUID. Linux uses machine-id and available DMI UUID. The optional Tailscale identifier is hashed separately. A stable explicit node name is recommended. To replace hardware take the old node offline, check the new fingerprint printed on the replacement machine and rebind in Fleet after the offline timeout. Rotate the node token separately.

Windows reads GPT partition GUID and filesystem serial. Linux uses PARTUUID and filesystem UUID. NTFS serials are normalized to the Windows low 32 bits. Preserve the same root relative path and case when moving a disk. Unsupported or missing IDs are rejected. A cloned disk can duplicate both identifiers. Never connect clones concurrently. Wait at least 30 seconds after detaching an offline host. Inventory keeps detached locations. Resolve paths only against currently mounted roots.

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
2. Fleet monitor shows inventory totals, memory and nodes. `Simulate edge metrics` uses synthetic telemetry only.
3. Data inventory covers 14 UTC days. A blank means no matching entry. Missing symbol metadata or an unsupported stream can also leave gaps. Click a gap to prefill a supported archive request. Confirm the market and native symbol before submitting it.
4. Venues & keys stores node-specific sockets and channels. Supply `WSVAULT_MASTER_KEY` before startup as 64 hex digits representing 32 random bytes from a secret manager. Without it, writes are locked. AES-256-GCM uses a fresh nonce per write and binds the venue and access tier. Keep the master key separate from SQLite. Losing it makes previous ciphertext unrecoverable. Enter a JSON string for compound credentials. Values are never returned to the UI.
5. Storage & sync controls transfer and retention.

## L4

```sh
wsvault catalog migrate captures/mexc_spot_20261211T150000Z_ticker_run-1-1.jsonl.zst --home vault
wsvault catalog verify vault/archives/ws_live/exchange-tos/mexc/spot/ticker/all/mexc_spot_202612_ticker.wsvault --home vault
```

Scan first. WSA2 member checksums are validated during extraction to scratch space. Pass explicit files with known member names and dates. Start with a small sample. Separate multi-period inputs before migration. Monthly output separates provenance, license, venue, market and type. Each append verifies the last member and closing a job verifies every affected part. The 4 GiB threshold applies at member boundaries. Continue appending under the logical name after `.part001.wsvault` appears. Check failed job logs and rerun the same input. This workflow does not write new WSV1 wrappers.

## Web Backfill Studio

```sh
wsvault catalog backfill --home vault --venue bybit --market perp --kind trade --symbol DOTUSDT --start 2023-01-18 --end 2023-01-19
wsvault catalog backfill --home vault --venue okx --market spot --kind orderbook --symbol BTC-USDT --start 2022-12-31 --end 2022-12-31
wsvault catalog backfill --home vault --venue binance --market spot --kind trade --symbol DOTUSDT --start 2023-01-18 --end 2023-01-18
wsvault catalog backfill --home vault --venue gate --market spot --kind candle --symbol BTC_USDT --start 2023-01-01 --end 2023-01-01
```

Both UTC endpoints are inclusive, with 1–367 days per request. Check holdings lists missing days. Estimated bytes use the mean of past downloads and are unknown without samples. The runner checks path, length and modification time. Indexed official bundles are checked by member before skipping. `holdings` records source URLs and compressed download hashes. Order books stream from their containers. CSV products use scratch `.csv.data` files with unchanged rows. Gate downloads a compressed month and selects the requested UTC day. Allow scratch space for the archive and the daily CSV. Scratch folders are released on success and ordinary errors. Check scratch files after forced termination. CSV preservation is raw only. Use Canonical for supported order books.

## Running an Edge

1. Generate at least 32 random bytes per node. Provision the same secret via the Hub environment variable `WSVAULT_TOKEN_station` and the Edge variable `WSVAULT_EDGE_TOKEN`. Replace station with the node ID. Keep secrets out of arguments and logs.
2. Use separate, dedicated homes. For remote operation, set `WSVAULT_TAILSCALE_IP` on the Hub to its own tailnet IPv4 address. Supply its HTTP URL and port to the Edge via `--hub`. Only the node API binds there. Restrict access with tailnet ACLs. The console stays on loopback. The Edge initiates outbound requests about every two seconds.
3. Select a node and venue in Venues & keys. Save Enabled, Sockets and the channel list. An empty list selects the whole profile. Only changed venues restart. Binance separates spot and perpetual markets and caps shards by subscription count. Bitkub uses separate trade, ticker and book sockets. Select depthchanged for books alone. The default profiles focus on BTC. For every symbol turn on [`all_markets`](#thinning), or name the venues in `WSVAULT_DISCOVER`, separated by commas.
4. Credentials are bound to the node, venue and tier. For Polymarket supply an `asset_ids` array in the JSON field. For Chainlink use `feed_ids`, `CHAINLINK_API_KEY` and `CHAINLINK_API_SECRET`. For PolyBolt set provider to polybolt and provide `POLYMARKET_API_KEY`, `POLYMARKET_API_SECRET`, `POLYMARKET_PASSPHRASE` and `CHAINLINK_API_KEY`. These raw capture profiles are disabled by default. Supply the public Indodax connection token through the Edge variable `INDODAX_PUBLIC_TOKEN`.
5. The Edge encrypts its last configuration in `desired_state.toml` using a key derived from its token. Collection continues during Hub outages. Archive the cache and reconnect to the Hub when changing the token. Authentication failure prevents startup.

## Collection and recovery

- Files rotate at UTC hour boundaries or around 48 MiB of raw data. Use `--rotate-seconds 90` for tests. See `quality.ndjson` for L3 verification and quality. Rows include control traffic. Check unsupported and record counts alongside unknown and bad.
- Select monthly level 4 in Storage & sync. Set the schedule to `immediate` or a UTC minute such as `02:00 UTC`. A scheduled transfer needs a poll during that minute. Configure absolute paths with `WSVAULT_HOT_ROOT` and `WSVAULT_COLD_ROOT` on the Hub. Defaults are hot and archives under the Hub home.
- The Hub verifies each L3 file and appends to a 4 GiB monthly set per provenance and license. Acknowledgment requires last-member and full verification and matching original hashes. Rolling removes acknowledged files oldest first. Uncollected files stay on disk. Disk warnings start at 85%. New capture writes pause at 95% and resume when space is available. Volume alarms compare the last complete UTC hour to the same hour yesterday and trigger below half.
- Destination `r2` also uploads verified L3 objects. Set `WSVAULT_R2_BUCKET_URL` to the HTTPS endpoint including the bucket and provision `WSVAULT_R2_ACCESS_KEY_ID` and `WSVAULT_R2_SECRET_ACCESS_KEY`. Setting `WSVAULT_R2_DRY_RUN=1` prepares the signed request and withholds deletion approval.
- Optional supervised updates use binaries named linux-aarch64, linux-x86_64, windows-x86_64 or windows-aarch64 under the Hub builds directory. Put independently verified SHA-256 digests on the Edge's allow list. Written one a line into the file named by `WSVAULT_APPROVED_FILE`, a new build can be approved without stopping collection; the comma-separated `WSVAULT_APPROVED_SHA256` is read only when the supervisor starts. Choose Deploy approved build in Fleet. Updates wait for disk utilization below 85%.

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

### Overlapping rows

During a handover both processes receive the same rows. The storage PC keeps both pieces whole. A trade received twice is
given once when read; order books of that time may come twice.

### Overlap splice of the offline catalog

This applies to `catalog migrate` only. Keep originals separately. Import legacy JSONL.zst or single-member archives before Edge L3 in chronological order with matching venue, market, stream, provenance and license. Automatic splice covers the last monthly member and one incoming segment, up to 512 MiB raw each. Inspect nested ranges, reversed input, ambiguous batches and unclassified rows before retrying.

- Switch at the overlap midpoint, using the new side from that instant. For each book switch at receipt of the first two-sided new snapshot inside the overlap. Timestamp fallback for delta feeds is flagged and cannot certify state continuity.
- Prefer exchange time for trades. Rescue unmatched trades within two seconds either side using ID or time, price, quantity and side. Tickers, derivatives and candles use instrument, kind, time and subtype keys. Selected lines stay byte identical.
- Check recent results in Storage & Sync or Data Inventory. `splice_audit` retains both input hashes, output SHA-256, cuts in microseconds, excluded rows, duplicate trades and per-symbol snapshot alignment. Compare originals and fully verify before retiring a collector. Events missed by both sockets are undetectable here.
