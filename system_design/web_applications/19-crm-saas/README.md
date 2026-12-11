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

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Multi-tenant CRM‌లో tenant isolation ఎలా నిర్ధారిస్తారు?
**సమాధానం:** Authenticated user membership నుంచి tenant‌ను resolve చేసి, ప్రతి query/command‌లో tenant scope అమలు చేస్తాను. Client పంపిన tenant ID‌ను మాత్రమే నమ్మను; cross-tenant access tests, database policyలతో అదనపు రక్షణ ఇస్తాను.

### 2. Shared database లేదా tenant-specific database‌ను ఎలా ఎంచుకుంటారు?
**సమాధానం:** చాలామంది tenants‌కు tenant keyతో shared storage ఖర్చు, నిర్వహణలో సమర్థవంతం. పెద్ద లేదా compliance ప్రత్యేకత ఉన్న tenants‌కు dedicated storage అవసరమవచ్చు; migration మరియు operational complexityను కూడా పరిగణిస్తాను.

### 3. Custom fields‌ను ఎలా మోడల్ చేస్తారు?
**సమాధానం:** స్థిరమైన core fields‌ను relational columns‌లో ఉంచి, custom field definitions‌ను versioned metadataగా నిల్వ చేస్తాను. EAV/JSON వంటి flexibility ఉన్నా type validation, index పరిమితి, query cost‌ను నియంత్రించాలి.

### 4. Noisy-neighbor సమస్యను ఎలా తగ్గిస్తారు?
**సమాధానం:** Tenant‌కు API quota, concurrent workflow/import limits, storage limits ఏర్పాటు చేస్తాను. Per-tenant latency, queue depth, resource consumption కొలిచి, ఒక tenant workload ఇతరులను ప్రభావితం చేయకుండా capacity వేరు చేస్తాను.

### 5. Workflow engine duplicate event‌లను ఎలా నిర్వహిస్తుంది?
**సమాధానం:** ప్రతి trigger/run‌కు idempotency key, workflow version ఇస్తాను. Action‌ను retry చేయగలిగేలా చేస్తాను; external side effect‌లకు provider idempotency లేదా delivery status tracking అవసరం.

### 6. CRM search index‌లో tenant data leak కాకుండా ఎలా చూస్తారు?
**సమాధానం:** ప్రతి indexed record‌కు tenant scope ఉంచి, queryలో authorization filter తప్పనిసరి చేస్తాను. Indexing lag ఉన్నా canonical API మళ్లీ tenant/record access‌ను validate చేస్తుంది.

### 7. Custom schema update సమయంలో పాత client requests‌ను ఎలా మద్దతిస్తారు?
**సమాధానం:** Schema definition‌కు version ఇస్తాను; validationలో ప్రస్తుత మరియు అవసరమైన compatibility window‌ను గుర్తిస్తాను. Breaking changes‌ను migration/rollout దశలుగా అమలు చేసి, పాత payload‌ను స్పష్టంగా reject లేదా transform చేస్తాను.

### 8. OAuth integrations భద్రతను ఎలా నిర్వహిస్తారు?
**సమాధానం:** Credentials‌ను secrets managerలో encrypt చేసి, కనీస అవసరమైన scopes మాత్రమే కోరుతాను. Refresh/rotation, revoke, webhook signature, access audit, tenant-specific authorization‌ను నిర్వహిస్తాను.

### 9. Bulk import విఫలమైతే ఏమి చేయాలి?
**సమాధానం:** Import‌ను job‌గా స్వీకరించి, ప్రతి rowకు validation/result నమోదు చేస్తాను. Retry idempotent‌గా ఉండాలి; పూర్తి లేదా పాక్షిక విజయాన్ని user‌కు చూపించి, rollback లేదా correction మార్గం ఇస్తాను.

### 10. CRM SaaS‌లో ఏ metrics ముఖ్యం?
**సమాధానం:** Per-tenant API latency/usage, authorization denial, workflow backlog, integration failures, search indexing lag, import errors, noisy-neighbor impact‌ను కొలుస్తాను. Tenant పరిమితులు దాటే ధోరణికి alerts పెడతాను.

