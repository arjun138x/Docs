# 19. CRM SaaS

**Reference pattern:** multi-tenant customer records, sales pipelines, permissions, workflows, and integrations.

## Requirements and targets
- Tenants manage contacts/accounts/deals, define fields and workflows, import/export data, and connect external systems.
- Tenant isolation and authorization are correctness requirements; customization must not make every query unbounded.

## High-level architecture
```mermaid
flowchart LR
  U[Browser] --> E[Edge + identity]
  E --> A[CRM API]
  A --> T[Tenant / policy resolver]
  A --> D[(Tenant data store)]
  A --> C[Custom schema / config]
  A --> O[Outbox / event bus]
  O --> W[Workflow workers]
  O --> X[Search + analytics]
  X --> I[Search index]
  W --> H[Integration adapters]
```

## Interfaces and data
- `GET /tenants/{tenantId}/contacts?cursor=`, `POST /tenants/{tenantId}/deals`, `POST /tenants/{tenantId}/imports`, and tenant-scoped workflow endpoints.
- Tenant-scoped CRUD/search, bulk import/export, custom field configuration, workflow CRUD, and OAuth integration management.
- Tenant, user/role, record, field definition, ownership/team, audit event, workflow version/run, and integration credential reference.
- Prefer shared tables with tenant key and row-level controls for many tenants; consider dedicated storage for exceptional scale/compliance needs.

## Main flows
1. Authenticate user, resolve tenant from trusted membership, enforce authorization/policy at service and query boundary.
2. Validate configurable fields against tenant schema version; persist record plus outbox. Search indexes and analytics update asynchronously.
3. Workflow engine evaluates versioned rules and enqueues idempotent actions. External integrations use OAuth tokens in a secrets manager and retry-safe webhooks.

## Full-stack, scale, and operations
- Client: configurable tables/forms, keyboard access, saved views, bulk actions with preview, optimistic edits, and clear validation on schema changes.
- Partition by tenant key; guard against noisy neighbors with quotas and per-tenant concurrency limits. Keep custom-field indexes bounded and explicit.
- Strong tenant isolation, field-level permissions, audit logs, encryption, export/deletion, webhook signing, CSRF defense, and secret rotation.
- Monitor per-tenant latency/usage, authorization denials, workflow backlog, integration failures, search indexing lag, and noisy-neighbor impact.
- Test cross-tenant access, schema migration, role revocation, workflow duplicate trigger, integration timeout, bulk import, and tenant export/delete.

## Key trade-offs
- EAV/flexible schemas speed customization but weaken relational constraints and complicate indexing; use typed core entities plus controlled custom fields.
- Shared infrastructure lowers cost but needs rigorous isolation and fair-use limits.

