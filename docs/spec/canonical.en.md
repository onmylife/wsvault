# Canonical schema (v1)

`wsvault read` turns rows into records of seven types with one header. Records are a derived view:
the rows are restored byte for byte first, nothing is stored, and the archive is unchanged.
Output is JSON Lines, one record per line, keys in the order below; Python and Node.js yield the
same objects.

**Rule:** a channel the collected data could not settle is not normalized (`rows_unsupported`; its
rows stay in the archive), and a field it could not settle is `null`. Nothing is mapped from
exchange documentation alone, and no unit is guessed.

!!! note "Not normalized is not \"not stored\""
    `pack` keeps every row of every exchange, 100% losslessly; `unpack` and `read --raw` give them
    back byte for byte. "Not normalized" (`rows_unsupported`) only means that `read` makes no
    canonical record of the row.

## Historical L2 without a collector envelope

Bybit `orderbook.<depth>.<symbol>` and OKX `instId/action/ts/asks/bids` downloads
produce one `orderbook` per row. With no receive clock, the exchange timestamp `ts`
(Unix milliseconds) provides both `recv_ts_ns = ts × 1,000,000` and
`event_ts_us = ts × 1,000`. The receive time is a proxy. Do not use it to measure latency.
The catalog uses the same time. Collector envelopes retain their existing clock rules.

Bybit `snapshot` and `delta` use `data.b` and `data.a`, the topic depth and `data.u`
for both sequence bounds. The linear `*_ob500.data` filenames default to `perp`.
Use `--market spot` for spot data. OKX `snapshot` and `update` use the first two
fields of each `[price, size, count]` or `[price, size, "0", count]` level. Depth is
`null` and missing sequence numbers stay `null`. The archive retains every field.

## Types

- **Decimals** are JSON strings with the exchange's own digits (`"0.010"` stays `"0.010"`;
  exponents are expanded by shifting digits). Computed values (`quote_qty`, `mid_px`, `spread`,
  contract conversions) use exact fixed-point arithmetic and are `null` on overflow. No floating
  point is involved anywhere.
- **Times** are integers: `*_ts_ns` nanoseconds, `*_ts_us` microseconds since the Unix epoch, UTC.
- **Side** is an integer: `1` buy, `-1` sell, `0` not settled by the data.
- **Units:** `*_px` in the quote currency, `*_qty` / `*_base` in the base currency,
  `*_quote` in the quote currency, `raw_contracts` in the exchange's contracts.

## Header (every record)

| Field | Type | Null | Meaning |
|---|---|---|---|
| `schema_ver` | int | no | `1` |
| `record_type` | string | no | `trade`, `bbo`, `ticker`, `orderbook`, `derivative`, `candle`, `option_trade` |
| `exchange` | string | no | exchange name ([list](../exchanges/index.md)) |
| `market_type` | string | no | `spot`, `perp`, `futures`; `option` (only on `option_trade`) |
| `symbol` | string | no | `BASE-QUOTE`, upper case (`BTC-USDT`; dated futures `BTC-USD-261225`) |
| `raw_symbol` | string | no | exchange symbol. Tokocrypto depth stream prefixes are uppercased to match trades |
| `recv_ts_ns` | int | no | receive time (see [Times](#receive-and-exchange-time)) |
| `event_ts_us` | int | no | exchange time; the receive time where the row has none |
| `recv_seq` | int | no | 0-based row of the input (`read --source-row N` prints it) |
| `sub_idx` | int | no | 0-based event within the row |

## `trade`

| Field | Type | Null | Meaning |
|---|---|---|---|
| `trade_id` | string | no | exchange id; generated (`{event_ts_us}_{i}`) where none is sent |
| `price` | decimal | no | |
| `base_qty` | decimal | yes | base quantity; null for contracts without a confirmed size |
| `quote_qty` | decimal | yes | `price × base_qty`, or the USD amount of inverse contracts |
| `side` | int | no | taker side |
| `is_snapshot` | bool | no | part of a recent-trades snapshot (may repeat earlier trades) |
| `is_liquidation` | bool | yes | null where the feed does not say |
| `raw_contracts` | decimal | yes | contract count as sent (contract markets) |
| `is_backfill` | bool | — | present (and `true`) only on trades recovered from REST history |

## `bbo`

| Field | Type | Null | Meaning |
|---|---|---|---|
| `bid_px`, `ask_px` | decimal | yes | best bid / ask |
| `bid_qty`, `ask_qty` | decimal | yes | null where sizes are not in base units |
| `mid_px`, `spread` | decimal | yes | computed when both sides are present |
| `update_id` | int | yes | exchange update id |

## `ticker`

| Field | Type | Null | Meaning |
|---|---|---|---|
| `last_px`, `last_qty` | decimal | yes | last trade |
| `bid_px`, `bid_qty`, `ask_px`, `ask_qty` | decimal | yes | best quotes |
| `open_24h`, `high_24h`, `low_24h` | decimal | yes | as sent; see the venue page for the window |
| `vol_24h_base` | decimal | yes | base volume |
| `turnover_24h_quote` | decimal | yes | quote volume |
| `window_type` | string | no | `rolling_24h` |

Prices of `0` (a day's first tick on some venues) are written as `null`.

## `orderbook`

| Field | Type | Null | Meaning |
|---|---|---|---|
| `is_snapshot` | bool | no | `true`: the whole book (or its top N); `false`: changes |
| `depth_limit` | int | yes | N of a top-N snapshot |
| `seq_start`, `seq_end` | int | yes | first / last update id covered |
| `seq_prev` | int | yes | id of the previous message, where sent |
| `checksum` | int | yes | exchange checksum as sent (OKX `books`, Kraken spot, Bitget `books`) |
| `bids`, `asks` | `[level, …]` | no | bids descending, asks ascending; in a change, `qty` `"0"` deletes the level |

A base level remains `[price, qty_base]`. Inverse levels have a null second slot and one named amount in the third slot.
OKX USD contracts use `["45677.4", null, {"qty_contracts":"639.8"}]` (contract count, no multiplier).
Bybit inverse and Deribit inverse perpetuals use `["45677.4", null, {"qty_quote":"20"}]` (USD).
Linear contracts whose size is not confirmed (OKX, Gate, KuCoin, HTX, BloFin) also give the count as `{"qty_contracts":…}`.
Never infer base quantity from price. A zero named amount deletes the price on updates.
An empty side remains `[]`. Consumers must accept both lengths. This does not change BBO or option handling.

Padding levels (price or quantity 0) in snapshots are dropped.

## `derivative`

| Field | Type | Null | Meaning |
|---|---|---|---|
| `sub_event` | string | no | `mark_funding`, `open_interest`, `liquidation` |
| `mark_px`, `index_px` | decimal | yes | |
| `funding_rate`, `next_funding_rate` | decimal | yes | per funding interval |
| `funding_interval_sec` | int | yes | |
| `next_funding_ts_us` | int | yes | |
| `open_interest_base`, `open_interest_quote` | decimal | yes | |
| `liq_side` | int | yes | the liquidation **order's** side: `1` sell (a long closed), `-1` buy |
| `liq_px`, `liq_base_qty` | decimal | yes | |
| `liq_contracts` | decimal | — | contracts liquidated; present only where the base amount is not known, as on Binance coin-margined liquidations |

Fields that do not belong to the `sub_event` are `null`.

## `candle`

| Field | Type | Null | Meaning |
|---|---|---|---|
| `interval` | string | no | as sent (`1m`, `1h`, …) |
| `interval_sec` | int | yes | null for calendar intervals (months) |
| `open_ts_us` | int | no | start of the candle |
| `open`, `high`, `low`, `close` | decimal | no | |
| `vol_base`, `turnover_quote` | decimal | yes | |
| `trade_count` | int | yes | |
| `is_closed` | bool | yes | only where the exchange sends it; updates of the open candle are included |

## `option_trade`

Option trades (Deribit). They are a type of their own, never `trade`: an option's price is a
premium, and for inverse options it is in the coin itself, so `-t trade` never mixes them with
spot or perp prices. Header: `market_type` `option`; `symbol`
`UNDERLYING-INDEXCCY-YYMMDD-STRIKE-C|P` (`BTC-26FEB27-56000-C` → `BTC-USD-270226-56000-C`,
`ETH_USDC-25DEC26-3000-P` → `ETH-USDC-261225-3000-P`; a `d` in the exchange's strike is its
decimal point, `0d625` → `0.625`); `raw_symbol` as sent.

| Field | Type | Null | Meaning |
|---|---|---|---|
| `trade_id` | string | no | exchange id |
| `price` | decimal | no | premium per unit of underlying, in `price_ccy` |
| `price_ccy` | string | no | taken from the symbol: inverse options (`BTC-…`, `ETH-…`) the coin (`BTC`, `ETH`); linear options (`…_USDC-…`) `USDC` |
| `base_qty` | decimal | yes | underlying amount (one contract = one unit of underlying; equal to the contract count on every collected trade) |
| `premium` | decimal | yes | `price × base_qty`, in `price_ccy` |
| `side` | int | no | taker side |
| `is_liquidation` | bool | yes | `true` when the trade carries a `liquidation` field, else null |
| `raw_contracts` | decimal | yes | contract count as sent |
| `underlying` | string | no | `BTC`, `ETH`, … |
| `strike` | decimal | no | in the index currency: USD for inverse options, USDC for linear ones |
| `option_type` | string | no | `C` call, `P` put |
| `expiry_ts_us` | int | no | expiry date of the symbol at **08:00 UTC** (Deribit's expiry time) |
| `iv_pct` | decimal | yes | implied volatility **in percent** (`"57.91"` = 57.91 %, not 0.5791); `null` when the exchange sent `0` or `999` or more (no volatility solved) |
| `index_px` | decimal | yes | underlying index price at the trade (USD / USDC) |
| `mark_px` | decimal | yes | the option's mark price, in `price_ccy` |
| `block_trade_id` | string | yes | block trade the leg belongs to; null for order-book trades |
| `block_trade_leg_count` | int | yes | legs of that block trade |
| `combo_id` | string | yes | combo instrument the leg belongs to (`BTC-CS-18DEC26-44500_46000`) |
| `combo_trade_id` | string | yes | trade of the combo |

**Block and combo trades:** every leg is a record of its own, on its own option, with its own
price, quantity and side, exactly as the exchange reports it. Legs are not merged and not
dropped; they are marked: `block_trade_id` + `block_trade_leg_count` for block trades (negotiated
off the book), `combo_id` + `combo_trade_id` for legs of a combo. For order-book trades only,
keep `block_trade_id == null`; to put a block trade back together, group by `block_trade_id`;
a combo by `combo_trade_id` (or `combo_id` and `event_ts_us`). The legs of one row share
`recv_seq` and differ in `sub_idx`. Combo instruments themselves (`trades.option_combo.*`),
option tickers and option order books are not normalized (`rows_unsupported`; raw rows kept losslessly).

## No-guess mapping

- **Contracts** become `base_qty` only with a contract size the data confirms (for example by
  `volume × size = base volume` in the exchange's own tickers). The count stays in
  `raw_contracts`. Confirmed sizes: OKX `BTC-USDT-SWAP` 0.01, `ETH-USDT-SWAP` 0.1; Gate `BTC_USDT`
  0.0001, `ETH_USDT` 0.01; KuCoin `XBTUSDTM` 0.001, `ETHUSDTM` 0.01; HTX `BTC-USDT` 0.001,
  `ETH-USDT` 0.01. Other contracts have `base_qty: null`.
- **Inverse contracts** count in USD: their trades give `quote_qty` (and `raw_contracts`), never
  `base_qty`. See the inverse levels above.
- **Options:** Deribit option trades are [`option_trade`](#option_trade) records. Option tickers,
  books and other exchanges' options are not normalized (`rows_unsupported`; raw rows kept losslessly).
- **Ticker windows** are not adjusted: a venue whose open / high / low are per trading day keeps
  them, and its page says so.
- **Sides** are the taker's; feeds that send the maker's side are inverted; where the data does
  not settle it, `0`.

## Receive and exchange time

`recv_ts_ns` is the collector's receive time, from the envelope, in this order:

1. `local_ts_us` × 1000
2. `us` × 1000
3. `r` (milliseconds) × 10⁶
4. the third envelope shape's `t` (µs), or a recorder's `ts_utc` (ISO 8601, to the nanosecond)

`event_ts_us` is the exchange's time as sent (its unit detected by magnitude: s, ms, µs or ns).
Exchange times are never adjusted or corrected against the receive time. Where a row has no
exchange time, `event_ts_us` is the receive time. Filters (`--from`, `--to`) select by receive
time.

## Labels

The exchange and market of an input are resolved in three steps, and `labels_from` in the summary
names the one used:

1. `--exchange` / `--market` options (`options`);
2. the labels inside a WSA4 archive (`metadata`; a `deriv` label reads as `perp`);
3. the collector file name (`file_name`; see [Collector spec](../guide/collector-spec.md)).

Exchanges whose rows name the market (OKX `-SWAP`, Bitget `instType`, Gate `futures.*`, KuCoin
`/contract*`, Bybit's envelope `c`) set it per record.

With no label, `read` stops and names the exchanges whose parsers recognise the first 400 rows:
`exchange unknown …; its first rows look like okx (100% recognised): --exchange okx`. This is a
hint, never a label.

When the labels come from the archive or the file name, they are checked at the end of each
input. A `label_warning` is added to the summary when:

- more than half the rows are of no shape the labelled exchange sends, and its parser is not
  among those that recognise them (`rows_look_like` names those that do); or
- a `spot` label meets rows only a derivatives connection sends (`perp_rows`).

## Connection state across hours

Some feeds need the connection's earlier messages: Bitfinex channel numbers (files from before 0.8.0), Bybit ticker
snapshots, Phemex field names (since 0.8.0 the Phemex 24-hour pack is read in any hour file). When an input directly follows an earlier hour of the same run
(same file name but for the hour stamp, same exchange), `read` continues with that hour's state
and the summary says `state_from_hour`. Read alone, such an hour gives `rows_unknown`. Collectors
should write the name of a Bitfinex channel into every row instead
([Collector spec](../guide/collector-spec.md#row-envelope)).

## REST backfill

Trades recovered from a REST history after a WebSocket gap (MEXC `"source":"rest-agg"` rows)
carry `"is_backfill": true`. They may repeat WebSocket trades of the same hour, so they are left
out unless `--include-backfill` (`include_backfill=True`, `includeBackfill: true`) is given; the
summary then reports `backfill_records_excluded`. In `wsvault get` the option is `--refilled`.

## Audit counters

`read --summary` prints one JSON document, with an entry per input, instead of the records:

```json
{
  "files": [
    {
      "exchange": "bybit",
      "input": "bybit_deriv_20261216T230000Z_raw_run-1-1.jsonl.wsvault",
      "labels_from": "metadata",
      "market_type": "perp",
      "records": {"candle": 11, "derivative": 7, "orderbook": 6, "ticker": 11, "trade": 13},
      "rows": 50,
      "rows_bad": 0,
      "rows_unknown": 0,
      "rows_unsupported": 12,
      "rows_with_records": 38
    }
  ],
  "schema_ver": 1
}
```

| Field | Meaning |
|---|---|
| `rows` | rows read |
| `rows_with_records` | rows that gave one or more records |
| `records` | records per type |
| `rows_unsupported` | rows the parser knows but does not normalize (subscription replies, heartbeats, option tickers and books, …); stored losslessly like every row, `read --raw` gives them |
| `rows_unknown` | rows of no shape the parser knows: a new channel or envelope, or a missing connection state (stored losslessly as well) |
| `rows_bad` | rows of a known shape with a required field missing or malformed |
| `labels_from` | `options`, `metadata`, `file_name` (joined by `+` when they were combined) |
| `label_warning` | present when the labels look wrong (see [Labels](#labels)) |
| `state_from_hour` | present when the connection state came from the previous hour |
| `backfill_records_excluded` | present when backfill trades were left out |

`rows_unknown` and `rows_bad` should be 0 on data a collector writes as specified.

## Roadmap

- `qty_unit` on records, so contract quantities can be given with their unit instead of `null`.
- A record for volatility indexes (Deribit DVOL), now not normalized (`rows_unsupported`; the raw rows are archived).

## Asia-Pacific markets

Parser version 4 recognizes JPY, TWD, THB, AUD and INR quotes. bitFlyer FX_BTC_JPY and GMO Coin BTC_JPY use the `perp` bucket to distinguish them from spot. This classification implies no funding or contract terms.

## Linear perpetual quantities

BloFin BTC-USDT trades retain `raw_contracts` and multiply by 0.001 for BTC. Lighter market 1 supplies BTC sizes and USD amounts directly. Both books use `qty_base`.

## Bitkub · parser_version 6

Bitkub `depthchanged` (pairing_id 1) is a two-sided BTC-THB snapshot at receive time. Bids descend and asks ascend. Each side has 100 levels in the feed. `price` is THB per BTC, `base_volume` is BTC and `quote_volume` is the THB amount. Preserve source order. Single-sided and duplicate-price lists remain excluded.

## The 16 exchanges of 0.8.0 · parser_version 8 {#new-venues}

Aster, BitMart, Bitrue, Bitunix, CoinEx, Coins.ph, DigiFinex, HashKey, LBank, NDAX, Orderly, Pionex, Poloniex, Polymarket,
Toobit and WEEX are read as records. What the collected rows did not confirm is left empty.

- `side` is `0` for every trade of Bitrue, Toobit and CoinEx, and for LBank trades sent as a plain `buy` or `sell`.
- No quantities on the coin-margined markets of CoinEx futures: trades have a price only, and there are no
  order book records.
- On the coin-margined markets of Bitunix a quantity is an amount in USD: trades give `quote_qty` and no `base_qty`,
  and books use `qty_quote`.
- Where the exchange sends no trade id (BitMart, Bitunix, LBank, Orderly, Polymarket, WEEX), `trade_id` is made as
  `{event_ts_us}_{i}`.
- On Polymarket `symbol` is the id of the outcome token and the price is USDC per share.

Earlier archives are read without packing them again. `pack ARCHIVE -o NEW` refreshes the symbols in their catalog.
