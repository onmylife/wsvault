# Canonical 스키마 (v1)

`wsvault read`는 행을 공통 헤더 하나를 가진 일곱 종류의 레코드로 바꿉니다. 레코드는 파생된 보기일 뿐입니다.
먼저 행을 바이트 단위로 복원한 뒤 변환하며, 따로 저장하는 것은 없고 아카이브도 바뀌지 않습니다. 출력은 한
줄에 레코드 하나인 JSON Lines이고 키 순서는 아래 표와 같습니다. Python과 Node.js도 같은 객체를 돌려줍니다.

**원칙:** 수집한 데이터로 확정할 수 없는 채널은 정규화하지 않고(`rows_unsupported`, 원본 행은 아카이브에 그대로
보존), 확정할 수 없는 필드는 `null`이 됩니다. 거래소 문서만 보고 매핑하는 것은 없고, 단위도 추측하지 않습니다.

!!! note "정규화 미변환은 '저장 안 함'이 아닙니다"
    `pack`은 모든 거래소의 모든 행을 100% 무손실로 보존하고, `unpack`과 `read --raw`가 바이트 단위로 그대로
    돌려줍니다. '정규화 미변환'(`rows_unsupported`)은 `read`가 그 행으로 표준 레코드를 만들지 않는다는 뜻일 뿐입니다.

## 수집기 엔벨로프가 없는 과거 L2 호가

Bybit `orderbook.<depth>.<symbol>`과 OKX `instId/action/ts/asks/bids` 공식 파일은
행마다 `orderbook` 하나를 만듭니다. 수신 시계가 없어 거래소 시각 `ts`(Unix 밀리초)를
`recv_ts_ns = ts × 1,000,000`, `event_ts_us = ts × 1,000`으로 환산합니다.
카탈로그에도 같은 기준을 씁니다. 이 수신 시각은 대체값이므로 전송 지연을 계산할 수 없습니다.
수집기 엔벨로프가 있으면 기존 시각 규칙을 따릅니다.

Bybit `snapshot`과 `delta`는 `data.b`, `data.a`와 토픽의 깊이를 쓰고 두 시퀀스 경계에
`data.u`를 씁니다. 선형 계약의 `*_ob500.data` 파일명은 기본 시장이 `perp`입니다.
현물 파일은 `--market spot`을 지정하세요. OKX `snapshot`과 `update`는
`[가격, 수량, 건수]` 또는 `[가격, 수량, "0", 건수]`의 앞 두 필드를 씁니다.
깊이와 누락된 시퀀스는 `null`입니다. 원본 필드는 모두 아카이브에 보존됩니다.

## 타입

- **소수**는 거래소가 보낸 자릿수 그대로의 JSON 문자열입니다(`"0.010"`은 `"0.010"` 그대로, 지수 표기는 자릿수를
  옮겨 풀어 씀). 계산한 값(`quote_qty`, `mid_px`, `spread`, 계약 환산)은 정확한 고정소수점 연산으로 구하며,
  넘치면 `null`입니다. 어디에서도 부동소수점을 쓰지 않습니다.
- **시각**은 정수입니다. `*_ts_ns`는 나노초, `*_ts_us`는 마이크로초이며 Unix epoch 기준 UTC입니다.
- **방향(side)**은 정수입니다. `1` 매수, `-1` 매도, `0`은 데이터로 확정할 수 없음.
- **단위:** `*_px`는 견적 통화, `*_qty` / `*_base`는 기준 통화, `*_quote`는 견적 통화, `raw_contracts`는 거래소의
  계약 수 단위입니다.

## 헤더 (모든 레코드)

| 필드 | 타입 | null | 의미 |
|---|---|---|---|
| `schema_ver` | int | 아니오 | `1` |
| `record_type` | string | 아니오 | `trade`, `bbo`, `ticker`, `orderbook`, `derivative`, `candle`, `option_trade` |
| `exchange` | string | 아니오 | 거래소 이름([목록](../exchanges/index.md)) |
| `market_type` | string | 아니오 | `spot`, `perp`, `futures`. `option`(`option_trade`에서만) |
| `symbol` | string | 아니오 | 대문자 `BASE-QUOTE`(`BTC-USDT`, 만기 선물은 `BTC-USD-261225`) |
| `raw_symbol` | string | 아니오 | 거래소 심볼. Tokocrypto 호가의 소문자 스트림 접두사는 체결 심볼과 같은 대문자로 기록 |
| `recv_ts_ns` | int | 아니오 | 수신 시각([시각](#receive-and-exchange-time) 참고) |
| `event_ts_us` | int | 아니오 | 거래소 시각. 행에 없으면 수신 시각 |
| `recv_seq` | int | 아니오 | 입력의 0부터 센 행 번호(`read --source-row N`이 그 행을 출력) |
| `sub_idx` | int | 아니오 | 행 안에서 0부터 센 이벤트 번호 |

## `trade`

| 필드 | 타입 | null | 의미 |
|---|---|---|---|
| `trade_id` | string | 아니오 | 거래소 id. 보내지 않으면 생성(`{event_ts_us}_{i}`) |
| `price` | decimal | 아니오 | |
| `base_qty` | decimal | 예 | 기준 수량. 계약 크기가 확인되지 않은 계약은 null |
| `quote_qty` | decimal | 예 | `price × base_qty`, 인버스 계약은 USD 금액 |
| `side` | int | 아니오 | 테이커 방향 |
| `is_snapshot` | bool | 아니오 | 최근 체결 스냅샷의 일부(앞선 체결이 반복될 수 있음) |
| `is_liquidation` | bool | 예 | 피드가 알려 주지 않으면 null |
| `raw_contracts` | decimal | 예 | 보낸 그대로의 계약 수(계약 시장) |
| `is_backfill` | bool | — | REST 이력에서 복구한 체결에만 있음(값은 `true`) |

## `bbo`

| 필드 | 타입 | null | 의미 |
|---|---|---|---|
| `bid_px`, `ask_px` | decimal | 예 | 최우선 매수 / 매도 호가 |
| `bid_qty`, `ask_qty` | decimal | 예 | 수량이 기준 통화 단위가 아니면 null |
| `mid_px`, `spread` | decimal | 예 | 양쪽 호가가 다 있을 때 계산 |
| `update_id` | int | 예 | 거래소 업데이트 id |

## `ticker`

| 필드 | 타입 | null | 의미 |
|---|---|---|---|
| `last_px`, `last_qty` | decimal | 예 | 마지막 체결 |
| `bid_px`, `bid_qty`, `ask_px`, `ask_qty` | decimal | 예 | 최우선 호가 |
| `open_24h`, `high_24h`, `low_24h` | decimal | 예 | 보낸 그대로. 집계 구간은 거래소 페이지 참고 |
| `vol_24h_base` | decimal | 예 | 기준 통화 거래량 |
| `turnover_24h_quote` | decimal | 예 | 견적 통화 거래대금 |
| `window_type` | string | 아니오 | `rolling_24h` |

가격 `0`(일부 거래소에서 그날 첫 틱)은 `null`로 기록합니다.

## `orderbook`

| 필드 | 타입 | null | 의미 |
|---|---|---|---|
| `is_snapshot` | bool | 아니오 | `true`: 호가창 전체(또는 상위 N개), `false`: 변경분 |
| `depth_limit` | int | 예 | 상위 N 스냅샷의 N |
| `seq_start`, `seq_end` | int | 예 | 포함된 첫 / 마지막 업데이트 id |
| `seq_prev` | int | 예 | 직전 메시지의 id(보내는 경우) |
| `checksum` | int | 예 | 보낸 그대로의 거래소 체크섬(OKX `books`, Kraken 현물, Bitget `books`) |
| `bids`, `asks` | `[level, …]` | 아니오 | 매수는 내림차순, 매도는 오름차순. 변경분에서 `qty`가 `"0"`이면 그 레벨 삭제 |

기준 통화 호가는 기존 `[price, qty_base]` 형식을 유지합니다. 인버스는 두 번째 칸이 null이고 세 번째 칸에 수량 필드 하나가 있습니다.
OKX USD 계약은 `["45677.4", null, {"qty_contracts":"639.8"}]`처럼 승수를 곱하지 않은 계약 수를 기록합니다.
Bybit 인버스와 Deribit 인버스 무기한은 `["45677.4", null, {"qty_quote":"20"}]`처럼 USD 금액을 기록합니다.
선형 계약이라도 계약 크기를 확인하지 못한 종목(OKX, Gate, KuCoin, HTX, BloFin)은 `{"qty_contracts":…}`로 계약 수를 기록합니다.
가격으로 기준 수량을 추정하지 않습니다. 변경분의 해당 수량이 0이면 가격 레벨을 삭제합니다.
빈 쪽은 `[]`입니다. 소비자는 두 길이를 모두 허용해야 합니다. BBO와 옵션 처리 방식은 그대로입니다.

스냅샷의 채움용 레벨(가격이나 수량이 0)은 버립니다.

## `derivative`

| 필드 | 타입 | null | 의미 |
|---|---|---|---|
| `sub_event` | string | 아니오 | `mark_funding`, `open_interest`, `liquidation` |
| `mark_px`, `index_px` | decimal | 예 | |
| `funding_rate`, `next_funding_rate` | decimal | 예 | 펀딩 주기당 비율 |
| `funding_interval_sec` | int | 예 | |
| `next_funding_ts_us` | int | 예 | |
| `open_interest_base`, `open_interest_quote` | decimal | 예 | |
| `liq_side` | int | 예 | 청산 **주문**의 방향: `1` 매도(롱 청산), `-1` 매수 |
| `liq_px`, `liq_base_qty` | decimal | 예 | |
| `liq_contracts` | decimal | — | 청산 계약 수. 바이낸스 코인 증거금 청산처럼 기준 수량을 알 수 없을 때만 있음 |

`sub_event`에 속하지 않는 필드는 `null`입니다.

## `candle`

| 필드 | 타입 | null | 의미 |
|---|---|---|---|
| `interval` | string | 아니오 | 보낸 그대로(`1m`, `1h`, …) |
| `interval_sec` | int | 예 | 달력 단위 간격(월)은 null |
| `open_ts_us` | int | 아니오 | 캔들 시작 시각 |
| `open`, `high`, `low`, `close` | decimal | 아니오 | |
| `vol_base`, `turnover_quote` | decimal | 예 | |
| `trade_count` | int | 예 | |
| `is_closed` | bool | 예 | 거래소가 보낼 때만. 아직 열린 캔들의 업데이트도 포함 |

## `option_trade`

옵션 체결(Deribit)입니다. `trade`와 섞지 않는 별도 타입입니다. 옵션 가격은 프리미엄이고, 인버스 옵션은 코인
자체로 표시되므로 `-t trade`가 현물·무기한 가격과 옵션 가격을 섞는 일이 없습니다. 헤더: `market_type`은
`option`, `symbol`은 `기초자산-지수통화-YYMMDD-행사가-C|P`(`BTC-26FEB27-56000-C` → `BTC-USD-270226-56000-C`,
`ETH_USDC-25DEC26-3000-P` → `ETH-USDC-261225-3000-P`. 거래소 행사가의 `d`는 소수점, `0d625` → `0.625`),
`raw_symbol`은 보낸 그대로입니다.

| 필드 | 타입 | null | 의미 |
|---|---|---|---|
| `trade_id` | string | 아니오 | 거래소 id |
| `price` | decimal | 아니오 | 기초자산 1단위당 프리미엄, `price_ccy` 단위 |
| `price_ccy` | string | 아니오 | 심볼에서 판별: 인버스 옵션(`BTC-…`, `ETH-…`)은 코인(`BTC`, `ETH`), 리니어 옵션(`…_USDC-…`)은 `USDC` |
| `base_qty` | decimal | 예 | 기초자산 수량(계약 1개 = 기초자산 1단위. 수집한 모든 체결에서 계약 수와 같음) |
| `premium` | decimal | 예 | `price × base_qty`, `price_ccy` 단위 |
| `side` | int | 아니오 | 테이커 방향 |
| `is_liquidation` | bool | 예 | 체결에 `liquidation` 필드가 있으면 `true`, 없으면 null |
| `raw_contracts` | decimal | 예 | 보낸 그대로의 계약 수 |
| `underlying` | string | 아니오 | `BTC`, `ETH`, … |
| `strike` | decimal | 아니오 | 지수 통화 단위: 인버스 옵션은 USD, 리니어 옵션은 USDC |
| `option_type` | string | 아니오 | `C` 콜, `P` 풋 |
| `expiry_ts_us` | int | 아니오 | 심볼 만기일의 **08:00 UTC**(Deribit 만기 시각) |
| `iv_pct` | decimal | 예 | 내재변동성, **백분율 단위**(`"57.91"` = 57.91 %, 0.5791이 아님). 거래소가 `0` 또는 `999` 이상을 보내면(변동성을 풀지 못한 값) `null` |
| `index_px` | decimal | 예 | 체결 시점 기초자산 지수 가격(USD / USDC) |
| `mark_px` | decimal | 예 | 옵션 마크 가격, `price_ccy` 단위 |
| `block_trade_id` | string | 예 | 이 레그가 속한 블록 체결. 호가창 체결은 null |
| `block_trade_leg_count` | int | 예 | 그 블록 체결의 레그 수 |
| `combo_id` | string | 예 | 이 레그가 속한 콤보 상품(`BTC-CS-18DEC26-44500_46000`) |
| `combo_trade_id` | string | 예 | 콤보 체결 id |

**블록·콤보 체결 처리 규칙:** 각 레그는 거래소가 보낸 그대로 자기 옵션, 자기 가격·수량·방향을 가진 별도
레코드입니다. 레그를 합치거나 버리지 않고 표시만 합니다. 블록 체결(호가창 밖에서 협상된 체결)은
`block_trade_id` + `block_trade_leg_count`, 콤보 레그는 `combo_id` + `combo_trade_id`로 표시합니다. 호가창
체결만 쓰려면 `block_trade_id == null`만 남기고, 블록 체결을 다시 묶으려면 `block_trade_id`로, 콤보는
`combo_trade_id`(또는 `combo_id`와 `event_ts_us`)로 묶습니다. 한 행의 레그는 `recv_seq`가 같고 `sub_idx`가
다릅니다. 콤보 상품 자체(`trades.option_combo.*`), 옵션 티커와 옵션 호가창은 정규화 미변환입니다
(`rows_unsupported`, 원본 무손실 저장).

## 추측하지 않는 매핑 {#no-guess-mapping}

- **계약 수량**은 데이터로 확인된 계약 크기가 있을 때만 `base_qty`로 바꿉니다(예: 거래소 자체 티커에서
  `거래량 × 크기 = 기준 통화 거래량`이 성립). 계약 수는 `raw_contracts`에 남습니다. 확인된 크기: OKX
  `BTC-USDT-SWAP` 0.01, `ETH-USDT-SWAP` 0.1, Gate `BTC_USDT` 0.0001, `ETH_USDT` 0.01, KuCoin `XBTUSDTM`
  0.001, `ETHUSDTM` 0.01, HTX `BTC-USDT` 0.001, `ETH-USDT` 0.01. 그 밖의 계약은 `base_qty: null`입니다.
- **인버스 계약**은 USD 단위로 셉니다. 체결은 `quote_qty`(와 `raw_contracts`)만 내고 `base_qty`는 내지 않습니다.
  인버스 호가 수량은 위의 호가 규칙을 따릅니다.
- **옵션:** Deribit 옵션 체결은 [`option_trade`](#option_trade) 레코드입니다. 옵션 티커·호가창과 다른
  거래소의 옵션은 정규화 미변환입니다(`rows_unsupported`, 원본 무손실 저장).
- **티커 집계 구간**은 조정하지 않습니다. 시가·고가·저가가 거래일 기준인 거래소는 그대로 두고, 해당 거래소
  페이지에 그렇게 적어 둡니다.
- **방향**은 테이커 기준입니다. 메이커 방향을 보내는 피드는 뒤집고, 데이터로 확정할 수 없으면 `0`입니다.

## 수신 시각과 거래소 시각 {#receive-and-exchange-time}

`recv_ts_ns`는 수집기의 수신 시각이며, 봉투에서 다음 순서로 가져옵니다.

1. `local_ts_us` × 1000
2. `us` × 1000
3. `r`(밀리초) × 10⁶
4. 세 번째 봉투 형태의 `t`(µs), 또는 레코더의 `ts_utc`(ISO 8601, 나노초까지)

`event_ts_us`는 거래소가 보낸 시각입니다(크기로 단위를 판별: s, ms, µs, ns). 거래소 시각을 수신 시각에 맞춰
조정하거나 보정하지 않습니다. 행에 거래소 시각이 없으면 `event_ts_us`는 수신 시각입니다. 필터(`--from`,
`--to`)는 수신 시각으로 고릅니다.

## 라벨 {#labels}

입력의 거래소와 시장은 세 단계로 정하며, 요약의 `labels_from`이 어느 단계를 썼는지 알려 줍니다.

1. `--exchange` / `--market` 옵션(`options`)
2. WSA4 아카이브 안의 라벨(`metadata`, `deriv` 라벨은 `perp`으로 읽음)
3. 수집기 파일 이름(`file_name`, [수집기 규격](../guide/collector-spec.md) 참고)

행에 시장이 드러나는 거래소(OKX `-SWAP`, Bitget `instType`, Gate `futures.*`, KuCoin `/contract*`, Bybit 봉투의
`c`)는 레코드마다 시장을 정합니다.

라벨이 하나도 없으면 `read`는 멈추고, 처음 400행을 알아보는 파서의 거래소 이름을 알려 줍니다:
`exchange unknown …; its first rows look like okx (100% recognised): --exchange okx`. 이것은 힌트일 뿐
라벨로 쓰이지 않습니다.

라벨이 아카이브나 파일 이름에서 왔다면 입력마다 끝에서 확인합니다. 다음 경우 요약에 `label_warning`이
붙습니다.

- 행의 절반 넘게가 라벨의 거래소가 보내는 형태가 아니고, 그 거래소의 파서가 그 행들을 알아보는 파서에 들지
  않을 때(`rows_look_like`에 알아보는 파서가 나옴)
- `spot` 라벨인데 파생상품 연결에서만 오는 행이 있을 때(`perp_rows`)

## 시간 파일을 넘는 연결 상태

어떤 피드는 그 연결의 앞선 메시지가 있어야 읽힙니다. Bitfinex 채널 번호(0.8.0 전의 파일), Bybit 티커 스냅샷, Phemex 필드
이름이 그렇습니다(Phemex의 24시간 묶음 티커는 0.8.0부터 어느 시간 파일에서나 읽힙니다). 입력이 같은 실행의 앞 시간 바로 다음이면(시각 부분만 다른 같은 파일 이름, 같은 거래소)
`read`는 그 시간의 상태를 이어받고 요약에 `state_from_hour`를 표시합니다. 그런 시간을 단독으로 읽으면
`rows_unknown`이 됩니다. 수집기는 Bitfinex 채널의 이름을 행마다 쓰는 것이 좋습니다
([수집기 규격](../guide/collector-spec.md#row-envelope)).

## REST 백필

WebSocket 공백 뒤 REST 이력에서 복구한 체결(MEXC `"source":"rest-agg"` 행)에는 `"is_backfill": true`가
붙습니다. 같은 시간대의 WebSocket 체결과 겹칠 수 있으므로 `--include-backfill`(`include_backfill=True`,
`includeBackfill: true`)을 주지 않으면 제외하고, 요약에 `backfill_records_excluded`를 표시합니다. `wsvault get`에서는 같은 옵션이 `--refilled`입니다.

## 감사 카운터 {#audit-counters}

`read --summary`는 레코드 대신 입력마다 항목이 하나씩 있는 JSON 문서 하나를 출력합니다.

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

| 필드 | 의미 |
|---|---|
| `rows` | 읽은 행 수 |
| `rows_with_records` | 레코드를 하나 이상 만든 행 수 |
| `records` | 타입별 레코드 수 |
| `rows_unsupported` | 파서가 알지만 정규화하지 않는 행(구독 응답, 하트비트, 옵션 티커·호가창, …). 다른 행과 똑같이 무손실 저장되며 `read --raw`로 볼 수 있음 |
| `rows_unknown` | 파서가 모르는 형태의 행: 새 채널이나 봉투, 또는 연결 상태 누락(역시 무손실 저장) |
| `rows_bad` | 아는 형태지만 필수 필드가 없거나 잘못된 행 |
| `labels_from` | `options`, `metadata`, `file_name`(여럿을 합쳤으면 `+`로 연결) |
| `label_warning` | 라벨이 틀려 보일 때만 있음([라벨](#labels) 참고) |
| `state_from_hour` | 연결 상태를 앞 시간에서 가져왔을 때만 있음 |
| `backfill_records_excluded` | 백필 체결을 제외했을 때만 있음 |

수집기가 규격대로 쓴 데이터라면 `rows_unknown`과 `rows_bad`는 0이어야 합니다.

## 로드맵

- 레코드에 `qty_unit`을 추가해, 계약 수량을 `null` 대신 단위와 함께 제공.
- 변동성 지수(Deribit DVOL)용 레코드. 지금은 정규화 미변환(`rows_unsupported`, 원본은 아카이브에 보존).

## 아시아·태평양 시장 구분

파서 버전 4에서 JPY, TWD, THB, AUD, INR를 호가 통화로 구분합니다. bitFlyer FX_BTC_JPY와 GMO Coin BTC_JPY는 현물과 구분하기 위해 `perp`로 분류합니다. 이는 시장 구분용이며 계약 조건이나 펀딩을 추정하지 않습니다.

## 선형 무기한 수량

BloFin BTC-USDT는 원계약 수를 `raw_contracts`에 보관하고 0.001을 곱해 BTC 수량을 냅니다. Lighter 시장 1은 BTC 수량과 USD 거래대금을 직접 제공합니다. 두 시장의 호가 수량은 `qty_base`입니다.

## Bitkub · parser_version 6

Bitkub `depthchanged`(pairing_id 1)는 수신 시각 기준 BTC-THB 양면 스냅샷입니다. 피드는 매수 내림차순, 매도 오름차순으로 각 100단계를 제공합니다. `price`는 BTC당 THB 가격, `base_volume`은 BTC 수량, `quote_volume`은 THB 금액입니다. 원본 순서를 유지하며 단면 목록과 가격 중복 목록은 계속 제외합니다.

## 0.8.0에 더한 16곳 · parser_version 8 {#new-venues}

Aster, BitMart, Bitrue, Bitunix, CoinEx, Coins.ph, DigiFinex, HashKey, LBank, NDAX, Orderly, Pionex, Poloniex, Polymarket,
Toobit, WEEX를 레코드로 읽습니다. 수집한 행으로 확인하지 못한 값은 비워 둡니다.

- `side`가 `0`인 곳: Bitrue, Toobit, CoinEx의 모든 체결과, LBank에서 단순히 `buy`나 `sell`로 온 체결입니다.
- 수량이 없는 곳: CoinEx 선물의 코인 증거금 시장입니다. 체결은 가격만 있고 호가창 레코드는 없습니다.
- Bitunix의 코인 증거금 시장은 수량이 USD 금액입니다. 체결은 `quote_qty`만 있고 `base_qty`는 없으며, 호가창은 `qty_quote`로 적습니다.
- 거래소가 체결 번호를 보내지 않는 곳(BitMart, Bitunix, LBank, Orderly, Polymarket, WEEX)은 `trade_id`를
  `{event_ts_us}_{i}`로 만듭니다.
- Polymarket의 `symbol`은 결과 토큰 번호이고 가격은 지분 하나의 USDC 값입니다.

이전 아카이브도 다시 압축하지 않고 읽을 수 있습니다. 카탈로그의 종목 목록은 `pack ARCHIVE -o NEW`로 갱신합니다.
