# 9. Bonus: Web caches and proxy networks

**Historical coverage:** 8th → 9th. This independent review extends the current curriculum with historical and still-useful concepts.

## The problem: repeated retrieval

A cache stores a reusable representation near consumers. A forward proxy serves clients; a reverse proxy sits in front of origins. A cache key normally includes method and URI and can vary by selected request headers. A shared cache must respect authorization, privacy and Vary rules.

**Why:** Repeated retrieval consumes bandwidth and adds origin load and round-trip delay.

**When:** Cache public static resources, versioned assets and explicitly cacheable responses. Never assume authenticated user-specific responses can be shared.

## Freshness and validation

Freshness is the period during which a stored response can be reused without revalidation. Cache-Control max-age specifies a lifetime; no-cache requires validation before reuse, while no-store generally prohibits storage. An ETag allows If-None-Match validation: a matching representation may produce 304 without a response body. A stale entry is not necessarily incorrect, but its reuse is governed by cache directives.

**Worked example:** If 80% of requests hit a cache with 10 ms response time and the others take 150 ms, mean response time is 38 ms (ignoring queuing).

## Executable example

```python
def expected_latency(hit, local, origin):
    return hit*local+(1-hit)*origin
assert abs(expected_latency(.8,10,150)-38.0) < 1e-9
print(expected_latency(.8,10,150))
```

## Exam practice

Why is no-cache different from no-store? **Answer:** revalidation versus storage prohibition. Why can a CDN cache hit still incur latency? **Answer:** network and cache processing still take time.

## Edition history: why it was removed, and what replaced it

The authors’ retirement index lists web caching for the eighth-to-ninth transition, but Pearson’s ninth-edition contents still lists section 2.2.5, Web Caching. Treat this as a conflicting record or a reduction in coverage, not proof that all caching coverage disappeared. The authors cite keeping the text modern and bounded in size, not a specific claim that caches are obsolete. CDN edge caches, browser caches, reverse proxies and modern HTTP cache controls continue the same design; they do not replace caching itself. HTTP/2 and HTTP/3 change transport efficiency, not the need for caches. See [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
