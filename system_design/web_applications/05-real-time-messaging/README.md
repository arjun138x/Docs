# 05. Real-time messaging

**Reference pattern:** one-to-one and group messaging across web and mobile clients.

## Requirements and targets
- Send, deliver, sync, and acknowledge messages across devices; support history, attachments, read state, and online presence.
- Delivery is at-least-once in practice: deduplicate by client-generated message ID. Define ordering per conversation, not globally.

## High-level architecture
```mermaid
flowchart LR
  C[Clients] <-->|WebSocket| G[Realtime gateways]
  G --> M[Message API]
  M --> D[(Conversation + message DB)]
  M --> O[Outbox / event bus]
  O --> R[Delivery workers]
  R --> G
  R --> P[Push notifications]
  C --> A[Attachment object storage]
  G --> S[Presence store]
```

## Interfaces and data
- `POST /conversations/{id}/messages` with `clientMessageId`; `GET /conversations/{id}/messages?before=`.
- WebSocket events: `message`, `ack`, `read_cursor`, `typing`; reconnect with a resumable cursor.
- Conversation membership, per-conversation sequence, message ID, sender, payload reference, timestamps, delivery state, and device sync cursor.

## Main flows
1. Gateway authenticates device and routes message to API. API verifies membership, assigns conversation sequence, persists message and outbox atomically.
2. Delivery workers push to connected devices and send push notification to offline devices; receivers acknowledge. Reconnect fetches from durable history after cursor.
3. Attachments use short-lived upload/download URLs; scan and enforce size/type before exposing to participants.

## Full-stack, scale, and operations
- Client: optimistic send state (pending/sent/delivered/failed), reconnect/backoff, local encrypted cache where appropriate, scroll anchoring, and multi-device conflict handling.
- Gateways are horizontally scaled and maintain connection maps; shard conversations by ID and partition history by conversation/time. Apply per-user and per-connection quotas.
- Encrypt transport and storage; if end-to-end encryption is required, define key backup, multi-device membership, recovery, and moderation consequences explicitly.
- Track connection count, delivery latency, message persistence errors, reconnect storm rate, queue lag, push failure, and storage growth.
- Test duplicate/reordered events, gateway loss, offline long gaps, membership removal, clock skew, large groups, and idempotent attachment uploads.

## Key trade-offs
- Keep durable message acceptance separate from best-effort online presence/typing indicators.
- Strict total ordering is expensive; sequence within each conversation and make client rendering resilient to late arrivals.

