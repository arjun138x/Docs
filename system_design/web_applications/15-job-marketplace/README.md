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

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Job search index పాతదైనా apply flow సురక్షితంగా ఎలా ఉంచుతారు?
**సమాధానం:** Search index‌ను discovery కోసం మాత్రమే వాడుతాను. Apply request వచ్చినప్పుడు authoritative databaseలో job active status, eligibility, application policyని మళ్లీ తనిఖీ చేస్తాను.

### 2. Application‌ను duplicate చేయకుండా ఎలా నిరోధిస్తారు?
**సమాధానం:** Candidate/job జంటకు product policyకి అనుగుణమైన uniqueness constraint, అలాగే client idempotency key వాడుతాను. Retry వచ్చినప్పుడు ఇప్పటికే ఉన్న application status‌ను తిరిగి ఇస్తాను.

### 3. Resume upload మరియు parsing pipeline ఎలా ఉంటుంది?
**సమాధానం:** Signed upload URL ద్వారా file స్వీకరించి, malware scan తర్వాత isolated worker‌లో parse చేస్తాను. Extract చేసిన వివరాలను candidate review/confirm చేసిన తర్వాతే profileలో ఉపయోగిస్తాను.

### 4. Candidate resume privacy‌ను ఎలా కాపాడుతారు?
**సమాధానం:** Resume visibility‌ను candidate controlలో ఉంచి, employer‌కు అవసరమైనప్పుడు మాత్రమే short-lived access ఇస్తాను. Encryption, access audit, retention, deletion/export నియమాలు వర్తింపజేస్తాను.

### 5. Employer tenant isolation ఎలా అమలు చేస్తారు?
**సమాధానం:** ప్రతి employer request‌కు tenant membership, role, job/application scope server-side తనిఖీ చేస్తాను. Queryలో tenant boundary తప్పకుండా వర్తింపజేసి, cross-tenant access tests నిర్వహిస్తాను.

### 6. Job publish చేసిన తర్వాత searchలో కనిపించకపోతే?
**సమాధానం:** Database write‌తో outbox event పంపి, indexer retry చేయగలిగేలా ఉంచుతాను. Search freshness lag‌ను monitor చేసి, candidate job page నుంచి canonical record‌ను తిరిగి చూడగలిగే మార్గం ఇస్తాను.

### 7. Scam job postings‌ను ఎలా ఎదుర్కొంటారు?
**సమాధానం:** Employer verification, posting limits, anomaly detection, report/moderation workflow ఉపయోగిస్తాను. Suspicious listings‌ను review/hold చేయవచ్చు; false positivesకు appeal మార్గం అవసరం.

### 8. Resume/job matching‌ను ఎలా ఉపయోగించాలి?
**సమాధానం:** Matching‌ను సహాయక సిఫారసుగా మాత్రమే చూపి, దాని పరిమితులు స్పష్టంగా తెలియజేస్తాను. సున్నితమైన లక్షణాలను అనుచితంగా ఉపయోగించకుండా fairness, explainability, user controlపై సమీక్ష చేస్తాను.

### 9. Job close, application submit ఒకేసారి జరిగితే?
**సమాధానం:** Application creation సమయంలో authoritative job status‌ను transactionally తనిఖీ చేస్తాను. Close‌కు ముందు accepted అయిన application ఫలితాన్ని స్పష్టమైన timestamp/stateతో ఉంచి, race behavior‌ను product policyలో నిర్వచిస్తాను.

### 10. Job marketplace‌లో ఏ metrics పర్యవేక్షిస్తారు?
**సమాధానం:** Search freshness, application creation error/duplicate rate, scam reports, resume pipeline failure, notification lag, employer response timeలను కొలుస్తాను. Search relevanceను conversionతో పాటు quality signalsతో అంచనా వేస్తాను.

