# 4. IP forwarding and programmable data planes

The network layer moves packets across links. Separate the fast path that handles each packet from the control mechanisms that decide what rules the fast path should use. Study with chapter 4.

![Concept map](images/chapter-4.svg)

## 4.1 Forwarding versus path computation

Forwarding is a local lookup for each packet; routing constructs paths and forwarding state across a network. IP is best effort: no universal delivery, latency or bandwidth guarantee. More specialized service may be deployed within controlled domains.

**Why:** Separating fast packet processing from slower route computation allows hardware to forward at line rate while routes adapt.

**When:** Use an IP datagram network for scalable interconnection; use admission and scheduling mechanisms where traffic guarantees are required.

**Trade-off / alternative:** Per-flow reservation offers stronger guarantees but requires state and coordination; best effort keeps core service simple.

**Worked example:** A router can forward millions of packets using the same table entry while a routing process independently handles a link failure.

## 4.2 Router architecture and scheduling

Input interfaces parse and classify packets; lookup identifies output; switching fabric moves packets to output queues; output scheduler arbitrates transmission. Fabrics may use shared memory, bus or crossbar. Input FIFO can suffer head-of-line blocking when the first packet targets a busy output. Output congestion causes buffering/drop. FIFO serves arrival order; strict priority can starve low classes; round robin shares opportunities, weighted fair approaches approximate rate allocations.

**Why:** Multiple input links contend for finite fabric and output bandwidth; buffering and arbitration are unavoidable under simultaneous demand.

**When:** Use FIFO for simplicity, weighted queues for differentiated sharing, priority with policing for tightly bounded latency-sensitive traffic.

**Trade-off / alternative:** Large buffers increase delay, priority can starve, and packet-count round robin is not byte-fair if packet lengths differ.

**Worked example:** Two 10 Gb/s inputs send continuously to one 10 Gb/s output: backlog grows at 10 Gb/s until drops or rate reduction.

## 4.3 IP addressing, CIDR, NAT and IPv6

IPv4 carries source/destination, length, TTL, protocol and header checksum; routers decrement TTL. A /p prefix fixes p leading bits; longest-prefix match chooses the most specific matching route. DHCP can lease addresses and supply gateway/DNS settings. NAT commonly translates private address/port tuples to public tuples, maintaining reverse mappings. IPv6 uses 128-bit addresses, fixed 40-byte base header, extension headers and hop limit; routers do not fragment IPv6 packets.

**Why:** CIDR aggregates routes and allocates flexible blocks; NAT conserves IPv4 addresses; IPv6 expands address space and simplifies base header processing.

**When:** Use CIDR for addressing and route aggregation, DHCP for dynamic host setup, IPv6 for modern connectivity, NAT when IPv4 address constraints require it.

**Trade-off / alternative:** NAT breaks direct inbound reachability without mappings; IPv6 requires compatible deployment. IPv4 routers may fragment when allowed, but fragmentation is fragile.

**Worked example:** 192.0.2.64/26 contains 64 addresses from .64 to .127. Conventional subnet hosts are .65–.126. A matching /28 takes precedence over /26 even if its route metric is higher.

## 4.4 Generalized forwarding and middleboxes

A match-action pipeline can match fields beyond destination IP (VLAN, ports, protocol, ingress interface) and apply actions like forward, drop, rewrite or meter. OpenFlow is one interface for programming switch rules. Firewalls, load balancers and NATs can maintain per-flow state and change packet treatment.

**Why:** Destination-only forwarding cannot express tenant isolation, policy routing, filtering or service chaining.

**When:** Use programmable forwarding in managed fabrics and policy-rich networks; use middleboxes when a needed function cannot be supplied only at endpoints.

**Trade-off / alternative:** Rules may overlap; priority and default action must be explicit. Stateful middleboxes complicate asymmetric routing, end-to-end transport and debugging.

**Worked example:** A policy might drop traffic destined to a restricted subnet except a specific service port, then use normal prefix lookup for allowed packets.

## 4.5 Architectural design principles

The end-to-end argument says some functions can be made fully correct only with endpoint participation, even if networks supply helpful optimizations. A narrow common IP service lets many link and transport implementations interoperate. Fate sharing keeps critical application state at the endpoints when possible.

**Why:** A simple shared waist enables independent evolution above and below it. Endpoint integrity remains necessary despite reliable links.

**When:** Keep correctness at endpoints, place local performance optimizations in the network when beneficial, and add middlebox state only with clear operational justification.

**Trade-off / alternative:** An entirely stateless core cannot express every policy; modern networks trade simplicity for isolation, security, observability and performance.

**Worked example:** A reliable Wi-Fi link still cannot guarantee file integrity after a remote disk failure; the application needs its own end-to-end verification.

## Programming lab

Build a tiny IPv4 longest-prefix forwarding table; Python's ipaddress library also validates CIDR notation.
```python
from ipaddress import ip_address, ip_network

table = [(ip_network(p), out) for p, out in [
    ("0.0.0.0/0", "default"),
    ("192.0.2.0/24", "port-A"),
    ("192.0.2.64/26", "port-B"),
    ("192.0.2.80/28", "port-C"),
]]

def forward(dst):
    addr = ip_address(dst)
    matches = [(net.prefixlen, out)
               for net, out in table if addr in net]
    return max(matches, key=lambda pair: pair[0])[1] if matches else None

assert forward("192.0.2.90") == "port-C"
assert forward("192.0.2.100") == "port-B"
assert forward("198.51.100.1") == "default"
print(forward("192.0.2.90"))
```
In a real forwarding ASIC, a trie or TCAM-like structure can accelerate lookup; this linear scan is for clarity. Extend the model with an ordered access-control table and a default deny rule.

## Exam practice

1. A /27 contains how many addresses? **Answer:** 32 (usually 30 conventional host addresses).
2. What distinguishes routing from forwarding? **Answer:** computing/distributing paths versus per-packet local action.
3. Why is packet-count round robin not byte fair? **Answer:** a flow with larger packets consumes more transmission time per turn.
4. Why must an IPv6 sender handle path MTU issues? **Answer:** routers do not fragment IPv6 packets in transit.

## Further reading

[IPv4 RFC 791](https://www.rfc-editor.org/rfc/rfc791) · [CIDR RFC 4632](https://www.rfc-editor.org/rfc/rfc4632) · [IPv6 RFC 8200](https://www.rfc-editor.org/rfc/rfc8200) · [Traditional NAT RFC 3022](https://www.rfc-editor.org/rfc/rfc3022)
