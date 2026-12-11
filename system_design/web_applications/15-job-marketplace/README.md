# 15. Job marketplace

**Reference pattern:** employer job postings, candidate profiles, discovery, and applications.

## Requirements and targets
- Candidates search/save/apply; employers manage jobs and applicants; moderators handle scams and policy violations.
- Search results may lag recent edits, but applications must be durable, deduplicated, and private to authorized parties.

## High-level architecture
```mermaid
flowchart LR
  C[Candidate app] --> A[API]
  E[Employer portal] --> A
  A --> J[Job service] --> D[(Relational DB)]
  A --> X[Application service]
  X --> Q[Outbox / events]
  Q --> S[Search indexing]
  Q --> N[Notifications]
  A --> F[Resume object storage + scan]
  S --> I[Search index]
  A --> M[Moderation / fraud]
```

## Interfaces and data
- `GET /jobs?query=&filters=&cursor=`, `POST /jobs`, `POST /jobs/{id}/applications` with idempotency key, and employer-scoped applicant endpoints.
- Candidate profile/consent, employer tenant, job, resume version, application state/timeline, saved search, and moderation decision.
- Search index is derived; canonical active/closed status and access checks come from authoritative data.

## Main flows
1. Employer drafts job; verify organization/role; publish DB change plus outbox event; index asynchronously.
2. Candidate uploads resume via signed URL; scan and parse in isolated workers; user can review extracted data before saving.
3. Application is transactionally created once per candidate/job policy; notify employer asynchronously. Closing job blocks new applications even if search index is stale.

## Full-stack, scale, and operations
- Candidate UX: filterable accessible search, saved searches, resume preview, application receipt/status, and privacy controls. Employer UX: role-scoped pipeline and bulk actions with confirmation.
- Partition/search index by region or tenant where useful; cache facets but always revalidate apply eligibility.
- Resume contents are sensitive: encryption, short-lived links, explicit visibility/retention, tenant isolation, malware scanning, and export/deletion.
- Monitor search freshness, application creation errors, duplicate rate, scam reports, resume pipeline failures, notification lag, and employer response time.
- Test concurrent apply/close, stale search result, duplicate form submission, recruiter permission changes, malicious resume, and bulk-operation rollback.

## Key trade-offs
- Resume parsing and candidate-job recommendations should assist, not silently make high-impact employment decisions.
- Search relevance must not bypass job visibility, regional eligibility, or candidate privacy settings.

