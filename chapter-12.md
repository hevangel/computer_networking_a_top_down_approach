# 12. Bonus: ATM, virtual circuits and explicit rate feedback

**Historical coverage:** 4th → 5th (ATM/MPLS treatment); 6th → 7th (ATM ABR). This independent review extends the current curriculum with historical and still-useful concepts.

![ATM cell format](images/chapter-12.svg)

## Fixed-size cells

Asynchronous Transfer Mode uses 53-byte cells: 5 bytes of header and 48 of payload. Virtual-path and virtual-channel identifiers select forwarding state. Adaptation layers segment variable-length messages and reassemble them.

**Why:** Small fixed-size units simplify hardware switching and limit serialization blocking for delay-sensitive traffic.

**When:** Historically used in carrier backbones and access networks; study it for legacy systems and the contrast between circuit-like and datagram networks.

## Available Bit Rate (ABR)

ABR uses feedback carried in resource-management cells. Network nodes can indicate congestion or reduce a sender's explicit allowed rate. A sender adjusts offered load subject to service parameters. This is network-assisted control rather than relying only on inferred packet loss.

**Trade-off:** Fine-grained state and signaling add complexity; small cells impose header and padding overhead. IP routers typically forward variable-length packets, while MPLS uses labels without ATM cell segmentation.

## Executable example

```python
from math import ceil
def wire_bytes(payload):
    # Simplified cell accounting; excludes AAL overhead.
    return ceil(payload/48)*53
assert wire_bytes(1500)==1696
print(1500/wire_bytes(1500))
rate=100
for explicit_rate in [80,30,60]:
    rate=explicit_rate
    print(rate)
```

## Exam practice

How much cell overhead for 48 payload bytes? **Answer:** 5/53 of transmitted cell bytes. Why is ABR called network-assisted? **Answer:** network feedback provides congestion/rate information.

## Edition history: why it was removed, and what replaced it

The fourth-edition ATM/MPLS treatment was listed as retired in the fifth edition; ATM ABR was retired in the seventh. ATM lost prominence to IP/Ethernet networks; MPLS remains a deployed technology and is covered in modern networking treatments. ECN, congestion control, traffic engineering and modern explicit telemetry provide overlapping functions, not an identical replacement for ABR. See [RFC 3031](https://www.rfc-editor.org/rfc/rfc3031) and [RFC 3168](https://www.rfc-editor.org/rfc/rfc3168).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
