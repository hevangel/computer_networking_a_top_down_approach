# 3. Transport: reliability and rate control

Transport connects processes across an unreliable packet service. The key engineering challenge is maintaining endpoint state that remains meaningful despite delayed, lost, corrupted and duplicated packets. Study with chapter 3.

![Concept map](images/chapter-3.svg)

## 3.1–3.2 Process delivery and socket selection

IP addresses interfaces or destinations; transport ports help select application endpoints. A TCP connection is identified by local and remote IP and port within TCP. A typical UDP server demultiplexes by local address and destination port; connected UDP sockets may filter peers. Multiplexing lets many applications share an IP path.

**Why:** Without transport demultiplexing, the operating system cannot deliver replies to the correct application instance.

**When:** Use a listening socket for a service and accepted sockets for individual TCP conversations.

**Trade-off / alternative:** TCP maintains per-connection state; UDP reduces setup/state but applications may still need their own state.

**Worked example:** Two clients connect to server port 443 with different source ports. Their connections can coexist because the tuples differ.

## 3.3 UDP and integrity checks

UDP adds source/destination ports, length and checksum. The Internet checksum uses one's-complement arithmetic over 16-bit words, including an IP pseudo-header for UDP. It detects many accidental errors but is not a cryptographic integrity mechanism. UDP supplies datagram boundaries without handshake, retransmission or in-order delivery.

**Why:** Some applications need minimal transport semantics or implement their own recovery and scheduling.

**When:** Use UDP for protocols with application-controlled delivery (e.g. QUIC), or small request/response traffic with bounded retries and congestion awareness.

**Trade-off / alternative:** TCP provides stronger delivery semantics; UDP avoids imposing those semantics but cannot guarantee latency or delivery.

**Worked example:** A duplicated UDP request can execute an operation twice unless the receiver deduplicates using an application request identifier.

## 3.4 Reliable delivery over lossy channels

A sender can number data, retain copies until acknowledgment, and retransmit on timeout. Stop-and-wait allows one outstanding packet; alternating sequence bits distinguish new data from retries. A sliding window pipelines many packets. Go-Back-N uses cumulative ACKs and typically discards out-of-order arrivals; Selective Repeat buffers acceptable out-of-order packets and retransmits missing units. SR sequence space must be at least twice window size in the symmetric modular model.

**Why:** ACKs can disappear, so retransmission without deduplication is incorrect. Waiting a full RTT per packet wastes high-bandwidth paths.

**When:** Use stop-and-wait for simplicity and low bandwidth-delay products; use pipelining for high BDP; prefer selective recovery when loss and large windows make repeated transmissions expensive.

**Trade-off / alternative:** GBN reduces receiver state at the cost of retransmission; SR needs buffers and careful sequence-wrap handling.

**Worked example:** With 1,000-byte packets, 10 Mb/s and 40 ms RTT, stop-and-wait utilization is .8/(40+.8) ≈ 1.96%. A window around 51 packets can fill this idealized pipeline.

## 3.5 TCP byte-stream state

TCP uses byte sequence numbers, cumulative ACKs, optional SACK, retransmission and receiver-advertised window (rwnd). SYN exchanges initial sequence numbers; FIN closes one direction; RST aborts. RTT smoothing estimates timeout: SRTT = (1-a)SRTT + a*sample; RTTVAR similarly tracks deviations; RTO includes variation and backoff. Avoid ambiguous RTT samples from retransmissions unless disambiguated. Flow control prevents overflowing the receiver; the sender also respects congestion limits.

**Why:** Reliability, backpressure and connection synchronization are common enough to implement in a shared transport.

**When:** Choose TCP for reliable ordered byte streams such as many file, database and HTTP connections.

**Trade-off / alternative:** TCP has setup/state overhead and byte-stream head-of-line blocking. A successful send call does not prove the remote application processed the message.

**Worked example:** If bytes 100–199 arrive but 200–299 are missing, a cumulative ACK of 200 indicates next expected byte. A later block can be reported by SACK but cannot advance the cumulative ACK through the gap.

## 3.6–3.7 Congestion control: Reno, CUBIC, BBR and ECN

Congestion arises when demand exceeds service capacity, increasing queues, delay and drops. Classic Reno increases cwnd exponentially per RTT in slow start, then approximately linearly per RTT in avoidance; loss signals trigger reductions (timeout more severe than fast recovery). CUBIC grows window as a cubic function of time since reduction. BBR estimates bottleneck bandwidth and minimum RTT to model the path and pace traffic. ECN-capable routers can mark rather than drop packets, and endpoints respond. Flight size is limited by both cwnd and rwnd. Fairness depends on RTT, algorithms, flow counts and bottleneck scheduling.

**Why:** Receiver flow control cannot protect a congested intermediate link. Uncoordinated retransmissions can worsen overload.

**When:** Use standard congestion-controlled stacks; compare model-based and loss-based approaches under representative delay, loss and competing traffic. ECN needs compatible endpoints and path behavior.

**Trade-off / alternative:** Loss-based algorithms may fill queues; model-based probing can interact with competing algorithms. ECN is feedback, not unlimited capacity.

**Worked example:** A path with 100 Mb/s bottleneck and 50 ms RTT has BDP 5 Mbit = 625,000 bytes. A 64 KiB window caps ideal rate near 10.5 Mb/s despite the fast link.

## 3.8 QUIC and transport evolution

QUIC integrates TLS 1.3, packet numbers, acknowledgments, loss recovery, flow control, congestion control and multiplexed streams above UDP. Connection IDs can support path migration subject to validation. Stream offsets define delivery order independently of packet numbers. HTTP/3 uses QUIC.

**Why:** Deploying transport changes in user space can avoid waiting for OS and middlebox upgrades; independent streams address cross-stream TCP ordering delays.

**When:** Use maintained QUIC implementations when needing secure multiplexing or connection migration; evaluate UDP reachability and fallback.

**Trade-off / alternative:** QUIC still has network congestion, stream-level ordering and implementation CPU costs. Zero-RTT application data can be replayed and must be restricted.

**Worked example:** If a packet carrying stream A is lost, stream B data received in another packet may still be delivered while A waits for recovery.

## Programming lab

Model Go-Back-N vs Selective Repeat for a single lost packet in a window. This is a pedagogical retransmission count, not a protocol implementation.
```python
def retransmissions(window, lost):
    assert 0 <= lost < window
    return window - lost, 1

gbn, sr = retransmissions(8, 2)
assert (gbn, sr) == (6, 1)
print("GBN:", gbn, "SR:", sr)

def ideal_window_rate(window_bytes, rtt, bottleneck):
    return min(8 * window_bytes / rtt, bottleneck)

assert ideal_window_rate(625000, .05, 100e6) == 100e6
print(ideal_window_rate(65536, .05, 100e6))
```
Extend the model with ACK loss and duplicated packets; specify receiver invariants before writing code.

## Exam practice

1. Why are sequence numbers needed even on a channel that never corrupts packets? **Answer:** lost ACKs cause retries and duplicates.
2. SR window size 5; minimum sequence space? **Answer:** 10 in the symmetric window model (4 bits if power of two).
3. rwnd=40 KiB and cwnd=64 KiB; maximum flight size? **Answer:** 40 KiB under the simplified limit.
4. Why distinguish TCP packet retransmissions from application exactly-once execution? **Answer:** a transport can deliver a byte stream while an application retry still repeats an operation.

## Further reading

[TCP RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) · [Congestion control RFC 5681](https://www.rfc-editor.org/rfc/rfc5681) · [RTO RFC 6298](https://www.rfc-editor.org/rfc/rfc6298) · [QUIC RFC 9000](https://www.rfc-editor.org/rfc/rfc9000) · [QUIC loss recovery RFC 9002](https://www.rfc-editor.org/rfc/rfc9002)
