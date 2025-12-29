# Fault Tolerance, Resilience & Reliability Patterns Reference

## Definitions

| Term | Meaning |
|------|---------|
| **Fault Tolerance** | Continue operating when components fail |
| **Resilience** | Recover quickly from failures |
| **Reliability** | Work correctly over time (measured: availability %, MTTR) |

**Phrase**: "Fault tolerance handles failures, resilience recovers from them, reliability measures long-term correctness."

## Fundamental Assumption

**Failures are normal, not exceptional.**

Types: Network timeouts, partial responses, slow dependencies, crashed processes, bad deploys.

**If your design assumes "this won't fail" → it's incomplete.**

## Pattern 1: Timeouts (Most Important)

Without timeouts: threads block → queues back up → system collapses.

**Rule**: Every network call must have a timeout.

**Best practices**:
- Shorter than upstream SLA
- Different timeouts per dependency
- Fail fast

## Pattern 2: Retries (Helpful but Dangerous)

### Naive Retry (Bad)

Immediate retry, many times → thundering herd, cascading failures.

### Exponential Backoff (Good)

```
Retry after: 100ms → 200ms → 400ms → 800ms + jitter
```

**Phrase**: "Retries must use exponential backoff with jitter."

### When NOT to Retry

- Non-idempotent operations
- Client errors (4xx)
- Timeouts caused by overload (makes it worse)

## Pattern 3: Circuit Breaker (Critical)

**Problem**: Retrying failed downstream endlessly makes things worse.

**States**:
- **Closed**: Normal operation
- **Open**: Fail fast (don't call downstream)
- **Half-open**: Test if recovered

**Trigger**: Failure rate exceeds threshold → circuit opens

**Benefits**:
- Prevents cascading failures
- Gives downstream time to recover
- Reduces latency during outages

**Phrase**: "Add circuit breaker around unstable dependencies."

## Pattern 4: Bulkhead

**Analogy**: Ships have compartments so one leak doesn't sink the ship.

**In systems**: Isolate resources (thread pools, connection pools, queues).

**Example**: Search traffic can't starve checkout.

**Strong senior-level signal.**

## Pattern 5: Graceful Degradation

**Principle**: Better to return partial functionality than nothing.

**Examples**:
- Show cached data when DB slow
- Disable recommendations, keep core features
- Reduce image quality
- Read-only mode

**Note**: "Social media feeds degrade well; payments don't."

## Pattern 6: Failover & Redundancy

**Redundancy**: Multiple servers, replicas, AZs, regions

**Failover**: Automatic promotion, health-check routing, DNS reroute

**Must-say**: "Failover should be automatic and fast."

## Failure Handling Matrix

| Failure Type | Pattern |
|--------------|---------|
| Transient (network glitch) | Retry with backoff |
| Slow dependency | Timeout + circuit breaker |
| Overloaded service | Circuit breaker + shed load |
| Component crash | Failover to replica |
| Partial failure | Graceful degradation |

## Analysis Questions

1. **What are external dependencies?** Each needs timeout + retry strategy
2. **What's critical vs non-critical?** Determines degradation paths
3. **Failure isolation?** Can one service take down others?
4. **Recovery automation?** Manual vs automatic failover
5. **Tested failure scenarios?** Chaos engineering?

## Common Gaps

- **No timeouts**: Blocking forever on slow dependencies
- **Blind retries**: No backoff, no jitter, no limits
- **No circuit breakers**: Cascading failures
- **No isolation**: One service affects all others
- **No degradation paths**: All-or-nothing responses
- **Untested failover**: Recovery only tested in production incidents

## Recommendations Pattern

> "Add timeouts on all external calls ([X]ms default). Retries with exponential backoff + jitter for transient failures. Circuit breakers around [unstable dependencies]. Bulkhead isolation between [critical path] and [non-critical]. Graceful degradation: if [service] fails, [fallback behavior]."
