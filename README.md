# tls-nv

TLS is the protocol that encrypts and authenticates most traffic on the
internet. Version 1.3 is specified in
[RFC 8446](https://www.rfc-editor.org/rfc/rfc8446). This package implements it
in novo-lang: the record layer, the handshake message codec, the key schedule,
certificate chain validation against a root store the caller supplies, and a
client and server handshake state machine that performs no input or output at
all.

The connection half sits over the standard library's networking and answers the
shape `std.tls` already has, so a client that declared a TLS hook can pass this
package where it expects one.

**Status: experimental, 0.1.0.** What is not built is marked NOT IMPLEMENTED
under "What is not included" and in "Implementation status".

This is TLS 1.3 and nothing else. There is no TLS 1.2, no renegotiation, no
compression, no session cache and no 0-RTT. "What is not included" says why for
each.

## What TLS 1.3 is

A TLS connection has two parts.

**The record layer** frames everything. A record is a five-byte header — a
content type, a legacy version number and a two-byte length — followed by at
most 16384 bytes of plaintext or 16640 bytes of ciphertext. After the handshake
begins, each record's payload is sealed with authenticated encryption, and the
real content type is the last non-zero byte inside the sealed payload.

**The handshake** agrees on keys. The client sends a `ClientHello` carrying its
supported cipher suites, the named groups it can do Diffie-Hellman over, and a
*key share* for the group it expects the server to pick. The server answers a
`ServerHello` with its own key share, and from that point both sides can compute
the same secrets. Everything after that is encrypted: the server's certificate,
its signature over the handshake so far, and a `Finished` message from each side
that proves both saw the same messages.

Between those two sits **the key schedule** (RFC 8446 section 7.1): a chain of
HKDF extract and expand steps that turns the Diffie-Hellman output and a running
hash of every handshake message into the traffic keys.

| Value | Size |
| --- | --- |
| Record header | 5 bytes |
| Largest plaintext record | 16384 bytes |
| Largest ciphertext record | 16640 bytes |

## Install

```
novo pkg add tls-nv
```

## Example

```novo ignore
use tlscert
use tlshs
use tlsconn

// Fetch one page over TLS 1.3, verifying the chain against the
// platform's trust store.
fn fetch(host: Str) -> Result<Bytes, TlsConnFault> [io, net, time, rand, fs]
    let roots = tlsconn.system_roots()!
    let cfg = tlshs.with_alpn(tlshs.client_config(host, roots), ["http/1.1"])

    let conn = tlsconn.dial(host, 443, cfg, tlscert.native_checker())!
    let _ = tlsconn.send(conn, bytes.from_str("GET / HTTP/1.1\r\nHost: ${host}\r\n\r\n"))!
    let body = tlsconn.recv(conn, 16384)!
    let _ = tlsconn.close(conn)
    Ok(body)
```

Build and test with:

```
novo pkg build               # type- and effect-check the package
novo test --isolate tests/tlskey_tests.nv
bash tests/coverage.sh       # measured line coverage over src/
```

`tests/interop_tests.nv` runs this package against `openssl s_server` and
`openssl s_client` over loopback and skips, saying so, when `openssl` is not
installed.

## What the package contains

Six modules perform no input or output. One does.

| Module | Contents | Effects |
| --- | --- | --- |
| `tlsrec` | The record layer: the header, the two ceilings, and a reader that is fed bytes and hands back whole records. | none |
| `tlsmsg` | The handshake messages and their extensions, as values, with a parser and a writer for each. | none |
| `tlssuite` | The cipher suites: their code points, their key, nonce and tag sizes, and the sealing and opening of a record. | none |
| `tlskey` | The transcript hash and RFC 8446 section 7.1's key schedule. | none |
| `tlscert` | Chain validation: path building, name matching, validity windows, basic constraints, key usage, and the signature checker interface with a native checker (ECDSA P-256, RSASSA-PSS, PKCS#1 v1.5). | none, except two functions that cost whatever the caller's signature checker costs |
| `tlshs` | The handshake state machine, client and server, as one type with a role. | none |
| `tlsconn` | The connection: dialling, accepting, sending, receiving and closing, the keys a session needs answered from, and PEM. | `[io, net]` for the socket, `[time]` for the one clock read a certificate's validity window needs, `[rand]` for the one function that draws keys and the hello random, and `[fs]` for the one function that reads the platform's trust store off disk |

`tlsconn` depends on the other six, and nothing depends on `tlsconn`. It is
about two hundred lines of pumping over the interface the other six define.

## How to choose an entry point

**A program that wants an ordinary TLS connection calls `tlsconn`.**
`tlsconn.dial` for a client, `tlsconn.accept` for a server, then `send`, `recv`
and `close`.

**A program with its own transport drives `tlshs` directly.** Feed it bytes,
act on the `TlsAction` it answers, and put the bytes wherever they go. A TLS
terminator in front of an existing event loop, a QUIC stack, or a device
speaking over a radio all work this way.

**A test or an analysis tool calls `tlskey`, `tlsmsg` and `tlsrec` on their
own.** RFC 8448's recorded traces are the oracle for every derivation in
`tlskey`, and running them needs the arithmetic and no connection.

## Driving the handshake yourself

A `TlsSession` is a handshake in progress. It is fed bytes and it answers one of
nine actions.

| Action | What the caller does |
| --- | --- |
| `TlsWantMoreBytes(least)` | Read from the peer and call `feed`. |
| `TlsSendBytes(length)` | Call `take_outgoing` and write to the peer. |
| `TlsDeliverPlaintext(length)` | Call `take_plaintext` and hand it to the application. |
| `TlsCheckCertificate(count)` | Run `tlscert.verify_chain`, answer with `supply_certificate_verdict`. |
| `TlsCheckSignature(scheme)` | Check the CertificateVerify in `pending_signature_check` with `tlscert.verify_handshake_signature`, answer with `supply_signature_verdict`. |
| `TlsSignTranscript(scheme)` | Sign `pending_signature_input`, answer with `supply_signature`. |
| `TlsPerformKeyExchange(group)` | Run the Diffie-Hellman, answer with `supply_shared_secret`. |
| `TlsHandshakeDone` | Ask `alpn_of` and `suite_of` what was agreed. |
| `TlsPeerClosed` | Stop reading. |

No action reports something this package did. There is no "I sent it" and no "I
checked it", because nothing in here holds a socket, a private key, a random
number generator or a clock. All four are on the caller's side of that boundary.

Three consequences follow.

- A whole handshake against RFC 8448's recorded traces is a test with no network
  and no timing in it, producing the same bytes every run.
- A secure element that will not export a private key is an ordinary case: the
  signature arrives as an argument.
- One more thing: an empty chunk handed to `feed` asks a session what it wants next,
after the caller has acted on the last answer. A session is changed in place;
the `TlsStep` a call answers holds the same session.

The client and the server share one state machine rather than two that drift
  apart.

## The rules a user needs

1. **A signature checker is required.** `tlscert.native_checker()` verifies
   ECDSA P-256 with SHA-256, RSASSA-PSS with SHA-256 and SHA-384, and
   RSASSA-PKCS1-v1_5 with SHA-256 and SHA-384. A chain signed with anything
   else (ECDSA P-384, Ed25519, RSA with SHA-512) is refused as
   `TlsCertSchemeUnsupported` naming the scheme, which is the checker's
   honest answer and not a bad signature. `tlscert.no_checker()` supports
   nothing.
2. **`tlssuite.suite_is_available` and `tlsmsg.group_is_available` answer
   honestly**, so a client offers only what it can actually complete. Do not
   assume a suite is usable because it has a code point: AES-128-CCM is named
   and not performed.
3. **The validity window is checked against an instant you supply.** `tlscert`
   reads no clock, so `tlscert.valid_at` takes the instant as an argument.
   `tlsconn.now_civil` is the one function in the package that produces one.
4. **A function can be generic over one caller-supplied effect, not two.**
   `tlsconn.handshake_over` is generic over the caller's byte pipe, so its
   signature checker is concrete: `tlscert.TlsFnSigCheck`, a pair of named
   functions. A caller whose verification itself costs something drives `tlshs`
   and `tlscert.verify_chain` directly instead, where the choice is free.
5. **The private keys are the host's.** `tlsconn.TlsKeyHolder` holds the
   ephemeral X25519 and P-256 secrets and, for a server, the ECDSA P-256
   secret of its certificate. `tlsconn.fresh_keys` draws them. A server signs
   with ECDSA P-256 only: there is no RSA signing in the grid, so an RSA
   certificate is a client-side case.
6. **Resumption tickets are yours to store.** `tlshs.tickets_of` hands them
   over. This package keeps no cache and does not resume.
7. **Nothing here prints.** Every failure is a value with a `message()`.
8. **A root store entry that is not a certificate is ignored.** An entry can
   only shrink what is trusted.
9. **Names come from `dNSName` subject alternative names only.** There is no
   common-name fallback. A wildcard stands for exactly one leftmost label.

## What is not included

- **TLS 1.2, and any fallback to it.** The `supported_versions` extension this
  package writes names 1.3 and nothing else. Offering 1.2 beside it is what lets
  a middlebox force a downgrade, and there would be nothing to fall back to:
  1.2's key schedule, record layer and handshake are a different protocol that
  happens to share a name.
- **0-RTT early data.** It is not replay protected, which RFC 8446 sections 2.3
  and 8 say plainly. Adding it would need a new action, an anti-replay window
  the server has to keep, and a client configuration field that cannot have a
  safe default.
- **Renegotiation.** TLS 1.3 removed it.
- **Client certificates (NOT IMPLEMENTED).** A server configured with
  `with_client_auth` refuses to begin. A client that is sent a
  CertificateRequest answers with an empty Certificate, so it can talk to a
  server that asks and does not insist.
- **Pre-shared keys and session resumption (NOT IMPLEMENTED).** The key schedule
  has the PSK and ticket derivations and RFC 8448 section 4's values are not
  replayed against them; the handshake offers no `pre_shared_key` and refuses
  a ServerHello that selects one.
- **RSA signing (NOT IMPLEMENTED).** rsa-nv verifies; a server signs with
  ECDSA P-256.
- **ECDSA P-384, Ed25519 and RSA-PSS-signed certificates.** Named in the
  scheme table and reported unsupported by name; the native checker does not
  perform them.
- **AES-128-CCM.** Named, not performed.
- **Certificate revocation, certificate policies and the OCSP and SCT
  extensions.** Path validation is x509-nv's: names, dates, CA flags, key
  usage, path length, name constraints and critical extensions are checked;
  policy processing is not.
- **A leak-free interop suite.** `tests/interop_tests.nv` and
  `tests/tlsconn_tests.nv` are reported by the runtime's leak check as leaking
  a few objects per connection (`tag 1003`); every other suite is clean. The
  cause is not located.
- **A session cache.** See rule 5.
- **Revocation checking.** OCSP and certificate revocation lists are a network
  fetch plus a policy about what to do when it fails, and the policy is the hard
  part. `tlscert` exposes what a caller needs to do it — `spki_of`,
  `signed_data`, the chain — and does none of it.
- **Name resolution.** `tlsconn.dial` takes a host and hands it to the standard
  library.
- **A compiled-in list of root certificates.** `TlsRootStore` is a value.
  `tlsconn.system_roots` reads the platform's bundle, and
  `tlsconn.roots_from_pem` takes one you supply. A copy of a certificate
  authority list is a data package with its own update schedule.
- **A build for a microcontroller with no heap allocator.** The six modules that
  perform nothing are shaped so they could be split into a package that makes
  such a claim; this one, which reaches a socket, cannot. The transcript is kept
  whole as bytes, which is a few kilobytes of heap.

## Related packages

| Package | What it supplies |
| --- | --- |
| [hkdf-nv](https://novo-lang.org/packages/hkdf-nv) | HKDF extract and expand over SHA-256, SHA-384 and SHA-512, which the whole of RFC 8446 section 7.1 is built from. `tlskey.hkdf_expand_label` is the structured wrapper the specification puts over expand, and getting that structure wrong is what this package's key-schedule tests exist to catch. |
| [crypto-nv](https://novo-lang.org/packages/crypto-nv) | SHA-256 and SHA-384 for the transcript hash, HMAC, AES and AES-GCM for the record layer, and `digest.ct_eq` for the `Finished` comparison — the one comparison in the handshake an attacker gets to iterate against. |
| asn1-nv | DER: SubjectPublicKeyInfo, and the conversion between the DER ECDSA signature TLS 1.3 carries and the fixed-width form p256-nv works in. |
| x509-nv | The certificate parser, the extensions, names, and the path rules `tlscert.verify_chain` is built on. The signatures are checked here, link by link, by the caller's checker. |
| rsa-nv | RSASSA-PSS and PKCS#1 v1.5 verification, for certificates and CertificateVerify. |
| [x25519-nv](https://novo-lang.org/packages/x25519-nv) | The key exchange every TLS 1.3 deployment actually uses, and the only group this package's default offer names first. |
| [p256-nv](https://novo-lang.org/packages/p256-nv) | The secp256r1 key exchange, and ECDSA over P-256 for certificates, CertificateVerify and a server's own signature. |
| calendar-nv | Civil dates, for the certificate validity window. |
| base64-nv | PEM, which is base64 with a header and a footer. `tlsconn.roots_from_pem` is how a caller's trust store gets from a file into a root store. |
| [chacha20-nv](https://novo-lang.org/packages/chacha20-nv) | ChaCha20-Poly1305, for `TLS_CHACHA20_POLY1305_SHA256`. |

## The reference implementation

`rustls` is the reference for the shape, and its split into a connection core
that performs nothing with an input/output adapter over it is the design this
package ports. RFC 8446 is the specification, RFC 8448 supplies recorded traces
for every derivation in `tlskey`, and RFC 5280 is what `tlscert` is a policy
over.

Four things differ from `rustls`.

It pumps its connection through read and write methods against the standard
library's I/O trait. Here the pump answers `TlsAction` values and the caller
does the reading, which is what makes "this function performs nothing" something
the compiler checks.

It owns its cryptographic providers behind a trait with two implementations
underneath. Here the signature checker is the caller's and the key exchange is
an action, so a secure element that will not export a key is an ordinary case;
the package ships one checker, `tlscert.native_checker`, and `tlsconn` answers
the actions from keys it holds.

Its root certificate store can be loaded from a compiled-in copy of Mozilla's
list. Here that list is not this package's to ship.

And it splits client and server into separate types over a shared core. Here
there is one session type with a role, because the two halves of a TLS 1.3
handshake are far more alike than they were in 1.2, and two types would mean two
state machines to keep in agreement.

## Implementation status

Everything the module tables above and the entry points name is tested. These
are NOT IMPLEMENTED:

| Item | State |
| --- | --- |
| `tlssuite`: TLS_AES_128_CCM_SHA256 | NOT IMPLEMENTED (named only) |
| `tlscert`: ECDSA P-384, Ed25519 and RSA with SHA-512 signatures | NOT IMPLEMENTED |
| `tlshs`: client certificates, pre-shared keys, resumption, 0-RTT | NOT IMPLEMENTED |
| `tlsconn`: RSA signing for a server | NOT IMPLEMENTED |
| `tlskey`: the resumption secret and the ticket PSK | derived and checked against RFC 8448 section 3; the handshake does not use them |

What the tests check, and against what:

- RFC 8448 section 3 (the 1-RTT handshake): every secret, key, IV and Finished
  value, the client's Finished, application data and alert records byte for
  byte, and the server's ServerHello and encrypted flight byte for byte.
- RFC 8448 section 5: the HelloRetryRequest transcript rewrite.
- SHA-384, KeyUpdate and the exporter against Python's `hmac` and `hashlib`.
- Sealed records against Python's `cryptography`.
- Certificate chains made with Python's `cryptography`, each broken in one way.
- OpenSSL 3.0 as server and as client over loopback, for the three suites,
  ECDSA and RSA certificates, HelloRetryRequest and KeyUpdate.

Measured line coverage over `src/` is 100% (`bash tests/coverage.sh`), with
`cov: skip` on regions that cannot be reached, each saying why.

## Licence

Apache-2.0. See `LICENSE`.
