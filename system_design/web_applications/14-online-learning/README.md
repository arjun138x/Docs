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

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Course content‌ను version చేయడం ఎందుకు అవసరం?
**సమాధానం:** Instructor course‌ను మార్చిన తర్వాత పాత learner progress లేదా quiz attempt‌ను కొత్త content‌తో తప్పుగా కలపకూడదు. ప్రతి publish‌కు immutable version ఇస్తాను; enrollment ఏ version‌ను అనుసరిస్తుందో నిర్వచిస్తాను.

### 2. Learner progress event‌లను ఎలా నిల్వ చేస్తారు?
**సమాధానం:** Lesson/assessment ID, client event ID, timestamp, course versionతో progress event స్వీకరిస్తాను. Offline retryలు duplicate కావచ్చు కాబట్టి idempotent‌గా apply చేసి, derived progress view‌ను అవసరమైతే rebuild చేయగలిగేలా ఉంచుతాను.

### 3. Assessment submissionలో ఏ consistency అవసరం?
**సమాధానం:** Attempt‌ను durableగా సృష్టించి, దానికి assessment version, submitted answers, submit time‌ను కట్టాలి. Grading asynchronous అయితే pending state చూపుతాను; retry వల్ల రెండో attempt అనుకోకుండా సృష్టించకూడదు.

### 4. Video content delivery, course metadata‌ను ఎలా వేరు చేస్తారు?
**సమాధానం:** Course structure, enrollment, progress‌ను API/database నిర్వహిస్తుంది; పెద్ద media files‌ను object storage/CDN ద్వారా అందిస్తాను. Signed URL, entitlement check‌తో access‌ను నియంత్రిస్తాను.

### 5. Instructor upload‌ను సురక్షితంగా ఎలా publish చేస్తారు?
**సమాధానం:** Upload‌ను scan, type/size validate, transcode చేసి captions/accessibility checks చేస్తాను. అన్ని అవసరమైన checks విజయవంతమైన తర్వాత మాత్రమే కొత్త course version‌ను publish చేస్తాను.

### 6. Offline learner progress server‌తో conflict అయితే?
**సమాధానం:** ప్రతి progress update‌కు client event ID, version, timestamp ఉంచుతాను. తుది completion rule‌ను స్పష్టంగా నిర్వచించి, assessment work‌కు సాధారణ progress కంటే బలమైన conflict handling వాడుతాను.

### 7. Grades‌ను ఎవరు చూడగలరో ఎలా నియంత్రిస్తారు?
**సమాధానం:** Learner తన attempts/results మాత్రమే, instructor తన course scopeలోని learners మాత్రమే చూడగలిగేలా server-side authorization చేస్తాను. Bulk export, role మార్పులను audit చేసి, grades‌ను సాధారణ public search index‌లో పెట్టను.

### 8. Course version update వల్ల enrolled learners‌పై ఏ ప్రభావం?
**సమాధానం:** Product policy ప్రకారం learner పాత version‌ను కొనసాగించవచ్చు లేదా migration‌ను స్పష్టంగా స్వీకరించవచ్చు. Assessment attempt‌లు పాత rubric/version‌తో audit‌కు అందుబాటులో ఉండాలి.

### 9. Accessibility‌ను ఎలా పరిగణిస్తారు?
**సమాధానం:** Captions/transcripts, keyboard navigation, screen-reader semantics, color contrast, accessible quiz controls‌ను design, test‌లో చేర్చుతాను. Media అందుబాటులో లేనప్పుడు ప్రత్యామ్నాయ పాఠ్యాన్ని కూడా అందిస్తాను.

### 10. Online learning platform‌లో ఏ metrics ముఖ్యమైనవి?
**సమాధానం:** Video startup/error, lesson completion, assessment submit failures, grading queue lag, content processing failures, accessibility defectsలను చూస్తాను. విద్యార్థుల విజయాన్ని కేవలం time-on-page‌తో కొలవను.

