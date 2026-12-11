# 13. Music streaming

**Reference pattern:** licensed music catalog, on-demand playback, playlists, and recommendations.

## Requirements and targets
- Browse/search tracks and artists, play audio, manage playlists/library, and resume across devices.
- Playback availability and entitlement are distinct from discovery; recommendations can be stale or unavailable without blocking playback.

## High-level architecture
```mermaid
flowchart LR
  C[Web / mobile player] --> P[Playback API]
  P --> E[Entitlement + rights]
  P --> M[Manifest service]
  C --> CDN[CDN audio segments]
  CDN --> O[Object storage origin]
  C --> A[Catalog API]
  A --> S[Search index]
  A --> D[(Catalog DB)]
  P --> Q[Playback events]
  Q --> R[Recommendations + royalty analytics]
```

## Interfaces and data
- `GET /search`, `GET /tracks/{id}`, `POST /playback-sessions`, playlist CRUD, library sync, and progress events.
- Track/artist/album, region/time rights, audio asset/codec, playlist ordering, user library, device session, and royalty-relevant playback event.
- Keep licensed asset versions and rights windows explicit; do not assume catalog presence implies playability in every region.

## Main flows
1. Playback session checks user plan, region, concurrent device policy, and track rights; returns signed manifest and short-lived segment access.
2. Player streams adaptive segments from CDN, reports start/stop/skip with session ID and sequence; event ingestion deduplicates before analytics.
3. Playlist updates use revision or operation IDs for multi-device edits; recommendations consume historical events asynchronously.

## Full-stack, scale, and operations
- Client: low-buffer playback, seek, queue, offline downloads with protected storage, accessible controls, device handoff, and explicit unavailable-track state.
- CDN serves immutable encrypted segments; partition catalog/search separately from user playlists/library. Batch playback telemetry.
- Enforce rights windows, device/session limits, signed URLs, anti-piracy controls, privacy for listening history, and deletion/export policies.
- Monitor play-start latency, rebuffering, decode failures by device, rights denial, playlist sync conflicts, CDN hit ratio, and event completeness.
- Test offline playback expiry, region changes, CDN failover, concurrent devices, duplicate telemetry, and playlist edit conflicts.

## Key trade-offs
- Higher-quality formats increase bitrate, storage, and device compatibility requirements.
- Recommendations and royalty analytics are asynchronous; entitlement checks remain on the playback path.

