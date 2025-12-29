# Authentication & Authorization Reference

## Core Distinction

| Concept | Question | Examples |
|---------|----------|----------|
| **Authentication (AuthN)** | Who are you? | Username/password, OAuth, API key, token |
| **Authorization (AuthZ)** | What can you do? | Can user edit document? Is key allowed to call /admin? |

**Mixing these up is an interview red flag.**

## Authentication Approaches

### Session-Based (Classic)

```
Login → Server creates session → Session ID in cookie → Server looks up session
```

**Pros**: Easy to revoke, small tokens, strong control
**Cons**: Requires shared session store, harder to scale horizontally

**Scales with**: Redis session store (adds latency)

### Token-Based / JWT (Stateless)

```
Login → Server issues JWT → Client sends JWT → Server validates locally (no DB lookup)
```

**JWT structure**: Header + Payload (claims) + Signature

**Pros**: Stateless, scales well, no per-request DB lookup
**Cons**: Hard to revoke, token leakage risk, payload must stay small

**Trade-off phrase**: "JWT trades revocability for scalability."

### JWT Best Practices

- Short TTL (minutes to hours, not days)
- Refresh tokens for extended sessions
- Minimal payload (no sensitive data)
- HTTPS only
- Never store sensitive data in payload (it's signed, not encrypted)

### JWT Pitfalls

- Long expiration times
- Sensitive data in payload
- Assuming JWT = encryption

## OAuth 2.0 (Delegated Authorization)

**Problem solved**: "Allow third-party app to access my data without sharing password."

**Flow** (Authorization Code):
1. User authenticates with provider
2. Provider issues authorization code
3. App exchanges code for token

**Used by**: Google login, GitHub login, Stripe integrations

**Key distinction**: OAuth is authorization, not authentication. Authentication layered via OIDC.

**Phrase**: "OAuth allows scoped, revocable access."

## Authorization Models

### RBAC (Role-Based Access Control)

```
User → Role → Permissions
```

**Example**: Admin, Editor, Viewer roles

**Pros**: Simple, easy to reason about
**Cons**: Role explosion at scale, inflexible

**Common default choice.**

### ABAC (Attribute-Based Access Control)

```
Allow if: user.department == resource.department
```

**Pros**: Very flexible, fine-grained
**Cons**: Complex rules, hard to audit

**Used in enterprise systems.**

## Authorization Check Layers

| Layer | What to Check |
|-------|---------------|
| API Gateway | Basic auth, rate limits |
| Service layer | Business logic permissions |
| Database | Row-level security (when supported) |

**Best practice**: "Authorize at multiple layers for defense in depth."

## Distributed System Challenges

### Stateless Services

- JWT preferred (no session affinity)
- Token validation at edge

### Token Revocation

- Short TTL
- Revocation lists (check on critical operations)
- Rotate signing keys

### Service-to-Service Auth

- mTLS (mutual TLS)
- Signed service tokens
- IAM roles (cloud environments)

## Analysis Questions

1. **User-facing or API?** Sessions vs API keys/JWT
2. **Revocation requirements?** Immediate → sessions; eventual OK → JWT
3. **Third-party integration?** OAuth needed
4. **Authorization granularity?** RBAC sufficient or ABAC needed?
5. **Service-to-service?** mTLS, service tokens, IAM?

## Common Gaps

- **JWT everywhere without revocation strategy**: Can't invalidate compromised tokens
- **No token expiration**: Long-lived tokens are security risk
- **Authorization scattered**: Inconsistent enforcement
- **No service-to-service auth**: Internal APIs unprotected
- **Sensitive data in JWT payload**: Tokens are visible to client

## Recommendations Pattern

> "For user authentication, use JWT with [X hour] expiration and refresh tokens. Authorization via RBAC at service layer, enforced again at API gateway. Service-to-service via [mTLS/IAM roles]. Sensitive operations require [additional verification]."
