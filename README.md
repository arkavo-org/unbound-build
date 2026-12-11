# arkavo-org/unbound-build

Hardened, bit-for-bit reproducible **SLSA Build L3** build repository for **`arkavo-unbound`** — the DNSSEC-validating recursive CAA resolver shipped as component #6 of the Arkavo Post-Quantum Merkle Tree Certificate (MTC) PKI stack (`mtc-deploy`, AWS Marketplace ECR container product).

## Why This Repository Exists

AWS Marketplace container products require every image to be built, scanned, signed, and hosted in seller-owned ECR repositories with end-to-end provenance rather than pulling third-party Docker Hub images (such as `mvance/unbound`).

This repository pins an official upstream [NLnet Labs Unbound](https://nlnetlabs.nl/projects/unbound/about/) source release in [`source.toml`](source.toml) and builds dual-architecture (`x86_64-unknown-linux-gnu` and `aarch64-unknown-linux-gnu`) hardened ELF binaries via [`arkavo-org/release-workflows/.github/workflows/unbound-release.yml`](https://github.com/arkavo-org/release-workflows/blob/main/.github/workflows/unbound-release.yml).

## Build & Security Guarantees

1. **Upstream cryptographic verification (`gate`):** Downloads only from `https://nlnetlabs.nl/downloads/unbound/`, verifies `tarball_sha256`, and verifies the detached OpenPGP signature (`.asc`) against [`keys/nlnetlabs-release-key.asc`](keys/nlnetlabs-release-key.asc) whose primary key fingerprint (`231018690C4D903EF419146AA144323DEAACDF45`, NLnet Labs releases signing key G2) is pinned inside `arkavo-org/release-workflows`.
2. **Sealed Bookworm dual-arch build (zero `apt-get`):** Compiles inside the digest-pinned Bookworm toolchain container shared with `rust-release.yml` using PIE (`ET_DYN`), Full RELRO + `BIND_NOW`, stack protector, `_FORTIFY_SOURCE=2`, builtin `mini-event`, and minimal dynamic linkage (`libc.so.6`, `libssl.so.3`, `libcrypto.so.3` only; `GLIBC <= 2.36` and `OPENSSL <= 3.0` ABI floor for forward compatibility with `gcr.io/distroless/cc-debian13:nonroot`'s `libssl3t64`).
3. **Independent bit-for-bit `rebuild-verify`:** Rebuilds both architectures from a distinct directory depth and fails closed if any byte differs.
4. **SBOMs, Sigstore Bundle v0.3, SLSA L3 Provenance & Immutable Releases:** Publishes CycloneDX 1.5 + SPDX 2.3 SBOMs, Cosign `v3.1.6` Sigstore bundles on every shipped file, GitHub SLSA Build Provenance + SBOM attestations, and atomic GitHub Immutable Releases on signed bare-semver tags (`X.Y.Z`, no `v` prefix).

## License

- Build configuration and packaging files in this repository are licensed under the Apache License, Version 2.0 ([`LICENSE`](LICENSE)).
- Upstream NLnet Labs Unbound is licensed under the BSD-3-Clause license; upstream `LICENSE` is bundled as `LICENSE.unbound` inside every release tarball.
