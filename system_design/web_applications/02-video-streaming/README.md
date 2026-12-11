# 02. Video streaming

**Reference pattern:** on-demand video subscription and user-uploaded playback.

## Requirements and targets
- Browse titles, manage a profile/subscription, start/resume playback, search, and optionally upload or publish content.
- Playback should start quickly and adapt to network conditions; catalog browsing may degrade independently of playback.
- Example targets: playback start p95 under a few seconds, durable media, and regional delivery from edge caches.

## High-level architecture
```mermaid
flowchart LR
  U[Web / TV / mobile] --> E[CDN + edge auth]
  E --> P[Playback API]
  P --> C[Catalog + entitlement]
  P --> M[Manifest / DRM]
  E --> O[Origin object storage]
  A[Upload API] --> I[Ingest queue]
  I --> T[Transcode workers]
  T --> O
  T --> D[Media metadata DB]
  D --> C
  C --> R[Recommendation service]
```

## Interfaces and data
- `GET /catalog`, `GET /titles/{id}`, `POST /playback-sessions`, `POST /progress` with user/device authorization.
- Data: title/episode/region availability, media assets and renditions, user profiles, entitlements, playback sessions, and progress checkpoints.
- Store large source and rendition files in object storage; relational metadata records point to immutable asset versions.

## Main flows
1. Playback API validates subscription, region, device limits, and title availability; returns a short-lived signed manifest/DRM license route.
2. Player requests adaptive-bitrate manifest and segments from CDN. CDN cache misses fetch from origin; authorization tokens must not leak across users or titles.
3. Upload is direct-to-object-storage multipart; completion emits an event. Validate media, transcode to multiple resolutions/codecs, package segments, then publish only after all required renditions pass checks.
4. Progress is sent periodically and on pause/end; tolerate duplicate/out-of-order updates using session sequence/time.

## Full-stack, scale, and operations
- Client: robust player state machine, captions/audio tracks, keyboard/remote controls, retry and network adaptation, resume position, and accessible catalog pages.
- Use CDN for immutable segments; multi-CDN/origin failover for availability. Keep catalog/control-plane APIs independent from the high-bandwidth data plane.
- Protect uploads with quotas, file validation, malware checks, signed URLs, encryption, and DRM/licensing where required. Apply privacy controls to viewing history.
- Monitor startup delay, rebuffer ratio, playback failures by device/region/codec, CDN hit ratio, transcode backlog, and origin egress/cost.
- Test device/browser matrices, corrupted segments, bandwidth changes, token expiry, upload retries, DRM failures, and CDN/origin failover.

## Key trade-offs
- More renditions increase compatibility and quality options but raise storage/transcode cost.
- Precompute popular recommendations; playback correctness and entitlement take priority over personalization.

