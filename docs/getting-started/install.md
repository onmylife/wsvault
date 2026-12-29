# 설치

WSVault는 실행 파일 `wsvault` 하나와, 그것을 실행하고 프로세스 안에서 아카이브를 읽는 Python·Node.js
패키지(선택)로 이루어져 있습니다. 릴리스 빌드는 다음 대상으로 나옵니다.

| 대상 | 파일 |
|---|---|
| Windows x64 | `wsvault-<version>-windows-x64.zip` (`wsvault.exe`), Python wheel, npm 패키지, 데스크톱 앱 설치 파일 |
| Linux ARM64 | `wsvault-<version>-linux-arm64.tar.gz` |
| WASI (`wasm32-wasip1`) | `wsvault-decode.wasm` (독립 복원기) |

릴리스마다 `SHA256SUMS`가 들어 있으니 내려받은 파일을 쓰기 전에 대조하세요.

## 명령줄

압축을 풀고 `wsvault`(`wsvault.exe`)를 `PATH`에 둡니다.

```sh
wsvault --version
wsvault --help
```

## Python

```sh
pip install wsvault-<version>-py3-none-win_amd64.whl
```

wheel에는 실행 파일과 프로세스 안에서 읽기 위한 네이티브 확장이 들어 있습니다
(`wsvault.native_available()`로 로드 여부를 확인합니다). [Python](../reference/python.md) 참고.

## Node.js

```sh
npm install ./wsvault-<version>.tgz
```

패키지는 함께 들어 있는 실행 파일을 실행하고(`WSVAULT_BIN`이나 `setBinary()`로 바꿀 수 있음),
읽기에는 선택적인 네이티브 애드온을 씁니다. 타입 정의가 포함되어 있습니다.
[Node.js](../reference/nodejs.md) 참고.

## WASI 복원기

`wsvault-decode.wasm`은 C 코드 없이, CLI에 의존하지 않고 아카이브를 복원합니다. 아무 WASI 런타임으로
실행하되 필요한 폴더 접근을 허용합니다.

```sh
wasmtime run --dir . wsvault-decode.wasm restore archive.wsvault archive.jsonl
wasmtime run --dir . wsvault-decode.wasm unbundle bundle.wsvault out/
wasmtime run --dir . wsvault-decode.wasm verify archive.wsvault
```

카탈로그가 있거나 없는 WSA3와 WSA4를 읽습니다. 다만 레벨 1로 파일 그대로 넣은 `.jsonl.zst`는 풀지 못하므로, 장기 보관할
아카이브는 [레벨 4로 올려](../guide/merging-and-migration.md#upgrade) 두세요. 복원기는 아카이브를 만든 프로그램과 같은 버전이거나 더
새것이어야 합니다. 장기 보관 아카이브 옆에 한 부 함께 두세요.

## 소스에서 빌드

소스는 공개하지 않습니다. 빌드는 stable Rust 툴체인으로 합니다:
`cargo build --release --locked`.
