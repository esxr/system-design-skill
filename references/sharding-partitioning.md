# Sharding & Partitioning Reference

## Problem Solved

Single database node has limits (CPU, memory, disk, I/O). Sharding splits data across multiple machines for horizontal scaling of writes and storage.

## Sharding vs Replication

| Concept | Purpose |
|---------|---------|
| **Sharding** | Scale writes & storage |
| **Replication** | Improve availability & read throughput |

Most systems use both.

## Shard Key Selection (Critical Decision)

A good shard key must:
- Distribute data evenly
- Match query patterns
- Avoid hot spots
- Be immutable (ideally)

| Shard Key | Risk |
|-----------|------|
| Country | US shard overloaded, others underutilized |
| User ID (hashed) | Even distribution, predictable routing ✓ |
| Timestamp | Sequential writes to one shard |

**Phrase**: "The shard key determines the scalability of the system."

## Sharding Strategies

### Range-Based

```
user_id 1-100k   → shard A
user_id 100k-200k → shard B
```

**Pros**: Simple, supports range queries
**Cons**: Hot shards if access skewed, painful rebalancing

**Best for**: Time-based data (logs)

### Hash-Based (Most Common)

```
shard = hash(user_id) % N
```

**Pros**: Even distribution, simple
**Cons**: Range queries hard, adding shards reshuffles data

### Consistent Hashing

Keys and shards mapped to a ring. Keys go to nearest shard.

**Pros**: Minimal reshuffling on scale changes
**Cons**: More complex, harder range queries

**Used in**: Caches, Dynamo-style systems

## Hot Partitions

**Problem**: One shard receives disproportionate traffic (celebrity user, viral content, trending hashtag)

**Solutions**:
1. Better shard key design
2. Split hot keys across multiple shards
3. Add caching in front of hot shards
4. Read replicas for hot shards

## Cross-Shard Operations

### Cross-Shard Queries

```sql
SELECT * FROM orders WHERE amount > 1000
```

Requires fan-out to all shards + merge. **Expensive**.

**Design principle**: Structure data to minimize cross-shard queries.

### Cross-Shard Transactions

Requires Two-Phase Commit (2PC): slow, failure-prone, blocks resources.

**Best practice**: "Design to avoid cross-shard transactions."

## Rebalancing

**Triggers**: Add/remove shards, hot shard mitigation

**Challenges**: Data migration, downtime risk, consistency guarantees

**Techniques**:
- Virtual shards (many virtual → few physical)
- Consistent hashing
- Gradual migration

## Analysis Questions

1. **What's the primary access pattern?** Determines shard key
2. **Are there predictable hot spots?** Celebrity users, trending items
3. **Need range queries?** Limits hash-based sharding
4. **Cross-entity queries needed?** May need denormalization
5. **Growth rate?** Plan for rebalancing

## Common Gaps

- **Shard key without access patterns**: Technology-first decision
- **Ignoring hot partitions**: No monitoring or mitigation
- **Assuming shards never change**: No rebalancing plan
- **Cross-shard transaction dependency**: 2PC as critical path
- **Range queries on hash-sharded data**: Forces full fan-out

## Recommendations Pattern

> "Shard by [user_id/entity_id] using hash-based sharding for even distribution. Avoid cross-shard transactions by [denormalizing X]. Add replication per shard for availability. Monitor shard load and plan rebalancing for [growth scenario]."
