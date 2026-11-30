# 16. Bonus: Quality of service, IntServ, DiffServ and RSVP

**Historical coverage:** 5th → 6th. This independent review extends the current curriculum with historical and still-useful concepts.

## Admission and scheduling

Best effort offers no strict delay or bandwidth guarantee. A token bucket allows bursts up to bucket capacity while limiting long-run rate; policing drops or marks nonconforming traffic, while shaping delays it. Scheduling determines service order. Guarantees require sufficient resources and appropriate assumptions about arrivals.

**Why:** Real-time applications can miss deadlines despite correct eventual delivery.

**When:** Managed networks carrying voice, industrial or latency-sensitive traffic. Prioritize carefully and bound high-priority traffic to avoid starvation.

## Per-flow versus aggregate policy

Integrated Services (IntServ) defines per-flow service models, with RSVP signaling resource reservations along paths. RSVP is receiver-oriented and maintains soft state refreshed periodically. Differentiated Services (DiffServ) marks packets with DSCP values and applies per-hop behaviors to traffic aggregates, avoiding per-flow state in every core router. Neither provides universal Internet-wide guarantees merely by setting a header field.

**Trade-off:** Per-flow reservation offers finer guarantees but higher state/signaling cost; aggregate treatment scales better but depends on provisioning and domain policies.

## Executable example

```python
# Token bucket in discrete slots, measured in bytes.
capacity, refill, tokens=1000,200,1000
accepted=[]
for size in [800,500,200,400]:
    tokens=min(capacity,tokens+refill)
    ok=size<=tokens
    accepted.append(ok)
    if ok: tokens-=size
assert accepted==[True,False,True,True]
```

## Exam practice

Why is strict priority risky? **Answer:** sustained high-priority traffic can starve lower classes. Does a DSCP mark reserve bandwidth? **Answer:** no; behavior depends on network policy.

## Edition history: why it was removed, and what replaced it

The fifth-edition QoS, IntServ, DiffServ and RSVP treatment was retired in the sixth edition. Modern deployments frequently use class-based queues, overprovisioning, active queue management, ECN, SDN policy and application adaptation. DiffServ and RSVP-related signaling remain useful; no one technology replaced all QoS mechanisms. See [RFC 1633](https://www.rfc-editor.org/rfc/rfc1633), [RFC 2205](https://www.rfc-editor.org/rfc/rfc2205), [RFC 2475](https://www.rfc-editor.org/rfc/rfc2475).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
