# qkd-stub wiki

Reference material for [qkd-stub](https://github.com/LUMII-Syslab/qkd-stub). Setup and quickstart are in the
[README](https://github.com/LUMII-Syslab/qkd-stub#readme).

- [Ubuntu prerequisites](Ubuntu-Prerequisites): packages, rustup, container check
- [Deployment notes](Deployment-Notes): separate machines, unrestricted mode, startup configuration
- [Key ID and key derivation](Key-ID-and-Key-Derivation): encrypted UUIDv4 IDs, AES and HKDF formulas, checksum and collision limits
- [Computational security](Computational-Security): PSK-based secrecy without QKD, assumptions, conditional proof sketch and limits
- [SAE authorization details](SAE-Authorization): pair rules, certificate selector matching
- [API details](API-Details): status fields, errors, limits
- [Development and testing](Development-and-Testing): test commands and what they cover

These pages describe the behavior of the code on `main`. Update them with any change to the
derivation, UUID layout or authorization rules.
