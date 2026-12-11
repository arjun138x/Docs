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

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Messaging‌లో WebSocket ఎందుకు ఉపయోగిస్తారు?
**సమాధానం:** Server నుంచి client‌కు తక్షణ updates పంపడానికి ప్రతి సారి polling అవసరం ఉండదు. పెద్ద సంఖ్యలో connections‌ను నిర్వహించేందుకు gateways‌ను horizontally scale చేసి, persistent message history‌ను వేరుగా నిల్వ చేస్తాను.

### 2. Messages‌కు ordering‌ను ఎలా హామీ ఇస్తారు?
**సమాధానం:** Global ordering అవసరం లేదు; ప్రతి conversation‌కు sequence number కేటాయిస్తాను. Client sequence ఆధారంగా render చేస్తుంది, ఆలస్యంగా వచ్చిన message‌లను సరిగా చేర్చుతుంది.

### 3. Message “sent” అయిందని ఎప్పుడు చూపాలి?
**సమాధానం:** Durable message store‌లో commit అయిన తర్వాత server ack ఇస్తుంది; దానికి ముందు UIలో pendingగా చూపాలి. Delivered/read అనేవి వేర్వేరు acknowledgements, అవి ప్రతి device ఆధారంగా మారవచ్చు.

### 4. Offline device‌కు message ఎలా చేరుతుంది?
**సమాధానం:** Message durable history‌లో ఉంటుంది; reconnect చేసినప్పుడు client తన చివరి cursor నుంచి మిగిలిన messages‌ను fetch చేస్తుంది. అవసరమైతే push notification పంపుతాను, కానీ push‌ను message deliveryకి authoritative‌గా పరిగణించను.

### 5. Duplicate message‌లను ఎలా నివారిస్తారు?
**సమాధానం:** Client ప్రతి outgoing message‌కు `clientMessageId` ఇస్తుంది. Server conversation/sender పరిధిలో uniqueness enforce చేసి, retry వచ్చినప్పుడు మొదట persist అయిన message‌నే తిరిగి చూపుతుంది.

### 6. Presence, typing indicators‌ను ఎందుకు వేరుగా ఉంచాలి?
**సమాధానం:** Presence, typing తరచుగా మారే తాత్కాలిక సమాచారం; ఇవి durable chat history‌లో ప్రతి మార్పునూ రాయాల్సిన అవసరం లేదు. TTL ఉన్న cache‌లో ఉంచి, అవి లేకున్నా message sending కొనసాగేటట్లు చేస్తాను.

### 7. Group chat‌లో delivery fanout‌ను ఎలా scale చేస్తారు?
**సమాధానం:** Conversation event‌ను queue ద్వారా batchలుగా members‌కు పంపుతాను. పెద్ద group‌లకు push delivery‌ను partition చేసి, online socket delivery మరియు offline notification‌ను వేర్వేరుగా నిర్వహిస్తాను.

### 8. End-to-end encryption architecture‌పై ఎలాంటి ప్రభావం చూపుతుంది?
**సమాధానం:** Server message body‌ను చదవలేకపోతే server-side search, moderation, multi-device recovery మారుతాయి. Key distribution, device addition/removal, backup, account recovery విధానాలను ముందుగానే నిర్ణయించి threat model చేయాలి.

### 9. WebSocket gateway క్రాష్ అయితే ఏమవుతుంది?
**సమాధానం:** Client backoff‌తో reconnect చేస్తుంది; కొత్త gateway session‌ను అంగీకరించి cursor తర్వాతి messages‌ను history నుంచి sync చేస్తుంది. Gateway memory‌ను durable source‌గా పరిగణించను.

### 10. Messaging వ్యవస్థలో ఏ metrics ముఖ్యం?
**సమాధానం:** Message persistence latency, delivery latency, active connectionలు, reconnect storms, queue lag, push failures, duplicate suppression, storage growthలను చూస్తాను. Typing/presence విఫలమైనా core message delivery ఆరోగ్యంగా ఉందో వేరుగా కొలుస్తాను.

