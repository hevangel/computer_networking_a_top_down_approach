# 8. Network security and trust

Security is not one feature. Start with adversary capabilities, assets, trust boundaries and desired guarantees. Use established protocols and libraries rather than inventing cryptographic constructions. Study with chapter 8.

![Concept map](images/chapter-8.svg)

## 8.1 Security goals and adversaries

Confidentiality prevents unauthorized reading, integrity detects unauthorized changes, authentication establishes a claimed identity, and availability keeps services usable. Authorization determines what an authenticated entity may do. A passive observer differs from an active adversary able to inject, replay or modify traffic.

**Why:** Without an explicit threat model, a defense may solve the wrong problem.

**When:** Use threat modeling before selecting protocols, and apply layered controls appropriate to data sensitivity and service needs.

**Trade-off / alternative:** Strong encryption cannot guarantee availability, and authenticated clients can still abuse authorized access.

**Worked example:** An encrypted connection to an impersonator provides confidentiality from some observers but not the intended identity guarantee.

## 8.2 Symmetric and public-key cryptography

Symmetric cryptography uses shared secret keys; authenticated encryption (AEAD) provides confidentiality and integrity for messages, given correct nonce/key handling. Public-key systems use key pairs for operations such as signatures or key agreement. Modern protocols often establish shared session secrets using authenticated ephemeral Diffie-Hellman and encrypt bulk traffic symmetrically.

**Why:** Distributing a different shared secret to every pair of communicating strangers is difficult; public-key methods establish or authenticate keys across administrative boundaries.

**When:** Use AEAD through mature libraries for bulk encryption; use standardized authenticated key exchange and certificate/identity validation for peers without pre-shared keys.

**Trade-off / alternative:** Public-key operations cost more and need trust infrastructure; symmetric keys are efficient but require secure distribution. Nonce reuse can break security for common AEAD algorithms.

**Worked example:** A browser authenticates a server and establishes fresh keys, then uses efficient symmetric encryption for application records.

## 8.3 Hashes, MACs and signatures

A cryptographic hash maps arbitrary input to a fixed-length digest and aims at preimage and collision resistance. HMAC combines a secret key with a hash to authenticate data; both holders of the key can generate tags. A digital signature uses a private signing key and a public verification key. Signed content is not automatically encrypted.

**Why:** An ordinary hash can reveal accidental corruption but an adversary who changes a message can recompute it. Authentication requires secret or private-key material.

**When:** Use hashes for integrity comparisons against trusted digests, HMAC for shared-secret message authentication, signatures for publicly verifiable authenticity.

**Trade-off / alternative:** MACs require shared secrets and do not distinguish which key holder created a tag; signatures require trustworthy public-key binding. Neither inherently stops replay.

**Worked example:** A server signs a software-release manifest; clients verify using a trusted public key. A secret-key API can instead verify a MAC over request bytes and freshness fields.

## 8.4 Fresh endpoint authentication

Challenge-response protocols authenticate knowledge or possession of a secret using fresh unpredictable nonces. Certificates bind public keys to identities under a trust model. Authentication must bind the peer, transcript and intended context; otherwise replay or man-in-the-middle substitution may remain possible.

**Why:** Sending a reusable password or static proof exposes material that may be replayed.

**When:** Use standard authenticated protocols, fresh challenges, and proper certificate and hostname verification; add replay handling when application operations require it.

**Trade-off / alternative:** Clock-based freshness needs synchronized clocks and replay windows; nonce-based freshness needs state or a suitable protocol design.

**Worked example:** A verifier generates a fresh random challenge; a client returns an authenticated response bound to that challenge and the session context.

## 8.5 Message-level email protection

Mail moves across several systems and can be stored for long periods. Message-level encryption/signatures (e.g., OpenPGP or S/MIME) protect message content independently of transport hops. SMTP TLS protects a connection rather than every storage location.

**Why:** A message can be exposed at intermediaries even when every individual network hop is encrypted.

**When:** Use end-to-end email protection where message confidentiality or verifiable sender signatures are required and recipients have compatible key management.

**Trade-off / alternative:** Key discovery, revocation and usability are difficult; headers and metadata may remain exposed. Losing private keys can make old encrypted messages inaccessible.

**Worked example:** An encrypted attachment remains ciphertext on a relay's disk, unlike an attachment protected only by relay-to-relay TLS.

## 8.6 TLS 1.3 and HTTPS

TLS negotiates parameters, authenticates the server (and optionally client), establishes shared secrets and protects records with AEAD. TLS 1.3 commonly uses ephemeral key agreement and transcript authentication, supports session resumption, and removes obsolete choices. The client must validate certificate chain and intended hostname. QUIC integrates the TLS 1.3 handshake rather than running TLS records over TCP.

**Why:** TCP alone guarantees ordered delivery, not authenticity or confidentiality; applications need a common secure channel.

**When:** Use HTTPS for web traffic and TLS for appropriate application protocols. Use vetted libraries with secure defaults; use mutual TLS when client certificates are suitable.

**Trade-off / alternative:** TLS does not protect compromised endpoints or all metadata; optional early data can be replayed. Certificate validation failures must not be bypassed.

**Worked example:** A certificate valid for example.org does not authenticate a server contacted as example.net unless its identities cover that name.

## 8.7 IPsec and VPNs

IPsec protects IP traffic via security associations (SAs) with keys, algorithms, sequence state and identifiers. ESP supplies confidentiality and/or integrity depending on negotiated transforms; AH provides integrity/authentication without encryption and is sensitive to address translation. Transport mode protects upper-layer payload; tunnel mode encapsulates an inner IP packet under a new outer header. IKEv2 negotiates keys and SAs. Replay windows help reject duplicated protected packets.

**Why:** Applications may need protection without individually changing each application, especially across untrusted networks or between sites.

**When:** Use IPsec tunnel mode for managed site-to-site or suitable remote-access VPNs; use TLS for application-specific authenticated channels.

**Trade-off / alternative:** VPNs add header overhead and operational complexity; they do not automatically protect data after tunnel termination. NAT traversal may require UDP encapsulation.

**Worked example:** A branch router encapsulates private-network traffic in ESP tunnel packets addressed to headquarters' public VPN gateway.

## 8.8 Wireless and cellular authentication

Wi-Fi WPA2/WPA3 use negotiated key establishment and protected data frames; WPA3-Personal uses SAE to improve resistance to offline guessing compared with WPA2-Personal's passphrase-based exchange. Enterprise access can use 802.1X/EAP with appropriate identity validation. 5G AKA or EAP-AKA' authenticate subscribers/networks using credentials and derive keys for radio/core security contexts. Subscriber privacy mechanisms reduce exposure of permanent identity.

**Why:** Radio transmissions can be observed by nearby receivers without physical access to a cable; networks need access authentication and link protection.

**When:** Use WPA3 where supported and enterprise authentication for managed users; rely on correctly provisioned subscriber authentication for cellular networks.

**Trade-off / alternative:** Wireless link security is hop-specific, not a replacement for end-to-end TLS. Legacy compatibility modes may weaken protections.

**Worked example:** A trusted Wi-Fi network encrypts radio frames but the access point still forwards IP packets; HTTPS continues to protect application traffic beyond it.

## 8.9 Firewalls, detection and operations

Stateless packet filters match headers; stateful firewalls track connection state; application proxies can inspect higher-level semantics where authorized. IDS alerts on observed behavior; IPS may block. Signature methods detect known patterns; anomaly detection identifies departures from expected behavior but can false-alarm. Least privilege, patching, logging, segmentation and incident response reduce operational risk.

**Why:** Cryptography cannot decide all access policy or detect every misuse by legitimate accounts.

**When:** Use default-deny boundaries where feasible, monitoring for incident visibility, and defense in depth rather than a single appliance.

**Trade-off / alternative:** Encryption limits payload visibility; inspection may introduce privacy and trust risks. False positives can harm availability, while false negatives miss incidents.

**Worked example:** Permit outbound client connections and their state-associated replies while denying unsolicited inbound connections; validate service identity separately.

## Programming lab

Demonstrate HMAC integrity on local toy data. The fixed key below is generated per execution; production systems need a real key-management and replay-prevention protocol.
```python
import hmac, secrets, hashlib

key = secrets.token_bytes(32)
message = b"amount=10;request=7"
tag = hmac.digest(key,message,"sha256")

def valid(payload, supplied_tag):
    expected = hmac.digest(key,payload,"sha256")
    return hmac.compare_digest(expected,supplied_tag)

assert valid(message,tag)
assert not valid(b"amount=90;request=7",tag)
assert valid(message,tag) # replay still verifies!
print(hashlib.sha256(message).hexdigest())
```
Explain why the last assertion is true, then design a receiver that rejects reused request identifiers while maintaining legitimate retry semantics. Do not invent a production encryption algorithm.

## Exam practice

1. Does a SHA-256 digest alone authenticate a message? **Answer:** no; an attacker can recompute it unless the digest is obtained through a trusted mechanism.
2. HMAC versus signature? **Answer:** shared-key authentication versus private signing/public verification.
3. What does forward secrecy protect? **Answer:** past session secrets against later compromise of long-term authentication keys, subject to protocol assumptions.
4. Does a VPN eliminate the need for HTTPS? **Answer:** no; VPN protection ends at the tunnel endpoint.
5. Why is TLS early data restricted? **Answer:** replay may repeat operations.

## Further reading

[TLS 1.3 RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) · [HMAC RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) · [IPsec RFC 4301](https://www.rfc-editor.org/rfc/rfc4301) · [IKEv2 RFC 7296](https://www.rfc-editor.org/rfc/rfc7296) · [OpenPGP RFC 9580](https://www.rfc-editor.org/rfc/rfc9580)
