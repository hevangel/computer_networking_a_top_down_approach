# 13. Bonus: IP multicast and broadcast

**Historical coverage:** 6th → 7th. This independent review extends the current curriculum with historical and still-useful concepts.

## One-to-many delivery

Unicast targets one destination; IPv4 broadcast targets hosts on a broadcast domain; multicast targets a group whose receivers join dynamically. IGMP manages IPv4 group membership on a link; IPv6 uses multicast listener discovery and has no broadcast. Multicast routers construct distribution trees and replicate packets at branches. PIM uses existing unicast routing information to help build multicast forwarding state.

**Why:** A source should not need to transmit one identical copy per receiver across a shared trunk.

**When:** Managed IPTV, financial feeds, service discovery, or controlled data-center fabrics. Internet-wide multicast is operationally difficult.

## Delivery semantics

Multicast does not automatically provide reliable delivery, retransmission, access control or congestion control. Per-receiver feedback can cause implosion; receivers may have very different path capacities.

**Trade-off:** Application-layer replication/CDNs are easier to deploy across independently administered networks but may duplicate bytes. Source-specific multicast reduces some group-management complexity.

## Executable example

```python
# Compare shared link load for unicast and multicast.
receivers, rate = 100, 2_000_000
assert receivers*rate == 200_000_000
print("unicast trunk:",receivers*rate)
print("ideal multicast trunk:",rate)
```

## Exam practice

Why does IPv6 not need broadcast? **Answer:** scoped multicast provides targeted discovery/group functions. Does multicast guarantee reliability? **Answer:** no.

## Edition history: why it was removed, and what replaced it

The dedicated IP multicast and broadcast material was retired in the seventh edition. Space was reallocated to newer IP forwarding and control topics; the general retired-material statement does not prove technological obsolescence. CDNs, application-layer fan-out and overlay multicast handle many public distribution workloads. IP multicast remains valuable inside managed networks. See [RFC 1112](https://www.rfc-editor.org/rfc/rfc1112), [RFC 4607](https://www.rfc-editor.org/rfc/rfc4607).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
