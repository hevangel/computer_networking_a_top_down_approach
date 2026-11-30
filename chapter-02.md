# 2. Applications and network services

Start from a user's goal: retrieve a page, deliver a message or stream a video. The application defines meaning; transport provides communication primitives. Study with chapter 2 of the ninth edition.

![Concept map](images/chapter-2.svg)

## 2.1 Application architecture and service selection

Client-server systems centralize a service; peer-to-peer systems distribute resource provision across participants. A process uses sockets, addressed by IP and port (plus transport protocol). Applications choose requirements for reliable delivery, latency, throughput and security.

**Why:** Separating application semantics from transport avoids reimplementing routing and loss recovery in every application.

**When:** Use client-server for centralized state, P2P where participants can share capacity, TCP for ordered bytes, UDP when application-specific timing/reliability is useful, QUIC for secure multiplexed streams.

**Trade-off / alternative:** P2P introduces discovery, trust and churn; TCP may block later bytes behind missing bytes; UDP supplies neither reliable delivery nor congestion control by itself.

**Worked example:** A file transfer must recover every byte; a live call may prefer dropping a late frame to delaying all future frames.

## 2.2 HTTP, state, caching and versions

HTTP has methods, headers, status codes and optional bodies. It is stateless at the protocol semantics level; cookies carry identifiers so servers can associate requests with sessions. Persistent connections amortize setup. Cache-Control sets freshness rules; validators such as ETag support conditional requests. HTTP/2 multiplexes frames on a TCP connection; HTTP/3 maps requests to QUIC streams over UDP with TLS integrated into QUIC.

**Why:** Repeated setup, redundant transfers, and serialized request processing waste latency and bandwidth. Modern versions reduce those costs.

**When:** Use HTTPS by default. Cache public immutable assets aggressively; choose HTTP/3 where supported and useful, with fallback. Mark personalized responses private or no-store as appropriate.

**Trade-off / alternative:** HTTP/2 streams still share TCP loss-induced head-of-line blocking. HTTP/3 isolates stream ordering but congestion and some shared control dependencies still affect streams. Cookies create privacy and security concerns.

**Worked example:** A page needs HTML plus 5 images. A warm multiplexed connection can overlap requests; a fresh nonpersistent TCP connection per image adds handshake delay. A 304 response validates a cached object without resending its body.

## 2.3 Mail as asynchronous delivery

SMTP transfers mail between agents using store-and-forward; MIME describes message contents and attachments. IMAP synchronizes mailbox state; POP3 is oriented toward retrieval. Webmail uses HTTP between browser and provider.

**Why:** The sender and recipient need not be online simultaneously; a queue can retry transient delivery failures.

**When:** Use SMTP submission for outgoing mail and IMAP or webmail for access. Use MIME to represent non-plain-text content.

**Trade-off / alternative:** SMTP hop-by-hop TLS does not automatically provide end-to-end message confidentiality; spam filtering and retries add complexity.

**Worked example:** A sending server queues mail while the recipient server is unavailable. Later the recipient opens the already delivered message using IMAP.

## 2.4 DNS as distributed naming

DNS maps hierarchical names to records. A recursive resolver queries root, TLD and authoritative servers as needed and caches results by TTL. A/AAAA identify addresses, CNAME aliases names, MX identifies mail exchangers, NS delegates zones. Negative results can also be cached.

**Why:** Hardcoding addresses makes services fragile and requires updating every client. Hierarchical delegation distributes authority and workload.

**When:** Use DNS to name services, delegate subdomains, and locate mail servers. Use short TTLs before planned migrations, subject to resolver behavior.

**Trade-off / alternative:** Caching reduces traffic but delays updates; DNSSEC authenticates signed data rather than encrypting queries; encrypted DNS protects a transport segment.

**Worked example:** A resolver caches an A record for 300 seconds. Changing the authoritative record at second 60 does not necessarily affect that resolver until expiry.

## 2.5 Streaming, adaptation and edge delivery

Video is encoded at multiple bitrates and divided into segments. An adaptive bitrate client chooses a representation according to estimated capacity and buffer level. CDNs place replicas or caches near users, selected by routing or application mechanisms.

**Why:** One fixed bitrate either stalls slow clients or underserves fast ones. A single distant origin can become a bottleneck.

**When:** Use adaptive HTTP streaming for heterogeneous access links; deploy CDNs for popular content and geographically dispersed users.

**Trade-off / alternative:** Lower bitrate reduces quality; buffering improves resilience but increases latency. Cache consistency and access control still matter.

**Worked example:** A 4-second segment encoded at 3 Mb/s is 12 Mbit. At 2 Mb/s it takes 6 seconds, consuming 2 seconds of playback buffer; switch down before repeated deficits stall playback.

## 2.6 Socket programming and QUIC

UDP preserves datagram boundaries but may lose/reorder packets. TCP exposes a reliable byte stream; recv may return any positive number of bytes up to the requested size and zero at EOF. Applications must frame messages (length prefix, delimiter or fixed size). QUIC provides multiple streams and secure connection management via a QUIC implementation, not merely raw UDP sockets.

**Why:** Framing solves ambiguity when the operating system splits or coalesces TCP writes; QUIC lets independent streams progress without a missing byte in another stream blocking their delivery.

**When:** Choose TCP for a simple reliable protocol; UDP for datagram semantics; use a maintained QUIC library for HTTP/3 or independent streams.

**Trade-off / alternative:** Reliable ordered streams can delay time-sensitive data. Raw UDP forces you to design rate control, loss handling and security when needed.

**Worked example:** Two sends of 4 bytes might be received as 1, 3 and 4 bytes. A length-prefixed parser must accumulate the full header and payload.

## Programming lab

Run this local socket-pair experiment (Python 3, no network service required). It simulates TCP-like byte-stream framing; use an actual AF_INET/SOCK_STREAM pair in a separate lab to inspect TCP packets.
```python
import socket, struct

def read_exact(s, n):
    data = bytearray()
    while len(data) < n:
        chunk = s.recv(n - len(data))
        if not chunk:
            raise EOFError("truncated message")
        data.extend(chunk)
    return bytes(data)

with socket.socketpair() as a, b:
    # A message split into several writes.
    payload = b"hello"
    a.sendall(struct.pack("!I", len(payload)))
    a.sendall(payload[:2])
    a.sendall(payload[2:])
    size, = struct.unpack("!I", read_exact(b, 4))
    assert size <= 1024
    assert read_exact(b, size) == payload
    print("complete message")
```
Try an HTTP service locally: run python -m http.server 8000 --bind 127.0.0.1 in an empty directory, then curl -v http://127.0.0.1:8000/. Inspect request, status and headers. Stop the server afterwards.

## Exam practice

1. Can one TCP send correspond to multiple receives? **Answer:** yes; TCP has no application message boundaries.
2. Which DNS record locates a mail exchanger? **Answer:** MX.
3. Why can HTTP/3 improve concurrent transfers on a lossy path? **Answer:** independent QUIC stream ordering, although congestion remains shared.
4. A 2-second, 6 Mb/s segment downloads at 3 Mb/s. **Answer:** four seconds, draining two seconds of buffer if playing.

## Further reading

[HTTP semantics RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) · [HTTP caching RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) · [HTTP/3 RFC 9114](https://www.rfc-editor.org/rfc/rfc9114) · [DNS RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) · [SMTP RFC 5321](https://www.rfc-editor.org/rfc/rfc5321)
