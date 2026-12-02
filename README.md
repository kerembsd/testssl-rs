# testssl-rs

Standalone Rust port of [`testssl/testssl.sh`](https://github.com/testssl/testssl.sh) (`3.3dev`, `26,886` lines, GPL-2.0-only) generated with `bash2rust --standalone`.

## Layout

- `src/main.rs` — compiled `testssl.sh` logic (`332,364` lines, `0` `UNSUPPORTED` markers)
- `src/runtime.rs` — embedded `bash2rust` synchronous shell runtime (`8,370` lines)
- `etc/` — upstream cipher mappings, curve tables, and CA bundles required at runtime
- `LICENSE` — GNU General Public License v2 (`GPL-2.0-only`)

## Build & Run

Requires OpenSSL in `$PATH` (or `--openssl <path>`), just like upstream `testssl.sh`:

```sh
cargo build --release --offline
./target/release/testssl-rs --quiet --color 0 -V
./target/release/testssl-rs https://example.com
```

## Verification (macOS arm64, GNU Bash 5.3 reference)

- **Clippy & Formatting**: `cargo fmt --all` and `cargo clippy --all-targets --offline -- -D warnings` pass cleanly (`0` warnings/errors).
- **Tier B local TLS 1.2/1.3 E2E (`--mode tls12_13 --full`)**: **11/11 passed** (`-p`, `-S`, `-P`, `-s`, `-f`, `-h`, `-c`, `-U`, `-E`, full default scan, and `--jsonfile`/`--csvfile`/`--htmlfile`/`--logfile`).
- **Tier A offline**: **5/10 exact** (`local_all`, `local_aes`, `local_hex`, `local_iana`, `local_wide`); the remaining 5 (`--help`, `-b`, `--version`, unknown flag, missing targets file) differ only on `$PROG_NAME` (`testssl-rs` vs `testssl.sh`) and upstream git commit metadata.

## Benchmarks (2 warmups + 5 runs, TLS 1.2/1.3 local server)

Binary sizes: `13,904,336 B` (`13.26 MiB`) release, `13,200,656 B` (`12.59 MiB`) stripped.

| Workload | Bash 5.3 mean (med) | Rust mean (med) | Speedup |
|---|---:|---:|---:|
| `--version` | `0.413s` (`0.413s`) | `0.314s` (`0.313s`) | `1.32x` |
| `-V` (`local_all`) | `2.241s` (`1.838s`) | `1.012s` (`0.938s`) | `2.21x` |
| `-V AES` (`local_aes`) | `1.907s` (`1.853s`) | `1.042s` (`1.035s`) | `1.83x` |
| `-p` (`protocols`) | `9.506s` (`9.499s`) | `9.626s` (`9.624s`) | `0.99x` |
| `-P` (`server_preference`) | `8.302s` (`8.452s`) | `7.898s` (`7.951s`) | `1.05x` |
| `-f` (`forward_secrecy`) | `12.404s` (`12.538s`) | `12.201s` (`12.199s`) | `1.02x` |
| `-h` (`headers`) | `5.067s` (`5.097s`) | `5.102s` (`4.698s`) | `0.99x` |
