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

