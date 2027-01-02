# Korean and US stocks (Namuh Securities)

Prices of Korean and US stocks from the open API of NH Investment & Securities' Namuh (NH PLUG), collected on a schedule. Nothing is received live. Only prices are asked for: the program cannot call the addresses for orders and accounts.

## What is available

| Source | Data | How far back | When it is asked |
|---|---|---|---|
| `namuh-stock-tick` | Korean trades (KRX, NXT) | **last 3 trading days** | every trading day after 20:10 Korean time |
| `namuh-stock-1m` | Korean one-minute candles (KRX, NXT) | **about 30 trading days** | each stock once a week, 1,200 stocks an evening |
| `namuh-stock-1d` | Korean daily candles (KRX, NXT) | 1990 | every trading day |
| `namuh-us-1m` | US one-minute candles, with the hours before and after the market | **about 8 trading days** | every trading day after 04:10 the next morning, US Eastern |
| `namuh-us-1d` | US daily candles | January 2024 | every trading day |

What is older than the periods in bold cannot be had again. `wsvault sources status` says late when one evening was missed, and `lost_from` in `--json` names the day on which data begins to disappear if nothing is done. Holidays are counted as trading days.

For the US the list holds 99 large stocks and 41 ETFs. Give a list of your own with `--list` for others. Asked for US trades, the source answers with the same rows as for one-minute candles.

## What is needed

Without these environment variables the sources are off.

| Variable | Meaning |
|---|---|
| `WSVAULT_KEY_SERVICE` | address of a key service on the same computer, by default `http://127.0.0.1:8000/api/call` |
| `WSVAULT_KEY_OWNER` | whose key is used, by the name the key service knows; there is no default |
| `WSVAULT_NAMUH_STOCKS` | where the list of Korean stocks, `m_new_stock.mst`, lies; for the Korean sources only |

- wsvault neither holds nor reads the broker's key. The key service holds it, and wsvault asks `<address>/namuh/<the broker's own path>` with the headers `X-Program: wsvault` and `X-Key-Owner`. The answer must come back as the broker gave it.
- When the key service itself refuses, its answer has the header `X-Hub-Error`. `busy` and `unreachable` are tried again after a pause; anything else ends the run at once.
- An address that is not on this computer must be `https`.
- The list of stocks is a file the broker publishes. wsvault does not download it: new listings are collected once a newer file is there. `status` says so when the file is older than 35 days.

## Collecting

```sh
wsvault sources run --home ./stocks --only namuh-stock-tick,namuh-stock-1m,namuh-stock-1d
wsvault sources run --home ./stocks --only namuh-us-1m,namuh-us-1d
wsvault sources status --home ./stocks
wsvault read --raw BUNDLE.wsvault        # the answers as received, one question a line
```

- These take long, so they run only when named; `sources run` without names passes them over. Give them a `--home` of their own so that they do not hold up other sources.
- After an interruption the next run goes on with the stocks that are missing.
- Nothing is asked at weekends. On other days one stock that always trades is asked first, and without a new trading day that one question is all.
- A stock is done when its rows reach what is held. The newest moment held is asked for again, because the last trade at 20:00:00 is missing that evening and appears later. So a row can stand in two answers.
- A stock whose rows do not reach back to what is held is named under `gaps` in the result.

Answers received earlier by another program are taken over with `wsvault sources import <source> <folder>`: one `.jsonl` or `.jsonl.gz` file a stock, rows in the form `sources run` writes. The SHA-256 of every row is checked, and what was stored is decoded and compared with what was read. The next run goes on from there.

## When using the data

- What is stored is the answer. **There are no canonical records yet**; read with `wsvault read --raw`. The rows are in `/Output_1` of the answer, always newest first.
- Keys begin with the market of the trade: `KRX:005930`, `NXT:005930`. Both together are the broker's combined prices (UNT), which are therefore not asked for.
- Korean times are Korean time. A one-minute candle is named by the **end** of its minute.
- US times are US Eastern and can go past 24: `253000` is 01:30 on the day after the one written.
- **Korean daily candles are adjusted for splits.** After a split the broker changes all past prices. Answers collected before stay as they are, so ask for everything again with `wsvault sources backfill namuh-stock-1d --from 1990-01-01` to have one consistent series. The row of a split has `flng_cls_code` `4`. Whether trades and minutes are adjusted was not checked.
- Delisted stocks are not given, so a test over the past sees only the survivors.
- The broker's terms for its open API and the exchanges' conditions for market data apply to use and redistribution.
