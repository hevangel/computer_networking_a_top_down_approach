# 10. Bonus: Peer-to-peer distribution and distributed hash tables

**Historical coverage:** 4th → 5th (search); 6th → 7th (DHT); 8th → 9th (P2P networking). This independent review extends the current curriculum with historical and still-useful concepts.

## Peer-assisted distribution

A peer can download and upload pieces of a file simultaneously. If a file has F bits, N clients, server upload u_s, client minimum download d_min, and peer uploads u_i, ideal fluid lower bounds for client-server distribution are max(NF/u_s,F/d_min); for peer-assisted distribution add the constraints F/u_s, F/d_min and NF/(u_s+sum(u_i)). Real transfers have piece availability and protocol overhead.

**Why:** Client-server upload demand grows with the number of receivers; peer upload capacity can grow too.

**When:** Large authorized file distribution, software images, decentralized applications. A centralized CDN is often easier for access control and predictable performance.

## Finding peers and objects

Unstructured overlays can flood queries, causing duplicate work; supernodes or trackers coordinate discovery. Structured overlays such as Chord map key and node IDs onto a ring; a key belongs to its clockwise successor. Finger tables provide shortcuts and typical logarithmic routing under suitable assumptions. Replication and stabilization are necessary under churn.

**Why:** Decentralized lookup needs a routing method without a global directory.

**When:** Use distributed hash tables where ownership and discovery should be spread across participants, and where replication, trust and membership can be managed.

## Executable example

```python
from bisect import bisect_left
nodes=[3,11,19,27]
def owner(key):
    i=bisect_left(nodes,key%32)
    return nodes[i%len(nodes)]
assert owner(20)==27 and owner(30)==3
F,N,us,d,u=1000,10,100,50,20
print(max(N*F/us,F/d))
print(max(F/us,F/d,N*F/(us+N*u)))
```

## Exam practice

What limits a swarm with many receivers but no uploaders? **Answer:** server upload and receiver links. Which node owns key 30? **Answer:** node 3 after wraparound.

## Edition history: why it was removed, and what replaced it

The authors list older unstructured P2P search as retired in the fifth edition, DHT coverage in the seventh, and general P2P coverage in the ninth. Their general reason is curricular space and modernization. CDN/cloud delivery and adaptive streaming became central for commercial content; modern DHTs (e.g., Kademlia) and peer-assisted systems still exist. There is no universal successor for P2P. See [BitTorrent BEP 5](https://www.bittorrent.org/beps/bep_0005.html) and [Chord](https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
