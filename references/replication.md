# Replication & Fault Tolerance Reference

## Problem Solved

Machines fail. Replication copies data across nodes for:
- **Availability**: System stays up
- **Durability**: Data survives failures
- **Read scalability**: Distribute read load

## Basic Model: Leader-Follower

```
Client → Leader → Followers (replicas)
```

- One leader handles writes
- Followers replicate data
- Reads may go to leader or replicas

**Most common pattern.**

## Replication Strategies

### Synchronous

Write succeeds only after replicas confirm.

**Pros**: Strong consistency, no data loss
**Cons**: High latency, lower availability

**Use when**: Correctness critical (banking)

### Asynchronous (Most Common)

Leader responds immediately, replicas catch up later.

**Pros**: Low latency, high throughput
**Cons**: Replica lag, possible data loss on leader failure

**Use when**: Scale matters more than perfect consistency

### Semi-Synchronous

Wait for at least one replica, then respond.

**Trade-off**: Balance between latency and safety

## Replica Lag

**Problem**: Delay between leader write and replica update causes stale reads.

**Impact**: User writes data, reads from replica, doesn't see update.

**Solutions**:
- Route read-your-writes to leader
- Select replicas by freshness
- Accept eventual consistency for non-critical reads

## Read Scaling Pattern

```
Writes → Leader
Reads → Replicas (with lag tolerance)
```

**Mitigations for stale reads**:
- Read-your-writes consistency
- Cache in front of replicas
- Replica freshness tracking

## Failover & Leader Election

When leader fails:
1. Detect failure (health checks)
2. Elect new leader (ZooKeeper, etcd, Raft, Paxos)
3. Redirect writes to new leader

**Critical**: Avoid split-brain (two leaders accepting writes).

## Split-Brain Problem

**What**: Two nodes believe they're leader, both accept writes.

**Danger**: Data divergence, inconsistent state.

**Solutions**:
- Quorum-based voting (majority decides)
- Fencing tokens
- External coordination service

## Multi-Leader Replication

Multiple leaders accept writes, replicate between them.

**Pros**: High availability, geo-distributed writes
**Cons**: Write conflicts, complex resolution

**Used in**: Multi-region systems, offline-first apps

### Conflict Resolution

When two leaders write conflicting data:
- Last-write-wins (timestamps)
- Version vectors
- Application-level merge logic
- CRDTs (conflict-free replicated data types)

**Note**: "Conflict resolution is usually pushed to the application."

## Analysis Questions

1. **What's acceptable data loss window?** Sync vs async decision
2. **Multi-region required?** May need multi-leader
3. **Read/write ratio?** High reads → more replicas
4. **What if leader fails?** Failover mechanism?
5. **Stale reads acceptable where?** Determines read routing

## Common Gaps

- **Ignoring replica lag**: Assuming replicas always current
- **No leader election mechanism**: Manual failover
- **No split-brain prevention**: Risk of data divergence
- **Async without durability awareness**: Assuming no data loss
- **No failover testing**: Untested recovery paths

## Recommendations Pattern

> "Use leader-follower replication with async replication for low latency. Route reads to replicas, but read-your-writes goes to leader. Leader election via [ZooKeeper/Raft] with quorum to prevent split-brain. Acceptable replica lag: [X seconds]."
