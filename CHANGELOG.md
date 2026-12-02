# Changelog

All notable changes to tls-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.2 — 2026-12-02

### Changed

- `tlsrec.head_at` reads the legacy version and the length of a record header with `bytes.u16_be_at` in place of two single-byte reads each, 2 lines changed.  The length test before them has made the five octets present, so no read misses.  No signature or answer changed.
- The `novo` floor is `>= 0.26.10`.

## 0.1.1 — 2026-12-02

### Changed

- `novo pkg build` prints no warning.  `dial`, `accept` and `close` bind the
  answer of the pipe's close with `let _ =`: the fault of the handshake or of
  the close_notify is the answer, and a close that fails adds none.  No
  signature or answer changes.
- The interop suite asserts the key-exchange group of the HelloRetryRequest
  case by `Temp Key: ECDH, prime256v1`, the text both `openssl s_client` 3.0
  (`Server Temp Key`) and 3.5 (`Peer Temp Key`) print.
- The lock takes the dependency releases its ranges admit, among them
  crypto-nv 0.1.10.

## 0.1.0 — 2026-11-01

The first implementation: every function has a body.

### Added

- The record layer, the three AEAD suites (AES-128-GCM, AES-256-GCM,
  ChaCha20-Poly1305), the key schedule, the handshake message codecs,
  the client and server handshake with HelloRetryRequest, KeyUpdate,
  close_notify and alerts, chain validation over x509-nv with the
  caller's signature checker, and the connection over a socket.
- `tlscert.native_checker`: ECDSA P-256, RSASSA-PSS and PKCS#1 v1.5
  over p256-nv and rsa-nv.
- `tlsconn.TlsKeyHolder`, `fresh_keys`, `holder_shares`, `key_update`,
  `civil_of_unix`, `system_root_paths`.
- `tlshs.TlsCheckSignature` action, `supply_signature_verdict`,
  `pending_signature_check`, `alert_for_fault`, `state_name`,
  `with_tickets`, `with_server_suites`, `with_server_groups`,
  `with_ee_extensions`.
- `tlsmsg.lift_client_hello`, `lift_server_hello`, `offers_tls13`,
  `alpn_names`, the extension builders, and the three RSASSA-PKCS1-v1_5
  signature schemes.

### Changed — breaking

- `tlsrec.feed` takes `Bytes` and answers a reader; `take` answers a
  `TlsRecordTake`; `close_reader` is new. The reader is a value.
- `Cursor` parameters are `var dst: Cursor`; `out: Bytes` parameters are
  `var out: Bytes`. `tlskey.exporter` takes no transcript.
- `tlshs.feed` takes `Bytes`. A `TlsSession` is changed in place and its
  fields are `var`; its field list changed.
- `tlsconn.dial`, `accept`, `send`, `recv`, `close` carry `[io, net]` (and
  `[time, rand]` for the first two). `accept` takes the server's signing
  secret and `handshake_over` takes a `TlsKeyHolder`.
- `TlsSecrets`, `TlsKeyFault`, `TlsMsgFault`, `TlsHsState`, `TlsAction`,
  `TlsSigScheme` and `TlsServerConfig` gain members.
- The package depends on crypto-nv 0.1.8 and hkdf-nv 0.1.1 (SHA-384,
  AES-GCM, HkdfSha384), chacha20-nv 0.1.1, x25519-nv 0.1.0, p256-nv 0.1.1,
  rsa-nv 0.1.0 and x509-nv 0.1.0.

### Not built

- AES-128-CCM, client certificates, pre-shared keys and resumption,
  0-RTT, RSA signing, ECDSA P-384 and Ed25519.

This release requires novo 0.23.0 or later.

## 0.0.2 — 2026-09-12

### Changed — The README is rewritten in plain technical-writer prose; no signature changed.

## 0.0.1 — 2026-09-12

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `tlsrec` — the record layer, `[]` throughout: five header bytes, the
  two different length ceilings, the inner content type that is the
  last non-zero byte of the plaintext rather than the byte in the
  header, and the all-padding record that is an error rather than an
  empty message.
- `tlsmsg` — the handshake messages and extensions as values, `[]`
  throughout: the version read out of `supported_versions` and never
  out of the version field, the HelloRetryRequest that is a ServerHello
  with a constant in its random, the server-decides ALPN rule, and the
  CertificateVerify context whose label differs by role.
- `tlssuite` — the four cipher suites, `[]` throughout: the per-record
  nonce as the XOR it is rather than the concatenation TLS 1.2 used,
  the associated data that is exactly the record header, and
  `suite_is_available` answering honestly that three of the four have
  no primitive on this grid.
- `tlskey` — RFC 8446 § 7.1's key schedule, `[]` throughout:
  HKDF-Expand-Label with the structure the specification puts in the
  info field, the transcript rewrite a HelloRetryRequest forces, the
  constant-time Finished comparison, and the sequence number that
  resets with every key.
- `tlscert` — certificate chain validation, `[]` plus two
  effect-polymorphic functions: SAN matching with no common-name
  fallback, a wildcard that matches one leftmost label and no dot, a
  path BUILT from the chain rather than walked, and `TlsSigCheck[e]`
  for the signature check that has no primitive on this grid yet.
- `tlshs` — the handshake state machine, client and server, `[]`
  throughout: `TlsAction` as the load-bearing interface, with the
  randomness, the key exchange, the certificate verdict and the
  signature all arriving as arguments.
- `tlsconn` — the host half: `dial`, `send`, `recv` and `close` in the
  shape `std.tls` already has, `handshake_over` effect-polymorphic over
  a caller's byte pipe, one `[time]` function and one `[fs]` function.
- API tests in `tests/tlswire_tests.nv` and `tests/tlshs_tests.nv`,
  red until the bodies land.

### Named as missing

Four primitives this package needs and this grid does not have, argued
in the README: ECDSA sign and verify over P-256, RSA verification, an
AES block cipher with GCM over it, and SHA-384.  And one package row —
`tls-core-nv`, the six `[]` modules — which the README recommends
taking.
