# 21. Bonus: Network management: the former standalone chapter

**Historical coverage:** 6th → 7th (merged); 8th → 9th (streamlined). This independent review extends the current curriculum with historical and still-useful concepts.

## Management architecture

A manager collects operational state from agents, using a structured management information base (MIB). SNMP operations read or modify managed variables; traps and informs report events. SNMPv3 supports authenticated and private messages. Polling counters gives historical rate estimates but can miss transient spikes.

**Why:** Networks require observation and configuration independent of forwarding decisions.

**When:** Monitor devices, track capacity, detect faults and audit configuration. SNMP is particularly useful for existing equipment.

## From variables to models

NETCONF manages structured configurations using defined datastores and operations; YANG describes schema and constraints. Streaming telemetry publishes state without frequent polling. A desired-state controller can compare actual with expected configuration and reconcile drift.

**Trade-off:** Model-based tools need compatible schemas and management access; streaming may produce high data volumes. Counters and configuration validity do not establish network-wide correctness.

## Executable example

```python
def rate(old,new,dt,width=32):
    # Assumes at most one wrap and no device reset.
    return ((new-old) % (1<<width))*8/dt
assert rate(100,600,2)==2000
assert rate((1<<32)-10,10,2)==80
```

## Exam practice

How can a counter reset mislead a rate calculation? **Answer:** it can look like a wrap or huge traffic increase. Why use a data model? **Answer:** schema validation and consistent automation.

## Edition history: why it was removed, and what replaced it

The sixth edition's separate management chapter was folded into chapter 5 in the seventh; the ninth further streamlines SNMP coverage. This is consolidation, not wholesale retirement. NETCONF/YANG, telemetry, automation and SDN complement or replace individual older workflows. See the authors' [older slide index](https://gaia.cs.umass.edu/kurose_ross/ppt-old.php) and [ninth-edition changes](https://www-net.cs.umass.edu/kurose_ross/ninth.php), [RFC 3411](https://www.rfc-editor.org/rfc/rfc3411), [RFC 6241](https://www.rfc-editor.org/rfc/rfc6241).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
