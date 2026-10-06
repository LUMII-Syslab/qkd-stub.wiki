# Key ID and key derivation

## UUID layout

**Breaking change:** older `QK`, `QA`, `QP`, and `QB` UUIDs are unsupported;
obtain new IDs after upgrading both servers. The new UUID carries no ASCII marker,
mode flags, PSK, or derivation-version field. The derivation labels below identify
the implementation format only; they are not stored in the UUID.

![UUID byte layout: key length, adjacent master and slave SAE codes, random bits with UUID version and variant, and checksum.](https://raw.githubusercontent.com/LUMII-Syslab/qkd-stub/main/docs/qkd-uuid-layout.png)

Start with 16 OS-random bytes, then overwrite the following fields. Byte offsets
are zero-based; all two-byte numbers are unsigned big-endian.

| Bytes / bits | Contents |
| --- | --- |
| 0–1 | Key length in bytes, 1–8,192 |
| 2–3 | Master SAE code |
| 4–5 | Slave SAE code |
| 6–14 | Random bits, except the UUID version and variant |
| High 4 bits of byte 6 | UUID version 8 |
| High 2 bits of byte 8 | UUID variant `10` |
| 15 | One-byte checksum |

The master and slave codes are adjacent. There are **66 random bits** per fixed
SAE pair and key length. No options are encoded in the ID. Both servers must agree
on configuration.

## Key derivation

![Three HKDF-SHA512 steps: extract the PSK, compute the UUID checksum, and derive the key from the full UUID.](https://raw.githubusercontent.com/LUMII-Syslab/qkd-stub/main/docs/qkd-key-derivation.png)

Key derivation uses HKDF-SHA512 with this exact formula (`||` means
concatenation):

```text
PRK = HKDF-Extract(
    salt = ASCII("qkd-stub:psk") || 0x00,
    IKM = shared 32-byte PSK)

UUID[15] = HKDF-Expand(
    PRK,
    info = ASCII("qkd-stub:id-check:v6") || 0x00 || UUID[0..15],
    L = 1)[0]

key = HKDF-Expand(
    PRK,
    info = ASCII("qkd-stub:key:v6") || 0x00 || UUID[0..16],
    L = key length in bytes)
```

The slices have exclusive upper bounds: the checksum covers the first 15 bytes,
and key derivation uses all 16 bytes, including the checksum. Input is raw UUID
bytes, not the printed string. SHA-512 supports the full 8,192-byte output limit.
See [HKDF, RFC 5869](https://www.rfc-editor.org/rfc/rfc5869.html).

On retrieval, the server validates length, UUID version/variant, and checksum.
SAE authorization then checks the URL's master SAE and the certificate's slave SAE
against the two embedded codes. Invalid checksums return HTTP 400 with no keys;
wrong SAE identities return HTTP 401. A batch fails entirely if any ID fails.

The checksum is a **configuration/error check, not a security boundary**. A wrong
PSK passes with probability 1/256 for an individual ID; in that case the server
returns a different key. Tampering can also pass an 8-bit check. Do not treat the
checksum as authentication or proof of issuance. It changes with each UUID rather
than exposing a fixed fingerprint of the PSK.

Repeat retrieval and restarts reproduce the same keys. Changing the PSK changes
the keys and usually invalidates existing checksums. Keep the original secret
when existing IDs must remain usable. There is no replay detection or proof that
another stub issued an ID. Colliding IDs reproduce the same key. Compromising the
PSK exposes past keys for known IDs.

