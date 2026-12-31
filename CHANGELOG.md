# Changelog

All notable changes to `kerberos_wire` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-31

### Added

- **Strict ASN.1 DER Engine (`der.blood`):**
  - Pure-index `DerCursor` and `@derive(Copy)` `DerReader` over `[u8]` with canonical DER length
    validation (rejecting indefinite `0x80`, reserved `0xFF`, and non-minimal long-form lengths),
    canonical two's-complement `INTEGER` validation (ITU-T X.690 §8.3.2), canonical `BOOLEAN`,
    `BIT STRING` padding verification, `KerberosFlags` (32-bit MSB-first), `GeneralString` (IA5),
    and Gregorian calendar-validated `KerberosTime` (`YYYYMMDDHHMMSSZ`).
  - Backpatched canonical `DerWriter` over `std.bytes.Bytes` supporting `SEQUENCE`,
    `[APPLICATION 1..30]`, and explicit/implicit `[0..15]` context-specific tags.
- **RFC 4120 / RFC 3961 / RFC 4121 / RFC 4556 / MS-KILE Constants (`constants.blood`):**
  - Application tags, message types, principal `NameType`, encryption types, checksum types,
    pre-authentication types, host address types, authorization data types, `KDCOptions` /
    `APOptions` / `TicketFlags` masks, and all 75 named `KRB-ERROR` codes with `krb_error_code_name`.
- **Owned Core Types & Wire Messages (`types.blood`, `messages.blood`):**
  - `Realm`, `NameType`, `PrincipalName`, `EncryptedData`, `EncryptionKey`, `Checksum`,
    `HostAddress`, `PaData`, `AuthorizationDataElement`, `Ticket`, `KdcReqBody`, `KrbSafeBody`.
  - Complete RFC 4120 message decoders: `decode_message`, `decode_as_req`, `decode_as_rep`,
    `decode_tgs_req`, `decode_tgs_rep`, `decode_ap_req`, `decode_ap_rep`, `decode_krb_safe`,
    `decode_krb_priv`, `decode_krb_cred`, `decode_krb_error`, `decode_ticket`.
- **Zero-Allocation Views & Iterators (`view.blood`):**
  - `KrbMessageView.parse`, `KrbMessageView.validate_all`, `TicketView.parse`,
    `PrincipalNameView` / `PrincipalNameIter`, `PaDataIter`, `EtypeIter`, `HostAddressIter`,
    `TicketIter`, `AuthorizationDataIter` — all proven at `0` heap allocations under
    `@budget(max_heap_allocs: 0)`.
- **Canonical DER Wire Encoders (`writer.blood`):**
  - `encode_message`, `encode_as_req`, `encode_as_rep`, `encode_tgs_req`, `encode_tgs_rep`,
    `encode_ap_req`, `encode_ap_rep`, `encode_krb_safe`, `encode_krb_priv`, `encode_krb_cred`,
    `encode_krb_error`, `encode_ticket`, plus streaming `write_*` builders verified byte-for-byte
    against `picky-krb 0.14.0` upstream test vectors.
- **Verification Suite:**
  - 32 BIR VM tests (`der_tests.blood`, `messages_tests.blood`, `budget_property_tests.blood`)
    covering canonical DER rejections, all 10 RFC 4120 messages, byte-for-byte `picky-krb 0.14.0`
    vectors, `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property round-trips, and zero-trap
    fuzzing.
