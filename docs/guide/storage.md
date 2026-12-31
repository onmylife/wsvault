# 보관 위치 나누기

한 디스크에 다 둘 수 없을 때 쓰는 방법입니다. 끝난 달을 다른 드라이브나 Google Drive로 옮기는 `library shelve`와,
수집기 디스크가 찰 때 수집기가 직접 내보내는 기능이 있습니다.

!!! warning "옮긴 파일은 한 부뿐입니다"
    둘 다 복사가 아니라 이동입니다. 옮긴 뒤 원래 자리의 파일은 지웁니다. 두 부가 필요하면 사본을 따로 만드세요.

## 1. 끝난 달 옮기기: `library shelve`

```sh
wsvault library shelve rules.json --dry-run            # 무엇을 옮길지만 보기
wsvault library shelve rules.json --max-gb 50          # 한 번에 50 GB까지
wsvault library shelve rules.json --only drive --brief # 한 곳으로 가는 것만, 결과 한 줄
```

규칙 파일은 어느 거래소를 어디에 둘지 적은 JSON입니다. 모르는 키가 있으면 실행하지 않습니다.

```json
{
  "from": "live",
  "sub": "ws_live",
  "places": {
    "disk": { "root": "archive-disk", "keep_gb": 100 },
    "drive": { "root": "google-drive", "google": true, "keep_gb": 100 }
  },
  "default": "drive",
  "venues": { "upbit": "disk", "binance": "disk" }
}
```

| 키 | 뜻 |
|---|---|
| `from` | 옮길 달이 있는 폴더. 경로가 아니라 [등록한 이름](reading.md#folders)입니다. |
| `sub` | 그 폴더 안에서 `<거래소>/<시장>/`이 시작되는 자리 |
| `places` | 보관 위치. `root`는 등록한 폴더 이름, `google`은 데스크톱용 Google Drive 폴더인지, `keep_gb`는 남겨 둘 여유 공간, `buffer`는 Google Drive가 보내기 전 파일을 두는 디스크 |
| `default`, `venues` | 거래소별 위치와, 적지 않은 거래소의 위치 |

보관 위치도 미리 `library add`로 등록합니다. 그래야 옮긴 뒤에도 `get`이 찾습니다. Google Drive 확인은 Windows의
데스크톱용 Google Drive가 파일에 붙이는 정보를 읽는 방식입니다.

**옮기는 조건:** 그 달의 다음 파트가 이미 있고, 레벨 4이며, 블록이 지금 압축 방법으로 만들어진 파트만 옮깁니다. 그 달의
마지막 파트는 달이 끝나고 5일이 지나야 옮깁니다.

**순서:** 큰 것부터 옮깁니다. 파일 하나가 실패하면 다음 파일로 넘어가고, 두 번 실패하면 멈춥니다.

1. 파일을 새 위치로 복사합니다.
2. 그쪽에 같은 바이트가 있는지 확인합니다. 드라이브는 다시 읽어 SHA-256을 대조합니다. Google Drive는 Google이
   알려 주는 MD5와 대조하며 최대 한 시간 기다립니다.
3. 목록을 새 위치로 먼저 바꿉니다.
4. 원래 자리에 `….partNNN.moved.json` 메모(위치, 해시, 들어 있던 파일)를 남기고 원본을 지웁니다.

메모가 있으므로 다음 파트 번호가 이어지고, 이미 옮긴 파일이 다시 들어와도 알아봅니다. **0.8.0보다 오래된
프로그램은 이런 달에서 `missing part`로 멈춥니다.** 덧붙이는 프로그램을 먼저 새것으로 바꾸세요.

허브를 쓰면 거래소별 위치를 허브의 보관 위치 화면에서 정하고 `--hub URL`로 따르게 할 수 있습니다. 허브가 답하지
않으면 규칙 파일대로 합니다.

## 2. 작은 파일 합치기: `library gather`

`backfill`로 받은 캔들은 종목마다 달마다 파일 하나입니다. 종목이 많으면 몇 KB짜리 파일이 수십만 개가 됩니다.
`library gather`는 끝난 달의 파일을 거래소·시장·봉 종류마다 한 파일로 합칩니다. 종목은 그 안에서 구성 파일로 나뉩니다.

```sh
wsvault library gather --dry-run          # 몇 개가 남았는지만 보기
wsvault library gather --venue upbit      # 한 거래소만
wsvault library gather --minutes 45       # 45분이 지나면 새 달을 시작하지 않기
wsvault library gather --years            # 끝난 해의 달 파일을 더 큰 단위로 묶기
wsvault library gather --years --max-gb 8 # 파일 하나의 한도 (기본 4 GB)
```

**달 파일이 많으면 `--years`로 더 묶습니다.** 올해보다 앞선 해만 다루고, 파일 하나가 `--max-gb`를 넘지 않는 가장 큰 단위를 고릅니다.

| 한도에 들어가는 것 | 만드는 파일 | 이름의 예 |
|---|---|---|
| 여러 해 | 이어진 해를 한 파일로 | `binance_spot_2017-2020_candle_1m.wsvault` |
| 한 해 | 그 해를 한 파일로 | `binance_spot_2021_candle_1m.wsvault` |
| 반기 | 한 해를 둘로 | `binance_spot_2022H1_candle_1m.wsvault` |
| 분기 | 반기를 둘로 | `binance_spot_2023Q3_candle_1m.wsvault` |
| 분기도 넘음 | 달 파일 그대로 | `binance_spot_202405_candle_1m.wsvault` |

종목이 아주 많은 일봉처럼 구성 파일이 많으면 용량이 한도에 못 미쳐도 더 작은 단위로 나눕니다. 파일 하나의 목차에 한도가 있기 때문입니다.

**일봉은 절반 아래로 줄어듭니다.** 일봉 한 달은 30줄쯤이라 구성 파일 하나의 목차 항목(약 250바이트)이 내용만큼 무겁습니다.
블록 하나에 담긴 원문이 평균 256 KB 미만이면 `--years`가 여러 구성 파일이 블록을 같이 쓰도록 다시 싸고, CSV는 한 종목의 이어진 달을 구성 파일 하나로 씁니다. 내려받은 CSV의 바이트는
달 순서대로 그대로 이어지고, 이름에 첫 달과 마지막 달이 들어갑니다(`…_20250101T000000Z-20251201T000000Z_candle_1d_BTCUSDT.csv.data`).
달마다 따로 있던 SHA-256 대신 이어 붙인 전체의 SHA-256이 남습니다. 바이낸스 현물 일봉 9년치: 155 MB → 70 MB, 한 종목 읽기 시간은 같습니다.
다른 거래소의 일봉(JSON 줄)과 1시간봉도 같은 기준으로 다시 쌉니다. JSON 구성 파일은 이름과 바이트가 그대로입니다. 크라켄 현물 일봉 13년치: 217 MB → 126 MB, 바이낸스 선물 1시간봉 6년치: 240 MB → 226 MB. 5분봉과 1분봉은 블록이 커서 그대로 옮깁니다.
같은 봉을 값이 같게 두 번 받은 날은 `get`이 나중에 읽은 사본을 남깁니다. 파일을 묶으면 그 줄의 `sub_idx`와 `recv_seq`(받은 응답 안의 자리)가 달라질 수 있고, 봉의 값은 달라지지 않습니다.

먼저 `gather`로 달 파일을 만든 뒤에 `gather --years`를 실행하세요. 나중에 받은 달은 다음 실행 때 그 파일에 더해지고,
여러 해를 담은 파일은 다음 해가 들어갈 자리가 있으면 그 해까지 넓어집니다.

- **읽는 방법은 그대로입니다.** `get`은 물어본 종목의 블록만 풉니다. 레코드의 `recv_seq`는 파일 안의 행 번호라서
  합치면 바뀝니다. 다른 값은 같습니다.
- **블록을 다시 압축하지 않고 옮깁니다.** 줄어드는 것은 파일마다 붙던 머리말과 목차입니다. 1일봉처럼 파일이 작을수록 많이 줄어듭니다.
- **작은 파일은 확인한 뒤에 지웁니다.** 새 파일을 전부 풀어 검증하고, 구성 파일마다 SHA-256이 같고, 목록이 새 파일을
  가리킬 때만 지웁니다. 도중에 끊기면 다시 실행하세요. 남은 일을 이어서 합니다.
- 이번 달은 합치지 않습니다. 나중에 받은 종목은 다음 실행 때 같은 파일에 더해집니다.

## 3. 수집기가 직접 보내기

평소에는 [보관 PC가 수집기에서 가져갑니다](../integration/hub.md). 보관 PC가 꺼져 있거나 밀려 수집기 디스크가
차면, 수집기가 조각을 직접 내보냅니다. 값은 허브의 보관 위치 화면에서 바꿉니다.

| 값 | 기본 | 뜻 |
|---|---|---|
| 시작 기준 | 디스크 60% | 이때부터 먼저 쓸 곳으로 보냅니다. 그곳이 실패하면 10분 쉬게 하고 다른 곳을 씁니다. |
| 동시 사용 기준 | 디스크 80% | 이때부터 두 곳에 함께 보냅니다. |
| 먼저 쓸 곳 | Google Drive | Google Drive 또는 오브젝트 스토리지 |
| 오브젝트 스토리지 한도 | 300 GB | 대기 중인 양이 이만큼이면 더 보내지 않습니다. |

- **Google Drive는 영구 보관입니다.** 위치를 Google Drive로 정한 거래소만 보냅니다. 디스크가 92%를 넘으면 수집이
  멈추지 않도록 모든 거래소를 보냅니다.
- **오브젝트 스토리지는 대기실입니다.** 보관 PC가 가져가 검증하고 합치고 나면 그 객체를 0바이트로 덮어써 비웁니다.
- 받은 쪽이 알려 준 MD5가 같고 허브가 기록한 다음에만 수집기에서 지웁니다. 보관 PC가 이미 받았거나 받는 중인
  조각은 보내지 않습니다.
- 이 기능은 시험으로 확인했습니다. 실제 수집 중에 디스크 기준을 넘어 돌아간 기록은 아직 없습니다(2026-12-29).

## 3. Google Drive 연결 {#google-drive}

Google의 **개인(Personal) 모드** 앱을 씁니다. 만든 계정 하나만 쓸 수 있는 대신 앱 인증, 도메인, 테스트 사용자
등록이 필요 없고 7일 만료도 없습니다([사용자 유형](https://support.google.com/cloud/answer/15549945),
[개인 모드 시작](https://support.google.com/cloud/answer/15544987)). 외부(External)로 만든 프로젝트는 개인으로 바꿀
수 없으니 새로 만드세요.

1. 자료를 둘 Google 계정으로 <https://console.cloud.google.com/auth/overview/personal>을 엽니다.
2. 새 프로젝트를 쓰고 **Application type**에서 **Desktop app**을 고릅니다.
3. 약관을 읽고 동의하면 **Continue**를 누릅니다. **Download JSON**으로 파일을 받습니다. 비밀번호가 든 파일은 이때
   한 번만 받을 수 있습니다.
4. <https://console.cloud.google.com/apis/enableflow;apiid=drive.googleapis.com>에서 같은 프로젝트의 Google Drive API를
   켭니다.
5. 브라우저가 있는 PC에서 로그인합니다.

```sh
wsvault google login client.json --hub "$HUB_URL" --node station
```

끝나면 드라이브 사용량과 전체 용량이 찍힙니다.

- 권한은 `drive.file`입니다. 이 프로그램이 만든 파일만 볼 수 있습니다.
- 로그인 정보는 허브 DB에 암호화해서만 둡니다. 받은 JSON은 연결된 뒤 지워도 됩니다.
- 끊으려면 Google 계정의 보안 화면에서 앱 연결을 지웁니다. 6개월 동안 쓰지 않으면 저절로 끊깁니다
  ([토큰 만료](https://developers.google.com/identity/protocols/oauth2)).

| 막히는 곳 | 할 일 |
|---|---|
| `client_user_mismatch` | 앱을 만든 계정이 아닙니다. 그 계정으로 다시 로그인하세요. |
| 도메인이나 개인정보처리방침을 묻는다 | 외부 유형이거나 웹 애플리케이션입니다. 1번부터 다시 만드세요. |
| `Google, space: 403` | Drive API가 꺼져 있거나 다른 프로젝트에 켰습니다. |
| `not a client file of the type Desktop app` | 유형이 데스크톱 앱이 아닙니다. |

## 4. 오브젝트 스토리지 연결

버킷의 사전 인증 주소를 허브 설정에 넣습니다. 객체 읽기와 쓰기만 되고 목록은 볼 수 없는 주소로 만드세요.

- **주소 자체가 열쇠입니다.** 화면, 기록, 저장소에 남기지 마세요. 허브는 암호화해서 보관합니다.
- 계정 키는 수집기에 두지 않습니다.
- 기한이 지나면 보내기와 꺼내기가 모두 멈춥니다. 기한 전에 새 주소로 바꾸세요. 기한은 만든 뒤에 늘릴 수 없고,
  언제든 지워서 막을 수 있습니다
  ([Oracle 문서](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usingpreauthenticatedrequests.htm)).
