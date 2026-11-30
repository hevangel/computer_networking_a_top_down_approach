# 17. Bonus: 2G and 3G cellular networks and CDMA

**Historical coverage:** 7th → 8th (2G/3G); 8th → 9th (CDMA). This independent review extends the current curriculum with historical and still-useful concepts.

## Generations and radio sharing

2G systems such as GSM digitized voice and used time/frequency allocation; GPRS/EDGE added packet data. 3G systems such as UMTS/WCDMA increased packet-data capability. Circuit-switched voice and packet-data cores coexisted in many deployments.

**Why:** Mobile systems must allocate spectrum, identify subscribers and preserve service while users move.

**When:** Study legacy networks to understand cellular evolution and compatibility constraints. Actual service availability depends on regional operators.

## Code division

Direct-sequence CDMA spreads symbols with chip sequences. In an ideal synchronized model, orthogonal sequences have zero cross-correlation, letting a receiver recover a desired symbol by correlation. Real channels introduce timing offsets, multipath and near-far effects; power control helps avoid stronger transmitters overwhelming weaker ones.

**Trade-off:** CDMA allows simultaneous use of a shared frequency band but requires careful interference management. OFDMA assigns orthogonal subcarrier/time resources and facilitates frequency-selective scheduling.

## Executable example

```python
a=[1,1,-1,-1]
b=[1,-1,1,-1]
assert sum(x*y for x,y in zip(a,b))==0
signal=[x-y for x,y in zip(a,b)]
assert sum(x*y for x,y in zip(signal,a))/4==1
assert sum(x*y for x,y in zip(signal,b))/4==-1
```

## Exam practice

What does orthogonality buy in ideal CDMA? **Answer:** separation by correlation. Why power control? **Answer:** mitigate near-far interference.

## Edition history: why it was removed, and what replaced it

2G/3G coverage was retired in the eighth edition; CDMA coverage in the ninth. 4G LTE and 5G NR became primary cellular teaching subjects, emphasizing packet cores and OFDM-based radio interfaces. Retired textbook coverage does not establish universal network shutdown. See [3GPP specifications](https://www.3gpp.org/specifications-technologies/specifications-by-series).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
