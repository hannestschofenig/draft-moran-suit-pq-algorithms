---
v: 3

title: "Post-Quantum Cryptographic Algorithms for Internet of Things (IoT) Firmware Updates"
abbrev: "PQ Algorithms for SUIT"
docname: draft-moran-suit-pq-algorithms-latest
category: std
submissiontype: IETF
consensus: true

ipr: trust200902
area: "Security"
workgroup: "Software Updates for Internet of Things"
keyword:
  - SUIT
  - firmware update
  - post-quantum cryptography
  - ML-DSA
  - SLH-DSA
  - ML-KEM
  - HPKE

stand_alone: yes
pi: [toc, sortrefs, symrefs]

author:
  -
    ins: B. Moran
    name: Brendan Moran
    organization: Arm Limited
    email: brendan.moran.ietf@gmail.com
  -
    ins: H. Tschofenig
    name: Hannes Tschofenig
    organization: University of the Bundeswehr Munich
    city: Neubiberg
    code: 85577
    country: Germany
    email: hannes.tschofenig@gmx.net
  -
    ins: M. Richardson
    name: Michael Richardson
    organization: Sandelman Software Works
    email: mcr+ietf@sandelman.ca
  -
    ins: R. Housley
    name: Russ Housley
    organization: Vigil Security, LLC
    email: housley@vigilsec.com

normative:
  RFC2119:
  RFC8174:
  RFC8610:
  RFC9052:
  RFC9053:
  RFC9459:
  RFC9964:
  I-D.ietf-suit-manifest:
  I-D.ietf-suit-mti:
  I-D.ietf-suit-firmware-encryption:
  I-D.ietf-cose-hpke:
  I-D.ietf-cose-hpke-pq-pqt:
  I-D.ietf-cose-sphincs-plus:
  I-D.ietf-jose-pq-composite-sigs:
  FIPS203:
    title: "Module-Lattice-Based Key-Encapsulation Mechanism Standard"
    author:
      org: National Institute of Standards and Technology
    date: 2024-08
    seriesinfo:
      NIST: FIPS 203
      DOI: 10.6028/NIST.FIPS.203
  FIPS204:
    title: "Module-Lattice-Based Digital Signature Standard"
    author:
      org: National Institute of Standards and Technology
    date: 2024-08
    seriesinfo:
      NIST: FIPS 204
      DOI: 10.6028/NIST.FIPS.204
  FIPS205:
    title: "Stateless Hash-Based Digital Signature Standard"
    author:
      org: National Institute of Standards and Technology
    date: 2024-08
    seriesinfo:
      NIST: FIPS 205
      DOI: 10.6028/NIST.FIPS.205
  IANA-COSE:
    title: "CBOR Object Signing and Encryption (COSE)"
    author:
      org: IANA
    target: https://www.iana.org/assignments/cose

informative:
  RFC9794:
  RFC9958:
  I-D.ietf-hpke-hpke:
  I-D.ietf-hpke-pq:
  I-D.ietf-cose-falcon:
  I-D.ietf-cose-pqc-kem:
  I-D.reddy-hpke-hqc:
  I-D.reddy-cose-hpke-hqc:
  I-D.becker-cnsa2-tls-profile:
  NISTIR8547:
    title: "Transition to Post-Quantum Cryptography Standards"
    author:
      - name: Dustin Moody
      - name: Ray Perlner
      - name: Andrew Regenscheid
      - name: Angela Robinson
      - name: David Cooper
    date: 2026-10
    seriesinfo:
      NIST: IR 8547
      DOI: 10.6028/NIST.IR.8547
  JOINT-STATEMENT:
    title: "Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities"
    author:
      - org: Office of the National Cyber Director
      - org: National Security Agency
      - org: Cybersecurity and Infrastructure Security Agency
    date: 2026-12-02
    target: https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf
  CIRG:
    title: "Initial Assessment of Anthropic's Findings on Lattice Cryptography"
    author:
      org: Cryptography Incident Review Group
    date: 2026-11-30
    target: https://cirg.org/statements/1/
  NSA-PQC:
    title: "Immediate Actions to Push Toward Post-Quantum"
    author:
      org: National Security Agency
    date: 2026-12
    seriesinfo:
      "Cybersecurity Advisory": PP-26-4956
    target: https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
  HQC-COSE-KEM:
    title: "Hamming Quasi-Cyclic (HQC) Key Encapsulation Mechanisms for COSE"
    author:
      - name: Hannes Tschofenig
      - name: Tirumaleswar Reddy
    date: 2026-10
    seriesinfo:
      "Work in Progress,": "draft-reddy-cose-hqc-kem (not yet submitted)"
    target: https://hannestschofenig.github.io/draft-reddy-cose-hqc-kem/draft-reddy-cose-hqc-kem.html
  CNSA2:
    title: "Announcing the Commercial National Security Algorithm Suite 2.0"
    author:
      org: National Security Agency
    date: 2022-09
    target: https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF

--- abstract

The Software Updates for Internet of Things (SUIT) manifest relies on
digital signatures to authenticate firmware and, optionally, on public
key cryptography to distribute the keys that protect the confidentiality
of firmware images. Most of the algorithm profiles defined for SUIT use
elliptic curve cryptography.

This document defines SUIT algorithm profiles that use post-quantum and
post-quantum/traditional hybrid algorithms. The profiles authenticate
manifests with the Module-Lattice-Based Digital Signature Algorithm
(ML-DSA), with a composite of ML-DSA and the Elliptic Curve Digital
Signature Algorithm (ECDSA), or with the Stateless Hash-Based Digital
Signature Algorithm (SLH-DSA). They distribute content keys using
Hybrid Public Key Encryption (HPKE) with the Module-Lattice-Based
Key-Encapsulation Mechanism (ML-KEM). This document also specifies
HPKE as a content key distribution method for encrypted SUIT payloads.

This document updates draft-ietf-suit-mti and
draft-ietf-suit-firmware-encryption.

--- middle

# Introduction

The Software Updates for Internet of Things (SUIT) manifest
{{I-D.ietf-suit-manifest}} describes how firmware and software is
fetched, verified, decrypted, and installed on constrained devices.
{{I-D.ietf-suit-mti}} defines algorithm profiles, which are sets of
CBOR Object Signing and Encryption (COSE) algorithms that authors and
recipients of manifests use, and
{{I-D.ietf-suit-firmware-encryption}} defines how payloads are
encrypted and how the content-encryption key (CEK) is distributed.

Most of the profiles in {{I-D.ietf-suit-mti}} authenticate the
manifest with the Elliptic Curve Digital Signature Algorithm (ECDSA)
or the Edwards-curve Digital Signature Algorithm (EdDSA) and
distribute the CEK with Ephemeral-Static Diffie-Hellman (ES-DH). None
of the profiles offers a stateless post-quantum signature algorithm or
a post-quantum public-key-based content key distribution method. The
US National Institute of Standards and Technology (NIST) intends to
deprecate these traditional algorithms after 2030 and to disallow them
after 2035 {{NISTIR8547}}.

The transition is no longer paced by progress in quantum computing
alone. In December 2026, US government agencies stated that the
latest artificial intelligence (AI) models are able to solve
previously unsolved mathematical problems, that discoveries affecting
the security of some cryptography currently in use have been
disclosed, and that the upgrade of digital infrastructure needs to be
accelerated {{JOINT-STATEMENT}}. Advances in cryptanalysis can affect
post-quantum algorithms as well as traditional ones (see {{cryptanalysis}}).

Firmware update has properties that make the transition to
post-quantum cryptography more urgent than for many other protocols:

* Internet of Things (IoT) devices remain in service for ten years and
  longer.

* The first-stage bootloader, which is part of the root of trust, is
  typically located in ROM or in write-protected memory and cannot be
  replaced in the field. The trust anchor it uses can often be
  replaced: many microcontrollers hold the hashes of several public
  keys in one-time-programmable memory and allow a key to be revoked
  in favor of the next one. This changes the key but not
  the signature algorithms that the immutable code implements. Those
  are fixed at manufacturing time for the lifetime of the device.
  {{NISTIR8547}} notes for this case that devices need to be designed
  to require quantum-resistant signatures if they may still be in use
  when a cryptographically relevant quantum computer (CRQC) becomes
  available.

* An attacker who can forge a firmware signature gains full control
  over a device.

* Encrypted firmware images that are distributed today using ES-DH can
  be recorded and decrypted once a CRQC is available.

This document

* defines four additional algorithm profiles for the "COSE SUIT
  Algorithm Profiles" registry established by {{I-D.ietf-suit-mti}}
  ({{profiles}}),

* adds Hybrid Public Key Encryption (HPKE) as a third content key
  distribution method to those defined in
  {{I-D.ietf-suit-firmware-encryption}} ({{hpke}}), and

* describes the status of post-quantum algorithms that are of interest
  for firmware update but are not yet ready for inclusion in a profile
  ({{future}}).

The new profiles authenticate manifests with the Module-Lattice-Based
Digital Signature Algorithm (ML-DSA) {{FIPS204}}, with a composite of
ML-DSA and ECDSA, or with the Stateless Hash-Based Digital Signature
Algorithm (SLH-DSA) {{FIPS205}}. Three of them distribute the CEK
using HPKE with the Module-Lattice-Based Key-Encapsulation Mechanism
(ML-KEM) {{FIPS203}}. The profiles defined in {{I-D.ietf-suit-mti}}
remain unchanged.

This document does not define profiles that use P-256, Curve25519 or
EdDSA. {{NSA-PQC}} lists elliptic curves other than P-384 and P-521,
and EdDSA, among the algorithms that are approved in neither version
of the Commercial National Security Algorithm (CNSA) suite and that
organizations are asked to identify and replace. The one profile that
retains a traditional component therefore uses P-384.

[^updates]

[^updates]: Editor's note: {{I-D.ietf-suit-mti}} and
    {{I-D.ietf-suit-firmware-encryption}} are in the RFC Editor queue.
    The "Updates" header will be added once RFC numbers have been
    assigned.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses the terms "post-quantum algorithm", "traditional
algorithm", "post-quantum/traditional (PQ/T) hybrid scheme" and
"composite" as defined in
{{RFC9794}}.

The terms "Author", "Recipient", and "Manifest" are defined in
{{I-D.ietf-suit-manifest}}.

# Algorithm Selection {#selection}

## Cost Model for Constrained Recipients

A SUIT recipient verifies signatures and, where a key encapsulation
mechanism (KEM) is used to distribute the CEK, decapsulates it. It
never creates signatures and never encapsulates. Signing
and encapsulation take place at the author or the distribution system,
where resources are plentiful. The cost of an algorithm for a
recipient is therefore determined by:

* the size of the signature, which is carried in the manifest envelope
  and has to be transported to, and often stored on, the device;

* the size of the public key used as a trust anchor. Space in
  one-time-programmable memory is scarce, and microcontrollers
  typically store only a hash of the public key there. The public key
  itself is then stored elsewhere on the device or delivered with the
  update, where its size adds to that of the signature;

* the code size and RAM needed for signature verification and for KEM
  decapsulation; and

* the hash functions required. Most microcontrollers with
  cryptographic hardware accelerate SHA-256, whereas acceleration for
  SHA-3 and SHAKE is available only on some recent devices. ML-DSA and
  ML-KEM use SHAKE internally, so on most devices this part of their
  computation runs in software.

{{sig-sizes}} lists the public key and signature sizes of the signature
algorithms discussed in this document. ECDSA with P-384 is included
for comparison.

| Algorithm          | Public Key | Signature | Defined in   |
|--------------------|-----------:|----------:|--------------|
| ESP384             |         96 |        96 | {{RFC9053}}  |
| SLH-DSA-SHA2-128s  |         32 |     7,856 | {{FIPS205}}  |
| SLH-DSA-SHA2-256s  |         64 |    29,792 | {{FIPS205}}  |
| ML-DSA-44          |      1,312 |     2,420 | {{FIPS204}}  |
| ML-DSA-65          |      1,952 |     3,309 | {{FIPS204}}  |
| ML-DSA-87          |      2,592 |     4,627 | {{FIPS204}}  |
| ML-DSA-87-ES384    |      2,689 |   ≤ 4,731 | {{I-D.ietf-jose-pq-composite-sigs}} |
{: #sig-sizes title="Public Key and Signature Sizes in Bytes"}

{{kem-sizes}} lists the sizes relevant for content key distribution.
The encapsulated key is carried in the manifest once per recipient.

| KEM                    | Public Key | Encapsulated Key |
|------------------------|-----------:|-----------------:|
| DHKEM(P-384)           |         97 |               97 |
| ML-KEM-512             |        800 |              768 |
| ML-KEM-768             |      1,184 |            1,088 |
| ML-KEM-1024            |      1,568 |            1,568 |
| MLKEM1024-P384         |      1,665 |            1,665 |
{: #kem-sizes title="HPKE KEM Public Key and Encapsulated Key Sizes in Bytes"}

## Authentication

Three kinds of signature algorithm are used in the profiles of this
document:

SLH-DSA:
: The security of SLH-DSA {{FIPS205}} relies only on the properties of
  the underlying hash function. This is the most conservative choice
  available. Verification needs little more than the hash function
  that the recipient already implements for digest computation, and
  the signer does not have to maintain state. The price is a large
  signature.

ML-DSA:
: ML-DSA {{FIPS204}} offers moderate signature and key sizes and fast
  verification. Its security relies on the hardness of problems over
  module lattices, which have been studied for a shorter time than
  hash functions or elliptic curves.

Composite ML-DSA with ECDSA:
: A composite signature {{I-D.ietf-jose-pq-composite-sigs}} is valid
  only if both the ML-DSA and the ECDSA component verify. An attacker
  has to break both algorithms. This protects against a flaw in
  ML-DSA or its implementation for as long as no CRQC exists, at the
  cost of also carrying ECDSA verification code on the device. This
  document uses ECDSA with P-384 as the traditional component.

Which of these is appropriate depends on the deployment: on regulatory
requirements, on the tolerance for large signatures, and on the
confidence placed in lattice-based cryptography. This document
therefore defines profiles for each of them instead of selecting one.

## Content Key Distribution

Advanced Encryption Standard (AES) Key Wrap with a pre-shared
key-encryption key, as defined in
{{Section 5.1 of I-D.ietf-suit-firmware-encryption}}, is not affected
by a CRQC in a way that requires a change of algorithm. Deployments
that can provision symmetric keys to devices do not need the
mechanisms defined in {{hpke}}.

For deployments that distribute the CEK using the public key of the
recipient, this document uses ML-KEM {{FIPS203}} through HPKE
{{I-D.ietf-cose-hpke}} {{I-D.ietf-cose-hpke-pq-pqt}}. The PQ/T hybrid
profile uses a hybrid KEM that combines ML-KEM-1024 with Elliptic
Curve Diffie-Hellman (ECDH) over P-384 so that the CEK remains confidential as long as one of the two
components is secure.

## Digest and Content Encryption

The profiles in this document use the digest and content encryption
algorithms already used by {{I-D.ietf-suit-mti}}, including AES in
counter mode (AES-CTR) {{RFC9459}}, and add SHA-384 and AES-256-GCM
for the two profiles that target NIST security category 5.

# Profiles {#profiles}

Each profile consists of a digest algorithm, an authentication
algorithm, a key exchange algorithm and an encryption algorithm, as
described in {{Section 3 of I-D.ietf-suit-mti}}. The requirements on
authors and recipients stated there apply to the profiles in this
document:

* Authors MUST implement all profiles with a status of 'MANDATORY' in
  {{iana}}.

* Recipients MAY choose which profile they implement. Recipients MAY
  choose not to implement encryption and the corresponding key
  exchange algorithm if they do not support encrypted payloads.

A recipient that is expected to remain in service when a CRQC may be
available SHOULD implement at least one profile with a post-quantum
or PQ/T hybrid authentication algorithm.

Several of the COSE algorithm identifiers used below have not yet been
assigned by IANA. They are referred to by name in this document; see
{{codepoints}}.

## Profile suit-sha256-slhdsa128s-a256kw-a256ctr {#profile-slhdsa}

This profile uses the stateless hash-based signature algorithm
SLH-DSA {{FIPS205}} {{I-D.ietf-cose-sphincs-plus}} and distributes the
CEK with AES Key Wrap. It uses neither lattice-based nor elliptic
curve algorithms and is intended for deployments that want to rely on
hash functions and AES alone.

SLH-DSA-SHA2-128s uses SHA-256 as its only hash function, which the
recipient also uses for the digest.

| Algorithm Type | Algorithm         | COSE Key |
|----------------|-------------------|----------|
| Digest         | SHA-256           | -16      |
| Authentication | SLH-DSA-SHA2-128s | TBD      |
| Key Exchange   | A256KW            | -5       |
| Encryption     | A256CTR           | -65532   |

## Profile suit-sha384-mldsa87es384-hpke10ke-a256gcm {#profile-hybrid}

This profile uses PQ/T hybrid algorithms. The manifest is
authenticated with a composite signature of ML-DSA-87 and ECDSA with
P-384. The CEK is distributed using HPKE with the MLKEM1024-P384
hybrid KEM, and the payload is encrypted with an Authenticated
Encryption with Associated Data (AEAD) cipher.

| Algorithm Type | Algorithm        | COSE Key |
|----------------|------------------|----------|
| Digest         | SHA-384          | -43      |
| Authentication | ML-DSA-87-ES384  | TBD      |
| Key Exchange   | HPKE-10-KE       | TBD      |
| Encryption     | A256GCM          | 3        |

## Profile suit-sha256-mldsa65-hpke12ke-a128ctr {#profile-pq-light}

This profile uses only post-quantum asymmetric algorithms and is
intended for constrained devices in deployments that do not want, or
are not permitted, to use a traditional component. The CEK is
distributed using HPKE with ML-KEM-768, the parameter set that
{{NISTIR8547}} recommends as the default.

| Algorithm Type | Algorithm        | COSE Key |
|----------------|------------------|----------|
| Digest         | SHA-256          | -16      |
| Authentication | ML-DSA-65        | -49      |
| Key Exchange   | HPKE-12-KE       | TBD      |
| Encryption     | A128CTR          | -65534   |

## Profile suit-sha384-mldsa87-hpke13ke-a256gcm {#profile-pq-high}

This profile uses only post-quantum asymmetric algorithms at NIST
security category 5. It combines ML-DSA-87, ML-KEM-1024, SHA-384 and
AES-256, the algorithms that {{CNSA2}} requires, and is intended for
deployments with mandates that require the exclusive use of
post-quantum algorithms at this level. See {{open-issues}} for an open
question regarding the key derivation function.

| Algorithm Type | Algorithm        | COSE Key |
|----------------|------------------|----------|
| Digest         | SHA-384          | -43      |
| Authentication | ML-DSA-87        | -50      |
| Key Exchange   | HPKE-13-KE       | TBD      |
| Encryption     | A256GCM          | 3        |

## Unassigned COSE Algorithm Identifiers {#codepoints}

{{pending}} lists the COSE algorithm identifiers used by the profiles
above that have been requested but not yet assigned. The "Requested"
column shows the value suggested by the defining document and is
subject to change.

| Name              | Requested | Defined in                          |
|-------------------|-----------|-------------------------------------|
| SLH-DSA-SHA2-128s | -51       | {{I-D.ietf-cose-sphincs-plus}}      |
| ML-DSA-87-ES384   | -57       | {{I-D.ietf-jose-pq-composite-sigs}} |
| HPKE-10-KE        | 59        | {{I-D.ietf-cose-hpke-pq-pqt}}       |
| HPKE-12-KE        | 63        | {{I-D.ietf-cose-hpke-pq-pqt}}       |
| HPKE-13-KE        | 65        | {{I-D.ietf-cose-hpke-pq-pqt}}       |
{: #pending title="Requested COSE Algorithm Identifiers"}

[^clash]

[^clash]: Editor's note: The value -51 requested for SLH-DSA-SHA2-128s
    has since been assigned to ESP384. The final value will differ.

# Content Key Distribution with HPKE {#hpke}

{{I-D.ietf-suit-firmware-encryption}} defines two content key
distribution methods: AES Key Wrap (AES-KW) and Ephemeral-Static
Diffie-Hellman (ES-DH). This section adds HPKE as a third method. All
other parts of {{I-D.ietf-suit-firmware-encryption}}, including the
encryption info parameter, the directives, content encryption and the
integrity checks on payloads, apply unchanged.

## Introduction

HPKE {{I-D.ietf-hpke-hpke}} is a public key encryption scheme built
from a KEM, a key derivation function and an AEAD cipher.
{{I-D.ietf-cose-hpke}} defines two ways to use HPKE in COSE. This
document uses the HPKE Key Encryption mode defined in
{{Section 3.3 of I-D.ietf-cose-hpke}}. The HPKE Integrated Encryption
mode MUST NOT be used for SUIT payload encryption, because it supports
only a single recipient and requires the payload to be encrypted with
the HPKE AEAD.

HPKE Key Encryption uses the same two-layer structure as ES-DH:

* Layer 0 contains the payload encrypted with the CEK. The encrypted
  payload is typically detached.

* Layer 1 contains one COSE_recipient structure per recipient. Each
  holds the CEK encrypted with HPKE to the public key of that
  recipient, and the HPKE encapsulated key in the "ek" header
  parameter.

Only the HPKE base mode is used. The "psk_id" header parameter MUST
NOT be present.

The algorithms for use with post-quantum and PQ/T hybrid KEMs are
defined in {{I-D.ietf-cose-hpke-pq-pqt}}. The processing rules in this
section do not depend on the KEM, and they also apply to the
algorithms with traditional KEMs defined in {{I-D.ietf-cose-hpke}} and
to HPKE algorithms registered in the future.

## Deployment Options

The deployment options are those described for ES-DH in
{{Section 5.2.2 of I-D.ietf-suit-firmware-encryption}}: either a
single CEK is encrypted to each recipient individually and all
recipients receive the same encrypted payload, or each recipient
receives a payload encrypted with its own CEK.

Since the encapsulated key of a post-quantum KEM is larger than an
ephemeral ECDH public key (see {{kem-sizes}}), the size of a manifest
that addresses many recipients with a single CEK grows by more than
1.1 kB to 1.7 kB per recipient, depending on the KEM. Distribution
systems SHOULD take this into account
when deciding how many recipients to address in one manifest.

## The CDDL of SUIT_Encryption_Info for HPKE {#hpke-cddl}

The Concise Data Definition Language (CDDL) {{RFC8610}} for HPKE-based
content key distribution is shown in
{{cddl-hpke}}. The structures empty_or_serialized_map and header_map
are defined in {{RFC9052}}.

~~~ cddl
SUIT_Encryption_Info_HPKE = #6.96([
  protected   : outer_header_map_protected,
  unprotected : outer_header_map_unprotected,
  ciphertext  : bstr / nil,
  recipients  : [ + COSE_recipient_HPKE ]
])

outer_header_map_protected = empty_or_serialized_map
outer_header_map_unprotected = header_map

COSE_recipient_HPKE = [
  protected   : bstr .cbor recipient_header_map_hpke,
  unprotected : recipient_header_unpr_map_hpke,
  ciphertext  : bstr        ; CEK encrypted with HPKE
]

recipient_header_map_hpke =
{
    1 => int / tstr,  ; COSE-HPKE key encryption algorithm
  ? 4 => bstr,        ; identifier of the recipient public key
  * label => values   ; extension point
}

recipient_header_unpr_map_hpke =
{
  ek => bstr,         ; HPKE encapsulated key
  * label => values   ; extension point
}

ek = -4               ; to be assigned, see [I-D.ietf-cose-hpke]
~~~
{: #cddl-hpke title="CDDL for HPKE-based Content Key Distribution"}

The "alg" parameter MUST be present in the protected header of the
COSE_recipient structure and MUST identify an HPKE Key Encryption
algorithm. The "kid" parameter SHOULD be present in the protected
header so that it is bound to the HPKE key schedule.

## Context Information

COSE-HPKE does not use the COSE_KDF_Context structure. Instead, the
Recipient_structure defined in
{{Section 3.3.1 of I-D.ietf-cose-hpke}} is passed to HPKE as the
"info" parameter. For SUIT payload encryption its fields are set as
follows:

* "next_layer_alg" MUST be the content encryption algorithm found in
  the "alg" parameter of the SUIT_Encryption_Info structure.

* "recipient_protected_header" MUST be the protected header of the
  COSE_recipient_HPKE structure as transmitted.

* "recipient_extra_info" MUST be the byte string 'SUIT Payload
  Encryption', the constant that
  {{Section 5.2.4 of I-D.ietf-suit-firmware-encryption}} places into
  the COSE_KDF_Context for ES-DH.

The HPKE "aad" parameter MUST be empty.

The recipient MUST construct the Recipient_structure from the content
encryption algorithm it is about to use. If an attacker changes the
content encryption algorithm in the SUIT_Encryption_Info structure,
decryption of the CEK fails.

This property matters for the profiles that use AES-CTR. As described
in {{Section 6 of I-D.ietf-suit-firmware-encryption}}, the protected
header of the SUIT_Encryption_Info structure is a zero-length byte
string when AES-CTR is used, and the content encryption algorithm is
carried in the unprotected header. With AES-KW and ES-DH, the
recipient relies on local policy to detect a modified algorithm
identifier. With HPKE, the algorithm identifier is cryptographically
bound to the CEK.

## Keys

The recipient is provisioned with an HPKE private key, and the author
or the distribution system obtains the corresponding public key. Keys
for the algorithms defined in {{I-D.ietf-cose-hpke-pq-pqt}} are
represented as COSE_Key structures of type Algorithm Key Pair (AKP)
{{RFC9964}}, as
described in {{Section 4 of I-D.ietf-cose-hpke-pq-pqt}}.

A key MUST only be used with the algorithm indicated in the "alg"
parameter of its COSE_Key. In particular, a key provisioned for HPKE
Key Encryption MUST NOT be used with HPKE Integrated Encryption.

## Example

{{example-hpke}} shows the SUIT_Encryption_Info structure for a
payload encrypted with AES-CTR-128 where the CEK is distributed with
HPKE-12-KE. The structure is illustrative: the encapsulated key and
the encrypted CEK are elided, and the values of the "alg" and "ek"
labels are those requested in {{I-D.ietf-cose-hpke-pq-pqt}} and
{{I-D.ietf-cose-hpke}}.

~~~ cbor-diag
96([
  / protected: / h'',
  / unprotected: / {
    / alg / 1: -65534 / A128CTR /,
    / IV / 5: h'DAE613B2E0DC55F4322BE38BDBA9DC68'
  },
  / ciphertext: / null / detached ciphertext /,
  / recipients: / [
    [
      / protected: / << {
        / alg / 1: 63 / HPKE-12-KE /,
        / kid / 4: 'kid-3'
      } >>,
      / unprotected: / {
        / ek / -4: h'...' / 1088 bytes /
      },
      / ciphertext: / h'...' / 16-byte CEK and 16-byte tag /
    ]
  ]
])
~~~
{: #example-hpke title="SUIT_Encryption_Info Example for HPKE"}

The Recipient_structure for this example is:

~~~ cbor-diag
[
  "HPKE Recipient",
  -65534 / A128CTR /,
  << { 1: 63, 4: 'kid-3' } >>,
  'SUIT Payload Encryption'
]
~~~

# Algorithms Under Development {#future}

Two further post-quantum algorithms are of interest for firmware
update. Neither is included in a profile, because the algorithm
specifications were not final at the time of writing.

## FN-DSA

The FFT over NTRU-Lattice-Based Digital Signature Algorithm (FN-DSA),
formerly known as Falcon, is a signature algorithm based on
NTRU lattices that NIST intends to publish as FIPS 206. Its
properties match the cost model in {{selection}} better than any
algorithm used in the profiles above: an FN-DSA-512 signature is 666
bytes and the public key 897 bytes, and verification uses only integer
arithmetic.

Signature generation, in contrast, relies on floating-point arithmetic
that is difficult to implement in constant time. The specification is
being revised to address this, but FIPS 206 has not been published.
The COSE serialization {{I-D.ietf-cose-falcon}} depends on the final
specification and will remain in development until then.

A profile with FN-DSA is expected to be defined
once FIPS 206 and the COSE algorithm identifiers are stable.

## HQC

Hamming Quasi-Cyclic (HQC) is a code-based KEM that NIST selected for
standardization as an
alternative to ML-KEM, in case weaknesses are found in lattice-based
cryptography. {{CIRG}} recommends that additional public-key
algorithms based on diverse designs be standardized for this reason.
The final specification of HQC has not been published.

The use of HQC in HPKE is specified in {{I-D.reddy-hpke-hqc}}, and the
corresponding COSE algorithms, including HPKE Key Encryption
algorithms for HQC and for PQ/T hybrids of HQC with ECDH, are
specified in {{I-D.reddy-cose-hpke-hqc}}. The use of post-quantum KEMs
in COSE without HPKE is specified in {{I-D.ietf-cose-pqc-kem}} for
ML-KEM, and {{HQC-COSE-KEM}} extends that framework with HQC. This
work is at an early stage.

Since the content key distribution method in {{hpke}} does not depend
on the KEM, HQC can be used with SUIT once these documents are
complete, and a profile can be registered. HQC public keys and
encapsulated keys are larger than those of ML-KEM. For HQC-1 they are
2,241 and 4,433 bytes.

# Operational Considerations

The operational considerations in {{Section 5 of I-D.ietf-suit-mti}}
and {{Section 10 of I-D.ietf-suit-firmware-encryption}} apply.

## Manifest Size

The signatures and encapsulated keys in the profiles of this document
are between one and two orders of magnitude larger than those of the
traditional profiles (see {{sig-sizes}} and {{kem-sizes}}).

Implementations need to be able to receive, buffer and store manifest
envelopes of the resulting size. Authors SHOULD determine the maximum
envelope size a recipient supports before selecting a profile, using
the discovery mechanisms listed in
{{Section 5.1 of I-D.ietf-suit-mti}}.

## Trust Anchors and Transition

A device whose bootloader cannot be updated keeps its signature
algorithms for its lifetime, even where its trust anchors can be
replaced. For such a device the choice of profile is made at
manufacturing time and needs to anticipate the entire service life.

Devices that can update their verification code and trust anchors can
move from a traditional to a post-quantum profile. The SUIT
authentication wrapper can carry more than one authentication block.
During a transition an author can sign a manifest with both a
traditional and a post-quantum algorithm so that updated and
not-yet-updated devices accept the same manifest. A device that has
been moved to a post-quantum trust anchor MUST NOT accept a manifest
on the basis of the traditional signature alone.

## HPKE Private Keys on Devices

The private key of an ML-KEM-based HPKE KEM is stored as a seed of 32
or 64 bytes from which the decapsulation key is derived. A recipient
can store the seed and derive the decapsulation key for every use,
which minimizes persistent storage, or store the expanded key, which
minimizes computation and RAM during an update. Either choice is
invisible to the author.

# Security Considerations

The security considerations of {{I-D.ietf-suit-mti}},
{{I-D.ietf-suit-firmware-encryption}}, {{I-D.ietf-cose-hpke}},
{{I-D.ietf-cose-hpke-pq-pqt}}, {{I-D.ietf-cose-sphincs-plus}},
{{I-D.ietf-jose-pq-composite-sigs}} and {{RFC9964}} apply.
{{RFC9958}} gives general background on the threat posed by a CRQC.

## Threats Addressed

Authentication and confidentiality are affected by a CRQC in different
ways.

A forged firmware signature is useful to an attacker only at the time
of the attack, so a traditional signature is secure for as long as its
algorithm cannot be broken. Today that means until a CRQC exists. The difficulty for firmware update is that the verification
algorithm of many devices cannot be changed after manufacturing. A
device that is shipped today with only an ECDSA trust anchor and
remains in service when a CRQC becomes available can then be made to
install arbitrary firmware.

An encrypted firmware image, in contrast, can be recorded today and
decrypted later. Where the confidentiality of a firmware image has to
outlast the arrival of a CRQC, content key distribution with ES-DH is
already insufficient. As discussed in
{{Section 4 of I-D.ietf-suit-mti}}, payload encryption limits the pool
of attackers but does not protect against an attacker who extracts the
plaintext from a device.

## Advances in Cryptanalysis {#cryptanalysis}

The time at which an algorithm is broken does not depend only on the
construction of a CRQC. {{JOINT-STATEMENT}} reports that AI models
have produced mathematical results with implications for cryptographic
systems. New attacks, whether found by people or with the help of AI,
can affect any algorithm whose security rests on a mathematical
assumption, including the post-quantum ones.

The first published result of this kind concerns the algorithms used
in this document: a quantum algorithm, found by an AI model, for
certain problems over module lattices, on which ML-KEM and ML-DSA are
based. According to the assessment in {{CIRG}}, the attack, when
applied to ML-KEM and ML-DSA, requires vastly more computation than
the best previously known attacks and falls far short of compromising
them. Its significance is asymptotic, and improvements are to be
expected. {{CIRG}} recommends continuing the transition to
post-quantum cryptography, choosing the highest security level an
application can support, using hybrids that combine schemes with
different mathematical foundations, and designing systems so that
algorithms can be replaced quickly.

For firmware update this has the following consequences:

* The registry of profiles gives authors the agility that {{CIRG}}
  asks for. A device whose verification code cannot be updated has
  none. For such a device the choice of profile needs to remain
  sound if one of its assumptions fails.

* The profile in {{profile-slhdsa}} is the only one in this document
  whose authentication does not rely on lattices. Its security rests
  on the hash function alone.

* The PQ/T hybrid profile in {{profile-hybrid}} remains secure against
  an attack on its lattice component that does not require a quantum
  computer, since ECDSA and ECDH are unaffected by such an attack. It
  does not help against a quantum attack on the lattice component,
  because a CRQC breaks the traditional component as well.

* Among the profiles that rely on ML-DSA and ML-KEM alone, the one in
  {{profile-pq-high}} uses the highest parameter sets.

## Choice between PQ/T Hybrid and Post-Quantum Profiles

ML-DSA and ML-KEM, and their implementations, are newer than the
traditional algorithms they replace. The PQ/T hybrid profile
({{profile-hybrid}}) remains secure if either the post-quantum or the
traditional component is broken, as long as the other is not.

{{NISTIR8547}} points out that hybrid solutions add complexity and are
expected to be temporary measures that lead to a second transition to
post-quantum algorithms alone. A device whose verification code cannot
be updated will not make that second transition: it carries the
traditional component, and the code for it, for its lifetime.

The profile in {{profile-slhdsa}} relies on the security of SHA-256
and AES alone and does not need a traditional component for a
comparable level of assurance.

The profiles in {{profile-pq-light}} and {{profile-pq-high}} rely
solely on ML-DSA and ML-KEM. They are defined for deployments in which
a traditional component is undesirable or not permitted.

## Security Levels

The profiles in {{profile-hybrid}} and {{profile-pq-high}} use
algorithms of NIST security category 5 throughout.

The profile in {{profile-pq-light}} combines ML-DSA-65 and ML-KEM-768,
which target category 3, with SHA-256 and AES-128. The lattice
parameter sets were chosen above the level of the symmetric
algorithms as a hedge against advances in the cryptanalysis of
lattices, as recommended in {{I-D.ietf-cose-hpke-pq-pqt}} and
{{NISTIR8547}}. The profile as a whole does not offer more than
category 1.

The profile in {{profile-slhdsa}} uses SLH-DSA-SHA2-128s, which
targets category 1.

## Side Channels and Fault Injection

Signature verification operates only on public data. KEM
decapsulation uses the private key of the device. An attacker with
physical access to a device can trigger decapsulation with chosen
encapsulated keys and observe power consumption or electromagnetic
emissions. Implementations of ML-KEM decapsulation on devices for
which physical attacks are in scope need countermeasures against
side-channel analysis. In a PQ/T hybrid KEM both components need to
be protected, since leaking either private key removes the benefit of
that component.

Fault injection during signature verification is a threat that is
independent of the signature algorithm. A composite signature
requires two verification results to be combined, and implementations
MUST ensure that a fault cannot cause the result of one component to
be skipped.

## Sender Authentication

HPKE in base mode does not authenticate the sender. Any party that
knows the public key of a recipient can create a valid
SUIT_Encryption_Info structure. Authentication of the encrypted
payload is provided by the signature over the manifest, which contains
the digest of the payload, as described in
{{Section 7 of I-D.ietf-suit-firmware-encryption}}.

# IANA Considerations {#iana}

IANA is requested to register the following profiles in the "COSE
SUIT Algorithm Profiles" registry established by
{{I-D.ietf-suit-mti}}.

Where a descriptor array contains an algorithm name, the RFC Editor is
requested to replace it with the value assigned to that algorithm in
the "COSE Algorithms" registry {{IANA-COSE}}.

## Profile: suit-sha256-slhdsa128s-a256kw-a256ctr

* Profile: suit-sha256-slhdsa128s-a256kw-a256ctr
* Status: MANDATORY
* Digest: -16
* Auth: SLH-DSA-SHA2-128s
* Key Exchange: -5
* Encryption: -65532
* Descriptor Array: \[-16, SLH-DSA-SHA2-128s, -5, -65532\]
* Reference: {{profile-slhdsa}} of THIS_DOCUMENT

## Profile: suit-sha384-mldsa87es384-hpke10ke-a256gcm

* Profile: suit-sha384-mldsa87es384-hpke10ke-a256gcm
* Status: MANDATORY
* Digest: -43
* Auth: ML-DSA-87-ES384
* Key Exchange: HPKE-10-KE
* Encryption: 3
* Descriptor Array: \[-43, ML-DSA-87-ES384, HPKE-10-KE, 3\]
* Reference: {{profile-hybrid}} of THIS_DOCUMENT

## Profile: suit-sha256-mldsa65-hpke12ke-a128ctr

* Profile: suit-sha256-mldsa65-hpke12ke-a128ctr
* Status: MANDATORY
* Digest: -16
* Auth: -49
* Key Exchange: HPKE-12-KE
* Encryption: -65534
* Descriptor Array: \[-16, -49, HPKE-12-KE, -65534\]
* Reference: {{profile-pq-light}} of THIS_DOCUMENT

## Profile: suit-sha384-mldsa87-hpke13ke-a256gcm

* Profile: suit-sha384-mldsa87-hpke13ke-a256gcm
* Status: MANDATORY
* Digest: -43
* Auth: -50
* Key Exchange: HPKE-13-KE
* Encryption: 3
* Descriptor Array: \[-43, -50, HPKE-13-KE, 3\]
* Reference: {{profile-pq-high}} of THIS_DOCUMENT

--- back

# CDDL {#cddl}

The following CDDL {{RFC8610}} extends the CDDL in
{{Appendix A of I-D.ietf-suit-mti}} with the profiles defined in this
document. The rules whose names start with "alg-" stand for COSE
algorithm identifiers that have not yet been assigned (see
{{codepoints}}).

~~~ cddl
SUIT_COSE_tool_tweak /= suit-sha256-slhdsa128s-a256kw-a256ctr
SUIT_COSE_tool_tweak /= suit-sha384-mldsa87es384-hpke10ke-a256gcm
SUIT_COSE_tool_tweak /= suit-sha256-mldsa65-hpke12ke-a128ctr
SUIT_COSE_tool_tweak /= suit-sha384-mldsa87-hpke13ke-a256gcm

SUIT_COSE_Profiles /= SUIT_COSE_Profile_SLHDSA128S_A256KW_A256CTR
SUIT_COSE_Profiles /= SUIT_COSE_Profile_MLDSA87ES384_HPKE10KE_A256GCM
SUIT_COSE_Profiles /= SUIT_COSE_Profile_MLDSA65_HPKE12KE_A128CTR
SUIT_COSE_Profiles /= SUIT_COSE_Profile_MLDSA87_HPKE13KE_A256GCM

suit-sha256-slhdsa128s-a256kw-a256ctr =
    [-16, alg-slh-dsa-sha2-128s, -5, -65532]
suit-sha384-mldsa87es384-hpke10ke-a256gcm =
    [-43, alg-ml-dsa-87-es384, alg-hpke-10-ke, 3]
suit-sha256-mldsa65-hpke12ke-a128ctr =
    [-16, -49, alg-hpke-12-ke, -65534]
suit-sha384-mldsa87-hpke13ke-a256gcm =
    [-43, -50, alg-hpke-13-ke, 3]

SUIT_COSE_Profile_SLHDSA128S_A256KW_A256CTR =
    SUIT_COSE_Profile<alg-slh-dsa-sha2-128s,-65532>
    .and COSE_Messages
SUIT_COSE_Profile_MLDSA87ES384_HPKE10KE_A256GCM =
    SUIT_COSE_Profile<alg-ml-dsa-87-es384,3> .and COSE_Messages
SUIT_COSE_Profile_MLDSA65_HPKE12KE_A128CTR =
    SUIT_COSE_Profile<-49,-65534> .and COSE_Messages
SUIT_COSE_Profile_MLDSA87_HPKE13KE_A256GCM =
    SUIT_COSE_Profile<-50,3> .and COSE_Messages
~~~

# Open Issues {#open-issues}

This appendix is to be removed before publication.

1. SLH-DSA parameter set. This version uses SLH-DSA-SHA2-128s, which
   is one of the two parameter sets with a COSE registration in
   progress and needs only SHA-256. SLH-DSA-SHA2-256s, as an alternative,
   uses a signature with 29,792 bytes instead of 7,856. It
   additionally requires SHA-512, and it has no COSE algorithm
   identifier.

2. Number and status of profiles. All four profiles are registered as
   MANDATORY for authors, following {{I-D.ietf-suit-mti}}. The
   registry does not allow a profile to move from OPTIONAL to
   MANDATORY later. Whether authoring tools can be expected to
   implement ten profiles needs discussion.

3. A lighter profile for constrained devices. The profile in
   {{profile-pq-light}} uses ML-DSA-65 with HPKE-12-KE (ML-KEM-768).
   A profile with ML-DSA-44 and HPKE-11-KE (ML-KEM-512) would reduce
   the signature from 3,309 to 2,420 bytes and the encapsulated key
   from 1,088 to 768 bytes, at NIST security categories 2 and 1.
   Whether such a profile should be defined in addition needs
   discussion. {{CIRG}} recommends the highest security level an
   application can support, which argues against it.

4. Digest algorithm. ML-DSA, ML-KEM and the HPKE key derivation
   function used with them are all built on Keccak. A profile that
   uses SHAKE256 (-45) as its digest would allow a recipient to omit
   SHA-2 entirely. On the other hand, SHA-256 is hardware accelerated
   on many microcontrollers.

5. PQ/T hybrid profiles. With P-256 and Curve25519 excluded, the only
   hybrid profile is at category 5 with P-384. A second hybrid profile
   for constrained devices could use ML-DSA-65-ES384, but
   {{I-D.ietf-cose-hpke-pq-pqt}} defines no hybrid KEM that pairs
   ML-KEM-768 with P-384.

6. CNSA 2.0. The suit-sha384-mldsa87-hpke13ke-a256gcm profile does not
   yet fully match CNSA 2.0. HPKE-13-KE uses SHAKE256 as its key
   derivation function. CNSA 2.0 allows SHA-3 for internal hardware
   functionality only {{NSA-PQC}}, and the CNSA 2.0 profile for TLS
   {{I-D.becker-cnsa2-tls-profile}} requires HKDF with SHA-384. HPKE
   itself supports ML-KEM-1024 with HKDF-SHA384 and AES-256-GCM
   {{I-D.ietf-hpke-pq}}, but {{I-D.ietf-cose-hpke-pq-pqt}} registers no
   COSE algorithm for this combination. It would have to be added
   there if the profile is to conform to CNSA 2.0.

7. The value of "recipient_extra_info". This version sets it to 'SUIT
   Payload Encryption' but leaving it empty would be simpler for generic
   COSE-HPKE libraries.

8. ML-KEM without HPKE. {{I-D.ietf-cose-pqc-kem}} defines
   ML-KEM-512+A128KW and related algorithms that fit the existing
   ES-DH structure more directly. This version uses HPKE only.

9. Examples with test vectors are missing.

10. There is no reference implementation of HPKE-based content key
    distribution for SUIT payload encryption with COSE yet.

# Acknowledgments
{:numbered="false"}

We would like to thank the SUIT working group chairs, Akira Tsukamoto
and Jacqueline McCall, as well as our IETF Security Area Director
Deb Cooley for prompting this work, and the participants of the
SUIT working group for the discussion on the mailing list.
