# 18. Bonus: 4G LTE and the evolved packet core

**Historical coverage:** 8th → 9th. This independent review extends the current curriculum with historical and still-useful concepts.

![LTE user-plane path](images/chapter-18.svg)

## LTE architecture

LTE uses an eNodeB radio access node and an Evolved Packet Core (EPC). The MME handles control-plane mobility and signaling; the serving gateway (S-GW) forwards/anchors traffic in relevant mobility cases; the packet data network gateway (P-GW) connects to external packet networks and supports policy enforcement. HSS holds subscriber information. Bearers associate connectivity with QoS context.

**Why:** Earlier cellular cores mixed circuit-switched and packet-switched architectures; LTE provides an all-IP packet system. Voice can use IMS/VoLTE.

**When:** LTE remains relevant to deployed mobile systems and 5G non-standalone architectures, where LTE/EPC can anchor service.

## Radio and handover

LTE downlink uses OFDMA; uplink traditionally uses SC-FDMA (DFT-spread OFDM) to reduce peak-to-average power demands. A scheduler assigns resources to devices; handover updates radio and tunnel paths. A user-plane GTP tunnel can separate subscriber packets from transport-network addresses.

**Trade-off:** Anchoring simplifies session continuity but may introduce nonoptimal routes; centralized gateways may increase latency.

## Executable example

```python
# Model a bearer-to-tunnel lookup, not actual GTP.
bearers={("ue-1",5):{"gateway":"sgw-A","teid":123}}
def handover(ue,bearer,new_gateway,new_teid):
    bearers[(ue,bearer)]={"gateway":new_gateway,"teid":new_teid}
handover("ue-1",5,"sgw-B",456)
assert bearers[("ue-1",5)]["teid"]==456
```

## Exam practice

Which EPC entity handles mobility signaling? **Answer:** MME. What carries user traffic to external networks? **Answer:** P-GW in the EPC architecture.

## Edition history: why it was removed, and what replaced it

Dedicated 4G material was retired in the ninth edition, which substantially expands 5G RAN, 5G core, software-based network functions and mobility. 5G standalone uses gNB, AMF, SMF and UPF instead of the corresponding LTE/EPC architecture; mapping is not one-to-one. LTE still operates and can coexist with 5G. See [3GPP TS 23.401](https://www.3gpp.org/dynareport/23401.htm) and [TS 23.501](https://www.3gpp.org/dynareport/23501.htm).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
