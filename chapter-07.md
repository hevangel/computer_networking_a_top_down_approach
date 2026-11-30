# 7. Wireless access and mobile systems

Wireless networking adds three design pressures: unpredictable radio channels, shared spectrum and moving endpoints. The ninth edition significantly expands this domain. Study with chapter 7.

![Concept map](images/chapter-7.svg)

## 7.1 Wireless versus mobility

Wireless means at least one radio link; mobility means a device changes its attachment point. A fixed wireless sensor is wireless but not mobile; a laptop moving between wired docks changes attachment without radio while disconnected. Access points or cellular base stations connect devices to a wired or wireless backhaul.

**Why:** Radio access removes the need for a physical cable per endpoint, but mobility also requires continuity of identity, routing and sessions.

**When:** Use wireless for movable or hard-to-wire devices; design handover only when sessions need continuity across attachments.

**Trade-off / alternative:** Wireless link rate and reliability vary with environment. Wired links are usually easier to provision predictably.

**Worked example:** A stationary Wi-Fi printer needs association, but not continuous handover between access points.

## 7.2 Radio channel, modulation and coding

Path loss reduces received power with distance; interference, noise, reflections and fading change signal quality. SNR compares signal power to noise; SINR includes interference. Shannon's ideal AWGN bound is B log2(1+SNR_linear) bits/s. Modulation maps bits to symbols; coding adds redundancy for recovery. Higher-order QAM carries more bits per symbol but needs better signal quality. OFDM divides a channel into orthogonal subcarriers to simplify frequency-selective channel handling.

**Why:** A fixed bit-to-waveform mapping fails to exploit good conditions or survive poor ones; adaptive modulation/coding balances throughput and error probability.

**When:** Use robust modulation and coding at low SINR; higher-order modulation when channel quality allows; OFDM for suitable wideband channels.

**Trade-off / alternative:** Redundancy and robust modulation reduce peak payload rate. Shannon capacity is a theoretical upper bound, not a promised Wi-Fi speed.

**Worked example:** 20 MHz bandwidth and 10 dB SNR (linear 10) give a bound near 69.2 Mb/s, before practical overhead.

## 7.3 Wi-Fi, 5G radio access, discovery and scheduling

Wi-Fi stations discover networks through beacons/probes, associate, authenticate and share channels. CSMA/CA uses sensing, randomized backoff and acknowledgments; hidden terminals may collide at a receiver despite not hearing each other. RTS/CTS can reduce some hidden-terminal collisions. Wi-Fi 6 adds OFDMA and coordinated features for dense networks; target wake time helps power management. 5G NR access uses scheduled time-frequency resources, adaptive modulation/coding, beamforming and a gNB. Devices discover and register before establishing usable service. A scheduler may prioritize channel quality, fairness, delay or QoS; proportional fairness balances instantaneous potential rate against historical service.

**Why:** Uncoordinated transmitters interfere. Scheduling and contention control distribute scarce spectrum while accommodating changing radio conditions and battery limits.

**When:** Use Wi-Fi for local unlicensed access, 5G for managed wide-area mobility and scheduled access. Select scheduler policy for traffic needs rather than only peak throughput.

**Trade-off / alternative:** Contention is decentralized but can waste airtime; scheduled access requires control overhead and channel measurements. Sleep reduces power but can increase latency.

**Worked example:** If station A can send at 100 Mb/s and B at 20 Mb/s, maximum-rate scheduling may starve B; a proportional-fair scheduler can increase B's priority after prolonged under-service.

## 7.4 5G core and session functions

The 5G core separates control functions from user-packet forwarding. AMF handles access and mobility control; SMF manages PDU sessions and selects/configures UPF; UPF forwards user traffic toward data networks. AUSF and subscriber-data functions support authentication. A PDU session establishes connectivity with policy and QoS context; virtualized/cloud-native functions allow independent scaling and placement.

**Why:** Hardwiring every network function into dedicated equipment makes upgrades and independent scaling difficult. A separate user plane can be placed nearer latency-sensitive applications.

**When:** Use distributed UPFs for suitable edge services; use centralized control where subscriber/session coordination is required.

**Trade-off / alternative:** Virtualization adds orchestration, transport and observability challenges. A radio upgrade alone does not guarantee low end-to-end latency.

**Worked example:** A device registers via the access network, control functions establish session state, and user packets traverse gNB to UPF and then the data network.

## 7.5 Handover and session continuity

Mobility management tracks the reachable attachment of a device. Handover changes access points/base stations and may update tunnels, forwarding state and security context. Wi-Fi roaming may retain the IP address on the same subnet; moving subnets can require address changes. Cellular networks use mobility procedures and session anchors to preserve connectivity where supported. Transport mechanisms such as QUIC may migrate across address changes after path validation.

**Why:** Applications should not have to restart every time a device changes radio attachment.

**When:** Use mobility-aware networks for moving users, fast roaming for managed WLANs, and application reconnection/session recovery as a fallback.

**Trade-off / alternative:** Anchoring can introduce path stretch; handover can lose packets and cause transient interruption. Mobility support is not zero downtime.

**Worked example:** A phone moving to another cell may keep its session while the core updates the user-plane path to the new gNB.

## 7.6 Bluetooth, satellites and IoT

Bluetooth Low Energy supports low-power short-range communication with advertising and connection events. Satellite access provides coverage where terrestrial infrastructure is difficult; LEO reduces propagation distance compared with GEO but needs moving-satellite tracking and handover. IoT networks often optimize energy, payload size, range and maintenance rather than peak bandwidth; LPWAN technologies can trade data rate for long range and battery life.

**Why:** Different devices have radically different energy, mobility, coverage and bandwidth requirements.

**When:** Use BLE for nearby sensors/peripherals, satellite for remote coverage, low-power wide-area links for sparse telemetry, and Wi-Fi for high-rate local devices.

**Trade-off / alternative:** A long-range low-power link may be unsuitable for video; satellite latency depends on geometry, gateways, routing and load, not altitude alone.

**Worked example:** A temperature sensor sending 20 bytes every minute benefits more from sleep scheduling than from gigabit bandwidth.

## Programming lab

Compare a maximum-rate scheduler with a simple proportional-fair metric. This is a model of scheduling choice, not a 5G implementation.
```python
from math import log2
def capacity(bandwidth_hz,snr_db):
    return bandwidth_hz*log2(1+10**(snr_db/10))

assert 69e6 < capacity(20e6,10) < 70e6
rates = [100,20]
average = [100,2]
print("max-rate:", max(range(2),key=lambda i:rates[i]))
print("proportional-fair:",
      max(range(2),key=lambda i:rates[i]/average[i]))
# max-rate selects 0; proportional-fair selects 1
```
Simulate 100 slots with a smoothed average service rate per user (including zero service in unscheduled slots). Compare total throughput and each user's share.

## Exam practice

1. Why does raising modulation order require better SINR? **Answer:** symbol decision regions become closer for fixed power.
2. Why can CSMA sensing miss hidden-terminal interference? **Answer:** transmitters may not hear one another but their signals overlap at the receiver.
3. AMF versus UPF? **Answer:** AMF is control-plane access/mobility management; UPF forwards user traffic.
4. Why is GEO satellite RTT usually much larger than terrestrial access? **Answer:** propagation distance is much greater.

## Further reading

[3GPP specifications](https://www.3gpp.org/specifications-technologies/specifications-by-series) · [IEEE 802.11 working group](https://www.ieee802.org/11/) · [Bluetooth specifications](https://www.bluetooth.com/specifications/specs/) · [QUIC RFC 9000](https://www.rfc-editor.org/rfc/rfc9000)
