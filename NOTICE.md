# NOTICE

`kerberos_wire` (`Blood-Libs/kerberos-wire`) is an independent, clean-room pure Blood
implementation of the RFC 4120 Kerberos v5 ASN.1/DER binary wire codec (strict canonical DER
primitive engine, owned message decoders, zero-allocation `@budget(max_heap_allocs: 0)` views and
streaming iterators, and canonical DER wire encoders).

## Upstream Reference Studied

- **Project:** `Devolutions/picky-rs` (crate `picky-krb` `0.14.0`)
  - **Repository:** <https://github.com/Devolutions/picky-rs>
  - **Crates.io `picky-krb 0.14.0` VCS SHA (`.cargo_vcs_info.json`):** `572df5bcda21ffa81aa101065110d95a9496e0fc` (`path_in_vcs: "picky-krb"`)
  - **Companion ASN.1 crates studied for wire compatibility:** `picky-asn1` `0.10.3` and `picky-asn1-der` `0.5.9`
  - **Original Authors:** Devolutions Inc.
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **RFC 4120** — The Kerberos Network Authentication Service (V5):
  - §5.2 Basic types: `KerberosString` (`GeneralString` / IA5String), `Realm`, `PrincipalName`
    (`NT-UNKNOWN`..`NT-ENTERPRISE`), `KerberosTime` (`GeneralizedTime` `YYYYMMDDHHMMSSZ` with
    Gregorian calendar validation), `Microseconds`, `HostAddress` / `HostAddresses`,
    `AuthorizationData`, `PA-DATA`, `KerberosFlags` (32-bit MSB-first `BIT STRING`),
    `EncryptedData`, `EncryptionKey`, `Checksum`.
  - §5.3 `[APPLICATION 1] Ticket`.
  - §5.4 `[APPLICATION 10] AS-REQ`, `[APPLICATION 11] AS-REP`, `[APPLICATION 12] TGS-REQ`,
    `[APPLICATION 13] TGS-REP`, `KDC-REQ-BODY`.
  - §5.5 `[APPLICATION 14] AP-REQ`, `[APPLICATION 15] AP-REP`.
  - §5.6 `[APPLICATION 20] KRB-SAFE`, `KRB-SAFE-BODY`.
  - §5.7 `[APPLICATION 21] KRB-PRIV`.
  - §5.8 `[APPLICATION 22] KRB-CRED`.
  - §5.9 `[APPLICATION 30] KRB-ERROR` (all 68 RFC 4120 §7.5.9 error codes, plus RFC 4556 PKINIT
    codes 77–81 and IAKERB codes 85–86).
- **RFC 3961 / RFC 3962 / RFC 4757 / RFC 8009** — Encryption type and checksum type registries.
- **RFC 4121 / MS-KILE** — GSS-API checksum constants, `NT-ENTERPRISE`, `PA-PAC-REQUEST`,
  `PA-FOR-USER`, `PA-PAC-OPTIONS`, `AD-WIN2K-PAC`, `AD-AUTH-DATA-AP-OPTIONS`.
- **ITU-T X.690** — ASN.1 Distinguished Encoding Rules (DER): canonical definite lengths,
  minimal two's-complement `INTEGER`, canonical `BOOLEAN`, and `BIT STRING` padding rules.

### Interoperability Note on Upstream `picky-krb 0.14.0`

In upstream `picky-krb 0.14.0` (`src/messages.rs`), `KrbErrorInner::cusec` is mistakenly typed as
`ExplicitContextTag3<KerberosTime>` instead of `Microseconds`. `kerberos_wire` implements the
official RFC 4120 §5.9.1 schema (`cusec [3] Microseconds OPTIONAL`). When constructing `KRB-ERROR`
messages intended to be deserialized by `picky-krb 0.14.0`, omit `cusec` (`None`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the Apache
License, Version 2.0 (see `LICENSE`).
