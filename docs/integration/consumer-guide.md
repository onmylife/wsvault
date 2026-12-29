# 데이터 소비자

수집기 연결과 거래소 인증 정보는 WSVault 운영자가 관리합니다. 소비 프로그램은 먼저 필요한 범위의 파일을 찾고, 권한 정책과 검증 상태를 확인하고, 로컬에서 필요한 행만 순차 처리합니다.

자료가 있는 PC에서 바로 읽는다면 `wsvault get`이 가장 쉽습니다. 파일을 고르지 않아도 됩니다. [자료 찾고 읽기](../guide/reading.md)를 보세요. 이 페이지는 허브의 목록이나 프로그램에서 읽는 방법입니다.

## 중앙 허브의 보관 목록

루프백 Hub에서 `GET /api/v1/catalog/files?venue=binance&kind=live&exclude_nc=true`를 호출합니다. 응답의 volume을 `GET /api/v1/catalog/state`의 volumes와 대조하고 mounted와 node가 맞을 때만 상대 경로를 연결합니다. 분리된 디스크는 재시도 대상으로 둡니다. volume과 path의 조합은 보관 위치이며 sha는 수거 입력 식별자입니다. 여러 입력이 동일 월간 번들을 가리킬 수 있으므로 위치별 한 번만 읽습니다. 혼합 라이브 스트림은 읽을 때 Canonical 유형을 선택합니다. 아래 catalog CLI는 오프라인 카탈로그용입니다.

## 1. CLI로 조회

```sh
wsvault catalog query --home vault --venue okx --market spot --kind orderbook --symbol BTC-USDT --start 2022-12-31 --end 2022-12-31 --exclude-nc --limit 100 --offset 0
wsvault catalog verify archive.wsvault --home vault
wsvault read archive.wsvault --summary
wsvault read archive.wsvault --type orderbook --symbol BTC-USDT --limit 10
```

날짜는 UTC 일 단위이며 조회의 종료일도 포함합니다. `--status verified`로 제한할 수 있습니다. 파일당 한 행으로 반환하며 `--limit`은 1~1000입니다. 다음 페이지는 `--offset`을 증가시킵니다. 카탈로그가 갱신되는 동안에는 경로와 해시로 중복을 제거합니다. 일별 멤버가 여러 개 들어 있는 번들은 조회 후 실제 스트리밍에서도 날짜를 제한하세요. `--exclude-nc`만으로 모든 이용 조건이 충족되지 않습니다. 별도 허용 목록으로 출처와 라이선스를 확인합니다.

## 2. REST & WebSocket

```sh
curl "http://127.0.0.1:8050/api/v1/catalog/files?venue=okx&market=spot&kind=orderbook&symbol=BTC-USDT&exclude_nc=true&status=verified&limit=100&offset=0"
curl "http://127.0.0.1:8050/api/v1/catalog/coverage?start=2022-12-01&end=2022-12-31&kind=orderbook&exclude_nc=true"
curl "http://127.0.0.1:8050/api/v1/catalog/venues"
curl "http://127.0.0.1:8050/api/v1/catalog/state"
```

`files`는 경로·노드·디스크·거래소·시장·심볼·종류·시각·행 수·해시·레벨·포맷·출처·라이선스·상태·파일 크기를 JSON 배열로 반환합니다. `start_ms`, `end_ms`는 밀리초이고 `rows`는 원문 행 수입니다. `symbol`은 JSON 배열을 담은 문자열일 수 있습니다. 누락 값은 `null`입니다. 경로는 허브 노드의 로컬 파일입니다. 이 API가 원문 파일을 전송하지는 않습니다. `coverage`는 UTC 날짜별 인덱스 수와 검증 수를 제공합니다. `ws://127.0.0.1:8050/api/v1/live`에서 2초 간격으로 최근 작업과 서버 시각을 받습니다. 연결 복구 시 `state`를 다시 읽습니다.

작업 요청은 `Content-Type: application/json`과 `X-WSVault: 1`이 필요합니다. `POST /api/v1/catalog/preview`와 `POST /api/v1/catalog/jobs/backfill`에 아래 JSON을 사용합니다. 후자는 작업 ID를 반환합니다. `jobs/migrate`와 `jobs/verify`는 등록한 경로 문자열 배열을 `paths` 키로 받습니다. 작업은 한 번에 하나이며 실패한 요청은 HTTP 상태와 본문을 확인합니다.

```json
{"venue":"okx","market":"spot","symbol":"BTC-USDT","kind":"orderbook","start":"2022-12-31","end":"2022-12-31"}
```

## 3. Python

```python
from urllib.request import urlopen
import json
import wsvault

url = "http://127.0.0.1:8050/api/v1/catalog/files"
params = "?venue=okx&kind=orderbook&status=verified&exclude_nc=true"
with urlopen(url + params, timeout=20) as response:
    files = json.load(response)
for f in files:
    if (f["provenance"], f["license_id"]) != ("official_archive", "exchange-tos"):
        continue
    for record in wsvault.read(f["path"], types=["orderbook"],
                               symbols=["BTC-USDT"], start="2022-12-31T00:00:00Z",
                               end="2023-01-01T00:00:00Z"):
        print(record)
```

## 4. Rust

```rust
use wsvault_core::api::{NormalizeQuery, NormalizeStream};
fn main() -> anyhow::Result<()> {
    let path = std::env::args_os().nth(1).expect("verified archive");
    let q = NormalizeQuery {
        types: vec!["orderbook".into()],
        symbols: vec!["BTC-USDT".into()],
        from: Some("2022-12-31T00:00:00Z".into()),
        to: Some("2023-01-01T00:00:00Z".into()),
        ..Default::default()
    };
    let mut rows = NormalizeStream::open(&[path.into()], &q)?;
    while let Some(record) = rows.next_record()? {
        println!("{}", record);
    }
    Ok(())
}
```

Rust 애플리케이션은 허가된 로컬 체크아웃의 `crates/wsvault-core`를 경로 의존성으로 추가합니다. 원문이 필요하면 Python `rows` 또는 Rust `RowStream`을 사용합니다. 파일 간 순서를 직접 결정하고 체크포인트에 파일 해시와 원본 행 번호를 함께 저장하세요.

## 5. 정규화와 단위

스트리밍 범위는 시작 포함·끝 제외입니다. `recv_ts_ns`는 나노초, `event_ts_us`는 마이크로초입니다. 공식 Bybit·OKX 호가의 수신 시각은 거래소 시각을 대체 사용합니다. 가격과 수량은 문자열로 유지하고 계산할 때 십진수로 파싱하세요. 현물은 `["price","qty_base"]`, 인버스 OKX와 계약 크기를 모르는 선형 계약은 `["price",null,{"qty_contracts":"5"}]`, 인버스 Bybit·Deribit는 `["price",null,{"qty_quote":"20"}]` 형식입니다. 결측 기초수량을 0으로 해석하거나 계약을 가격으로 임의 환산하면 안 됩니다. 스냅샷으로 상태를 초기화하고 이후 델타를 순서대로 적용합니다. 수집 공백 뒤에는 다음 스냅샷까지 기다립니다.

[전체 Canonical 규격](../spec/canonical.md) · [공급처와 권한](venues.md) · [허브 운영](hub.md)
