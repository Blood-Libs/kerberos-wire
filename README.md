# `kerberos_wire` — Pure Blood Zero-Alloc RFC 4120 Kerberos v5 ASN.1/DER Wire Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/kerberos-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/kerberos-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/kerberos-wire@v0.1.0 --name kerberos_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/kerberos-wire/](https://blood-libs.github.io/kerberos-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.232 ms | 0.962 ms | **Blood 4.14× faster** |
| WASM32 `Oz` gz | 12.6 KiB | 53.8 KiB | -77% |
| Native ELF / RSS | 189.7 KiB / 1916 KiB | 433.7 KiB / 2372 KiB | -56% ELF |
| LLVM Tests | 32/32 passed (0.94s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, strict canonical **ASN.1/DER binary wire codec** for **RFC 4120 (The Kerberos Network
Authentication Service V5)** and **RFC 4121 / MS-KILE** extensions in pure **Blood `v0.0.26`**,
interoperable byte-for-byte with `Devolutions/picky-rs` (`picky-krb 0.14.0`).

Core capabilities:

- **Strict ASN.1 DER Primitive & Tag Engine (`der.blood`):**
  - Pure-index `DerCursor` and `@derive(Copy)` `DerReader` over `[u8]` with Universal tags
    (`BOOLEAN`, `INTEGER`, `BIT STRING`, `OCTET STRING`, `SEQUENCE`, `GeneralString`,
    `GeneralizedTime`), `[APPLICATION 1..30]`, and explicit/implicit context-specific `[0..15]`.
  - Enforces ITU-T X.690 DER canonicality: rejects indefinite lengths (`0x80`), reserved `0xFF`,
    non-minimal long-form lengths, non-minimal two's-complement `INTEGER` bytes, non-canonical
    `BOOLEAN` values, malformed `BIT STRING` padding, non-IA5 `GeneralString` bytes, trailing
    bytes, and nesting beyond `MAX_DER_DEPTH` (`32`).
  - `KerberosFlags` (32-bit MSB-first `BIT STRING`) and `KerberosTime` (`YYYYMMDDHHMMSSZ` with
    full Gregorian leap-year calendar validation).
  - Canonical in-place backpatched `DerWriter` over `std.bytes.Bytes` emitting minimal DER lengths
    in a single forward pass.
- **Core RFC 4120 Primitives & Owned Messages (`types.blood`, `messages.blood`, `constants.blood`):**
  - `Realm`, `NameType` (`NT-UNKNOWN`..`NT-ENTERPRISE`), `PrincipalName`, `EncryptedData`,
    `EncryptionKey`, `Checksum`, `HostAddress`, `PaData`, `AuthorizationDataElement`,
    `Ticket` (`[APPLICATION 1]`), `KdcReqBody`, `KrbSafeBody`.
  - All 10 core RFC 4120 wire messages: `AsReq` (`[APPLICATION 10]`), `AsRep` (`[APPLICATION 11]`),
    `TgsReq` (`[APPLICATION 12]`), `TgsRep` (`[APPLICATION 13]`), `ApReq` (`[APPLICATION 14]`),
    `ApRep` (`[APPLICATION 15]`), `KrbSafe` (`[APPLICATION 20]`), `KrbPriv` (`[APPLICATION 21]`),
    `KrbCred` (`[APPLICATION 22]`), and `KrbError` (`[APPLICATION 30]`) with all 68 RFC 4120 §7.5.9
    + RFC 4556 + IAKERB error codes and canonical mnemonic names (`krb_error_code_name`).
- **Zero-Allocation Views & Streaming Iterators (`view.blood`):**
  - `KrbMessageView.parse`, `KrbMessageView.validate_all`, `TicketView.parse`,
    `PrincipalNameView` / `PrincipalNameIter`, `PaDataIter`, `EtypeIter`, `HostAddressIter`,
    `TicketIter`, and `AuthorizationDataIter` walk arbitrary Kerberos v5 DER messages directly over
    borrowed `[u8]` slices with **0 heap allocations** (proven by `@budget(max_heap_allocs: 0)`).
- **Canonical DER Wire Encoders (`writer.blood`):**
  - `encode_message`, `encode_as_req`, `encode_as_rep`, `encode_tgs_req`, `encode_tgs_rep`,
    `encode_ap_req`, `encode_ap_rep`, `encode_krb_safe`, `encode_krb_priv`, `encode_krb_cred`,
    `encode_krb_error`, `encode_ticket`, plus streaming `write_*` helpers — verified byte-for-byte
    against `picky-krb 0.14.0` wire vectors.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero I/O — compiles identically to native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Zero lint warnings:** Passes `blood check`, `blood test --engine vm` (32 tests), and
  `blood lint` with `0 lint findings` and no lint suppressions.

## Installation

Add `kerberos_wire` to your `package.blood`:

```blood
Package {
    name: "my_krb5_service"
    src: "."
    deps: [
        Dep { name: "kerberos_wire", git: "https://github.com/Blood-Libs/kerberos-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Message Inspection (`0` Heap Allocations)

```blood
let view: kerberos_wire.KrbMessageView = kerberos_wire.KrbMessageView.parse(wire_bytes)?
match view {
    .AsReq { msg } => {
        let opts: kerberos_wire.KerberosFlags = msg.req_body.kdc_options
        let it: kerberos_wire.EtypeIter = msg.req_body.etypes()
        loop {
            let .Some(etype) = it.next()? else { break }
            let _ = etype
        }
        let _ = (opts, msg.req_body.realm, msg.req_body.nonce)
    },
    .KrbError { msg } => {
        let name: view str = kerberos_wire.krb_error_code_name(msg.error_code)
        let _ = (name, msg.realm, msg.susec)
    },
    _ => {},
}
```

### Owned Decode & Canonical DER Encode

```blood
let t_till: kerberos_wire.KerberosTime = kerberos_wire.KerberosTime.new(2026u16, 12u8, 31u8, 23u8, 59u8, 59u8)?
let req: kerberos_wire.KdcReq = kerberos_wire.KdcReq {
    pvno: kerberos_wire.KRB5_PVNO,
    msg_type: kerberos_wire.MSG_TYPE_AS_REQ,
    padata: [],
    req_body: kerberos_wire.KdcReqBody {
        kdc_options: kerberos_wire.KerberosFlags.new(
            kerberos_wire.KDC_OPT_FORWARDABLE | kerberos_wire.KDC_OPT_RENEWABLE,
        ),
        cname: .Some(kerberos_wire.PrincipalName.new(.Principal, ["alice"])),
        realm: kerberos_wire.Realm.new("EXAMPLE.COM")?,
        sname: .Some(kerberos_wire.PrincipalName.new(.SrvInst, ["krbtgt", "EXAMPLE.COM"])),
        from: .None,
        till: t_till,
        rtime: .None,
        nonce: 0x1D20_EB0Bu32,
        etype: [
            kerberos_wire.ETYPE_AES256_CTS_HMAC_SHA1_96,
            kerberos_wire.ETYPE_AES128_CTS_HMAC_SHA1_96,
        ],
        addresses: [],
        enc_authorization_data: .None,
        additional_tickets: [],
    },
}
let der_bytes: Vec<u8> = kerberos_wire.encode_as_req(req)?
let decoded: kerberos_wire.KdcReq = kerberos_wire.decode_as_req(der_bytes.view_of())?
assert decoded == req
```

## Parity & Coverage vs Upstream (`picky-krb 0.14.0` / RFC 4120)

| Feature / Area | `kerberos_wire` `v0.1.0` | Upstream `picky-krb 0.14.0` | Notes |
|---|---|---|---|
| Strict ASN.1 DER engine (`DerReader`, `DerCursor`, `DerWriter`) | Complete (canonical X.690) | Via `picky-asn1` + `picky-asn1-der` | Rejects non-minimal lengths/ints & invalid calendar dates |
| `PrincipalName`, `Realm`, `KerberosTime`, `KerberosFlags` | Complete | Complete | `kerberos_wire` validates Gregorian leap years strictly |
| `EncryptedData`, `EncryptionKey`, `Checksum`, `HostAddress`, `PaData`, `AuthorizationData` | Complete | Complete | Both owned and zero-alloc views/iterators |
| `[APPLICATION 1]` `Ticket` | Complete | Complete | Byte-for-byte identical DER |
| `[APPLICATION 10/12]` `AS-REQ` / `TGS-REQ` + `KDC-REQ-BODY` | Complete | Complete | Verified byte-for-byte on upstream vectors |
| `[APPLICATION 11/13]` `AS-REP` / `TGS-REP` | Complete | Complete | Verified byte-for-byte on upstream vectors |
| `[APPLICATION 14/15]` `AP-REQ` / `AP-REP` | Complete | Complete | Verified byte-for-byte on upstream vectors |
| `[APPLICATION 20]` `KRB-SAFE` + `KRB-SAFE-BODY` | Complete | Not implemented | RFC 4120 §5.6.1 complete |
| `[APPLICATION 21/22]` `KRB-PRIV` / `KRB-CRED` | Complete | Complete | Verified byte-for-byte on upstream vectors |
| `[APPLICATION 30]` `KRB-ERROR` + 75 error codes | Complete | Partial (`cusec` bug) | Upstream `KrbErrorInner::cusec` is mis-typed as `KerberosTime`; `kerberos_wire` follows RFC 4120 (`Microseconds`) |
| Zero-allocation message views & streaming iterators | Complete (`0` heap allocs) | Owned `Vec`/`String` only | Proven under `@budget(max_heap_allocs: 0)` |
| Symmetric crypto (AES-CTS-HMAC-SHA1-96), GSS-API/SPNEGO, PAC, PKINIT, CredSSP, NegoEx | Out of scope (v0.1.0 wire codec) | Implemented | Planned for separate crypto/GSS layers |

## Known Limitations

- `kerberos_wire` `v0.1.0` focuses exclusively on the RFC 4120 ASN.1/DER wire layer; symmetric
  cipher suites (AES-CTS-HMAC-SHA1-96 / RC4-HMAC), GSS-API/SPNEGO wrappers, MS-PAC NDR decoding,
  PKINIT CMS envelopes, CredSSP, and NegoEx are outside the v0.1.0 scope.
- `EncTicketPart`, `EncAsRepPart`, `EncTgsRepPart`, `EncApRepPart`, `EncKrbPrivPart`,
  `EncKrbCredPart`, and `Authenticator` plaintext inner structures (only visible after decryption)
  are planned for a follow-up release alongside the crypto layer.
- Kerberos v5 ASN.1 uses single-byte short-form tags (`0..=30`); high-tag-number base-128 tags
  (`>= 31`) are rejected by `DerReader`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `picky-krb` 0.14.0 + `picky-asn1` 0.10 + `picky-asn1-der` 0.5 using identical fixtures, identical FNV-1a 64-bit output checksums (`8177341544707937270`), ABBA interleaving, and `5×` liveness gates. Full harness and all 220 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 213-kerberos-wire Benchmark Workload (RFC 4120 Kerberos v5 ASN.1/DER Wire Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.232 ms/call | 0.962 ms/call | **Blood 4.14× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1916 KiB | 2372 KiB | -19% |
| **Native ELF binary** (stripped release) | 189.7 KiB | 433.7 KiB | -56% |
| **Release build time** (cold) | 2.5s | 12.9s | 5.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.286 ms/call | 1.384 ms/call | **Blood 4.84× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 62.9 KiB / **17.4 KiB** | 156.8 KiB / 53.9 KiB | -68% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 35.4 KiB / **12.6 KiB** | 172.6 KiB / 53.8 KiB | -77% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (0.94s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.14× faster natively** (`0.232 ms` vs `0.962 ms`) and **Blood is 4.84× faster in WASM32** (-77% `Oz` gz), with `0 unsafe`, `caps: []`, -56% native ELF, and -19% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
