# 중앙 Hub와 직접 수거

상시 가동 호스트 한 곳에서 PostgreSQL 전용 DB와 Hub 한 개를 실행합니다. 콘솔은 루프백 8050에서 열립니다. 원격 관리는 터널로 접속하세요. 선택한 사설망 주소에는 인증된 에이전트 API만 바인딩합니다. HTTP를 공용 인터넷에 노출하지 마세요.

## 준비

1. 전용 서비스 계정이 소유한 PostgreSQL DB를 만들고 `PGUSER`, `PGPASSWORD`, `PGDATABASE`, `PGPORT`를 설정합니다. 기본 포트는 5432입니다. IPv4 루프백 TCP 접속을 허용하고 `wsvault hub --home vault --port 8050`을 실행합니다. 내장 마이그레이션이 테이블을 만들고 세션 잠금이 두 번째 Hub를 차단합니다.
2. 무작위 32바이트를 16진수 64자로 만들어 `WSVAULT_MASTER_KEY` 또는 `WSVAULT_MASTER_KEY_FILE`이 지정한 서비스 계정 소유 0600 파일에 둡니다. 거래소 키는 JSON으로 입력합니다. AES-256-GCM 암호문에 매번 새 nonce를 쓰며 노드·거래소·등급을 인증합니다. 마스터 키는 DB와 분리해 별도 백업하세요. Hub의 `WSVAULT_TOKEN_station`과 해당 노드의 `WSVAULT_EDGE_TOKEN`에 동일한 무작위 토큰을 설정합니다. station은 노드 ID로 바꾸며 노드마다 다른 값을 사용합니다.
3. pg_dump를 PATH에 두고 같은 DB 환경에서 매일 새 파일명으로 `wsvault hub backup catalog.dump`를 실행합니다. 접근 제한 디렉터리에 저장하고 격리된 DB에서 pg_restore를 시험하세요. 원본 아카이브와 마스터 키는 덤프에 포함되지 않습니다.
4. Hub의 사설망 주소를 `WSVAULT_TAILSCALE_IP`로 설정합니다. 에이전트 API와 파일 전송 포트는 사설망 접근 정책으로 제한합니다. 원본 호스트와 수거 PC의 `WSVAULT_PULL_TOKEN`에는 32자 이상 별도 전송용 난수를 설정합니다.

## 에이전트 운용

```sh
wsvault agent --roles collect,serve --node station --home spool --hub "$HUB_URL" --endpoint "$EDGE_URL"
wsvault agent --roles pull,backfill --node storage --home client --hub "$HUB_URL" --volume "$ARCHIVE_ROOT"
```

URL에는 루프백 또는 사설망의 숫자 IPv4 주소와 포트를 명시합니다. 파일 전송은 8051 등 별도 포트를 사용합니다. 수집 홈은 빈 전용 경로로 지정합니다. 보관 루트를 미리 만들고 디스크마다 `--volume`을 반복합니다. 역할은 조합할 수 있습니다. `--once`는 현재 대기 작업을 처리합니다. PC가 원본 호스트에서 직접 읽어 크기·SHA-256·L3 무결성을 확인합니다. Hub는 메타데이터를 중계합니다. WS 알림과 주기 조회를 병행해 재접속 시 대기 건을 처리합니다.

Fleet에서 수집 노드와 거래소를 선택하고 채널·소켓을 설정합니다. Storage & Sync에서 볼륨 ID를 복사해 해당 수집 노드와 거래소 규칙의 Destination에 입력합니다. level 4, month와 immediate 또는 HH:MM UTC를 사용합니다. 출처·라이선스를 분리하고 4 GiB 소프트 상한으로 .part001/.part002를 생성합니다. 마지막 멤버를 검증한 뒤 상대 경로와 영수증을 보냅니다. ACK 전송 실패 시 보류 영수증으로 재시도합니다. 디스크 85%에서는 롤링 허용 및 검증이 끝난 파일만 정리합니다. 95%에서 쓰기를 중단합니다. 독립된 검증 사본을 별도로 유지하세요.

Web Backfill Studio의 목적지를 확인한 뒤 기간을 지정하면 일별 작업을 등록합니다. 해당 볼륨 소유 PC에서 backfill 역할을 실행합니다. `--backfill` JSON 파일은 venue, market, kind, symbol, start, end를 받습니다. 공식 아카이브는 라이선스별 경로에 보관합니다.

## 하드웨어 식별과 복구

Windows는 MachineGuid와 유효한 SMBIOS UUID, Linux는 machine-id와 사용 가능한 DMI UUID를 조합합니다. Tailscale ID는 별도 해시로 기록합니다. 명시한 노드 이름을 유지하세요. 하드웨어 교체 시 기존 노드를 오프라인으로 전환하고 새 장치가 출력한 지문을 대조한 뒤 Fleet에서 Rebind합니다. 노드 토큰도 별도로 교체하세요.

Windows는 GPT 파티션 GUID와 파일시스템 일련번호, Linux는 PARTUUID와 FSUUID를 사용합니다. NTFS는 Windows 기준 하위 32비트를 맞춥니다. 이동 시 루트 상대 경로와 대소문자를 유지하세요. 식별자가 없는 디스크는 거부합니다. 복제 디스크는 두 값이 같을 수 있어 동시에 연결하면 안 됩니다. 오프라인 호스트에서 분리한 뒤 30초 이상 기다리세요. 분리된 위치는 Inventory에 남습니다.

## 오프라인 호환 모드

`wsvault hub --offline`은 기존 로컬 SQLite 콘솔과 카탈로그 시험용입니다. PostgreSQL과 자동 동기화하지 않습니다. 다음 스캔·레거시 예제는 이 모드에만 적용합니다.

```sh
wsvault hub --offline --home vault --port 8050
wsvault edge --node station
wsvault catalog venues --home vault
wsvault catalog scan captures --home vault --node station --provenance ws_live
wsvault catalog scan archives --home vault --node local --provenance official_archive
```

## 첫 스캔과 대시보드

1. 입력은 읽기 전용으로 사용합니다. 스캔은 기존 파일을 변경하거나 삭제하지 않습니다. `indexed`는 파일 발견, `verified`는 전체 무결성 검사 성공, `unreadable`은 읽기 실패입니다. zstd 원본은 이름과 크기부터 기록하므로 해시·레코드 수·종목이 비어 있을 수 있습니다. 미확인 값은 0으로 해석하지 마세요.
2. Fleet monitor는 파일 수, 확인된 행 수, 메모리와 노드 상태를 보여 줍니다. `Simulate edge metrics`는 화면에서만 사용하는 예시입니다.
3. Data inventory에서 시작일과 종류를 지정하면 UTC 14일을 표시합니다. 빈 칸은 일치하는 인덱스가 없다는 뜻입니다. 미확인 종목, 시작일 또는 지원하지 않는 스트림도 빈 칸이 될 수 있습니다. 빈 칸을 누르면 지원되는 다운로드 조건을 채웁니다. 시장과 원래 심볼을 확인한 뒤 실행하세요.
4. Venues & keys에서 노드별 채널과 소켓 수를 저장합니다. UI가 키를 표시하지 않습니다. 허브 시작 전 `WSVAULT_MASTER_KEY`에 별도 비밀 관리자가 만든 무작위 32바이트의 64자리 16진수 표현을 제공합니다. 설정하지 않으면 키 저장은 잠깁니다. 각 저장은 AES-256-GCM의 새 nonce와 거래소·등급을 사용합니다. 암호화된 키는 SQLite에, 마스터 키는 별도 보관합니다. 마스터 키가 없으면 기존 암호문을 복구할 수 없습니다. 복수 필드는 하나의 JSON 문자열로 등록합니다.
5. Storage & sync에서 수거와 보관 정책을 지정합니다.

## L4

```sh
wsvault catalog migrate captures/mexc_spot_20261211T150000Z_ticker_run-1-1.jsonl.zst --home vault
wsvault catalog verify vault/archives/ws_live/exchange-tos/mexc/spot/ticker/all/mexc_spot_202612_ticker.wsvault --home vault
```

먼저 입력 경로를 스캔하세요. 기존 WSA2는 내부 멤버의 해시를 검사하며 임시 공간에 복원합니다. 멤버 이름과 UTC 날짜가 명확한 입력 파일만 명시적으로 지정합니다. 작은 파일부터 시험하고 여러 날짜가 섞인 원본은 미리 분리합니다. 이관은 출처·이용 정책·거래소·시장·종류별 월간 번들을 만듭니다. 마지막 멤버 검증 후 작업 종료 시 전체 검증을 실행합니다. 4 GiB는 멤버 경계 기준입니다. `.part001.wsvault`가 생겨도 다음 추가에는 원래 이름을 사용합니다. 작업이 실패하면 로그를 확인하고 같은 입력으로 다시 실행합니다. 기존 WSV1 묶음을 새로 만드는 기능은 제공하지 않습니다.

## Web Backfill Studio

```sh
wsvault catalog backfill --home vault --venue bybit --market perp --kind trade --symbol DOTUSDT --start 2023-01-18 --end 2023-01-19
wsvault catalog backfill --home vault --venue okx --market spot --kind orderbook --symbol BTC-USDT --start 2022-12-31 --end 2022-12-31
wsvault catalog backfill --home vault --venue binance --market spot --kind trade --symbol DOTUSDT --start 2023-01-18 --end 2023-01-18
wsvault catalog backfill --home vault --venue gate --market spot --kind candle --symbol BTC_USDT --start 2023-01-01 --end 2023-01-01
```

기간은 UTC 양끝 포함 1~367일입니다. Check holdings로 결손 날짜를 확인합니다. 예상 크기는 이전 다운로드 평균 기준이고 표본이 없으면 알 수 없음입니다. 카탈로그 경로와 크기·수정 시각을 확인하며, 미검증 공식 번들은 해당 날짜 멤버를 확인한 후 건너뜁니다. 출처 URL과 원본 압축 파일의 SHA-256은 `holdings`에 기록합니다. 주문장 컨테이너는 직접 스트리밍합니다. CSV 제품은 행을 바꾸지 않고 `.csv.data` 임시 파일로 준비하며 Gate 월간 파일은 요청한 UTC 일자만 추출합니다. 다운로드와 CSV 준비에 하루치 임시 공간이 필요하고 Gate는 월간 압축본이 필요합니다. 정상 종료와 일반 오류 시 임시 폴더를 제거합니다. 프로세스 강제 종료 뒤에는 작업 상태와 임시 폴더를 확인하세요. CSV는 원문 보관 전용입니다. 주문장 Canonical과 혼동하지 마세요.

## Edge 운용

1. 새 노드마다 32바이트 이상 난수를 만들어 비밀 관리자로 전달합니다. Hub 프로세스의 `WSVAULT_TOKEN_station`과 해당 노드의 `WSVAULT_EDGE_TOKEN`에 동일한 값을 넣습니다. 이름 끝의 station은 실제 노드 ID와 맞춥니다. 명령줄과 로그에는 키를 넣지 마세요.
2. 로컬 시험에서는 Hub와 Edge에 각각 새 디렉터리를 지정합니다. 원격 운용 시 Hub에서 `WSVAULT_TAILSCALE_IP`를 자기 Tailnet IPv4로 지정하세요. Edge에 `--hub`로 해당 IP의 HTTP URL과 포트를 전달합니다. 콘솔은 루프백 전용입니다. 원격 리스너에는 노드 전용 경로만 있습니다. Edge가 약 2초마다 상태를 전송하며 인바운드 서비스는 열지 않습니다. Tailnet ACL에서도 해당 노드만 허용하세요.
3. Venues & keys에서 노드와 거래소를 선택하고 Enabled, Sockets, 채널을 저장합니다. 변경한 거래소만 재시작합니다. 빈 채널 목록은 프로필 전체입니다. Binance는 현물과 무기한으로 분리되고 샤드는 구독 항목 수가 상한입니다. Bitkub은 거래·티커·호가 소켓을 독립 운용합니다. 호가만 원하면 depthchanged를 선택하세요. 기본 표본은 BTC 중심입니다. `WSVAULT_DISCOVER`에 upbit,bithumb,korbit,coinone,mexc,binance 중 전 종목을 탐색할 대상을 쉼표로 지정합니다. 시작 시 탐색에 실패하면 기본 표본을 사용합니다.
4. 키 설정은 노드·거래소·등급에 묶입니다. Polymarket의 JSON에는 `asset_ids` 배열을 넣습니다. Chainlink에는 `feed_ids`, `CHAINLINK_API_KEY`, `CHAINLINK_API_SECRET`이 필요합니다. PolyBolt는 provider를 polybolt로 두고 `POLYMARKET_API_KEY`, `POLYMARKET_API_SECRET`, `POLYMARKET_PASSPHRASE`, `CHAINLINK_API_KEY`를 사용합니다. 이 프로필은 기본 비활성이며 원문 보관용입니다. Indodax의 공개 접속 토큰은 Edge 환경변수 `INDODAX_PUBLIC_TOKEN`으로 공급합니다.
5. 마지막 설정은 노드 토큰에서 파생한 키로 암호화해 `desired_state.toml`에 기록합니다. Hub 장애 중에는 마지막 설정으로 동작합니다. 토큰 변경 시 기존 캐시를 별도 보관하고 Hub가 연결된 상태에서 재등록하세요. 캐시 인증에 실패하면 시작이 중단됩니다.

## 수거와 장애 대응

- UTC 정시 또는 원문 약 48 MiB마다 회전합니다. 시험 시 `--rotate-seconds 90`을 사용할 수 있습니다. L3 검증 결과와 품질 수치는 `quality.ndjson`에 남습니다. 입력 행 수에는 제어 메시지도 포함됩니다. unknown, bad 외에 unsupported와 실제 레코드 수도 확인하세요.
- Storage & sync에서 월 단위, 레벨 4를 선택합니다. 일정은 `immediate` 또는 `02:00 UTC` 형식입니다. 지정한 분에 노드가 연결돼 있어야 예약 수거가 시작됩니다. 로컬 저장 위치는 Hub의 `WSVAULT_HOT_ROOT`와 `WSVAULT_COLD_ROOT` 절대 경로로 설정합니다. 미지정 시 Hub 홈의 hot과 archives를 사용합니다.
- Hub가 L3 전체를 확인하고 출처·라이선스별 4 GiB 월간 번들에 추가합니다. 마지막 멤버 및 전체 검증, 원문 해시 대조를 통과하면 수거 확인을 반환합니다. 롤링을 켜면 확인된 파일만 오래된 순으로 정리합니다. 미수거 파일은 보호합니다. 85%부터 경보를 표시하고 95%부터 신규 수집 쓰기를 중단합니다. 사용량을 줄이면 재개합니다. 전일 동일한 완료 시간대 대비 행 수가 절반 미만이면 경보를 표시합니다.
- 목적지가 `r2`이면 검증된 L3도 전송합니다. 버킷까지 포함한 HTTPS URL을 `WSVAULT_R2_BUCKET_URL`에 두고 `WSVAULT_R2_ACCESS_KEY_ID`, `WSVAULT_R2_SECRET_ACCESS_KEY`를 설정합니다. `WSVAULT_R2_DRY_RUN=1`은 서명 준비까지만 수행하며 삭제 승인을 보류합니다.
- 업데이트는 선택 사항입니다. Hub의 builds 디렉터리에 linux-aarch64, linux-x86_64, windows-x86_64 또는 windows-aarch64 이름으로 바이너리를 둡니다. 독립적으로 확인한 SHA-256을 Edge의 `WSVAULT_APPROVED_SHA256` 허용 목록에 쉼표로 등록해 감독 프로세스를 시작합니다. Fleet의 Deploy approved build를 사용하세요. 디스크가 85% 이상이면 보류합니다.

## 웨이브 교대와 이관

감독 모드에서 기존 파일과 승인 목록을 유지하세요. 후보 이미지는 다운로드 후 SHA-256을 대조하고 웨이브마다 별도 프로세스와 세션 디렉터리에서 시작합니다. 파일명의 `-g` 뒤 세대 ID로 같은 시각의 원본을 구별합니다.

1. 기본 `WSVAULT_WAVE_SIZE=6`이며 `WSVAULT_SINGLETONS=binance,bithumb`는 개별 교대합니다. UTC 매시 02~16분에는 시작을 보류합니다. `WSVAULT_AVOID_PACK=0` 또는 즉시 배포용 `WSVAULT_FORCE_UPDATE=1`로 우회할 수 있습니다.
2. 연결과 수신, 예상 호가 스냅샷, 미분류·오류 행을 확인합니다. 준비 제한은 `WSVAULT_READY_TIMEOUT=120`초입니다. 기본 겹침은 `WSVAULT_OVERLAP_SECONDS=30`초이며 `WSVAULT_OVERLAP_binance=45`처럼 재정의합니다. 같은 그룹에서는 가장 긴 시간을 적용합니다.
3. 통과한 그룹만 기존 수집을 닫고 L3로 마감합니다. 후보 실패 시 해당 기존 그룹은 계속 수집하며 이전 그룹은 기존 쪽 준비 후 되돌립니다. 마지막 교대 후 실행 포인터가 전환됩니다. 새 세대의 그룹별 프로세스는 유지됩니다.

### 겹침 병합

원본을 별도 보존하고 같은 거래소·마켓·스트림·출처·라이선스의 월간 세트에 기존 파일부터 시간순으로 넣으세요. 기존 JSONL.zst 또는 단일 멤버 아카이브 뒤에 Edge L3를 넣습니다. 월간 마지막 멤버와 겹치는 단일 구간만 자동 접합합니다. 구간당 비압축 512 MiB 이내로 준비하세요. 중첩·역순, 분할이 필요한 혼합 행, 미분류 행은 원본을 보존하고 조사하세요.

- 겹침 중간 시각 전은 기존, 이후는 신규를 사용합니다. 호가는 종목별 신규 양방향 스냅샷의 수신 시각부터 전환합니다. 스냅샷 없는 델타는 시각 기준으로 표시하며 상태 연속성을 보증하지 않습니다.
- 체결은 거래소 시각을 우선하고 경계 양쪽 2초에서 누락 후보를 구제합니다. ID 또는 시각·가격·수량·방향으로 대조합니다. 티커·파생·캔들은 종목·종류·시각과 세부 키를 사용합니다. 행 내부를 편집하지 않습니다.
- Storage & Sync 또는 Data Inventory에서 최근 감사 내역을 확인하세요. PostgreSQL `splice_audit`에 두 입력과 결과 SHA-256, 마이크로초 단위 경계, 제외 행·중복 체결 수, 종목별 스냅샷을 보존합니다. 원본과 결과를 대조하고 전체 verify 후 운영 수집기를 전환하세요. 두 소켓이 모두 놓친 이벤트는 이 방식으로 검출할 수 없습니다.
