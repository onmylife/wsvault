# LBank · history

How to download past data the exchange publishes. Live (WebSocket) collection is on [the LBank exchange page](../exchanges/lbank.md).

!!! warning "This may close soon"
    Past trades can only be had from LBank's V2 API. The exchange's documents say V2 is to end in January 2027 and name no day. The new V3 API gives the latest 100 trades only.

## What can be downloaded

| Market | Data | Unit | Host |
|---|---|---|---|
| spot | trades | REST requests (600 each) | `api.lbkex.com` |

The oldest trades are those of BTC and ETH on 2018-03-14. Other symbols begin with their listing. wsvault does not download candles here.

## How to download

```sh
wsvault catalog backfill --venue lbank --market spot --kind trade --symbol ERA_USDT --start 2026-12-01 --end 2026-12-31
wsvault get lbank trade ERA 2026-12-30 2026-12-31   # read what was downloaded
```

`--dry-run` only counts, `--all-symbols` takes every symbol of the exchange's list. The rows are stored at level 4 and verified in full. Reading is described in [Finding and reading data](../guide/reading.md).

### Taking everything

```sh
wsvault catalog backfill --venue lbank --market spot --kind trade --all-symbols --start 2018-03-14 --end 2026-12-31 --newest-first --missing-only --concurrency 16
```

- `--newest-first` begins with the latest month of every symbol and goes back a month at a time. If the interface closes before the end, the latest months are there.
- `--missing-only` leaves out months already taken. Use it whenever you start again.
- To share the work between two computers, add `--shard 1/2` on one and `--shard 2/2` on the other. Symbols are divided by their names alone, so no symbol is taken twice.
- `--partial-gb 2` begins no new month while those being downloaded take more than 2 GB. Months already begun go on, so it can grow somewhat above that. A month is about 0.3 GB a symbol, 0.9 GB for BTC and ETH.
- `--free-gb 10` begins no new month while less than 10 GB of the disk is free, and goes on when there is room.
- Packing at level 4 can take longer than downloading (about 0.4 MB a second on one thread). In a hurry, store with `--level 2` and raise it later in VaultHub, or with `wsvault pack FILE -o NEW_FILE -l 4`.
- A stored month may be moved elsewhere and is not downloaded again. The days taken are noted in the library's `catalog.sqlite`, so keep that file.
- If the exchange closes before a month is finished, `wsvault catalog store-parts` stores what was received. The file name then has `_until_` and the time of the last trade, and only whole days count as taken.
- The months before a listing cost one request a symbol.

With a Hub, [register the same work as a job](../integration/hub.md#download) under `Download`. Two nodes divide the
symbols between them; if one is refused, all stay stopped until a person has looked. The number of requests is for each
node and starts at 190; nodes of one public address share it. Finished months can be [gathered on another computer](../integration/hub.md#carry).

## Good to know

- Each trade is kept on a line of its own, letter for letter as the exchange wrote it and in its order, with its id `tid`. The `msg`, `result` and `ts` around an answer are not stored.
- The exchange gives up to 600 trades **later** than `time`; those of the same millisecond are left out. So wsvault asks again from one millisecond before the last trade of a page, and of the trades that come twice it drops those with the same `tid`, nothing else.
- Trades are taken and stored a month at a time. A download that was stopped goes on from the last trade received, also within a month (folder `partial` of the library). If some days from the middle of a month are taken first and the whole month later, those days are stored twice, so it is best to begin on the first of a month. Reading gives them once.
- At most 20 requests are sent in ten seconds, a tenth of the limit the exchange states (200). `WSVAULT_LBANK_PER_10S` takes it up to 190. Requests are counted when they are really sent, repeated ones too. The documents do not say whether the limit is counted by address, nor what happens above it.
- Within a symbol each request waits for the answer before it. To go faster, take several months and symbols side by side with `--concurrency` (32 at most); each asks two to four times a second, so six to eight reach 190 in ten seconds; add a few for the time spent packing.
- Errors of the server are asked again up to five times. A refusal (429, 418, code 10004 and the like) ends everything that is being downloaded, and its time and the rate are written to `refused_lbank.json` in the library. Nothing is downloaded again until that file is removed.
- A symbol that left the list cannot be downloaded: all 16 tried, such as `BSV_USDT` and `BTT_USDT`, were answered as unknown (2027-01-01).
- `side` is filled only for trades with a suffix, such as `buy_market` or `sell_fok`. A plain `buy` or `sell` does not say whose side it is, so it is 0. The `trade_id` that `read` gives is the `tid`, which is also the id on the V3 socket.

## How much there is

Even symbols that look quiet have long stretches with a trade every second (86,000 a day). Estimate before you start: 600 trades are one request, and a row is about 120 bytes.

| Symbol, period | Trades | Requests | Original |
|---|---:|---:|---:|
| BTC, 2026-12-30 | 143,724 | 240 | 17.1 MB |
| ERA, 2026-12-30 | 3,752 | 7 | 0.4 MB |
| BTC, 2020-03-12 | 2,020 | 4 | 0.2 MB |
| BTC, 2018-07-10 | 496 | 1 | 0.05 MB |

## Stored size

A small test (2027-01-01, level 4). The id `tid` of each trade is random, so it hardly shrinks.

| Market | Data | Rows | Original | Stored | Ratio |
|---|---|---:|---:|---:|---:|
| spot | BTC trades, 2026-12-30 | 143,724 | 17.3 MB | 2.8 MB | 16.4% |
| spot | LB trades, June 2024 | 529,056 | 64.4 MB | 13.8 MB | 21.5% |
| spot | LB trades, July 2024 | 114,855 | 14.1 MB | 3.0 MB | 21.1% |
