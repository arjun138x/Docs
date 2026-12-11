# 12. Collaborative documents

**Reference pattern:** browser-based text documents with simultaneous editors, comments, and history.

## Requirements and targets
- Users create/share documents, edit concurrently, see presence/cursors, comment, and restore versions.
- The editing algorithm must converge despite latency, duplicate delivery, reconnects, and concurrent operations.

## High-level architecture
```mermaid
flowchart LR
  C[Editor clients] <-->|WebSocket ops| G[Realtime gateway]
  G --> R[Document session / sequencer]
  R --> L[(Operation log)]
  R --> S[Snapshot store]
  R --> P[Presence TTL store]
  C --> A[Document API + ACL]
  A --> D[(Metadata DB)]
  L --> H[History / export workers]
```

## Interfaces and data
- `POST /documents`, `GET /documents/{id}`, `POST /shares`; realtime `join`, `operation`, `ack`, `presence`, and `leave`.
- Document metadata/ACL and content operation log are separate. Operation includes document ID, client ID, operation ID, causal/version context, and payload.
- Choose OT or CRDT based on editor semantics, offline requirements, and implementation expertise. State the chosen algorithm and convergence invariant.

## Main flows
1. Client loads snapshot plus operations after snapshot version, joins authorized room, then applies local edits optimistically.
2. Server validates operation/ACL, assigns sequence or merges CRDT operation, persists before acknowledging, and broadcasts to peers.
3. Reconnect sends last acknowledged version; deduplicate operation IDs and replay missing operations. Compact log into snapshots without losing recovery history.

## Full-stack, scale, and operations
- Client: editor model separate from rendered DOM, selection/cursor mapping, offline queue, conflict-safe undo, accessibility, and large-document virtualization.
- Route a document to a session owner/partition; persist every acknowledged op. Presence is ephemeral and TTL-based; never let presence failure block edits.
- Enforce document ACL on join and every export/share action; sanitize rich content, validate embeds, prevent XSS, and audit share changes.
- Monitor edit acknowledgement p95, reconnect/replay size, op rejection, snapshot lag, session hot spots, and convergence test failures.
- Test randomized concurrent edits, offline/online merge, duplicated/reordered operations, process crash, permission revocation, and large document compaction.

## Key trade-offs
- OT often centralizes transform order; CRDT can support decentralized/offline edits but may add metadata and complexity.
- Use a simpler single-writer model for modest scale; distribute only when measured document/session load requires it.

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Collaborative editing‌లో OT, CRDT‌లను ఎలా ఎంచుకుంటారు?
**సమాధానం:** OT సాధారణంగా operationలను క్రమబద్ధీకరించి transform చేయడంపై ఆధారపడుతుంది; CRDT concurrent/offline మార్పులను merge చేయగలదు కానీ metadata, implementation complexity పెరగవచ్చు. Offline అవసరాలు, document semantics, టీమ్ నైపుణ్యాల ఆధారంగా ఎంచుకుంటాను.

### 2. రెండు users ఒకేసారి edit చేసినా document ఎలా converge అవుతుంది?
**సమాధానం:** ప్రతి operation‌కు ID, causal/version సమాచారం ఇస్తాను. ఎంచుకున్న OT/CRDT algorithm ప్రకారం operationలను transform లేదా merge చేసి, అదే operation set నుంచి clients ఒకే document state‌కు చేరేలా చేస్తాను.

### 3. Server acknowledgement ఇవ్వడానికి ముందు operation‌ను persist చేయాలా?
**సమాధానం:** అవును. Acknowledged operation crash తర్వాత కోల్పోకూడదు. Durable operation log‌లో commit అయిన తర్వాత ack ఇచ్చి, broadcast‌ను retry-safe eventగా పంపుతాను.

### 4. Reconnecting client మిస్సైన edits‌ను ఎలా పొందుతుంది?
**సమాధానం:** Client తన చివరి acknowledged version/cursor‌ను పంపుతుంది. Server snapshot తర్వాతి operations‌ను replay చేస్తుంది; cursor అందుబాటులో లేకపోతే తాజా snapshot‌తో resync చేస్తుంది.

### 5. Operation log పెద్దదవకుండా ఎలా నియంత్రిస్తారు?
**సమాధానం:** నిర్దిష్ట పరిమాణం/సమయం తర్వాత snapshot సృష్టించి, snapshotకు ముందు ఉన్న operations‌ను retention policy ప్రకారం compact చేస్తాను. Snapshot, log version సంబంధాన్ని atomicగా ఉంచి recovery పరీక్షిస్తాను.

### 6. Presence‌ను document content నుంచి ఎందుకు వేరు చేస్తారు?
**సమాధానం:** Cursor, typing, online status తాత్కాలికం; వీటిని durable operation log‌లో చేర్చడం అనవసర write amplification కలిగిస్తుంది. TTL store‌లో ఉంచి, presence outage వచ్చినా edits కొనసాగేటట్లు చేస్తాను.

### 7. Document permission మారితే open session‌ను ఎలా నిర్వహిస్తారు?
**సమాధానం:** Share/ACL మార్పు వచ్చినప్పుడు active session‌కు revoke event పంపి, తదుపరి operationను server-side మళ్లీ authorize చేస్తాను. ఇప్పటికే పంపిన content, cached client data తొలగింపుకు పరిమితులు ఉంటే వాటిని స్పష్టంగా నిర్వచించాలి.

### 8. పెద్ద documents, అనేక collaborators‌ను ఎలా scale చేస్తారు?
**సమాధానం:** Document session‌ను ఒక owner/partition‌కు route చేసి, operationలను క్రమబద్ధం చేస్తాను. Hot documents‌కు session capacity limits, backpressure, bounded broadcast, అవసరమైతే read-only degradation ఏర్పాటు చేస్తాను.

### 9. Rich text content‌లో XSS ప్రమాదాన్ని ఎలా తగ్గిస్తారు?
**సమాధానం:** Client/server input‌ను schema ప్రకారం validate చేసి, render సమయంలో untrusted HTML‌ను sanitize చేస్తాను. External embeds‌కు allowlist, CSP, safe URL checks వర్తింపజేస్తాను.

### 10. Collaborative editor సరిగా పనిచేస్తుందని ఎలా పరీక్షిస్తారు?
**సమాధానం:** Concurrent insert/delete, reordered/duplicate operation, offline edit/reconnect, process crash, snapshot replay, permission revoke వంటి scenarios‌ను randomized tests‌తో పరీక్షిస్తాను. Clients converge అవుతున్నాయా అన్న invariant‌ను నిర్ధారిస్తాను.

