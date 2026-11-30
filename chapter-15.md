# 15. Bonus: Real-time multimedia, compression and signaling

**Historical coverage:** 5th → 6th (selected material); 7th → 8th (multimedia chapter). This independent review extends the current curriculum with historical and still-useful concepts.

## Coding, playout and jitter

Uncompressed audio requires sample_rate × bits_per_sample × channels bits/s. Video compression exploits spatial and temporal redundancy, quantizing transformed residuals and predicting frames. Lossy coding sacrifices fidelity for bandwidth. A playout buffer absorbs arrival jitter at the expense of delay; late packets may be unusable even if eventually delivered.

**Why:** Raw media bitrates are high and real-time deadlines differ from bulk transfer requirements.

**When:** Choose latency-conscious codecs and buffering for conversation; use larger buffers and adaptive HTTP segments for on-demand video.

## RTP, RTCP and session signaling

RTP supplies sequence numbers, timestamps, payload types and source identifiers for real-time media; it does not guarantee QoS. RTCP reports delivery statistics and timing information. SIP establishes, modifies and terminates sessions, often using SDP to describe media. H.323 is a suite for multimedia signaling/control. These protocols separate session establishment from media delivery.

**Trade-off:** UDP-based media must manage congestion and loss; retransmission, forward error correction and concealment have different deadline costs. Modern WebRTC combines ICE, DTLS-SRTP and RTP-related media handling; signaling is application-defined.

## Executable example

```python
raw=48000*16*2
assert raw==1536000
arrivals=[20,35,85,90]
playout=[60,80,100,120]
assert sum(a>p for a,p in zip(arrivals,playout))==0
assert sum(a>p-20 for a,p in zip(arrivals,playout))==1
```

## Exam practice

Why use timestamps as well as sequence numbers? **Answer:** ordering and media timing serve different purposes. Why might retransmission harm a live call? **Answer:** arrival after playback deadline is useless.

## Edition history: why it was removed, and what replaced it

The sixth edition retired earlier compression and real-time protocol treatment, including RTP/RTCP, SIP and H.323; the eighth retired the standalone multimedia chapter, with streaming and scheduling topics retained elsewhere. DASH/HLS, CDNs, WebRTC, modern codecs (Opus/AV1) and conferencing platforms represent newer approaches. RTP and SIP are still widely relevant, not obsolete. See [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550), [RFC 3261](https://www.rfc-editor.org/rfc/rfc3261), [RFC 8834](https://www.rfc-editor.org/rfc/rfc8834).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
