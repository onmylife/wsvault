# WSVault

WebSocket 시세 데이터(JSONL)를 무손실로 보관하는 아카이브. 디코딩 없이 훑어볼 수 있는 카탈로그가 들어 있습니다.

- **`pack`**: 수집기의 시간 단위 JSONL 파일을 원래 크기의 몇 퍼센트인 `.wsvault` 아카이브로 만들고,
  **`unpack`**: SHA-256으로 확인하며 바이트 하나 다르지 않게 되돌립니다.
- **`read`**: 24개 거래소의 정규화 레코드(체결, 최우선 호가, 티커, 호가창, 파생상품, 캔들)를 거래소가 보낸
  소수 자릿수 그대로 내보냅니다.
- **`inspect`**: 아카이브 폴더에 무엇이 있는지 각 파일 끝의 몇 KB만 읽고 알려 줍니다.

**문서:** 이 저장소의 `docs/` 폴더이며 GitHub Pages로 게시됩니다. 한국어가 기본(`x.md`)이고 영어판은 `x.en.md`,
사이트에서는 `/en/` 아래에 있습니다.

- [설치](docs/getting-started/install.md) · [빠른 시작](docs/getting-started/quickstart.md)
- [압축 레벨](docs/guide/compression-levels.md) · [수집기 규격](docs/guide/collector-spec.md) · [병합과 이전](docs/guide/merging-and-migration.md)
- [컨테이너 형식](docs/spec/container.md) · [Canonical 스키마](docs/spec/canonical.md) · [거래소](docs/exchanges/index.md)
- [명령줄](docs/reference/cli.md) · [Python](docs/reference/python.md) · [Node.js](docs/reference/nodejs.md) · [벤치마크](docs/reference/benchmarks.md)

바이너리(Windows x64, Linux ARM64, WASI 복원기)는 릴리스마다 `SHA256SUMS`와 함께 배포됩니다. 이 저장소에는 문서만
있습니다.

## English

Lossless archives of WebSocket market data (JSONL), with a catalog you can scan without decoding.
The English documentation is under `/en/` on the site and in the `*.en.md` files
([Install](docs/getting-started/install.en.md) · [Quick start](docs/getting-started/quickstart.en.md) ·
[Canonical schema](docs/spec/canonical.en.md) · [Exchanges](docs/exchanges/index.en.md)).

사이트를 로컬에서 빌드하려면:

```sh
pip install -r requirements.txt
mkdocs serve
```
