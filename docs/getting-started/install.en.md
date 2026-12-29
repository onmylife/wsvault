# Install

WSVault is one executable, `wsvault`, plus optional Python and Node.js packages that run it and
read archives in process. Release builds are published for:

| Target | File |
|---|---|
| Windows x64 | `wsvault-<version>-windows-x64.zip` (`wsvault.exe`), Python wheel, npm package, desktop app setup |
| Linux ARM64 | `wsvault-<version>-linux-arm64.tar.gz` |
| WASI (`wasm32-wasip1`) | `wsvault-decode.wasm`, the independent restorer |

Each release carries `SHA256SUMS`; check a download against it before use.

## Command line

Unpack the archive and put `wsvault` (`wsvault.exe`) on your `PATH`:

```sh
wsvault --version
wsvault --help
```

## Python

```sh
pip install wsvault-<version>-py3-none-win_amd64.whl
```

The wheel contains the executable and a native extension for in-process reading
(`wsvault.native_available()` tells whether it loaded). See [Python](../reference/python.md).

## Node.js

```sh
npm install ./wsvault-<version>.tgz
```

The package runs the bundled executable (override with `WSVAULT_BIN` or `setBinary()`) and uses
an optional native addon for reading. Typings are included. See [Node.js](../reference/nodejs.md).

## WASI restorer

`wsvault-decode.wasm` restores archives with no C code and no dependency on the CLI. Run it with
any WASI runtime, granting access to the folders it needs:

```sh
wasmtime run --dir . wsvault-decode.wasm restore archive.wsvault archive.jsonl
wasmtime run --dir . wsvault-decode.wasm unbundle bundle.wsvault out/
wasmtime run --dir . wsvault-decode.wasm verify archive.wsvault
```

It reads WSA3 and WSA4 with or without a catalog. It cannot decode `.jsonl.zst` files stored as they are at level 1, so
[raise archives to level 4](../guide/merging-and-migration.md#upgrade) for long-term storage. The restorer must be of the same version
as the program that wrote the archive, or newer. Keep a copy next to long-term archives.

## Building from source

The source is not public. Builds use the stable Rust toolchain:
`cargo build --release --locked`.
