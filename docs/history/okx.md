# OKX · 차트와 과거 자료

거래소가 공개한 지난 자료를 나중에 내려받는 방법입니다. 실시간(WebSocket) 수신은 [OKX 거래소 페이지](../exchanges/okx.md)에 따로 있습니다.

## 받을 수 있는 자료

| 시장 | 자료 | 받는 단위 | 주소 |
|---|---|---|---|
| 현물 | 호가창 | 하루 한 파일 | `static.okx.com` |
| 무기한 선물 | 호가창 | 하루 한 파일 | `static.okx.com` |
| 현물 | 봉 `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST 요청 | `www.okx.com` |
| 무기한 선물 | 봉 `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST 요청 | `www.okx.com` |

## 받는 방법

```sh
wsvault get okx 1h BTC 2026-12-01 2026-12-20 --fetch   # 없으면 받아서 바로 읽기
wsvault catalog backfill --venue okx --market spot --kind candle_1h --symbol BTC-USDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue okx --market perp --kind candle_1h --symbol BTC-USDT-SWAP --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue okx --market spot --kind orderbook --symbol DOT-USDT --start 2026-12-20 --end 2026-12-20
wsvault catalog backfill --venue okx --market perp --kind orderbook --symbol DOT-USDT-SWAP --start 2026-12-20 --end 2026-12-20
```

`--dry-run`은 받지 않고 세기만 하고, `--all-symbols`는 모든 종목을 받습니다. 받은 답은 그대로 레벨 4로 저장되고 전체 검증을 거칩니다. 읽는 법은 [자료 찾고 읽기](../guide/reading.md)에 있습니다.

## 알아 둘 점

- 받을 수 있는 봉: 1분, 3분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월(현물과 무기한). 한 번에 100개씩 옵니다. 일·주·월은 UTC 날짜 기준으로 받습니다.
- 응답 안에 심볼이 없습니다.
- 호가창은 하루 한 파일(400단계, tar.gz)로 현물과 무기한을 받을 수 있습니다. 2026-08-05 파일부터 형식이 열이 많은 CSV로 바뀌었습니다.
- 펀딩비는 최근 약 3개월만 줍니다. 문서에 적힌 제한은 2초에 10번입니다.
- BTC 롱·숏 비율은 최근 180일을 줍니다.
- 대여 금리의 지난 값(`finance/savings/lending-rate-history`)은 한 시간에 한 줄, 한 번에 100줄까지입니다. `before`와 `after`는 적은 시각 자체를 빼고 줍니다. 창을 이어 붙일 때 경계의 한 줄이 빠지지 않게 1밀리초 앞을 적으세요. 문서의 제한은 1초에 6번입니다.

## 압축 크기

모든 종목의 봉을 받아 보관한 크기입니다(레벨 4).

| 시장 | 봉 | 종목 | 받은 크기 | 저장 크기 | 비율 |
|---|---|---:|---:|---:|---:|
| 현물 | `1d` | 1,260 | 77.1 MB | 14.4 MB | 18.7% |
| 무기한 선물 | `1d` | 573 | 36.4 MB | 6.9 MB | 18.9% |

작은 시험(2027-01-01, 종목 하나, 풀린 원본 기준)입니다. 파일이 작을수록 비율이 커집니다.

| 시장 | 자료 | 행 | 원본 | 저장 크기 | 비율 |
|---|---|---:|---:|---:|---:|
| 현물 | BTC `1m` | 4,400 | 487.1 KB | 57.0 KB | 11.7% |
| 현물 | BTC `1h` | 1,400 | 164.3 KB | 25.5 KB | 15.5% |
| 현물 | BTC `1d` | 400 | 48.1 KB | 9.6 KB | 20.0% |
| 무기한 선물 | BTC `1m` | 4,400 | 425.3 KB | 44.0 KB | 10.3% |
| 무기한 선물 | BTC `1h` | 1,400 | 143.3 KB | 21.3 KB | 14.8% |
| 무기한 선물 | BTC `1d` | 400 | 42.3 KB | 8.5 KB | 20.2% |
| 현물 | DOT 호가창, 2026-12-20 | — | 1.40 GB | 19.5 MB | 1.4% |
| 무기한 선물 | DOT 호가창, 2026-12-20 | — | 2.15 GB | 25.3 MB | 1.2% |
