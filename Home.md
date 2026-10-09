# qkd-stub wiki

Reference material for [qkd-stub](https://github.com/LUMII-Syslab/qkd-stub). Setup and quickstart are in the
[README](https://github.com/LUMII-Syslab/qkd-stub#readme).

- [Ubuntu prerequisites](Ubuntu-Prerequisites): packages, rustup, container check
- [Standalone provisioning](Standalone-Provisioning): executable-only setup, CSR workflow, saved configuration, and two-endpoint demo
- [Dashboard](Dashboard): `qkd-stub-gui`, a desktop window showing configuration, checks, and live client requests
- [Deployment notes](Deployment-Notes): separate machines, startup configuration
- [Key ID and key derivation](Key-ID-and-Key-Derivation): encrypted UUIDv4 IDs, AES and HKDF formulas, checksum and collision limits
- [Computational security](Computational-Security): PSK-based secrecy without QKD, assumptions, conditional proof sketch and limits
- [Forward-secrecy discussion](Computational-Security#discussion-forward-secrecy-without-kme-to-kme-communication): possible epoch ratchets, clock/counter tradeoffs, erasure and compromise recovery (not implemented)
- [SAE authorization details](SAE-Authorization): pair rules, certificate selector matching
- [API details](API-Details): status fields, errors, limits
- [Development and testing](Development-and-Testing): test commands and what they cover

These pages describe the behavior of the code on `main`. Update them with any change to the
derivation, UUID layout or authorization rules.
