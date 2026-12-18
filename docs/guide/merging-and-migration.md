# 병합과 이전

## 번들

입력이 여러 개면 **번들**이 됩니다. 각 파일은 멤버가 되어 바이트 단위로 복원되며, 그 행들은 자기만의
블록에 들어갑니다. 번들 하나에는 거래소 하나, 시장 하나만 담기고, 스트림은 달라도 됩니다. 멤버는
줄바꿈으로 끝나야 합니다.

```sh
wsvault pack h00.jsonl h01.jsonl -o day.wsvault
wsvault unpack day.wsvault -o day/                 # 모든 멤버
wsvault unpack day.wsvault -o day/ --member T01    # 이름에 T01이 들어간 멤버
wsvault unpack day.wsvault -o day/ --from 2026-12-17T03:00Z --to 2026-12-17T06:00Z
```

선택한 멤버의 블록만 디코딩합니다.

## 덧붙이기

```sh
wsvault pack h02.jsonl -o day.wsvault --append
```

- 이름과 바이트가 같은 멤버가 이미 있으면 건너뜁니다. 이름은 같은데 바이트가 다르면 `--replace` 없이는
  오류입니다.
- 새 멤버는 항상 새 블록에서 시작하고, 기존 블록은 다시 쓰지 않습니다.
- **저널을 쓰는 제자리 덧붙이기:** 무엇이든 쓰기 전에 파일 끝의 기존 카탈로그와 푸터를 (바이트, 오프셋,
  원래 길이, SHA-256과 함께) `ARCHIVE.append-journal`에 저장하고 디스크에 동기화합니다. 그다음 새 블록,
  카탈로그, 푸터를 쓰고, 파일을 동기화한 뒤 다시 열어 새 블록을 검증하고 나서 저널을 지웁니다.
- **실행이 중간에 끊기면** 그 아카이브에 다음 `pack --append`를 실행할 때 저장해 둔 바이트를 되돌려 쓰고
  원래 길이로 자르므로, 아카이브는 덧붙이기 전 상태로 돌아갑니다. 저널이 남아 있는 아카이브는 `verify`와
  `unpack`이 거부합니다.
- `--copy`, `--replace`, 라벨 변경, 카탈로그 없는 아카이브의 경우에는 검증된 사본을 쓴 뒤 그 사본으로
  아카이브를 바꿔치기합니다.

## 폴더 묶기

```sh
wsvault pack collector/ -o archive/ --group-by day --append
wsvault pack archive/ -o yearly/ --group-by year --append -l 5
```

- 거래소·시장·스트림·기간마다 번들 하나: `{exchange}_{market}_{period}_{stream}.wsvault`
  (`period`는 `YYYYMMDD`, `YYYYMM`, `YYYY`).
- 번들이 `--max-bundle-size`(기본 `2G`)나 멤버 60,000개에 이르면 `_part02`, `_part03`, …으로 이어집니다.
- 어느 파트에든 이미 들어 있는 입력(이름과 SHA-256이 같음)은 건너뛰므로, 새 시간 파일이 들어올 때마다
  같은 명령을 다시 실행하면 됩니다.
- 입력은 JSONL, zstd JSONL, 아카이브(번들 포함) 모두 됩니다. 출력은 멤버 이름순으로 정렬됩니다.

## 예전 아카이브

모든 명령이 WSA1, WSA2, WSA3, WSA4 아카이브를 읽습니다. 0.6.0 이전에 쓴 아카이브에는 카탈로그가
없습니다. `inspect`는 이런 파일을 형식, 크기, 이름 속 시각으로 나열하고(`"catalog": false`), 심볼이나
레코드 종류 필터에서는 알 수 없음으로 셉니다.

```sh
wsvault pack old.wsvault -o new.wsvault           # 카탈로그 추가: 블록 복사, 재인코딩 없음
wsvault pack old.wsvault --in-place -l 4          # 현재 레벨로 재인코딩
wsvault pack old_hours/ -o archive/ --group-by day --append   # 일 단위 번들로 옮기기
```

0.5.1의 리더와 WASI 복원기는 0.6.0이 쓴 아카이브를 읽습니다. 0.4.0 이하의 리더는 WSA4를 읽지
못합니다.

## 0.5의 명령 {#commands-of-05}

| 0.5 | 0.6.0 |
|---|---|
| `wrap`, `pack-v3`, `bundle` | `pack` |
| `restore`, `unpack-v3`, `unbundle` | `unpack` |
| `cat` | `read --raw` |
| `normalize` | `read` |
| `info`, `list`, `inspect-v3` | `inspect`, `inspect --members` |
| `verify-v3` | `verify` |
| `recode`, `repack-v3` | `pack ARCHIVE -l N [--fast]` |
| `remux` | `pack ARCHIVE -o NEW --exchange …` (`-l` 없이) |
| `upgrade`, `convert`, `upgrade-dir` | `pack … --in-place` 또는 `pack DIR -o OUT --group-by …` |
| `search`, `index` | 필터를 준 `inspect DIR` (그리고 `--cache`) |
