# 19. Bonus: Mobile IP and network-layer mobility

**Historical coverage:** 8th → 9th. This independent review extends the current curriculum with historical and still-useful concepts.

![Mobile IP indirect routing](images/chapter-19.svg)

## Stable identity and changing location

Classic Mobile IPv4 separates a stable home address from a care-of address indicating current attachment. A mobile node registers its care-of address with a home agent, which intercepts traffic to the home address and tunnels it toward the mobile node. Some designs use a foreign agent; a co-located care-of address is another option.

**Why:** Ordinary IP routing locates an address topologically; changing networks can break existing transport sessions.

**When:** Understand Mobile IP when studying historical network-layer mobility and anchor-based design. Modern applications may use transport migration or application reconnection instead.

## Indirect routing

A correspondent sends to the home address. The home agent tunnels the packet to the current location; return traffic may use a different route or reverse tunnel. Triangular routing adds path length; registration must be authenticated. Mobile IPv6 uses different mechanisms including route optimization.

**Trade-off:** Stable home addresses simplify endpoints but introduce anchor dependence, tunnel overhead and possible route stretch.

## Executable example

```python
home="192.0.2.10"
bindings={home:"198.51.100.8"}
def tunnel(dst,payload):
    return {"outer_dst":bindings[dst],"inner_dst":dst,"payload":payload}
assert tunnel(home,b"hi")["outer_dst"]=="198.51.100.8"
bindings[home]="203.0.113.9"
assert tunnel(home,b"hi")["inner_dst"]==home
```

## Exam practice

Why can triangle routing increase latency? **Answer:** packets detour via a home agent. Is QUIC migration identical to Mobile IP? **Answer:** no, it preserves a transport connection rather than all IP traffic.

## Edition history: why it was removed, and what replaced it

Mobile IP was retired from the ninth edition as cellular mobility received a modern treatment. 5G mobility procedures, session anchoring, VPN/overlay techniques and QUIC connection migration address related needs at different layers. No one is a universal replacement. See [RFC 5944](https://www.rfc-editor.org/rfc/rfc5944), [RFC 6275](https://www.rfc-editor.org/rfc/rfc6275), [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
