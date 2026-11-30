# 6. Local networks and link protocols

A link is the mechanism that moves an IP packet one hop, not the entire journey. Study with chapter 6.

![Concept map](images/chapter-6.svg)

## 6.1 Framing and adjacent delivery

The link layer encapsulates a network packet in a frame and may supply addressing, medium access, error detection and local retransmission. NIC hardware, firmware and drivers share these functions. The physical layer sends symbols; the link layer interprets structured frames.

**Why:** Different physical media need different local mechanisms while presenting a common packet service to IP.

**When:** Use link-level recovery when local errors are common and retries are inexpensive; retain end-to-end correctness checks.

**Trade-off / alternative:** Local reliability can reduce transport loss but cause jitter and cannot cover all end-to-end failures.

**Worked example:** Wi-Fi retries a frame across one radio hop; TCP still needs recovery for losses elsewhere.

## 6.2 Parity, checksum and CRC

Parity detects odd numbers of flipped bits; two-dimensional parity can locate one flipped bit under simple assumptions. Internet checksums add words with end-around carry. CRC interprets bits as polynomials over GF(2), divides by a generator and appends the remainder so the transmitted codeword is divisible. XOR replaces subtraction. Error detection ability depends on the generator; CRC is not cryptographic.

**Why:** Noise and hardware faults can corrupt frames; detection lets receivers discard or request recovery instead of silently passing damaged data.

**When:** Use CRC for link frames and other structured bit streams; use error-correcting codes when retransmission is unavailable or expensive.

**Trade-off / alternative:** More redundancy consumes bandwidth. Checksums are cheap but have different detection guarantees; none of these authenticates malicious inputs.

**Worked example:** A parity bit detects a single flip but can miss two flips. A well-chosen degree-r CRC detects all burst errors up to r bits.

## 6.3 Multiple access and cable systems

Shared channels require coordination. TDMA/FDMA allocate time/frequency resources; random access permits contention and retries; token/polling schedules turns. Slotted ALOHA with independent attempts has success probability Np(1-p)^(N-1), approaching 1/e at optimal p=1/N for large N. Legacy shared Ethernet used CSMA/CD; DOCSIS cable networks use coordinated access including upstream scheduling.

**Why:** Without arbitration, overlapping transmissions can corrupt each other or waste capacity.

**When:** Use contention for sporadic traffic, partitioning for predictable demand, scheduling when a coordinator can efficiently allocate resources.

**Trade-off / alternative:** Static partitions waste idle allocations, contention degrades at high load, centralized scheduling adds control overhead.

**Worked example:** Four nodes independently transmit with probability .25 in a slot. Exactly one succeeds with probability 4*.25*.75^3 = .421875.

## 6.4 Ethernet, ARP, switches and VLANs

A switch learns source MAC addresses and ingress ports, then forwards known unicast to the learned destination port; unknown unicast and broadcast flood within the VLAN, excluding ingress. ARP resolves IPv4 next-hop addresses to MAC addresses on the local link. Modern switched full-duplex Ethernet does not use collision detection. VLANs separate logical broadcast domains, with 802.1Q tags on trunk links. Loops require prevention such as spanning tree or an appropriate fabric design.

**Why:** Hubs repeat every transmission; switches isolate link contention and reduce unnecessary forwarding. VLANs separate traffic without separate physical switches.

**When:** Use switched Ethernet for local wired networking, VLANs for logical segmentation, routers or L3 switches for inter-VLAN connectivity.

**Trade-off / alternative:** VLANs are not encryption; MAC tables age and unknown destinations flood; ARP lacks built-in cryptographic authentication.

**Worked example:** To send to a remote subnet, a host resolves the gateway's MAC, not the remote host's MAC.

## 6.5 Overlays and label switching

MPLS forwards using locally significant labels that are swapped or removed along label-switched paths. VXLAN encapsulates Ethernet frames in UDP/IP between tunnel endpoints and uses a 24-bit VNI to identify virtual segments. The underlay routes outer IP packets; the overlay supplies virtual connectivity.

**Why:** Physical topology and tenant logical topology need not be identical. MPLS enables label-based transport; VXLAN extends segmentation beyond local VLAN limits.

**When:** Use MPLS for suitable provider traffic engineering/VPN designs; VXLAN for scalable virtual L2 domains over routed data-center fabrics.

**Trade-off / alternative:** Encapsulation adds overhead and MTU constraints. Overlay troubleshooting requires understanding both outer and inner headers.

**Worked example:** Two tenants use the same private IP range but distinct VNIs; a tunnel endpoint keeps their virtual segments separate.

## 6.6 Data-center topology

Leaf-spine networks connect server-facing leaves to multiple spines, providing multiple equal-cost paths and predictable hop counts. ECMP hashes flows onto paths. Oversubscription is aggregate offered capacity divided by available upstream capacity. East-west traffic between servers often dominates.

**Why:** A single hierarchical aggregation link may bottleneck distributed workloads; multiple paths improve capacity and resilience.

**When:** Use leaf-spine for scalable data centers and ECMP for flow distribution; consider congestion-aware designs for demanding workloads.

**Trade-off / alternative:** Hash collisions can concentrate large flows on one path; physical cables, ports and transceivers cost money. Multipath is not perfect load balance.

**Worked example:** A leaf with 48x25 Gb/s server ports and 4x100 Gb/s uplinks has 1200:400 = 3:1 nominal oversubscription.

## 6.7 Tracing a web request across layers

A new IPv4 host may obtain an address, default gateway and DNS resolver through DHCP Discover/Offer/Request/Ack. It resolves a next-hop MAC with ARP, queries DNS, reaches the server through routed IP, establishes TCP/TLS (or QUIC), and exchanges HTTP messages. Cached state can skip many steps. At each router link headers are rebuilt.

**Why:** Layer-specific debugging prevents confusing a DNS issue with transport or application failure.

**When:** Use a packet capture on an authorized interface plus OS route and neighbor tables when diagnosing connectivity.

**Trade-off / alternative:** Caches and encryption limit what a capture reveals; DHCP and ARP apply differently in IPv6 networks.

**Worked example:** A working ARP exchange only proves local neighbor resolution, not Internet connectivity or successful HTTPS.

## Programming lab

Compute a toy CRC with polynomial 1011 (degree 3). This is not Ethernet's CRC-32 wire algorithm.
```python
def remainder(bits, generator):
    work = list(map(int,bits))
    g = list(map(int,generator))
    for i in range(len(work)-len(g)+1):
        if work[i]:
            for j,b in enumerate(g):
                work[i+j] ^= b
    return "".join(map(str,work[-(len(g)-1):]))

data, g = "110101", "1011"
frame = data + remainder(data+"000",g)
assert remainder(frame,g) == "000"
flipped = str(1-int(frame[0])) + frame[1:]
assert remainder(flipped,g) != "000"
print(frame)
```
Extend the experiment by enumerating all single- and double-bit errors for this frame length. Count undetected patterns rather than assuming every error is detected.

## Exam practice

1. What MAC does a host use for a remote IP destination? **Answer:** local next-hop router's MAC.
2. Why does a CRC detect a burst of length at most its degree? **Answer:** a nonzero error polynomial of smaller degree cannot be divisible by the generator (after removing any leading power of x for a generator with constant term 1).
3. Can two VLANs communicate through a plain L2 switch? **Answer:** not without an appropriate L3 or other explicit bridging mechanism.
4. What is VXLAN's underlay? **Answer:** the IP network carrying encapsulated packets.

## Further reading

[ARP RFC 826](https://www.rfc-editor.org/rfc/rfc826) · [VXLAN RFC 7348](https://www.rfc-editor.org/rfc/rfc7348) · [MPLS RFC 3031](https://www.rfc-editor.org/rfc/rfc3031) · [DHCP RFC 2131](https://www.rfc-editor.org/rfc/rfc2131)
