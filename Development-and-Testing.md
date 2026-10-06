# Development and testing

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
cargo build --locked
python3 tests/https.py
python3 tests/mtls.py
python3 tests/psk.py
```

The Rust tests cover the API, UUID validation, independent fixed vectors, SAE
authorization, and mandatory PSK configuration and the explicit SAE opt-out. HTTPS tests
check transport, both directions, restarts, certificate mappings and invalid
clients. PSK tests independently implement HKDF to verify the checksum and keys,
both methods, the full key-size range, both authorization settings, damaged IDs,
atomic batch rejection, wrong PSKs, and restart recovery.

`scripts/smoke-test.sh CA_CERT A_URL B_URL` tests servers started with
`--no-sae-binding`; they must use the same PSK. `QKD_STUB_BIN` selects
an alternate binary for the Python tests.

## Development tools

`cargo fmt` and `cargo clippy` need `rustfmt` and `clippy`:
`rustup component add rustfmt clippy`. Ubuntu 24.04 has no versioned `clippy`
package, so use rustup for those. The Python tests need Python 3.11+ (`tomllib`).

## Checking the Ubuntu prerequisites

`scripts/check-ubuntu.sh [IMAGE]` (default `ubuntu:24.04`, requires Docker and
network) installs exactly the apt packages from the README on a fresh container,
then builds, runs the README quickstart, the Rust tests and all three Python tests.
It takes about 90 seconds and passes on Ubuntu 24.04.

Ubuntu 22.04 was checked only for the rustup build and certificate generation, since
its Python 3.10 cannot run the Python tests. The build was also confirmed with
`rustc-1.89`, and fails with 1.85.
