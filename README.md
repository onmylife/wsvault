# WSVault

**WebSocket 시세 데이터(JSONL)를 무손실로 보관하는 아카이브. 디코딩 없이 훑어볼 수 있는 카탈로그가 들어 있습니다.**

### 📖 [가이드 사이트 바로가기 → onmylife.github.io/wsvault](https://onmylife.github.io/wsvault/)

[빠른 시작](https://onmylife.github.io/wsvault/getting-started/quickstart/) ·
[설치](https://onmylife.github.io/wsvault/getting-started/install/) ·
[압축 레벨](https://onmylife.github.io/wsvault/guide/compression-levels/) ·
[수집기 규격](https://onmylife.github.io/wsvault/guide/collector-spec/) ·
[거래소 59곳](https://onmylife.github.io/wsvault/exchanges/) ·
[명령줄](https://onmylife.github.io/wsvault/reference/cli/) ·
[벤치마크](https://onmylife.github.io/wsvault/reference/benchmarks/) ·
[English](https://onmylife.github.io/wsvault/en/)

---

## 무엇을 하나

시세 수집기는 WebSocket 메시지 하나당 JSON 한 행을 수신 시각과 함께 시간 단위 파일에 씁니다. WSVault는 이
파일들을 원래 크기의 몇 퍼센트로 줄여 오래 보관하고, 필요할 때 바이트 하나 다르지 않게 되돌려 줍니다.

| 명령 | 하는 일 |
|---|---|
| `pack` | 파일·폴더·아카이브를 `.wsvault`로 압축, 레벨 변경, 일·월·연 단위 번들로 병합 |
| `unpack` | 원본 바이트 복원 (번들은 멤버별 또는 시간 범위로 일부만) |
| `read` | 59개 거래소의 [Canonical 레코드](https://onmylife.github.io/wsvault/spec/canonical/) (체결, 최우선 호가, 티커, 호가창, 파생상품, 캔들) |
| `verify` | 전체 복원과 SHA-256 확인 |
| `inspect` | 폴더 안 아카이브의 거래소·심볼·레코드 종류·시간 범위·분 단위 커버리지를 파일 끝 몇 KB만 읽고 표시 |
| `get` | 파일을 고르지 않고 거래소·종류·종목·날짜로 읽기. 없는 과거 자료는 내려받기 |
| `upgrade` | 폴더 안의 아카이브 가운데 레벨이 낮거나 옛 방법으로 압축된 것만 다시 압축 |

**특징**

- **무손실:** 키 순서, 숫자 표기, 공백까지 그대로. 부동소수점을 거치는 값이 없고, 블록·멤버·파일마다 SHA-256으로 확인합니다.
- **작음:** 거래가 많은 스트림은 기본 레벨에서 JSONL의 약 1–5%. 전용 컬럼 부호화기가 있는 스트림은 `xz -9e`보다 29–67% 작습니다.
- **빠른 탐색:** 각 아카이브 끝의 카탈로그만 읽으므로 `inspect`는 파일 크기와 관계없이 수십 ms.
- **독립 복원기:** CLI와 따로 빌드한 순수 Rust WASI 복원기(`wsvault-decode.wasm`)가 같은 바이트를 복원합니다.
- **추측하지 않는 정규화:** 데이터로 확정할 수 없는 필드는 `null`. 소수는 거래소가 보낸 자릿수 그대로의 문자열입니다.

## 얼마나 작아지나

1시간 수집 파일, 2026-12 측정. 괄호 안은 JSONL 대비 비율.

| 스트림 | JSONL | xz -9e | WSVault 레벨 3 (수집기) | 레벨 4 (기본) |
|---|---|---|---|---|
| 업비트 최우선 호가 | 235.9 MB | 15.09 MB (6.4%) | 12.18 MB (5.2%) | 10.76 MB (4.6%) |
| 빗썸 호가창 | 233.1 MB | 7.04 MB (3.0%) | 3.33 MB (1.4%) | 2.80 MB (1.2%) |
| MEXC 체결 | 162.9 MB | 14.34 MB (8.8%) | 6.52 MB (4.0%) | 4.71 MB (2.9%) |
| OKX 파생상품 혼합 | 59.8 MB | 2.83 MB (4.7%) | 5.16 MB (8.6%) | 2.84 MB (4.7%) |
| 바이낸스 티커 | 4.4 MB | 0.43 MB (9.8%) | 0.71 MB (16.1%) | 0.45 MB (10.2%) |

OKX 혼합 채널과 바이낸스 티커처럼 행을 거의 그대로 두는 스트림은 `xz -9e`와 비슷한 수준입니다. 압축·복원 시간과
`--fast` 비교는 [벤치마크](https://onmylife.github.io/wsvault/reference/benchmarks/)에 있습니다.

## 30초 사용법

```sh
# 수집기: 끝난 시간 파일을 레벨 3으로 빠르게 압축하고 확인
wsvault pack upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.zst -l 3
wsvault verify upbit_spot_20261217T050000Z_trade_run-1-1.jsonl.wsvault

# 보관 서버: 일 단위 번들(레벨 4)로 모으기. 다시 실행하면 새 시간만 덧붙음
wsvault pack incoming/ -o archive/ --group-by day --append -l 4

# 찾고 읽기
wsvault inspect archive/ -s BTC-KRW -t trade --from 2026-12-17 --to 2026-12-18
wsvault read archive/upbit_spot_20261217_trade.wsvault -s XRP-KRW --limit 5
```

```python
import wsvault
for rec in wsvault.read("archive/", types="trade", symbols="BTC-KRW", start="2026-12-17T05:00Z"):
    print(rec["event_ts_us"], rec["price"], rec["base_qty"], rec["side"])
```

자세한 흐름은 [빠른 시작](https://onmylife.github.io/wsvault/getting-started/quickstart/)을 보세요.

## 지원 거래소

**정규화 59곳** (`read`가 레코드를 냄): 업비트, 빗썸, 코인원, 코빗, 바이낸스, MEXC, Hyperliquid, OKX, Bybit,
Bitget, Gate, Coinbase, Kraken, KuCoin, HTX, Bitfinex, Bitstamp, Crypto.com, Deribit, BingX, dYdX v4, Gemini,
Phemex, WhiteBIT, Backpack, Bitso, Bitvavo, Coincheck, Independent Reserve, Indodax, MAX, Tokocrypto, bitFlyer, GMO Coin, bitbank, BitoPro, Bitkub, BTC Markets, CoinDCX, BtcTurk, Foxbit, BloFin, Lighter,
Aster, BitMart, Bitrue, Bitunix, CoinEx, Coins.ph, DigiFinex, HashKey, LBank, NDAX, Orderly, Pionex, Poloniex,
Polymarket, Toobit, WEEX. 거래소별 채널, 필드 매핑, 알려진 한계는 [거래소](https://onmylife.github.io/wsvault/exchanges/)
페이지에 있습니다.

**보관 전용 0곳**. 지원 목록의 59곳 모두 파서가 있습니다. 미지원 채널도 원문 그대로 복원됩니다.

## 다운로드

릴리스마다 다음 파일과 `SHA256SUMS`가 함께 배포됩니다.

| 대상 | 파일 |
|---|---|
| Windows x64 | `wsvault-<version>-windows-x64.zip`, Python wheel, npm 패키지, 데스크톱 앱 설치 파일 |
| Linux ARM64 | `wsvault-<version>-linux-arm64.tar.gz`, Python wheel |
| WASI | `wsvault-decode.wasm` (독립 복원기) |

설치 방법은 [설치](https://onmylife.github.io/wsvault/getting-started/install/) 페이지에 있습니다.

## 문서 목록

| 구분 | 페이지 |
|---|---|
| 시작하기 | [설치](https://onmylife.github.io/wsvault/getting-started/install/) · [빠른 시작](https://onmylife.github.io/wsvault/getting-started/quickstart/) |
| 가이드 | [자료 찾고 읽기](https://onmylife.github.io/wsvault/guide/reading/) · [압축 레벨](https://onmylife.github.io/wsvault/guide/compression-levels/) · [수집기 규격](https://onmylife.github.io/wsvault/guide/collector-spec/) · [병합과 이전](https://onmylife.github.io/wsvault/guide/merging-and-migration/) · [보관 위치 나누기](https://onmylife.github.io/wsvault/guide/storage/) |
| 명세 | [컨테이너 형식 (WSA4)](https://onmylife.github.io/wsvault/spec/container/) · [Canonical 스키마](https://onmylife.github.io/wsvault/spec/canonical/) |
| 레퍼런스 | [통합 허브](https://onmylife.github.io/wsvault/integration/hub/) · [데이터 소비자](https://onmylife.github.io/wsvault/integration/consumer-guide/) · [공급처와 권한](https://onmylife.github.io/wsvault/integration/venues/) · [명령줄](https://onmylife.github.io/wsvault/reference/cli/) · [Python](https://onmylife.github.io/wsvault/reference/python/) · [Node.js](https://onmylife.github.io/wsvault/reference/nodejs/) · [벤치마크](https://onmylife.github.io/wsvault/reference/benchmarks/) · [변경 이력](https://onmylife.github.io/wsvault/changelog/) |

## 이 저장소

이 저장소에는 문서만 있습니다. `docs/`의 Markdown이 원본이며, 한국어가 기본(`x.md`), 영어판은 `x.en.md`입니다.
main에 push되면 GitHub Pages로 자동 게시됩니다. 로컬에서 보려면:

```sh
pip install -r requirements.txt
mkdocs serve
```

---

## English

Lossless archives of WebSocket market data (JSONL), with a catalog you can scan without decoding.
`pack` keeps a collector's hourly files at a few percent of their size, `unpack` restores them byte
for byte (SHA-256 checked), `read` streams normalized records for 59 exchanges, and `inspect`
tells what a folder of archives holds from the last few kilobytes of each file.

**📖 [Documentation → onmylife.github.io/wsvault/en](https://onmylife.github.io/wsvault/en/)** ·
[Quick start](https://onmylife.github.io/wsvault/en/getting-started/quickstart/) ·
[Install](https://onmylife.github.io/wsvault/en/getting-started/install/) ·
[Collector spec](https://onmylife.github.io/wsvault/en/guide/collector-spec/) ·
[Exchanges](https://onmylife.github.io/wsvault/en/exchanges/) ·
[Command line](https://onmylife.github.io/wsvault/en/reference/cli/) ·
[Benchmarks](https://onmylife.github.io/wsvault/en/reference/benchmarks/)
