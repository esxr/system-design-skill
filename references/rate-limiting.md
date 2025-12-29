# Rate Limiting & Throttling Reference

## Problem Solved

- One user/service can overwhelm the system
- Traffic spikes cascade into outages
- Abuse (bots, scraping, DDoS-like behavior)

**Rate limiting** = hard limit, reject excess (HTTP 429)
**Throttling** = slow down excess requests

## Where to Apply

| Layer | Examples |
|-------|----------|
| API Gateway | Most common, earliest protection |
| Load balancer | Basic limits |
| Application layer | Business logic limits |
| Per-service | Internal API protection |

**Common dimensions**: Per user, per IP, per API key, per endpoint

**Principle**: "Apply rate limiting as early as possible, ideally at the edge."

## Algorithms

### Fixed Window Counter

Count requests in fixed time window (e.g., 100/minute).

**Problem**: Burst at window boundaries (200 requests across 2 seconds spanning minute boundary).

**Usually rejected unless improved.**

### Sliding Window Log

Store timestamp of each request, count requests in last N seconds.

**Pros**: Very accurate
**Cons**: High memory & CPU

**Rarely used at scale.**

### Sliding Window Counter

Approximation using weighted average of two windows.

**Better than fixed window, more efficient than log.**

### Leaky Bucket

Bucket leaks at constant rate; requests queue up; excess dropped.

**Pros**: Predictable output rate
**Cons**: Bursts delayed or dropped

**Good for smoothing writes.**

### Token Bucket (Recommended Default)

- Tokens added at constant rate
- Each request consumes one token
- Bucket has max capacity

**Key behavior**: Allows short bursts, enforces long-term rate.

**Example**: Rate 10/sec, capacity 20 → user can burst 20, then limited to 10/sec.

**Used by**: AWS, Stripe, Google APIs

## Distributed Rate Limiting

Single-server counters fail with multiple app instances.

### Centralized Store (Most Common)

Redis/Memcached with atomic increments + TTL.

**Pros**: Simple, consistent
**Cons**: Redis can become bottleneck

### Local + Global Hybrid

Local counters for speed, periodic sync to central store.

**Trade-off**: Slight inaccuracies, much better performance

**Phrase**: "Perfect accuracy is less important than system stability."

## Handling Limit Exceeded

**Response**: HTTP 429 (Too Many Requests) with `Retry-After` header

**Optional graceful behaviors**:
- Queue requests (if acceptable delay)
- Degrade functionality (serve cached/partial)
- Return cached responses

## Rate Limit Dimensions

| Dimension | Example |
|-----------|---------|
| User/API key | 1000 req/hour per user |
| IP address | 100 req/min per IP |
| Endpoint | 10 req/min for `/expensive-operation` |
| Tier-based | Free: 100/hour, Pro: 10000/hour |

## Analysis Questions

1. **What needs protection?** APIs, databases, downstream services
2. **Fair usage or abuse prevention?** Determines strictness
3. **Tiered access needed?** Different limits per user type
4. **Distributed deployment?** Need centralized or hybrid approach
5. **Burst tolerance?** Token bucket vs leaky bucket

## Common Gaps

- **Only fixed window**: Boundary burst problem
- **Single-node counters**: Doesn't work with multiple instances
- **No graceful handling**: Hard failures instead of degradation
- **Limits too late in pipeline**: Damage done before rejection
- **No Retry-After header**: Clients retry immediately, making it worse

## Recommendations Pattern

> "Use token bucket algorithm at API gateway with Redis-backed counters. [X] requests/[time] per [API key/user]. On limit breach, return HTTP 429 with Retry-After. Tier limits: Free [X], Pro [Y]. Monitor for abuse patterns and adjust."
