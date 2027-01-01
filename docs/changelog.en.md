# Changelog

## 0.8.0 (in preparation, as of 2026-12-29)

**First of all:** programs up to 0.7.1 may not read archives written by 0.8.0. Update the readers first, then the
writers. Archives of all earlier versions are read as before.

- **The guide's tables of size and speed keep themselves current.** A scheduled job measures the [benchmark samples](reference/samples.md) as Parquet and at levels 1 to 5 and rewrites the tables of the exchange pages and of [Benchmarks](reference/benchmarks.md). The tables that were measured once by hand are gone; a cell not measured yet shows `–`.
- **Level 5 computes what the rows already say.** Some fields follow from the rest of the rows: Hyperliquid's trade hash, the totals of an Upbit or Bithumb order book, the checksum of a Kraken order book. Level 5 now leaves them out and computes them again on reading, when that gives the same bytes and a smaller file. Five whole samples were 26.7% smaller together: Hyperliquid perpetual 42.2%, Kraken spot 22.0%, Kraken futures 18.6%, Upbit spot 16.3%, Bithumb spot 10.7%. Files of other exchanges stay the same size. Writing such a file takes up to twice as long. Programs older than this version cannot read such a file.
- **Level 5 is about a fifth smaller.** The rows are coded a second way (codec 9) and the smaller result is kept. On 20 samples it was 21.8% smaller on average and none grew. Writing takes about 9 times as long and reading runs at 0.1 to 0.5 MB a second. Programs older than this version cannot read such a file. Other levels and level 5 files written before are unchanged.
- **16 more exchanges, 59 in all, are read as records:** Aster, BitMart, Bitrue, Bitunix, CoinEx, Coins.ph, DigiFinex,
  HashKey, LBank, NDAX, Orderly, Pionex, Poloniex, Polymarket, Toobit and WEEX. What was not confirmed is left empty
  ([schema](spec/canonical.md#new-venues)). BitoPro's trades and tickers are read too. Catalog `parser_version` is 8.
- **Reading without choosing files:** register folders with `library`, and `get` finds data by exchange, kind, symbol
  and day. `--fetch` downloads history that is missing. `table` reads tables copied out of a database. See [Finding and
  reading data](guide/reading.md).
- **Reads of a time range or a symbol are faster**; blocks that are not needed are not decoded. Trades of KuCoin
  futures and funding rates of BloFin are no longer missing from reads by time.
- **Corrected values:** units, times and symbols that were wrong on several exchanges. The originals were never
  affected; reading again is enough.
- **Levels 4 and 5 are smaller, and level 4 is several times faster**, with a layout that splits rows into fields for
  any exchange. See [Compression levels](guide/compression-levels.md).
- **Level 1 stores a `.jsonl.zst` file byte for byte**; `unpack --as-is` gives the file back.
- **`-j auto`** fits the number of blocks done at once to idle cores, free memory and the disk.
- **`upgrade`** packs again only the blocks of a folder that are below a level or made by an older method.
- **`pack --append` copies the blocks of archive inputs** when `-l` is not given; it packed them again at level 4
  before. Folders with very many small files are split into parts.
- **`pack` does not write a block it cannot restore:** each transformed block is turned back and compared first.
- **Hub and collectors:** a central Hub, storage PCs that fetch directly, replacing a collector without a gap, whole
  symbol lists with thinning, and market data screens. See [Hub operations](integration/hub.md).
- **REST data:** `sources` collects notices, indicators and the like on a schedule. See [Collector
  spec](guide/collector-spec.md#rest-sources).
- **Candles are read several times faster:** `get` reads the rows once, finds files through an index of symbols and no longer opens the neighbouring months. Candles an exchange offers for download are read from the downloads only (`--source all` reads collected files too). See [Finding and reading](guide/reading.md).
- **Joining small files:** `library gather` joins candle files kept per symbol into one a month, and with `--years` the months of finished years into quarters, halves, a year or several years; files of small blocks, as daily and hourly candles, are then written anew and shrink further. See [Spreading storage
  over places](guide/storage.md).
- **Storage places:** `library shelve` moves finished months to another drive or Google Drive. See [Spreading storage
  over places](guide/storage.md).

## 0.7.1 (2026-12-20)

- Bitkub `depthchanged` now yields L2 snapshots. Catalog `parser_version` is 6.
- The default rollover threshold is 4 GiB. Split bundles use `.part001`, `.part002` and recover interrupted first splits on append. Legacy parts remain readable.
- Merge and split independent compressed blocks without re-encoding. Use `verify --last` or `verify --member NAME` for a targeted check. The format and codecs remain compatible with 0.7.0.

## 0.7.0 (2026-12-20)

- **43 of 43 exchanges have Canonical parsers.** Coverage grew from 24 to 43 across three groups. The eight introduced in 0.6.1 were Backpack, Bitso, Bitvavo, Coincheck, Independent Reserve, Indodax, MAX and Tokocrypto. This release adds bitFlyer, GMO Coin, bitbank, BitoPro, Bitkub, BTC Markets and CoinDCX in APAC, plus BtcTurk, Foxbit, BloFin and Lighter. No listed exchange remains archive-only. Unsupported channels remain available with `read --raw`.
- Catalog `parser_version` is 5. Tokocrypto depth and trade symbols now share uppercase spelling.
- Bybit, OKX and Deribit inverse books preserve each level as `["price", null, {"qty_contracts":"..."}]` or `["price", null, {"qty_quote":"..."}]`. No base size is inferred.
- Stream `.gz`, `.zip` and `.tar.gz` into `pack` and `read` without extracting to disk. Official Bybit and OKX order books without collector envelopes use exchange timestamps. Catalog construction validates levels without building full books.
- New adapters are `okx_l2(26)` v3, `bybit_ob(27)` v2 and `derived_amounts(28)` v1. Bybit CSV and Bitso amount predictions preserve differing spellings literally.
- **Readers through 0.6.x cannot decode blocks using these new adapters.** Upgrade readers first. Existing adapter 24 remains readable. SHA-256 verification is strict by default. Only `unpack --allow-derived-mismatch` can keep a single unverified output after a derived block hash mismatch. CRC and decoding errors still fail.

## 0.6.1 (2026-12-19)

- **Eight more exchanges in `read`:** Backpack (spot and perps: trades, best quotes, book updates,
  mark price and funding, open interest, candles), Bitso (trades, REST book snapshots), Bitvavo
  (trades, book updates, 24-hour tickers, candles), Coincheck (trades, book updates), Independent
  Reserve (trades, each once although it comes on every ticker channel), Indodax (trades, book
  snapshots), MAX (trades, books, tickers, candles), Tokocrypto (trades, 20-level books, tickers).
  Taker sides and units were checked on collected data; order-by-order feeds with no snapshot
  (Bitso `diff-orders`, Independent Reserve order events) stay not normalized (raw kept losslessly).
  Archives of these exchanges packed earlier are read as they are; `pack ARCHIVE -o NEW` (no `-l`)
  refreshes their catalog.
- A row holding several messages of one WebSocket frame (`"m":{..} {..}`, Indodax) gives the
  records of every message instead of counting as `rows_unknown`.
- Symbols ending in `IDR` and `TWD` are split (`BTCIDR` → `BTC-IDR`).

## 0.6.0 (2026-12-19)

**The command line is new:** five commands for data (`pack`, `unpack`, `read`, `verify`,
`inspect`) and three for diagnosis (`events`, `explain`, `diff`). The other commands of 0.5 are
removed; see the [command map](guide/merging-and-migration.md#commands-of-05). Archives of 0.5 and
older are read as before, and 0.5.1 reads 0.6.0 archives.

- `pack -l 1–5`: levels raw, fast, edge, archive (default), cold. One input makes an archive,
  several a bundle. An archive input is re-encoded with `-l` (`--fast`: lanes re-coded only) or,
  without `-l`, keeps its blocks while labels and catalog are rewritten. `--in-place` replaces the
  input after a round-trip check.
- `pack --append` adds members in place, protected by a journal that the next run uses to undo a
  run cut short; `--copy` and `--replace` write a verified copy instead.
- `pack DIR -o OUT --group-by day|month|year [--max-bundle-size 2G]`: one bundle per exchange,
  market, stream and period, deduplicated by name and SHA-256.
- **Source provenance:** each member records the input file it was packed from
  (`source_name`, `source_sha256` and `source_size` of the file's own bytes, hashed in the same
  read) and the files before it (`source_chain`), kept when an archive is rewritten without a new
  input. `pack` reports one receipt per input member in `entries` (source, `bundle_path` with the
  exact part, `member_name`, `orig_sha256`, `status`); `inspect --members` shows the keys, with
  `--json` as `member_list`. See [source provenance and
  receipts](guide/merging-and-migration.md#source-provenance).
- **Catalog:** every archive carries a summary of what it holds (symbols, record kinds, rows per
  kind, time ranges, minute coverage) between its blocks and its footer. `inspect DIR` reads only
  file ends, in parallel, with filters and an optional cache.
- `unpack --member / --from / --to` restores part of a bundle, decoding only its blocks.
- `read` (was `normalize`; `read --raw` was `cat`), `verify`, `events`, `explain`, `diff` keep
  their output.
- Output is refused inside folders marked with a `.wsvault-protect` file.
- Python and Node.js: `pack`, `unpack`, `verify`, `inspect`, `scan`, `read`, `rows`, `events`,
  `explain`, `source_row` / `sourceRow`.
- **`option_trade`:** Deribit option trades become a record type of their own (`market_type`
  `option`, symbol `BTC-USD-270226-56000-C`), never `trade`: `price_ccy` from the symbol (inverse
  BTC / ETH, linear USDC), `premium`, strike, call / put, expiry at 08:00 UTC, `iv_pct` in percent
  (0 and 999 → null), index and mark price, block and combo legs marked by `block_trade_id` /
  `combo_id`. They used to be `rows_unsupported`. The catalog's parser version is 2.
- `read --raw` reads plain JSONL and zstd JSONL (`.jsonl`, `.jsonl.zst`) like archives, one file or
  folders mixed with archives, with the same filters (`--limit`, `--symbol`, `--from` / `--to`,
  `--grep`, `--merge-ts`); so do Python and Node `rows`. `--member` on such a file is refused with
  a clear message.
- Removed: writing WSA2, `search` and `index` (with their SQLite dependency).

## 0.5.1 (2026-12-17)

- `pack --threads N` encodes up to N blocks at once; the archive is byte-identical for any N.
- `normalize` reads WSA1 / WSA2 archives of one row stream.

## 0.5.0 (2026-12-17)

**Update readers first:** 0.4.0 and older cannot open WSA4.

- `pack` writes WSA4: the WSA3 blocks plus labels (exchange, market, stream, source name,
  `--meta`), from the options or the collector file name.
- `normalize`: Canonical Schema v1 records for 24 exchanges, with exact decimals; Python and
  Node.js bindings.
- Encoder: Hyperliquid adapter, quoted decimals and cross-column predictors in the generic column
  coder, relative levels in the order-book coder, larger blocks, brotli and a lane search for
  one-block files.
