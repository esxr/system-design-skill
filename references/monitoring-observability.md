# Monitoring, Logging & Observability Reference

## Core Question

"How do we know the system is healthy—and how do we debug it when it isn't?"

## Three Pillars

| Pillar | Question | Data Type | Examples |
|--------|----------|-----------|----------|
| **Metrics** | Is something wrong? | Numeric time-series, aggregated | Request rate, latency, error rate, CPU |
| **Logs** | What exactly happened? | Discrete events, high cardinality | Errors, warnings, business events |
| **Traces** | Where did the request go? | Request-level, cross-service | Distributed traces, span timings |

**Phrase**: "Metrics tell you something is wrong, logs tell you what, traces tell you where."

## Observability

**Definition**: A system is observable if you can understand its internal state from its outputs.

**Observability = Metrics + Logs + Traces**

Not a tool—a design principle.

## The Golden Signals (Critical)

| Signal | What It Measures |
|--------|------------------|
| **Latency** | How long requests take |
| **Traffic** | Requests per second |
| **Errors** | Failure rate |
| **Saturation** | Resource usage (how "full" the system is) |

**Phrase**: "If you monitor nothing else, monitor these."

## Metrics Best Practices

### What to Measure

**Infrastructure**: CPU, memory, disk I/O, network

**Application**:
- QPS (queries per second)
- P95/P99 latency (not just averages!)
- Error rate (4xx, 5xx)
- Cache hit ratio
- Queue depth

**Signal**: "Track tail latency, not just averages."

### Latency Percentiles

| Percentile | Meaning |
|------------|---------|
| P50 (median) | Half of requests faster |
| P95 | 95% of requests faster |
| P99 | 99% of requests faster |

**P99 often reveals problems hidden by averages.**

## Logging Best Practices

### Structured Logging

**Bad**:
```
"User failed"
```

**Good**:
```json
{
  "user_id": "123",
  "error": "timeout",
  "service": "checkout",
  "trace_id": "abc123"
}
```

### Log Levels

| Level | Use |
|-------|-----|
| DEBUG | Development only |
| INFO | Normal operations |
| WARN | Potential issues |
| ERROR | Failures |
| FATAL | System cannot continue |

**Avoid logging everything—hurts performance and signal quality.**

## Distributed Tracing

**Problem**: One request touches API Gateway → Auth → Cache → DB → Payment. Where's the latency?

**Solution**: Each request has trace ID; each service adds spans; end-to-end timeline.

**Tools**: Jaeger, Zipkin, OpenTelemetry

## Alerting

### Bad Alerting

- Alert on every error
- Pager fatigue
- Alerts ignored

### Good Alerting

- Alert on user impact
- Error budget burn rate
- Sustained failures (not single events)

**Phrase**: "Alerts should wake humans only when action is required."

## SLIs, SLOs & SLAs

| Term | Meaning | Example |
|------|---------|---------|
| **SLI** (Indicator) | Metric | Request success rate |
| **SLO** (Objective) | Target | 99.9% success |
| **SLA** (Agreement) | Contract | Refund if below 99.5% |

**Used for**: Driving alerting, making trade-offs, deciding deployment safety.

## Debugging Flow

When something breaks:
1. **Dashboards (metrics)**: What's the impact?
2. **Identify services**: Which are affected?
3. **Traces**: Where's the bottleneck?
4. **Logs**: What's the root cause?
5. **Mitigate**: Rollback, disable feature, scale

**Shows operational maturity.**

## Analysis Questions

1. **What's measured?** Coverage of golden signals
2. **How is latency tracked?** Averages vs percentiles
3. **Distributed tracing?** Cross-service visibility
4. **Alert strategy?** Impact-based or noise?
5. **SLOs defined?** Clear targets for reliability

## Common Gaps

- **Only logs, no metrics**: Can't see trends
- **Averages only**: P99 problems hidden
- **No distributed tracing**: Can't debug cross-service
- **Alert on raw metrics**: Alert fatigue
- **No SLOs**: No clear reliability targets
- **Treating observability as afterthought**: Designed in production

## Recommendations Pattern

> "Instrument with golden signals: latency (P95/P99), traffic, errors, saturation. Structured logging with correlation IDs. Distributed tracing via [OpenTelemetry/Jaeger]. Alert on SLO burn rate, not individual errors. SLO: [X]% availability, [Y]ms P99 latency."
