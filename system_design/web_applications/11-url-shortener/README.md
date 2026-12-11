# 11. URL shortener

**Reference pattern:** create short links, redirect visitors, and provide basic analytics.

## Requirements and targets
- Authenticated or anonymous user creates a short code for a validated destination, optionally with expiry/custom alias.
- Redirect reads dominate writes. Redirect service should be highly available; analytics may be delayed.

## High-level architecture
```mermaid
flowchart LR
  C[Browser / client] --> E[Edge + abuse controls]
  E --> R[Redirect service]
  R --> K[Cache]
  R --> D[(Code mapping DB)]
  R --> Q[Click event queue]
  Q --> A[Analytics workers]
  U[Web dashboard] --> M[Management API]
  M --> D
```

## Interfaces and data
- `POST /links` -> code, destination, expiry; `GET /{code}` -> redirect; `GET /links/{id}/stats?cursor=`.
- Mapping has code, destination, owner, created/expiry times, status, and policy result. Analytics events are separate and may be sampled/aggregated.
- Use base62/random collision-checked IDs or allocated ID ranges with encoding. Avoid leaking sensitive sequential IDs.

## Main flows
1. Validate scheme and destination; block dangerous protocols and known abuse. Create unique code with database constraint and return it only after durable write.
2. Redirect checks cache then database, verifies status/expiry, emits a bounded click event asynchronously, and returns 301/302 according to editability and cache policy.
3. Link update/disable invalidates cache and may require CDN purge; define behavior for already-cached redirects.

## Full-stack, scale, and operations
- Dashboard: copy link, edit/expire, ownership controls, analytics with privacy-safe aggregation, and accessible error states.
- Cache hot mappings at edge with TTL bounded by link expiry and update policy; shard mapping by code. Protect against cache stampedes and random-code enumeration.
- Rate limit creation, scan destinations, prevent phishing/malware, protect management APIs from CSRF, and minimize IP/user-agent retention.
- Monitor redirect p95/availability, cache hit ratio, missing-code rate, abuse reports, write collisions, and event queue lag.
- Test expired links, cache invalidation, collision retry, destination update, malicious URL inputs, and analytics queue outage.

## Key trade-offs
- Permanent redirect caching is efficient but makes edits/disable harder; choose redirect code/status to match product semantics.
- Keep redirect path lean; analytics should never block a valid redirect.

