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
{"t":1797466846106583,"v":"kucoin","s":"futures","p":"{\"topic\":\"...\"}"}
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
- The market word of these bundles is `rest`. They have no canonical records; read them with `--raw`.
- `sources views --out DIR` makes the summaries for the Hub's [market data screens](../integration/hub.md#screens).

## Adding an exchange or a channel

1. Follow the name and envelope rules above.
2. Collect at least one hour, better 12–24 hours. Parsers are written from collected data, never
   from the documentation alone; a field the data cannot settle stays `null`.
3. Note the exchange name and market word, the subscribed channels, the meaning of `c`, and for
   contracts whether they are linear or inverse and their contract size.
