# 08. Cloud file storage

**Reference pattern:** personal/team drive with web upload, sync, sharing, and version history.

## Requirements and targets
- Upload/download files, sync changes across devices, share access, restore versions, and delete or recover files.
- Metadata and permissions need strong enough consistency to prevent unauthorized access; file bytes need durability and integrity.

## High-level architecture
```mermaid
flowchart LR
  C[Web / desktop sync client] --> A[Metadata API]
  A --> D[(File metadata DB)]
  A --> U[Upload session service]
  U --> O[Object storage]
  O --> V[AV / content validation]
  V --> E[Change event log]
  E --> S[Sync notifications]
  A --> H[Share / ACL service]
  C --> CDN[Authorized download edge]
```

## Interfaces and data
- `POST /upload-sessions`, chunk PUTs, `POST /complete`, `GET /changes?cursor=`, `POST /shares`, `GET /files/{id}/versions`.
- File metadata: opaque ID, parent, owner/tenant, name, size, hash, version, object key, ACL, tombstone, and change sequence.
- Object keys are immutable/versioned. Metadata points to verified objects; a completed upload is not visible until validation succeeds.

## Main flows
1. Client asks for multipart session and signed chunk URLs, uploads resumably, then finalizes with expected size/hash.
2. Server validates chunks/hash/type, scans content, atomically creates new version and change-log entry; sync clients resume from cursor.
3. Download checks ACL and returns short-lived URL/token; revocation and deleted-file behavior must account for already-issued links.

## Full-stack, scale, and operations
- Client: resumable chunking, offline queue, conflict copies, file-tree virtualization, progress, trash/restore, and sync cursor recovery.
- Separate metadata database from object bytes; use lifecycle tiers, deduplicate only when privacy/legal model permits, and avoid listing entire folders.
- Enforce tenant ACLs on every path, share-link expiry/password policy, malware scanning, encryption, quota, retention, and legal deletion.
- Monitor upload completion, checksum mismatch, sync lag, orphan-object count, permission denial, restore success, and storage/egress cost.
- Test interrupted upload, duplicate finalize, conflicting edits, ACL revocation during download, corrupted chunk, and metadata/object reconciliation.

## Key trade-offs
- Content-addressed dedup saves storage but can reveal file existence or complicate per-user encryption.
- Sync events can be compact change cursors or full snapshots; provide a resync path when cursors expire.

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. File bytes మరియు file metadata‌ను ఎందుకు వేర్వేరుగా నిల్వ చేస్తారు?
**సమాధానం:** పెద్ద file content‌ను object storage సమర్థంగా, చౌకగా నిల్వ చేస్తుంది; metadata DBలో పేరు, owner, ACL, version, object key వంటి query చేయాల్సిన సమాచారం ఉంటుంది. రెండింటి మధ్య consistency‌ను upload workflow నిర్వచిస్తుంది.

### 2. Multipart/resumable upload ఎలా పనిచేస్తుంది?
**సమాధానం:** Server upload session, chunk పరిమాణం, short-lived signed URLs ఇస్తుంది. Client ఒక్కో chunk‌ను checksum‌తో upload చేసి, అంతరాయం తర్వాత మిగిలిన వాటినే తిరిగి పంపుతుంది; finalize సమయంలో server మొత్తం పరిమాణం/hash‌ను ధృవీకరిస్తుంది.

### 3. Upload పూర్తయ్యేలోపు file‌ను user‌కు చూపాలా?
**సమాధానం:** కాదు. అన్ని chunks వచ్చి checksum, type, malware validation పూర్తయిన తర్వాత metadata version‌ను publish చేస్తాను. అప్పటివరకు file pendingగా ఉండాలి; incomplete object‌ను download చేయనివ్వకూడదు.

### 4. Sync client మార్పులను ఎలా తెలుసుకుంటుంది?
**సమాధానం:** ప్రతి file change‌కు monotonically increasing cursor లేదా change sequence ఇస్తాను. Client చివరి cursor నుంచి మార్పులు fetch చేస్తుంది; cursor గడువు ముగిస్తే పూర్తి resync మార్గం అందిస్తాను.

### 5. రెండు devices ఒకే file‌ను మార్చితే ఏమవుతుంది?
**సమాధానం:** Version/ETag ఆధారంగా optimistic concurrency తనిఖీ చేస్తాను. Conflict అయితే ఒక మార్పును నిశ్శబ్దంగా తొలగించకుండా conflict copy లేదా merge UX అందిస్తాను.

### 6. Share link access‌ను ఎలా రక్షిస్తారు?
**సమాధానం:** Link token‌ను అంచనా వేయలేనిదిగా, scope పరిమితంగా, expiry/revocation కలిగినదిగా చేస్తాను. Download సమయంలో ACL మళ్లీ validate చేసి, signed URL‌కు తక్కువ TTL ఇస్తాను; ఇప్పటికే issue అయిన URL revoke ఆలస్యాన్ని కూడా స్పష్టపరుస్తాను.

### 7. Metadata DB, object storage మధ్య partial failure అయితే?
**సమాధానం:** Upload session/state machine ద్వారా object validate అయిన తర్వాత metadata publish చేస్తాను. Reconciliation job orphan objects, dangling metadata గుర్తించి సురక్షితంగా repair/cleanup చేస్తుంది; deletion‌కు retention grace ఉండవచ్చు.

### 8. Version history, deletion ఎలా నిర్వహిస్తారు?
**సమాధానం:** ప్రతి update‌కు immutable object version మరియు metadata reference ఉంచుతాను. Delete‌ను tombstone‌గా నమోదు చేసి, retention/trash గడువు, legal deletion అవసరాలు ముగిసిన తర్వాత bytes తొలగిస్తాను.

### 9. File storage ఖర్చును ఎలా నియంత్రిస్తారు?
**సమాధానం:** Quota, lifecycle tiering, egress monitoring, chunk retry నియంత్రణ ఉపయోగిస్తాను. Deduplication‌ను ఎంచుకునే ముందు privacy side-channel, encryption, tenant isolation ప్రభావాలను పరిశీలిస్తాను.

### 10. ఏ consistency guarantee‌లు అవసరం?
**సమాధానం:** ACL మరియు file version మార్పులకు బలమైన తనిఖీ అవసరం; sync notification కొద్దిగా ఆలస్యమైనా client cursor ద్వారా సరిచేసుకోవచ్చు. Cache freshness, revocation delay, conflict semantics‌ను స్పష్టంగా నిర్వచిస్తాను.

