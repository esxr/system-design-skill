# CAP Theorem & Consistency Models Reference

## CAP Theorem

**In presence of a network partition, choose between Consistency and Availability.**

| Property | Meaning |
|----------|---------|
| **C** - Consistency | All clients see same data at same time |
| **A** - Availability | Every request gets non-error response (may be stale) |
| **P** - Partition Tolerance | System operates despite network failures |

**Key insight**: Partitions are inevitable. You choose between C and A *when* P happens.

## CP vs AP Systems

### CP (Consistency + Partition Tolerance)

**Behavior**: Reject requests during partition to ensure correctness

**Examples**: Traditional SQL, HBase, ZooKeeper

**Use when**: Correctness > uptime (money, inventory, identity)

**Phrase**: "Better to fail than be wrong."

### AP (Availability + Partition Tolerance)

**Behavior**: Always respond, data may be stale or conflicting

**Examples**: DynamoDB, Cassandra, DNS, caches

**Use when**: Uptime > strict correctness (feeds, likes, views)

**Phrase**: "Better to be eventually right than unavailable."

### CA Systems

Only exist in theory (single node) or with perfect network (doesn't exist).

## Consistency Models

| Model | Guarantee | Trade-off | Use Case |
|-------|-----------|-----------|----------|
| Strong | Read sees latest write | High latency, lower availability | Payments, locks |
| Eventual | Replicas converge if no new writes | Temporary inconsistency | Feeds, counters |
| Read-your-writes | User sees own updates immediately | Others may see delay | Social posts |
| Monotonic reads | Never see older value after seeing newer | Avoids "time travel" | User sessions |
| Causal | Related operations seen in order | Stronger than eventual | Comment threads |

## Analysis Questions

1. **What happens if data is briefly stale?** Determines consistency requirements
2. **Is user-facing latency critical?** Strong consistency adds latency
3. **What's the partition scenario?** Multi-region? Multi-AZ?
4. **Are there critical vs non-critical paths?** Different models per path

## Matching Business to Consistency

| Business Need | Model | Example |
|---------------|-------|---------|
| Financial transactions | Strong | Bank transfers |
| User-generated content | Eventual + read-your-writes | Social posts |
| Analytics/counters | Eventual | View counts, likes |
| Inventory with oversell protection | Strong | E-commerce checkout |
| Cached content | Eventual | News feeds |

## Common Gaps

- **Assuming single model fits all**: Different paths need different consistency
- **Ignoring partition scenarios**: "Our network doesn't fail"
- **Conflating ACID with CAP consistency**: They're different concepts
- **No read-your-writes**: User posts then doesn't see own content

## Common Misconceptions

- "This database is CP" → Only during a partition
- "We don't have partitions" → You do
- "Eventual consistency = random data" → It converges

## Recommendations Pattern

> "The system is AP during partitions. For most reads, allow eventual consistency. Guarantee read-your-writes for user-facing actions like [posting]. For critical paths like [payments], use strongly consistent storage."
