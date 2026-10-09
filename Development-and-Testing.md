# Development and testing

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
cargo build --locked
python3 tests/setup.py
python3 tests/https.py
python3 tests/mtls.py
python3 tests/psk.py
```

The Rust executable tests also cover CSR generation and external CA signing,
certificate installation, wrong-key rejection, secret preservation on reruns,
PSK import, client CA management, SAE conflicts, configuration-relative paths,
and real two-endpoint mTLS demo verification (including wrong-PSK failure).
These run on both Linux and Windows as part of `cargo test --locked`.
Users can run `qkd-stub demo init`, start the two generated configurations, and
run `qkd-stub demo verify` without installing test tools; see
[Standalone provisioning](Standalone-Provisioning).

The Rust tests cover the API, UUID validation, independent fixed vectors, SAE
authorization, and mandatory PSK configuration and the explicit SAE opt-out. HTTPS tests
check transport, both directions, restarts, certificate mappings and invalid
clients. PSK tests use OpenSSL AES and an independent Python HMAC/HKDF implementation
to verify encrypted IDs, checksums and keys,
both methods, the full key-size range, both authorization settings, damaged IDs,
atomic batch rejection, wrong PSKs, and restart recovery.

`scripts/smoke-test.sh CA_CERT A_URL B_URL` tests servers started with
`--no-sae-binding`; they must use the same PSK. `QKD_STUB_BIN` selects
an alternate binary for the Python tests.

Ubuntu setup and the container check are on the
[Ubuntu prerequisites](Ubuntu-Prerequisites) page. `cargo fmt` and `cargo clippy`
need `rustup component add rustfmt clippy`. The Python tests need Python 3.11+.

Ubuntu and Windows tests run on code pushes and all pull requests, and can also
be started manually. Pushes that change only `docs/**` or Markdown files skip
the test workflows.
