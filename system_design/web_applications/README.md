# Web application system design collection

Twenty end-to-end reference architectures for common system-design exercises. These are **teaching designs**, not claims about the private internals of the named products. “Top 20” here means broad, commonly encountered product patterns, not a measured popularity ranking.

## Architecture guides

| # | Product pattern | What it teaches |
|---|---|---|
| 01 | [Web search](01-web-search/README.md) | crawling, indexing, ranking, autocomplete |
| 02 | [Video streaming](02-video-streaming/README.md) | media pipelines, CDN delivery, playback |
| 03 | [E-commerce marketplace](03-ecommerce-marketplace/README.md) | catalog, inventory, checkout, orders |
| 04 | [Social network and feed](04-social-network-feed/README.md) | graph relationships, feed fanout, ranking |
| 05 | [Real-time messaging](05-real-time-messaging/README.md) | WebSockets, delivery, ordering, presence |
| 06 | [Ride-hailing](06-ride-hailing/README.md) | geospatial matching, trip lifecycle, location |
| 07 | [Food delivery](07-food-delivery/README.md) | multi-party dispatch, menus, live order status |
| 08 | [Cloud file storage](08-cloud-file-storage/README.md) | multipart upload, sync, sharing, versioning |
| 09 | [Payment processing](09-payment-processing/README.md) | idempotency, ledger, authorization, webhooks |
| 10 | [Online banking](10-online-banking/README.md) | account balances, transfers, auditability |
| 11 | [URL shortener](11-url-shortener/README.md) | redirects, key generation, cache strategy |
| 12 | [Collaborative documents](12-collaborative-documents/README.md) | concurrent editing, CRDT/OT, realtime |
| 13 | [Music streaming](13-music-streaming/README.md) | catalogs, playback, recommendations |
| 14 | [Online learning platform](14-online-learning/README.md) | course delivery, progress, assessments |
| 15 | [Job marketplace](15-job-marketplace/README.md) | search, matching, applications, privacy |
| 16 | [Travel booking](16-travel-booking/README.md) | supplier inventory, holds, booking saga |
| 17 | [Event ticketing](17-event-ticketing/README.md) | high-demand inventory, queues, seat holds |
| 18 | [Multiplayer game platform](18-multiplayer-game-platform/README.md) | realtime sessions, authoritative state |
| 19 | [CRM SaaS](19-crm-saas/README.md) | multi-tenancy, workflows, extensibility |
| 20 | [AI chat assistant](20-ai-chat-assistant/README.md) | streaming inference, context, quotas, safety |

## How to use the guides

1. Start with the problem statement, user journeys, and non-functional requirements. Make assumptions explicit; do not jump directly to a technology list.
2. Read the diagram as a set of independently scalable responsibilities. For an MVP, combine services behind a modular monolith and split them only when ownership, scale, or reliability requires it.
3. Trace one read and one write through browser/mobile client, API, storage, and asynchronous work. Check where consistency is required and where eventual consistency is acceptable.
4. For an interview, estimate traffic and storage from stated assumptions, identify hot keys and bottlenecks, then evolve the simplest viable design.
5. Treat examples such as PostgreSQL, Redis, Kafka, object storage, and Kubernetes as interchangeable implementation choices—not requirements.

## Full-stack checklist (applies to every guide)

### Product and requirements
- Define actors, permissions, primary journeys, out-of-scope features, and success metrics.
- Separate functional requirements from latency, availability, durability, privacy, and cost targets.
- Estimate peak and average read/write rates, payload sizes, retention, and regional distribution. State the assumptions.

### Frontend and API
- Design responsive web/mobile experiences, loading/empty/error/offline states, optimistic updates, pagination, and accessibility.
- Use a CDN for immutable static assets; use SSR/edge rendering where first-load performance or discoverability matters.
- Specify REST/GraphQL/gRPC boundaries, validation, versioning, pagination, idempotency, error shapes, and realtime transport where needed.
- Keep authorization on the server. Treat browser state as untrusted; avoid putting secrets or sensitive records in local storage.

### Backend and data
- Keep domain rules in an application/service layer; isolate persistence behind clear ownership.
- Choose relational, document, key-value, search, graph, and object storage by access pattern. Define indexes, partition keys, retention, and migrations.
- Use a transactional outbox or equivalent when a database commit must reliably publish an event. Make consumers idempotent.
- Use caches only with explicit freshness/invalidation rules. Use queues for work that can be delayed; apply backpressure and dead-letter handling.

### Security and privacy
- Threat-model authentication, authorization, tenant isolation, injection, CSRF, XSS, SSRF, abuse, secrets, and supply-chain risk.
- Use TLS, secure/session cookies where appropriate, least privilege, encryption at rest, key rotation, and audited administrative access.
- Minimize personal data; define retention, deletion/export, consent, and applicable compliance obligations for the product and region.

### Reliability, delivery, and operations
- Define SLOs and error budgets. Set timeouts, bounded retries with jitter, circuit breakers, quotas, and graceful degradation.
- Make backups restorable; test disaster recovery and regional failover. A backup that has not been restored is unverified.
- Instrument structured logs, traces, and metrics (including queue lag and business outcomes); alert on user-visible symptoms.
- Test unit/domain rules, API contracts, database migrations, integration paths, load/soak behavior, security, and accessibility.
- Deliver through CI/CD with reviewed changes, staged rollout/canary, feature flags, rollback, and infrastructure-as-code.

### Design review questions
- What must be strongly consistent? What can be stale, delayed, or temporarily unavailable?
- What happens on duplicate requests, reordered events, worker crash, dependency timeout, and partial regional outage?
- What are the top cost drivers? How will capacity, data growth, and abuse be bounded?
- How are schema/API changes deployed without requiring every client and service to update at once?

