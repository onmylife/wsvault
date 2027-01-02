# Finding and reading data

There are three ways to read.

| Command | When to use it |
|---|---|
| `wsvault get` | you know the exchange, kind, symbol and day; the program finds the files, and can download what is missing |
| `wsvault read` | you know the file or folder |
| `wsvault table` | tables copied out of a database |

All of them but `table` give the same records; the fields are in the [Canonical schema](../spec/canonical.md).

## 1. Registering folders {#folders}

`get` looks in the folders you registered. Register once; the files are only read.

```sh
wsvault library use  catalog/                  # where the list is kept; no --home needed afterwards
wsvault library add  archive/ --name live      # a folder with archives
wsvault library sync                           # new, changed and vanished files only
wsvault library list                           # the folders and their days
wsvault library report                         # files, rows, size, levels and period by exchange, kind and folder (JSON)
wsvault library find BTC                       # which exchange holds what, from when to when
```

- Name the origin of a folder of downloaded history with `--provenance official_archive`. Values: `ws_live`
  (default), `official_archive`, `dex_onchain`, `oracle_paid`.
- `--raw` also takes captures that are still `.jsonl.zst`.
- On Windows a drive is remembered by its serial number, not its letter, so it is found under another letter. When
  the drive is not there, the list stays and you are told to connect it.
- A folder that takes less than 1.5 s to walk is looked at again when you read, at most every five minutes. Run
  `sync` for larger ones.
- After moving files, `add` the new folder, `sync`, and actually read one day.
- When an exchange renames a coin, `library link` joins the old and the new name; either name then reads both.

## 2. One line: `get`

```sh
wsvault get upbit trade BTC 2026-12-24                     # one day
wsvault get binance:perp trade BTC 2026-12-24              # exchange:market
wsvault get bithumb 1h BTC 2026-12-20 2026-12-21 --fetch   # candles: the length as the kind; downloaded when missing
wsvault get hyperliquid trade cash:TSLA 2026-07-02         # Hyperliquid defaults to perp
```

- **Kind:** `trade`, `bbo`, `ticker`, `orderbook`, `derivative`, `option_trade`, or a candle length `1m` `5m` `1h` `1d`.
- **Symbol:** `BTC`, `KRW-BTC`, `BTCUSDT` or `ETHBTC`, whichever is handy; it is turned into the exchange's spelling.
- **Market:** `spot`, and `perp` for Hyperliquid. Change it with `--market` or `exchange:market`.
- **Days** are UTC, the last one included, by exchange time; candles by their start. `read --from / --to` goes by
  receive time instead.

| Option | Meaning |
|---|---|
| `--plan` | does not read; says as JSON what would be read and downloaded. Takes several symbols (`A,B,C` or `@file`) and answers `held`, `can_download`, `nothing_there` or `cannot` for each. |
| `--fetch` | downloads what is missing and can be had, then reads |
| `--source` | `auto` (default), `live` (collected only), `archive` (downloaded only), `all` (both, repeats included). Candles an exchange offers for download are read from the downloads only under `auto`: collected files hold every channel of every symbol, so finding one symbol's candles in them takes long. For a period not downloaded yet use `--fetch`, or `--source all` to read the collected files too. |
| `--refilled` | also trades asked for later over REST where the collection had a hole (`is_backfill: true`); `--include-backfill` in `read` |
| `--limit`, `-j` | number of records, blocks decoded at once (default 3) |

When several files hold the same time:

- The choice is made hour by hour: downloaded history first, else the capture that holds most of that hour.
- Trades of several captures are merged by time and each is given once.
- A candle held several times is given once.
- Hours without data are counted on standard error.

## 3. Download, then read: `--fetch`

What is missing is downloaded from the exchange, packed at level 4, fully verified, registered, and then read. The
answers are kept as received; `read --raw` shows them.

| Kind | Exchanges |
|---|---|
| candles | upbit, bithumb, coinone, korbit, mexc, binance, okx, bybit, bitget, gate, coinbase, kraken, kucoin, htx, bitfinex, hyperliquid, deribit, bingx (18) |
| trades | binance, bybit, gate |
| order books | okx, bybit, gate |

- The markets and candle lengths of each exchange, what to watch out for and the stored sizes are in [Charts and history](../history/index.md).
- Binance data carries the non-commercial mark `binance-nc`.
- Days already asked are remembered, so a day the exchange has nothing for is not asked every time.
- A 429 or 418 ends the download at once.
- Only finished days count for candles; today's may still change.
- A candle record has its start (`open_ts_us`). In a backtest treat it as known from its end, the start plus
  `interval_sec`. Used at its start, the close would be seen in advance.

## 4. When you know the file: `read`

```sh
wsvault read archive/ -t trade -s BTC-KRW --from 2026-12-24T05:00Z --to 2026-12-24T06:00Z
wsvault read --raw archive/upbit_spot_20261224_raw.wsvault --limit 5    # the original lines
```

### Skipping by time

With `--from` and `--to`, blocks more than a minute outside the range are not decoded. The receive times of the files
in a bundle and the list of symbols of each block are used too. The result equals reading everything and filtering.

| What was read | Before | After |
|---|---|---|
| one hour of a Bitso month (298 MB) (2026-12-25) | 52.1 s | 8.4 s |
| 30 minutes of Upbit trades, 37,158 records (2026-12-25) | 42.2 s | 7.2 s |
| one symbol, one hour of a MEXC month (2026-12-28) | 151 s | 9 s |
| all trades of one MEXC hour (2026-12-28) | 45 s | 9 s |
| two trades of a 403 MB Bybit bundle (2026-12-28) | over 100 s | 5 s |

- **Decoded from the beginning:** exchanges whose rows need earlier rows. Bitfinex, Independent Reserve and GMO Coin
  always; Bybit and Phemex only when tickers or derivative values are asked for.
- **Without order books:** in mixed blocks of Upbit, Bithumb and MEXC the book lines are not decoded unless asked for.
  The SHA-256 of the whole block cannot be compared then, only the CRC of each part. Use `verify` to check the
  original.
- **A bundle being written:** the reader waits up to 60 s for an append to end.
- `WSVAULT_READ_NO_INDEX=1` turns the skipping off, to compare results.

### While two collectors receive at once

While a collector is replaced or moved to another computer, two of them receive the same exchange, and both copies are
stored. Reading gives the same record once. This holds for `read`, `get`, Python and Node.js.

- **What counts as the same:** records received by different collectors within 10 seconds, equal in every value but the
  receive time and the place in the message. This covers trades, order books, tickers, mark prices, funding,
  liquidations and candles.
- **What one collector received twice** is given twice. On exchanges without trade ids, identical trades do happen.
- **What only one of them received** is given. A gap of one collector is filled by the other.
- **Order books sent as changes** are followed on one collector at a time. A whole book from the other starts the book
  anew, so a few changes just before it may come again.
- **What still comes twice:** records that differ in any value. Examples are tickers whose sending time differs per
  connection and books sampled at another moment for each connection. Measured in January 2027 over such stretches: none
  of OKX spot's whole books became one, and 990 of 1,614 of Bitget spot's did. On both, trades received by the two came once.
- `read --raw` gives the stored lines of both as they are.

Collectors are told apart by the names of the pieces (`_live_run-`). Files are matched when they are `.wsvault` files of
the same exchange and market in one folder.

## 5. Tables: `table`

Reads tables copied out of a database, without the database.

```sh
wsvault table                                              # the tables, their columns and when they were copied
wsvault table candle_day --where market=KRW-BTC --from 2026-12-01 --to 2026-12-24
wsvault table macro_daily --where series=DGS10 --columns obs_date,value --jsonl
```

- CSV by default, one JSON object a line with `--jsonl`.
- The same column given twice in `--where` picks rows with one of the values.
- A table is a copy of one moment; later changes are not in it.
- The folder is taken from `--tables`, then `WSVAULT_TABLES`, then `wsvault_tables` beside the catalog's folder.

Notices, indicators and other data collected over REST rather than WebSocket: see the
[Collector spec](collector-spec.md#rest-sources).

## Not possible yet

- `get` reads one symbol at a time; only `--plan` takes several.
- Candles are not built from trades.
- `--source all` gives overlapping data as it is, and kinds other than trades and candles are not deduplicated.
- Where two collectors received at once, order books and tickers that differ in any value
  [come twice](#while-two-collectors-receive-at-once). Uncompressed JSONL pieces and files in different folders are not matched.
- Past trades that an exchange sends again on a new connection are repeated by `read` if they are older than 10 seconds.
  `get` leaves them out.
- LBank sends the same trade over its sockets and its REST list; it is given once. Each file counts for itself,
  so `read` may repeat trades where one file follows another. `get` leaves them out.
- Hyperliquid's on-chain fill files (`fills_*`) are registered by name only and do not show per symbol in
  `library find`. `get` works on them.
- The Python and Node.js packages have no `get` or `table`; run the command and read its output.
