# Load Balancing Reference

## Problem Solved

Distribute requests across servers to increase throughput, reduce latency, and improve fault tolerance.

## Key Decisions

### L4 vs L7

| Layer | Works At | Routes By | Use When |
|-------|----------|-----------|----------|
| L4 | TCP/UDP | IP + port | Database connections, raw performance |
| L7 | HTTP | URL, headers, cookies | API routing, A/B testing, canary |

### Algorithm Selection

| Algorithm | How It Works | Best For | Watch Out |
|-----------|--------------|----------|-----------|
| Round Robin | Rotate through servers | Homogeneous servers, simple setup | Ignores server load |
| Weighted Round Robin | More traffic to higher-weight servers | Mixed instance types | Manual weight tuning |
| Least Connections | Route to server with fewest connections | Long-lived connections (WebSockets) | Connection count ≠ actual load |
| Hash-based | `hash(key) % N` → server | Session affinity, cache locality | Adding servers reshuffles all clients |
| Consistent Hashing | Hash ring, minimal reshuffling | CDNs, distributed caches | More complex, still no range queries |

## Analysis Questions

1. **Are servers homogeneous?** If no → weighted algorithms or least connections
2. **Need session affinity?** If yes → hash-based or sticky sessions (prefer external session store)
3. **Long-lived connections?** If yes → least connections
4. **Cache locality important?** If yes → consistent hashing

## Common Gaps

- **LB as SPOF**: Single load balancer with no redundancy
- **No health checks**: Dead servers still receive traffic
- **Wrong algorithm**: Round robin with heterogeneous servers
- **Ignoring session state**: Sticky sessions without failover plan

## Recommendations Pattern

> "Use L7 load balancing with [algorithm] because [access pattern]. Ensure LB redundancy via [active-passive/DNS failover]. Externalize session state to [Redis/DB] to enable horizontal scaling."
