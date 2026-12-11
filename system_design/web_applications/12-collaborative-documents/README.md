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

