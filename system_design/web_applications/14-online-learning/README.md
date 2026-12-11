# 14. Online learning platform

**Reference pattern:** course catalog, lessons, video, quizzes, learner progress, and instructor tools.

## Requirements and targets
- Discover/enroll in courses, consume lessons, submit assessments, track progress, and let instructors publish updates.
- Content publication and grading need versioning; video/attachments are served separately from course metadata.

## High-level architecture
```mermaid
flowchart LR
  L[Learner web / app] --> G[API gateway]
  G --> C[Course + enrollment]
  G --> P[Progress + assessment]
  C --> D[(Course DB)]
  P --> R[(Progress DB)]
  C --> CDN[CDN / media]
  I[Instructor studio] --> U[Upload + validation]
  U --> O[Object storage]
  U --> E[Publish event]
  E --> X[Search + notification + analytics]
```

## Interfaces and data
- `GET /courses`, `POST /enrollments`, `GET /courses/{id}/content`, `POST /progress`, `POST /assessments/{id}/submissions`.
- Course versions, lesson/content blocks, enrollment, progress events, assessment version, attempt, answer, grade, and certificate.
- Pin attempts to assessment version and preserve grading rubric/version for audit and fair regrading.

## Main flows
1. Instructor drafts and uploads media; validate permissions, malware, captions, and processing; publish an immutable course version.
2. Learner enrollment checks access/payment/seat policy, then serves content via authorized CDN URLs.
3. Progress events are idempotent and can sync from offline clients. Assessment submission is persisted before grading; asynchronous grading exposes pending status.

## Full-stack, scale, and operations
- Learner UI: course outline, responsive player, captions/transcripts, save/resume, offline state, quizzes, and clear progress semantics.
- CDN caches media and public catalog; isolate tenant/institution data and keep grades in strongly controlled storage.
- Protect assessments from answer leakage, enforce instructor/learner roles, secure uploads, provide accessibility (captions, keyboard, screen reader), and define retention.
- Monitor video startup, lesson completion, assessment submit errors, grade queue lag, content processing failures, and accessibility defects.
- Test duplicate progress, late offline sync, course revision mid-enrollment, grading retry, expired access, and media rendition failure.

## Key trade-offs
- Progress can be eventually consistent, but assessment submission and grading history need durable, versioned records.
- Offline mode improves access but needs an explicit policy for content expiry and syncing graded work.

