# Caching Reference

## Problem Solved

Reduce latency and database load by serving frequently-accessed data from fast storage (memory).

**Latency comparison**: Memory ~1ms, Database 10-100ms, Remote service 100+ms

## Cache Locations

| Location | Examples | Pros | Cons |
|----------|----------|------|------|
| Client-side | Browser, mobile app | Zero server load | Hard to invalidate |
| CDN/Edge | CloudFront, Cloudflare | Static assets, global reach | Limited to static content |
| Application | Redis, Memcached | Most flexible, interview focus | Invalidation complexity |

## Caching Strategies

### Cache-Aside (Lazy Loading) — Most Common

```
Read: App → Cache (miss) → DB → Cache → Response
Write: App → DB (then invalidate cache)
```

**Pros**: Cache only what's needed, simple
**Cons**: Cache miss penalty, stale data risk

### Write-Through

```
Write: App → Cache → DB (synchronous)
```

**Pros**: Cache always consistent
**Cons**: Higher write latency, caches rarely-read data

### Write-Back (Write-Behind)

```
Write: App → Cache (async) → DB
```

**Pros**: Very fast writes
**Cons**: Data loss risk, complex recovery

## Eviction Policies

| Policy | Evicts | Best For |
|--------|--------|----------|
| LRU | Least recently accessed | General purpose (default choice) |
| LFU | Least frequently used | When frequency matters more than recency |
| TTL | Expired keys | Time-sensitive data, natural cleanup |

## Critical Problems

### Cache Invalidation

- **TTL-based**: Simple, eventual consistency
- **Write-based**: Delete/update cache on writes
- **Event-based**: Publish events, consumers invalidate

### Cache Stampede

Many concurrent requests for same missing key → DB overload

**Solutions**:
1. Request coalescing (single flight): One request fetches, others wait
2. Locking: Acquire short-lived lock on miss
3. Stale-while-revalidate: Serve stale briefly, refresh async

### Hot Keys

Single cache node overloaded by popular keys (celebrity profile, trending content)

**Solutions**:
1. Key sharding: Same data under multiple keys
2. Local in-process cache
3. Replicate hot keys

## Analysis Questions

1. **What's the read/write ratio?** High reads → cache is high impact
2. **What consistency is acceptable?** Strong → write-through; Eventual → cache-aside
3. **What's the working set size?** Must fit in cache memory
4. **Are there predictable hot keys?** Plan for hot key mitigation

## Common Gaps

- **No invalidation strategy**: "Just add Redis" without freshness plan
- **No TTL**: Data never expires
- **No stampede protection**: Popular key expiry causes outages
- **Cache capacity ignored**: Working set exceeds cache size

## Recommendations Pattern

> "Implement cache-aside with Redis, LRU eviction, and [X minute] TTL. Invalidate on writes to [entity]. For hot keys like [example], add request coalescing. Monitor cache hit ratio (target >90%)."
