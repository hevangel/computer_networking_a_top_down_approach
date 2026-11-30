# 5. Routing and network control

The control plane is a distributed systems problem: how do devices converge on useful forwarding state when topology, business relationships and configuration change? Study with chapter 5.

![Concept map](images/chapter-5.svg)

## 5.1 Control architecture

Traditional routers exchange routing messages and compute local forwarding tables. SDN separates control logic from forwarding devices and can expose a logically centralized network view. A controller may actually consist of multiple replicated processes.

**Why:** Routing must adapt to failures without requiring every packet to discover its entire path.

**When:** Use distributed control where failure independence and administrative autonomy matter; use centralized policy computation where a managed domain benefits from global visibility.

**Trade-off / alternative:** Centralized reasoning can simplify policy but introduces controller availability and consistency concerns; decentralized algorithms can converge slowly.

**Worked example:** A failed link changes the topology; the control plane computes new next hops, then updates the data plane.

## 5.2 Shortest paths and distributed convergence

Represent routers as vertices, links as weighted edges. Dijkstra computes shortest paths for nonnegative edge costs using a known topology. Link-state protocols flood topology information and run local shortest-path algorithms. Distance-vector protocols exchange estimates with neighbors and apply Bellman-Ford: D(x,y) = min over neighbors v of c(x,v)+D(v,y). Changes propagate asynchronously. Stale estimates can cause loops and count-to-infinity; split horizon and poisoned reverse mitigate some cases, not all.

**Why:** Static routing does not scale when links fail or weights change. Automated route computation discovers alternatives.

**When:** Use link state in larger managed domains where topology distribution is feasible; distance vector in simpler domains or where neighbor-only state is appropriate.

**Trade-off / alternative:** Link state costs memory, flooding and computation; distance vector has limited visibility and can converge slowly after failures.

**Worked example:** A–B costs 2, B–C costs 3, A–C costs 9. The best A-to-C path costs 5 via B; if B–C fails, A must eventually use its direct path costing 9.

## 5.3 OSPF within an autonomous system

An autonomous system (AS) has common routing administration. OSPF exchanges link-state advertisements, builds topology databases, computes shortest paths using configured costs, and supports hierarchy through areas with backbone area 0. Equal-cost paths can share traffic.

**Why:** A single flat topology database can be costly in a large domain; area boundaries localize much topology information.

**When:** Use OSPF as an interior gateway protocol when operating a routed enterprise or provider domain; alternatives include IS-IS.

**Trade-off / alternative:** OSPF cost is not automatically measured latency. Misconfigured area relationships and inconsistent policy cause reachability problems.

**Worked example:** Two paths to a prefix have costs 20 and 30; OSPF prefers 20 independent of physical hop count.

## 5.4 BGP, policy and anycast

BGP exchanges prefix reachability and path attributes between ASes (eBGP) and distributes external reachability inside ASes (iBGP). AS_PATH records AS traversal and helps prevent loops. Local preference, path length, and other attributes influence decisions according to local policy. A network may prefer a customer route over a cheaper-hop provider route. Anycast advertises one address/prefix from multiple sites; routing selects a reachable instance, not necessarily the geographically nearest.

**Why:** Independent organizations cannot agree on a single global link cost or economic objective. They need control over which traffic they carry.

**When:** Use BGP for interdomain routing, multihoming and policy; use anycast for distributed services with suitable state handling.

**Trade-off / alternative:** BGP convergence and route leaks can disrupt traffic. RPKI route-origin validation helps validate origins but does not authenticate every AS-path claim.

**Worked example:** A provider learns prefix P via AS path 65002 65003 and via 65004. It may select the longer path if local preference is greater.

## 5.5 SDN control applications

A controller discovers topology and devices, computes policy, and installs match-action rules through a southbound interface. Applications consume a network abstraction through northbound interfaces. OpenFlow supports messages for rules, events and counters; other systems use different configuration and telemetry protocols. A logically central control service can coordinate traffic engineering across a fabric.

**Why:** Per-device manual configuration is hard to reason about and easy to make inconsistent.

**When:** Use SDN for automated provisioning, traffic engineering and consistent tenant policy in a managed network.

**Trade-off / alternative:** Partial updates can create transient loops or blackholes. Controllers need fault tolerance, authentication and versioned updates.

**Worked example:** Install downstream rules before redirecting ingress traffic to a new path when that ordering avoids a temporary blackhole.

## 5.6 ICMP diagnostics

ICMP carries control and error information associated with IP, including echo, destination unreachable and time exceeded. Ping estimates reachability and RTT; traceroute sends probes with increasing TTL/hop limit and observes responses. IPv6 ICMP also supports essential functions such as neighbor discovery and packet-too-big signaling.

**Why:** Best-effort forwarding alone gives endpoints little explanation for failure.

**When:** Use ping and traceroute as diagnostics, interpreting them alongside application tests and routing telemetry.

**Trade-off / alternative:** ICMP may be filtered, deprioritized or rate-limited; a missing response does not establish that all traffic fails.

**Worked example:** TTL=1 can expire at the first router; TTL=2 can reveal the next responding router. ECMP may make different probes follow different paths.

## 5.7 Monitoring and configuration

SNMP exposes managed objects through a MIB, with operations such as reading counters and sending notifications. NETCONF supports configuration datastores and operations; YANG models data structure, types and constraints. Streaming telemetry is another option for time-series operational state.

**Why:** Manual device-by-device inspection does not scale, and text CLI scraping is brittle.

**When:** Use SNMPv3 for compatible secure monitoring, model-driven configuration for repeatable change management, and telemetry for timely observations.

**Trade-off / alternative:** Polling may miss bursts; streaming increases data volume; model validation is not proof of safe network-wide behavior.

**Worked example:** Derive average bit rate from two monotonic byte-counter samples: 8*(new-old)/elapsed. Handle counter reset and wrap before computing a rate.

## Programming lab

Implement Dijkstra and recover a shortest path. Nonnegative costs are assumed; unreachable destinations are absent from dist.
```python
from heapq import heappush, heappop

graph = {"A":{"B":2,"C":9}, "B":{"A":2,"C":3},
         "C":{"A":9,"B":3}}

def shortest(g, start):
    dist, prev = {start:0}, {}
    q = [(0,start)]
    while q:
        d,u = heappop(q)
        if d != dist[u]:
            continue
        for v,w in g[u].items():
            assert w >= 0
            if d+w < dist.get(v,float("inf")):
                dist[v],prev[v] = d+w,u
                heappush(q,(d+w,v))
    return dist,prev

d,p = shortest(graph,"A")
assert d["C"] == 5 and p["C"] == "B"
del graph["B"]["C"]
del graph["C"]["B"]
assert shortest(graph,"A")[0]["C"] == 9
print("converged after failure")
```
This assumes a complete current topology. Extend it with asynchronous distance-vector advertisements and measure convergence rounds after the same failure.

## Exam practice

1. Why can shortest AS path lose in BGP? **Answer:** local policy may rank another route higher.
2. Which protocol distributes link state within an AS? **Answer:** OSPF is one example.
3. Why can count-to-infinity occur? **Answer:** neighboring routers can believe stale routes through one another.
4. Why is a ping timeout inconclusive? **Answer:** filtering, loss or rate limiting may affect ICMP independently.

## Further reading

[OSPF RFC 2328](https://www.rfc-editor.org/rfc/rfc2328) · [BGP RFC 4271](https://www.rfc-editor.org/rfc/rfc4271) · [NETCONF RFC 6241](https://www.rfc-editor.org/rfc/rfc6241) · [YANG RFC 7950](https://www.rfc-editor.org/rfc/rfc7950)
