# Collector spec

WSVault archives any line-based JSON, but labels, the catalog and canonical records depend on
two conventions: the **file name** and the **row envelope**. They apply to exchanges with a
parser and to those without one yet, so the data is ready when a parser is added.

## File name

```text
{exchange}_{market}_{YYYYMMDD}T{HHMMSS}Z_{stream}_run-{run_id}.jsonl[.zst]
okx_deriv_20261216T220000Z_raw_run-1797442218226-686816.jsonl.zst
```

| Part | Rule |
|---|---|
| `exchange` | lower-case letters and digits only (no `_`, `.`, `-`); never change the spelling once chosen. The 59 names with a parser are listed in [Exchanges](../exchanges/index.md). The legacy `binancef` reads as Binance `perp`. |
| `market` | `spot`, `perp` (perpetual), `futures` (dated), or `deriv` (several markets on one connection). Keep the same word for the same connection over time. |
| time | the start of the UTC hour bucket, exactly 16 characters (`20261217T010000Z`). |
| `stream` | one word without `_`: `raw`, `trade`, `orderbook`, `top`, `ticker`, `candle`, `liq`, `mark`, `backfill`, … |

- Names are read only when the first word is a known exchange or the whole name has this
  pattern. Folder names are never used.
- The market is taken from the second part only.
- Write a file being filled as `<name>.tmp` and rename it when the hour closes; `*.tmp` files
  are skipped by every command. Reading or packing a folder also skips side files with lower-case `_meta_` in the name.

Labels may also be given explicitly (`pack --exchange okx --market perp --stream raw`). Once
packed, they live inside the archive, so renaming the file does not lose them.

## Row envelope {#row-envelope}

One WebSocket message per line, UTF-8 JSON, ending with `\n`. Three shapes are read:

```json
{"r":1797458400279,"us":1797458400279265,"v":"deribit","c":"btc","m":{"...":"the message as received"}}
{"r":1797458400038,"local_ts_us":1797458400038593,"recv_seq":7886735,"m":{"...":"..."}}
{"p":"{\"topic\":\"...\"}","s":"futures","t":1797466846106583,"v":"kucoin"}
```

| Key | Rule |
|---|---|
| `r` | required: receive time, epoch milliseconds (UTC). |
| `local_ts_us` / `us` | recommended: receive time in microseconds. Priority `local_ts_us` > `us` > `r`. |
| `m` | required: the exchange message **as received** — an object or an array. Do not drop, rename or re-format fields (`"0.010"` stays `"0.010"`). Subscription replies, heartbeats and errors may stay; they count as `rows_unsupported`. |
| `c` | required when one file mixes markets whose channel names collide. **Bybit needs `spot`, `linear` or `inverse`.** Other values are informational. |
| `t`, `s`, `p` | the third shape: `t` receive time (µs), `s` as `c`, `p` the message as a JSON string, exactly as received. |
| other keys | free (`recv_seq`, `session_id`, `conn_epoch`, `collector_id`, …). |

Placement rules:

- Put `m` **last** in the envelope. The parsers of Upbit, Bithumb, Binance, Coinone, Korbit, MEXC and Hyperliquid take
  the first `"m":{` of the line as the payload; their `m` must be an object.
- Do not use the top-level keys `stream`, `raw`, `ts_utc` or `source`; they identify other row
  formats (a Hyperliquid recorder layout and REST backfill rows).
- Decompress text frames (gzip) before writing. Write binary frames (protobuf) as base64 inside
  `m`: `{"protobufBase64":"..."}`.
- **Leave out messages about the connection.** Signs of life (`ping`/`pong`, heartbeats), answers to a
  subscription and refusals are not market data, and a refusal may name your IP address. Log refusals
  instead. Some exchanges put the first book inside the "subscribed" answer (dYdX): keep every message that
  holds content.
- **Channel numbers** (Bitfinex `chanId`): a row carries a number instead of a symbol, and only the
  connection's `subscribed` replies say what it means. Do not store the replies: write the meaning into
  `c` of every row, as `channel:symbol` (`channel:key` for `candles` and `status`), and leave `m` as
  received. Every row then names its symbol, wherever a file begins.
  `{"r":1798527623065,"us":1798527623065697,"v":"bitfinex","c":"trades:tBTCUSD","m":[917932,"te",[7,1798527623000,0.1,45469]]}`
  Collectors before 0.8.0 wrote the replies again at the start of every hour file. Those files are still read.
- Mark rows recovered from a REST history so they are not mistaken for live data
  (`"source":"rest-agg"` for MEXC trades). They become trades with `is_backfill: true`.

## What the exchange sends and what is stored {#wire-vs-stored}

The collector does not rewrite a message. The text under `m` is the frame as the exchange sent it (only a trailing line break is removed): it is not serialised again and no number changes shape. In these cases, though, the stored row is not the bytes that came over the socket.

**Every exchange**

| Difference | What happens |
|---|---|
| An envelope is added | The receive time (`r`, `us`: the collector's clock), the exchange (`v`) and the connection's label (`c`) around the message |
| Messages about the connection are not stored | Pings, pongs, heartbeats, answers to a subscription, greetings, status notices, refusals. They are not market data and are no part of the original. A message that is not recognised is stored |
| Compressed frames are stored unpacked | A frame sent as gzip, zlib or deflate is stored as its text. The content is the same; the compressed bytes are not kept |
| Text that is not JSON | Stored as one JSON string when it does not start with `[` or `{` |
| Rows the collector adds | REST answers such as market lists, as `"c":"rest_meta"` with `m` = `{"url","sha256","body"}`: when they change and once a day |
| Thinned books and tickers | Book and ticker rows that arrive more often than the interval set are kept once an interval for each symbol. A kept row is unchanged and no book level is cut. Trades, liquidations, funding and candles are never thinned |
| Order | Within one socket, the order of arrival. With several sockets `us` may be slightly out of order |
| Repeats | Nothing is deduplicated when writing. For about 30 seconds while a collector is replaced, the old and the new one both receive, so a message is in two files. After a reconnect the exchange's first book is stored again |

**By exchange**

| Exchange | Difference |
|---|---|
| MEXC spot | Sent as protobuf. The known fields are given as JSON and the whole frame is kept beside them in `protobufBase64` (the original can be rebuilt from it). `c` is `public<number>` |
| Bitfinex | A data row carries only a channel number. Its meaning is read from the subscription answers and written in `c` as `channel:symbol` (`trades:tBTCUSD`); the answers and `hb` rows are not stored. `m` is the array as received. Files recorded before 0.8.0 have the connection's label in `c` and still hold the answers |
| bitbank, CoinDCX, KuCoin, Lighter, BloFin, HTX, BingX | Stored as `{"p":"…","s":…,"t":…,"v":…}`, where `p` is the message as a string. bitbank and CoinDCX speak socket.io: only frames starting with `42` are kept, and that number stays in `p` |
| HTX, BingX, BitMart, Bitrue, DigiFinex | Compressed frames stored unpacked |
| Upbit, Bithumb | JSON sent in binary frames is stored as text. The short field names (`ty`, `cd`) are the `SIMPLE` format the collector asks for: the exchange sends them so |
| Bitkub, Indodax | A frame of several lines becomes one row a line (same time). `global.ticker` lines are not stored. For Bitkub only trade, ticker and book-change frames are kept |
| Bitso | At every connection the whole book fetched over REST is added as `"c":"rest_snap"` |
| Bybit, Polymarket, edgeX | At every connection the instrument or market list is added as `rest_meta` rows. edgeX's channels name a contract by number, and this list ties numbers to names |
| Bybit, OKX, Gate, MEXC futures | For a symbol with an interval, a whole-book channel (`orderbook.1`, `books5`, …) is taken and thinned instead of the book changes, which are then not subscribed or not stored for that symbol |
| Bitget, Coinbase, Kraken spot, KuCoin, HTX, BingX, Bitstamp, Bitvavo, Hyperliquid and others | These offer book changes only. For a symbol with an interval the book is not subscribed at all (trades are) |

The intervals are in the collector's settings (`ob_ms`, `ticker_s` and others); 0 stores everything. For an exchange taken with all its symbols and no setting, the default symbols are kept whole and the others get one book row every 60 seconds and one ticker row every 10.

## After packing

```sh
wsvault verify FILE.wsvault          # full restore and SHA-256 check
wsvault read --summary FILE.wsvault  # rows_unknown and rows_bad should be 0
```

Delete the source only after `verify` passes.

`read --summary` also takes `.jsonl` and `.jsonl.zst` files that are not packed yet. A `.zst` still being written ends in
`read failed (a zstd file cut short?)`. An exchange without a parser gives `unsupported exchange`; `read --raw` shows its
lines.

## Exchanges whose sockets leave trades out

Some exchanges send only part of their trades over WebSocket (LBank about half). Ask their REST list of trades as well
and write the new ones as one row:

```json
{"r":1798428036100,"m":{"type":"rest_trades","pair":"gm_usdt","hole":false,"data":[{"date_ms":1798428035747,"amount":3989,"price":0.0009579,"type":"sell_ioc"}]}}
```

`hole` is `true` when more trades happened between two questions than the list can hold, so some were missed. The
collector that comes with WSVault fits the pause between questions to how fast each symbol trades. A trade that came
both ways is given once when read.

## Data collected over REST {#rest-sources}

Notices, indicators, rates, funding history and other data without a WebSocket are asked for on a schedule by
`wsvault sources`. Each source is a declaration: address, symbols, interval and the pause between questions.

```sh
wsvault sources list                               # what is asked how often, and why one is off
wsvault sources run                                # ask once what is due, then end
wsvault sources status                             # exit code 2 when something is late
wsvault sources backfill fear-greed --from 2018-02-01
wsvault read --raw BUNDLE.wsvault                  # the answers as received, one question a line
wsvault sources list --where nature=official --where class=economy
wsvault sources tidy                               # pack a finished month's answers together; run does this itself
```

- Call `run` every hour. What was missed is asked from where the data ended. `--brief` ends with a one-line summary.
- What is stored is the answer. A row has the receive time `r`, the source `src`, the question `key` and `url`,
  `status`, `sha256`, `bytes` and `body`; `same_as` instead of the body when the answer equals the one before, `error`
  when it failed. So "nothing changed" and "not collected" can be told apart.
- There are three kinds. `backfillable` can be asked again at any time. `window` gives only recent days and `snapshot`
  only the moment; what these two miss for long is lost.
- After a 429, 418, 403 or 451 the host is not asked again in that run, then rests for 1, 12 and 24 hours in turn.
- Keys are read from environment variables. A stored address holds only the variable's name, and a source without its
  key is off.
- [Prices of stocks](../history/namuh.md) are asked for through a key service on the same computer, and only when named.
- The market word of these bundles is `rest`. They have no canonical records; read them with `--raw`.
- Answers are written smaller as they gather. At its end `run` packs a bundle together once more than 24 small pieces
  have piled up, and the whole month once more when it is over. Rows, members and checksums stay the same, and the old
  file is replaced only after the new one has been read back in full.
- `sources views --out DIR` makes the summaries for the Hub's [market data screens](../integration/hub.md#screens).

### Who states a value, and about what {#source-labels}

Every source has a label. Nothing is added to the stored answers: the labels are a table in the program, looked up by
the source's name, so bundles collected earlier show them too. `sources list` prints one line, `--json` everything with
the meaning of each word.

| Label | Meaning |
|---|---|
| `publisher`, `site` | who states the value, and where it was fetched; the two may differ (a Fed rate fetched from FRED) |
| `dataset` | what the publisher calls it |
| `class` | what it is about: coin, stock, fund, bond, currency, commodity, derivative, index, economy, chain, protocol, venue, company, whole market, other |
| `venue`, `market` | the exchange and market when it is one exchange's data; the Hub shows such data under that exchange |
| `topics` | fixed words such as funding, open interest, interest rates, notices |
| `subject` | the field that names the thing (`at`) and the kind of identifier (`scheme`) |
| `unit`, `currency`, `frequency` | unit, currency, how often a value comes |
| `time` | three moments: the one the value is of (`value`), of its publication (`published`), of its receipt (`received`, always `r`); one the answer does not carry is left out |
| `revised` | whether the publisher changes past values later |
| `nature` | how exact it is, below |

| `nature` | Meaning | An exact value? |
|---|---|---|
| `official` | said by the party that sets or settles it: an exchange on its own market, a central bank on its rate | yes |
| `measured` | read or counted from a chain's record | yes |
| `index` | exists only by its maker's formula: a fear and greed index | as published |
| `text` | not a number: notices, news | as written |
| `derived` | worked out by a third party from others' values: value locked, market cap | no; another method gives another value |
| `compiled` | a third party's list: hacks, unlock schedules, contract addresses | no; it may miss or err |
| `estimated` | statistics from samples or approximations | no; revised later |
| `unknown` | cannot be told | unknown |

Identifiers differ too. An ISIN, a FRED series id or a chain with a contract address names one thing. An exchange's
symbol is certain only on that exchange, and only until the name is given to another coin. A coin ticker such as `ACT`,
or a name, can be several coins. `certain` of the `scheme` says so: `yes`, `within` or `no`.

## Adding an exchange or a channel

1. Follow the name and envelope rules above.
2. Collect at least one hour, better 12–24 hours. Parsers are written from collected data, never
   from the documentation alone; a field the data cannot settle stays `null`.
3. Note the exchange name and market word, the subscribed channels, the meaning of `c`, and for
   contracts whether they are linear or inverse and their contract size.
