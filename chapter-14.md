# 14. Bonus: PPP and point-to-point access

**Historical coverage:** 5th → 6th. This independent review extends the current curriculum with historical and still-useful concepts.

## Framing and link configuration

PPP carries network-layer packets over a point-to-point link. HDLC-like framing can delimit frames, identify payload protocols and detect corruption using a frame check sequence. LCP negotiates link options; network control protocols configure network-layer protocols (IPCP for IPv4). Authentication mechanisms may be negotiated.

**Why:** A serial link carrying arbitrary bytes needs a framing boundary and a way to negotiate compatible settings.

**When:** Legacy serial links, some broadband PPPoE access, and embedded point-to-point links. Use Ethernet/IP where a shared standardized link is more appropriate.

## Byte stuffing

In asynchronous HDLC-like PPP framing, reserved flag and escape bytes must be escaped inside the frame. This is distinct from synchronous bit stuffing. A complete implementation also handles the negotiated control-character map and FCS.

**Trade-off:** Stuffing increases size and PPP adds negotiation overhead, but point-to-point operation avoids multi-access arbitration.

## Executable example

```python
def stuff(data):
    out=bytearray()
    for b in data:
        out.extend((0x7d,b^0x20) if b in (0x7d,0x7e) else (b,))
    return bytes(out)
assert stuff(b"\x7e\x7dA")==b"\x7d\x5e\x7d\x5dA"
print(stuff(b"\x7e").hex())
```

## Exam practice

Why escape a flag byte in a payload? **Answer:** to prevent it from being interpreted as a frame boundary. LCP versus IPCP? **Answer:** link negotiation versus IPv4 configuration.

## Edition history: why it was removed, and what replaced it

PPP was retired from the sixth edition. Ethernet, IP-based access, DHCP and broadband access systems displaced much dial-up PPP usage, but PPPoE and serial PPP still exist. The authors do not identify a single replacement. See [RFC 1661](https://www.rfc-editor.org/rfc/rfc1661), [RFC 1662](https://www.rfc-editor.org/rfc/rfc1662), [RFC 2516](https://www.rfc-editor.org/rfc/rfc2516).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
