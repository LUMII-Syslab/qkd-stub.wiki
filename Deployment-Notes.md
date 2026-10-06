# Deployment notes

## Separate machines

Securely copy the same PSK to both machines. Configure identical SAE numeric code
assignments. Each server can use its own TLS certificate and local client CA;
neither TLS private keys nor CA private keys need to be shared. Each application
trusts its local server CA and presents its own mapped client certificate.

Both servers can listen on `127.0.0.1:8443` on their respective machines. For
applications elsewhere in the LAN, bind the server to an appropriate interface
and include its actual DNS name/IP when generating the server certificate.

## Unrestricted mode and startup configuration

`--no-sae-binding` disables client authentication and SAE authorization. It
conflicts with `--tls-client-ca` and `--sae-map`. New IDs use zero for both SAE
codes. Retrieval skips SAE checks, even for IDs containing nonzero codes.

The PSK is always required, including with `--no-sae-binding`. There is no
`--no-psk` option or public derivation mode. A PSK alone does not restrict API
access: keep SAE authorization enabled when clients must be restricted.

Configuration is read at startup. Missing required flags, missing/unreadable
files, or PSKs of the wrong length fail startup. There is no generated default
PSK or silent fallback. `--inspect-cert` and `--help` need no server configuration.
