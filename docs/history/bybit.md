# Bybit · 차트와 과거 자료

거래소가 공개한 지난 자료를 나중에 내려받는 방법입니다. 실시간(WebSocket) 수신은 [Bybit 거래소 페이지](../exchanges/bybit.md)에 따로 있습니다.

## 받을 수 있는 자료

| 시장 | 자료 | 받는 단위 | 주소 |
|---|---|---|---|
| 무기한 선물 | 호가창 | 하루 한 파일 | `quote-saver.bycsi.com` |
| 무기한 선물 | 체결 | 하루 한 파일 | `public.bybit.com` |
| 현물 | 호가창 | 하루 한 파일 | `quote-saver.bycsi.com` |
| 현물 | 체결 | 하루 한 파일 | `public.bybit.com` |
| 현물 | 봉 `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST 요청 | `api.bybit.com` |
| 무기한 선물 | 봉 `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` | REST 요청 | `api.bybit.com` |

## 받는 방법

```sh
wsvault get bybit 1h BTC 2026-12-01 2026-12-20 --fetch   # 없으면 받아서 바로 읽기
wsvault catalog backfill --venue bybit --market spot --kind candle_1h --symbol BTCUSDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue bybit --market perp --kind candle_1h --symbol BTCUSDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue bybit --market spot --kind trade --symbol DOTUSDT --start 2026-12-20 --end 2026-12-20
wsvault catalog backfill --venue bybit --market perp --kind trade --symbol DOTUSDT --start 2026-12-20 --end 2026-12-20
wsvault catalog backfill --venue bybit --market spot --kind orderbook --symbol DOTUSDT --start 2026-12-20 --end 2026-12-20
wsvault catalog backfill --venue bybit --market perp --kind orderbook --symbol DOTUSDT --start 2026-12-20 --end 2026-12-20
```

`--dry-run`은 받지 않고 세기만 하고, `--all-symbols`는 모든 종목을 받습니다. 받은 답은 그대로 레벨 4로 저장되고 전체 검증을 거칩니다. 읽는 법은 [자료 찾고 읽기](../guide/reading.md)에 있습니다.

## 알아 둘 점

- 받을 수 있는 봉: 1분, 3분, 5분, 15분, 30분, 1시간, 4시간, 일, 주, 월(현물과 linear). 한 번에 200개씩 받습니다. 문서에 적힌 제한은 5초에 600번입니다.
- 체결은 `public.bybit.com`에서 하루 한 파일로 받습니다(현물과 무기한).
- 호가창도 하루 한 파일로 있습니다. 200단계이고, 무기한은 200단계 파일이 없으면 500단계 파일을 씁니다.
- 펀딩비 이력은 한 번에 200개씩 옵니다.

## 압축 크기

모든 종목의 봉을 받아 보관한 크기입니다(레벨 4).

| 시장 | 봉 | 종목 | 받은 크기 | 저장 크기 | 비율 |
|---|---|---:|---:|---:|---:|
| 현물 | `1d` | 489 | 42.8 MB | 8.4 MB | 19.7% |
| 무기한 선물 | `1d` | 932 | 46.8 MB | 9.9 MB | 21.1% |

작은 시험(2027-01-01, 종목 하나, 풀린 원본 기준)입니다. 파일이 작을수록 비율이 커집니다.

| 시장 | 자료 | 행 | 원본 | 저장 크기 | 비율 |
|---|---|---:|---:|---:|---:|
| 현물 | BTC `1m` | 4,320 | 371.2 KB | 49.0 KB | 13.2% |
| 현물 | BTC `1h` | 1,392 | 125.7 KB | 23.5 KB | 18.7% |
| 현물 | BTC `1d` | 362 | 33.7 KB | 8.5 KB | 25.3% |
| 무기한 선물 | BTC `1m` | 4,320 | 349.2 KB | 37.7 KB | 10.8% |
| 무기한 선물 | BTC `1h` | 1,392 | 117.7 KB | 19.4 KB | 16.5% |
| 무기한 선물 | BTC `1d` | 362 | 31.4 KB | 7.4 KB | 23.6% |
| 현물 | DOT 체결, 2026-12-20 | 14,064 | 553.1 KB | 51.2 KB | 9.3% |
| 무기한 선물 | DOT 체결, 2026-12-20 | 80,583 | 10.1 MB | 2.0 MB | 19.4% |
| 현물 | DOT 호가창, 2026-12-20 | — | 51.6 MB | 3.2 MB | 6.2% |
| 무기한 선물 | DOT 호가창, 2026-12-20 | — | 116.4 MB | 7.4 MB | 6.4% |
