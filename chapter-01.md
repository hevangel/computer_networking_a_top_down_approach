# 1. Internet fundamentals

The core abstraction is communication between independently operated computers. Distinguish a service (what is promised), an interface (how to request it), and a protocol (rules peers follow). Review alongside chapter 1 of the ninth edition; examples and explanations here are independently authored.

![Concept map](images/chapter-1.svg)

## 1.1 Hosts, links and protocols

A host runs applications; a router moves packets between networks; a link carries symbols between adjacent interfaces. An application asks the operating system to send data through a socket. A protocol defines message syntax, meaning, ordering and reactions to errors. The Internet is not the Web: HTTP is one of many applications on top of IP.

**Why:** Independent implementations need a shared contract. A browser and a server can be written by different teams and still interoperate.

**When:** Use an existing standardized protocol when interoperating across systems; design a new application protocol only when existing semantics are inadequate.

**Trade-off / alternative:** A private protocol can optimize for one product, but adds integration and maintenance costs. An API is local; a protocol crosses a communication boundary.

**Worked example:** A request containing GET and a resource path means something only because both peers agree on HTTP syntax and semantics. A socket write itself does not define that meaning.

## 1.2 Access links and physical media

The network edge includes client devices, servers and their first-hop connections. Copper carries electrical signals, fiber carries light, and radio uses shared electromagnetic spectrum. Link rate (bits/s) is not propagation speed (m/s). Home fiber, cable, Wi-Fi and cellular have different sharing and mobility properties.

**Why:** Access networks bridge personal devices to a larger network without requiring a dedicated global physical connection for each pair of hosts.

**When:** Choose wired Ethernet or fiber for predictable stationary capacity, Wi-Fi for local mobility, cellular for broad coverage. Check upload rate as well as download.

**Trade-off / alternative:** Radio is convenient but interference and scheduling vary; fiber is high-capacity but installation costs money. Shared cable capacity varies with demand.

**Worked example:** A 100 Mb/s connection transmits 1,500 bytes in 120 microseconds; a 20 km fiber path at 200,000 km/s adds another 100 microseconds of propagation.

## 1.3 Sharing the core: packets and circuits

Packet switching splits traffic into discrete units, statistically multiplexes them across links, and typically forwards each unit after reception. Circuit switching reserves capacity along a path before communication; time or frequency slots can divide a link. ISPs exchange reachability and traffic through transit and peering; content providers may connect directly or deploy caches nearby.

**Why:** Reserved circuits waste capacity during silent periods; packet switching shares idle bandwidth among bursty sources.

**When:** Use packet networks for variable web and interactive traffic; reserve or schedule resources when predictable timing or capacity is essential.

**Trade-off / alternative:** Packet sharing creates queues and possible loss. Reservation can guarantee capacity under its assumptions but blocks new calls when exhausted.

**Worked example:** Ten users each need 1 Mb/s only 10% of the time. A 10 Mb/s circuit link supports exactly ten reservations; packet sharing can serve more users statistically, but simultaneous bursts may exceed capacity.

## 1.4 Latency, loss and useful delivery rate

At a forwarding node, delay = processing + queuing + transmission + propagation. Transmission is L/R for L bits and R bits/s; propagation is d/s. A finite buffer drops packets when full. For a single flow with no other traffic, bottleneck rate bounds steady-state throughput; goodput excludes retransmitted bytes and headers. Offered load near capacity leads to steep queue growth; average load below capacity does not eliminate bursts.

**Why:** These quantities explain why increasing bandwidth does not always reduce response time and why buffering cannot solve persistent overload.

**When:** Use latency for interactive requests, throughput for bulk transfers, goodput for delivered application payload, and jitter for real-time media.

**Trade-off / alternative:** Bigger buffers absorb bursts but can create bufferbloat. Faster links improve serialization delay, not the speed of light.

**Worked example:** Two store-and-forward links at 2 and 5 Mb/s carry 1,000-byte packets. First packet serialization totals 4 + 1.6 = 5.6 ms, ignoring propagation and queues; long transfers approach 2 Mb/s.

## 1.5 Layering and encapsulation

An Internet stack commonly has application, transport, network, link and physical layers. Each wraps payload with its own control information. At a router, incoming link framing is removed and a new link frame is created; IP forwarding may change TTL/hop limit. End-to-end transport normally stays between hosts.

**Why:** Modularity allows applications to survive changes in radio, Ethernet and router implementations.

**When:** Use layers to isolate bugs: confirm link association, IP reachability, transport connection and application response separately.

**Trade-off / alternative:** Strict boundaries ease evolution but hide information that might improve performance. Cross-layer optimization and middleboxes complicate assumptions.

**Worked example:** An HTTP message becomes TCP bytes, IP datagrams and Ethernet frames. On a different Ethernet segment the MAC addresses change, while endpoint IP addresses ordinarily remain.

## 1.6 Threat models and resilience

A network can lose availability through overload, disclose traffic to observers, or deliver altered/spoofed messages. An IP address is a routing identifier, not proof of identity. Encryption, authentication, rate limiting and redundancy address different threats.

**Why:** A network designed only for cooperative peers fails when inputs are malicious or equipment breaks.

**When:** Protect sensitive communications with authenticated encryption; use rate limits and capacity planning for availability; monitor failure patterns.

**Trade-off / alternative:** Encryption does not prevent congestion or compromised endpoints. A firewall cannot establish application-level correctness.

**Worked example:** A forged source address may cause responses to go elsewhere; validating a TLS certificate establishes a much stronger identity claim than checking the packet source.

## 1.7 Evolution as an engineering constraint

Packet switching, interconnection of heterogeneous networks, common TCP/IP standards, the Web, commercial access, and cloud/CDN deployment each solved different scaling or interoperability problems. Modern traffic often flows through private backbones and nearby edge infrastructure rather than a simple hierarchy.

**Why:** Understanding deployment history explains why backward compatibility, incremental rollout and administrative autonomy matter.

**When:** Apply incremental deployment reasoning when proposing changes to an Internet-wide protocol.

**Trade-off / alternative:** A clean-slate design may be simpler but cannot replace billions of working endpoints immediately.

**Worked example:** IPv6 can coexist with IPv4 through dual-stack deployments rather than requiring a single synchronized switchover.

## Programming lab

Calculate store-and-forward timing and a pipeline of packets. All units are SI; no queueing or propagation in this model.
```python
def finish_times(bits, rates, count):
    free = [0.0] * len(rates)
    for _ in range(count):
        ready = 0.0
        for i, rate in enumerate(rates):
            ready = max(ready, free[i]) + bits / rate
            free[i] = ready
        yield ready

times = list(finish_times(8000, [2e6, 5e6], 3))
assert all(abs(a-b)<1e-9 for a,b in zip(times,[.0056,.0096,.0136]))
print([round(t*1000, 2) for t in times]) # [5.6, 9.6, 13.6]
```
Change the second rate to 1 Mb/s. Explain why the completion spacing changes. Then add propagation per link without holding the transmitter busy during propagation.

## Exam practice

1. A 12,000-bit packet crosses 3 Mb/s and 6 Mb/s links with 2 ms propagation each. **Answer:** 4 + 2 + 4 = 10 ms, absent other delays.
2. Why does a 1 Gb/s upgrade not fix a 100 ms propagation delay? **Answer:** serialization and propagation are independent.
3. Why can a lightly loaded packet network still drop packets? **Answer:** correlated bursts and finite queues.
4. Which addresses change at a router? **Answer:** link addresses typically change; IP endpoints generally do not, absent translation.

## Further reading

[RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) · [RFC 8200](https://www.rfc-editor.org/rfc/rfc8200)
