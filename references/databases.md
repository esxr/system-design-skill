# Databases & Data Modeling Reference

## Core Principle

**Access patterns determine database design**, not the other way around.

## SQL vs NoSQL Decision

### SQL (Relational)

**Examples**: PostgreSQL, MySQL, Oracle

**Choose when**:
- Strong consistency required (ACID)
- Complex transactions
- Data relationships with joins
- Well-defined, stable schema

**Best for**: Payments, orders, inventory, user accounts

**Signal**: "I need strong consistency and transactions."

### NoSQL Types

| Type | Examples | Best For |
|------|----------|----------|
| Key-value | Redis, DynamoDB | Sessions, caches, simple lookups |
| Document | MongoDB | Flexible schemas, nested data |
| Column-family | Cassandra | Time-series, write-heavy |
| Graph | Neo4j | Relationship-heavy queries |

**Choose when**:
- Massive scale required
- Simple access patterns
- Flexible/evolving schema
- High throughput over consistency

**Best for**: Feeds, events, analytics, logs

**Signal**: "Access pattern is simple and scale is massive."

## Data Modeling

### Normalized (SQL-style)

```sql
Users(id, name, email)
Profiles(user_id, bio, avatar)
```

**Pros**: Clean schema, no duplication
**Cons**: Requires joins, slower at scale

### Denormalized (NoSQL-style)

```json
{
  "user_id": "123",
  "name": "Alice",
  "email": "alice@example.com",
  "bio": "...",
  "avatar": "..."
}
```

**Pros**: Single read, fast
**Cons**: Data duplication, harder updates

**Trade-off**: "We trade storage for read performance."

## Read-Heavy vs Write-Heavy

| Pattern | Strategy |
|---------|----------|
| Read-heavy | Cache aggressively, denormalize, read replicas, eventual consistency OK |
| Write-heavy | Append-only writes, sequential I/O, partition by time/key |

## Indexing

### Index Types

| Type | Use Case | Trade-off |
|------|----------|-----------|
| B-Tree | Range queries, sorting, equality | Faster reads, slower writes |
| Hash | O(1) lookups | No range queries |
| Composite | Multi-column queries | Order matters: (A, B) supports A, not B alone |

### Index Costs

- Speed up reads
- Slow down writes
- Consume storage
- Require maintenance

**Rule**: Index only for critical query paths.

## Analysis Questions

1. **What are the primary access patterns?** Determines model shape
2. **Read/write ratio?** Informs normalization vs denormalization
3. **Consistency requirements?** SQL for strong, NoSQL for eventual
4. **Expected data volume?** Influences scaling strategy
5. **Query complexity?** Joins needed → SQL; Simple lookups → NoSQL

## Common Gaps

- **Choosing DB before access patterns**: Technology-first instead of requirements-first
- **Over-normalizing in NoSQL**: Trying to do joins in application code
- **Missing indexes on critical queries**: Full table scans
- **Wrong indexes**: Composite index order doesn't match query pattern
- **Assuming joins are cheap**: They're expensive at scale

## Recommendations Pattern

> "Given [read/write pattern], use [SQL/NoSQL type] with data partitioned by [key]. Add indexes on [critical query fields]. For [specific access pattern], denormalize [data] to enable single-read retrieval."
