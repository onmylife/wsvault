# Gate · 차트와 과거 자료

거래소가 공개한 지난 자료를 나중에 내려받는 방법입니다. 실시간(WebSocket) 수신은 [Gate 거래소 페이지](../exchanges/gate.md)에 따로 있습니다.

## 받을 수 있는 자료

| 시장 | 자료 | 받는 단위 | 주소 |
|---|---|---|---|
| 현물 | 봉 (1m, 파일) | 한 달 한 파일 | `download.gatedata.org` |
| 현물 | 호가창 | 한 시간 한 파일 | `download.gatedata.org` |
| 무기한 선물 | 호가창 | 한 시간 한 파일 | `download.gatedata.org` |
| 현물 | 체결 | 한 달 한 파일 | `download.gatedata.org` |
| 무기한 선물 | 펀딩비·마크 가격 | 한 달 한 파일 | `download.gatedata.org` |
| 현물 | 봉 `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | REST 요청 | `api.gateio.ws` |
| 무기한 선물 | 봉 `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` | REST 요청 | `api.gateio.ws` |

## 받는 방법

```sh
wsvault get gate 1h BTC 2026-12-01 2026-12-20 --fetch   # 없으면 받아서 바로 읽기
wsvault catalog backfill --venue gate --market spot --kind candle_1h --symbol BTC_USDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue gate --market perp --kind candle_1h --symbol BTC_USDT --start 2026-12-01 --end 2026-12-20
wsvault catalog backfill --venue gate --market spot --kind trade --symbol DOT_USDT --start 2026-11-01 --end 2026-11-30
wsvault catalog backfill --venue gate --market perp --kind funding --symbol BTC_USDT --start 2026-11-01 --end 2026-11-30
```

`--dry-run`은 받지 않고 세기만 하고, `--all-symbols`는 모든 종목을 받습니다. 받은 답은 그대로 레벨 4로 저장되고 전체 검증을 거칩니다. 읽는 법은 [자료 찾고 읽기](../guide/reading.md)에 있습니다.

## 알아 둘 점

- 무기한 봉의 거래량 `vol_base`는 코인 수가 아니라 계약 수입니다.
- 아직 올라오지 않은 달 파일은 "파일 없음"으로 답합니다(2027-01-01에 2026-11의 현물 1분봉 파일이 없었음). 이때는 `candle_1m`으로 REST에서 받으면 됩니다.
- 펀딩비 파일에는 1분마다 마크 가격, 지수 가격, 펀딩비가 들어 있습니다(2026-11의 BTC_USDT 43,200행).
- 받을 수 있는 봉: 1분, 5분, 15분, 30분, 1시간, 4시간, 일, 주. wsvault는 한 번에 봉 900개 길이의 기간을 요청합니다. 요청 간격이 0.5초보다 짧으면 연결이 끊깁니다.
- `download.gatedata.org`에서 파일로도 받습니다: 현물 1분봉, 현물 체결, 선물 펀딩비는 한 달 파일, 현물·선물 호가창은 한 시간 파일입니다.
- 내려받은 현물 체결의 방향은 1이 매수, 2가 매도입니다. 2026-11-30 자료의 19건을 `/api/v4/spot/trades`의 `side`와 체결 번호로 맞춰 모두 같은 것을 확인했습니다. 현물 호가창 파일은 반대로 1이 매도 호가, 2가 매수 호가입니다.

## 압축 크기

모든 종목의 봉을 받아 보관한 크기입니다(레벨 4).

| 시장 | 봉 | 종목 | 받은 크기 | 저장 크기 | 비율 |
|---|---|---:|---:|---:|---:|
| 현물 | `1d` | 2,088 | 220.1 MB | 43.2 MB | 19.6% |
| 무기한 선물 | `1d` | 1,026 | 61.8 MB | 9.8 MB | 15.9% |

작은 시험(2027-01-01, 종목 하나, 풀린 원본 기준)입니다. 파일이 작을수록 비율이 커집니다.

| 시장 | 자료 | 행 | 원본 | 저장 크기 | 비율 |
|---|---|---:|---:|---:|---:|
| 현물 | BTC `1m` | 4,324 | 399.3 KB | 49.4 KB | 12.4% |
| 현물 | BTC `1h` | 1,393 | 134.0 KB | 24.5 KB | 18.3% |
| 현물 | BTC `1d` | 362 | 35.6 KB | 8.7 KB | 24.5% |
| 무기한 선물 | BTC `1m` | 4,324 | 450.0 KB | 43.8 KB | 9.7% |
| 무기한 선물 | BTC `1h` | 1,393 | 150.3 KB | 21.1 KB | 14.0% |
| 무기한 선물 | BTC `1d` | 362 | 39.8 KB | 7.9 KB | 19.8% |
| 현물 | DOT 체결, 2026-11 | 957,482 | 38.7 MB | 3.8 MB | 9.9% |
| 무기한 선물 | BTC 펀딩비·마크 가격, 2026-11 | 43,200 | 2.4 MB | 404.1 KB | 16.6% |
