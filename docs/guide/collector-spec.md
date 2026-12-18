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
| `exchange` | lower-case letters and digits only (no `_`, `.`, `-`); never change the spelling once chosen. The 24 names with a parser are listed in [Exchanges](../exchanges/index.md). The legacy `binancef` reads as Binance `perp`. |
| `market` | `spot`, `perp` (perpetual), `futures` (dated), or `deriv` (several markets on one connection). Keep the same word for the same connection over time. |
| time | the start of the UTC hour bucket, exactly 16 characters (`20261217T010000Z`). |
| `stream` | one word without `_`: `raw`, `trade`, `orderbook`, `top`, `ticker`, `candle`, `liq`, `mark`, `backfill`, … |

- Names are read only when the first word is a known exchange or the whole name has this
  pattern. Folder names are never used.
- The market is taken from the second part only.
- Write a file being filled as `<name>.tmp` and rename it when the hour closes; `*.tmp` files
  are skipped by every command.

Labels may also be given explicitly (`pack --exchange okx --market perp --stream raw`). Once
packed, they live inside the archive, so renaming the file does not lose them.

## Row envelope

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

- Put `m` **last** in the envelope. Several parsers take the first `"m":{` of the line as the
  payload.
- Do not use the top-level keys `stream`, `raw`, `ts_utc` or `source`; they identify other row
  formats (a Hyperliquid recorder layout and REST backfill rows).
- Decompress text frames (gzip) before writing. Write binary frames (protobuf) as base64 inside
  `m`: `{"protobufBase64":"..."}`.
- **Channel numbers** (Bitfinex `chanId`): the meaning of a number is only in the connection's
  `subscribed` replies. At the start of every hour file, write those replies again, with their
  original receive time and text. They produce no records, so repeating them is harmless. Without
  them, an hour can only be read right after the previous hour of the same run (the summary then
  says `state_from_hour`).
- Mark rows recovered from a REST history so they are not mistaken for live data
  (`"source":"rest-agg"` for MEXC trades). They become trades with `is_backfill: true`.

## After packing

```sh
wsvault verify FILE.wsvault          # full restore and SHA-256 check
wsvault read --summary FILE.wsvault  # rows_unknown and rows_bad should be 0
```

Delete the source only after `verify` passes.

## Adding an exchange or a channel

1. Follow the name and envelope rules above.
2. Collect at least one hour, better 12–24 hours. Parsers are written from collected data, never
   from the documentation alone; a field the data cannot settle stays `null`.
3. Note the exchange name and market word, the subscribed channels, the meaning of `c`, and for
   contracts whether they are linear or inverse and their contract size.
