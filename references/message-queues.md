# Message Queues & Event-Driven Systems Reference

## Problem Solved

Synchronous systems don't scale when:
- Traffic spikes
- Downstream services are slow/unavailable
- Tasks are long-running

**Bad pattern** (synchronous chain):
```
API → DB → Email → Analytics
```
Any step fails → request fails.

**Solution**: Accept work quickly, process later.

## Basic Architecture

```
Producer → Queue/Broker → Consumer(s)
```

Producers and consumers are decoupled—they don't need to know about each other.

## Queues vs Streams

### Traditional Message Queues

**Examples**: SQS, RabbitMQ

- Messages consumed once
- Removed after processing
- Order per queue

**Best for**: Background jobs, emails, image processing

### Event Streams

**Examples**: Kafka, Pulsar

- Messages retained for time period
- Multiple consumers can replay
- Partitioned for scale

**Best for**: Event sourcing, analytics, activity feeds

## Delivery Guarantees (Critical)

| Guarantee | Meaning | Trade-off |
|-----------|---------|-----------|
| At-most-once | May lose messages, never duplicate | Rarely acceptable |
| **At-least-once** | Delivered 1+ times, duplicates possible | Most common, requires idempotency |
| Exactly-once | Delivered exactly once | Very hard, requires heavy coordination |

**Key phrase**: "Exactly-once is often simulated with idempotency."

## Consumer Idempotency

Since at-least-once means duplicates, consumers must handle reprocessing safely.

**Techniques**:
- Idempotency keys (track processed message IDs)
- Upserts instead of inserts
- Conditional writes

## Consumer Groups & Parallelism

Messages partitioned; each partition → one consumer in group.

```
Topic (P1 P2 P3)
      ↓  ↓  ↓
Consumers (C1 C2 C3)
```

**Benefits**: Parallel processing, order preserved per partition

## Ordering Guarantees

**Global ordering is expensive.** Most systems guarantee order per key/partition.

**Design**: Partition by entity (order_id, user_id) to maintain order where it matters.

**Phrase**: "We only guarantee ordering where it matters."

## Backpressure

**Problem**: Consumers slower than producers → unbounded queue growth.

**Solutions**:
- Bounded queues
- Rate limit producers
- Auto-scale consumers
- Dead-letter queues for overflow

## Dead-Letter Queues (DLQ)

Messages that repeatedly fail processing go to DLQ for inspection.

**Benefits**:
- Prevents stuck pipelines
- Enables debugging
- Isolates poison messages

## Retry Strategies

| Strategy | When |
|----------|------|
| Immediate retry | Transient failures |
| Exponential backoff | Downstream recovery |
| Retry count limits | Prevent infinite loops |

**Always combine with idempotency.**

## Analysis Questions

1. **What operations can be async?** Non-user-facing, eventual OK
2. **What's acceptable processing delay?** Seconds, minutes, hours?
3. **Ordering requirements?** Per-entity or global?
4. **Failure impact?** Critical vs lossy operations
5. **Throughput requirements?** Queue vs stream choice

## Common Gaps

- **Synchronous where async works**: Blocking on non-critical paths
- **Missing idempotency**: Duplicates cause issues
- **No retry or DLQ**: Failed messages lost or stuck
- **Assuming exactly-once**: No duplicate handling
- **No backpressure handling**: Queue grows unbounded
- **Global ordering assumption**: Expensive and often unnecessary

## Recommendations Pattern

> "Use event-driven architecture with [Kafka/SQS] for [async operations]. At-least-once delivery with idempotent consumers using [idempotency key strategy]. Partition by [entity_id] for ordering. DLQ for failed messages after [N] retries with exponential backoff."
