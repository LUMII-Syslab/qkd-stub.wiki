# Development and testing

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
cargo build --locked
cargo clippy --locked --all-targets --features gui -- -D warnings   # dashboard; CI runs it on Windows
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
authorization, and mandatory PSK configuration. HTTPS tests
check transport, both directions, restarts, certificate mappings and invalid
clients. PSK tests use OpenSSL AES and an independent Python HMAC/HKDF implementation
to verify encrypted IDs, checksums and keys,
both methods, the full key-size range, damaged IDs,
atomic batch rejection, wrong PSKs, and restart recovery.

The classical Python tests start the server with `--config FILE serve` and create OpenSSL
test credentials with `scripts/gen-*`. `qkd-stub demo verify` checks two running
demo endpoints. `QKD_STUB_BIN` selects an alternate binary for the Python tests.

For TLS 1.3 interoperability with ML-DSA certificates, run `python3 tests/mldsa.py`
with OpenSSL 3.5+ in **both** the CLI and Python. Compare `openssl version` with
`python3 -c "import ssl; print(ssl.OPENSSL_VERSION)"`. Linux CI runs this test
in the `python:3.13-trixie` container; the classical TLS 1.2/1.3 tests also run
on systems with older OpenSSL 3 versions.

Ubuntu setup and the container check are on the
[Ubuntu prerequisites](Ubuntu-Prerequisites) page. `cargo fmt` and `cargo clippy`
need `rustup component add rustfmt clippy`. The Python tests need Python 3.11+.

Ubuntu and Windows tests run on code pushes and all pull requests, and can also
be started manually. Pushes that change only `docs/**` or Markdown files skip
the test workflows.
