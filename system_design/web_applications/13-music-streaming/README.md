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

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Music playback‌లో CDN ఎందుకు ఉపయోగిస్తారు?
**సమాధానం:** Audio segment‌లు పెద్దవిగా, ఎక్కువగా చదివేవిగా ఉంటాయి. CDN వినియోగదారుడికి దగ్గరగా content అందించి origin load, latency తగ్గిస్తుంది; rights, signed access నియమాలు కూడా పాటించాలి.

### 2. Track catalog‌లో rights‌ను ఎలా మోడల్ చేస్తారు?
**సమాధానం:** Track availability‌ను ప్రాంతం, కాలపరిమితి, license, plan/device నియమాలతో స్పష్టంగా నిల్వ చేస్తాను. Searchలో కనిపించడం playback‌కు అనుమతి ఉందని అర్థం కాదు; playback session సమయంలో rights మళ్లీ తనిఖీ చేస్తాను.

### 3. Playback session ప్రారంభించే ముందు ఏ checks ఉంటాయి?
**సమాధానం:** User plan, region, concurrent device పరిమితి, track rights‌ను తనిఖీ చేసి short-lived manifest access ఇస్తాను. Client నిర్ణయాన్ని నమ్మకుండా server-side authorization చేస్తాను.

### 4. Network మారినప్పుడు uninterrupted playback ఎలా ఇస్తారు?
**సమాధానం:** Audio‌ను segmentలుగా అందించి, client buffer స్థితి మరియు throughput ఆధారంగా bitrate/format మార్చుతుంది. Retryలను పరిమితం చేసి, బలహీన network‌లో lower bitrate లేదా offline fallback చూపుతాను.

### 5. Playlist‌ను అనేక devices నుంచి edit చేస్తే?
**సమాధానం:** Playlist revision లేదా operation ID ఉపయోగించి concurrent updates‌ను గుర్తిస్తాను. Conflict‌ను నిశ్శబ్దంగా overwrite చేయకుండా deterministic merge లేదా user‌కు conflict resolution అందిస్తాను.

### 6. Playback analytics duplicate కాకుండా ఎలా చేస్తారు?
**సమాధానం:** Playback session ID, sequence, event IDతో telemetry పంపించి, ingestionలో deduplicate చేస్తాను. Event streamను royalty reporting‌తో కలపక ముందు business-specific qualification నియమాలను అమలు చేస్తాను.

### 7. Offline listening‌ను ఎలా మోడల్ చేస్తారు?
**సమాధానం:** App encrypted protected storage‌లో content ఉంచి, entitlement/expiryను క్రమానుగతంగా తిరిగి ధృవీకరిస్తుంది. Device loss, rights expiry, account cancellation పరిస్థితులలో offline copy ఎలా తొలగించాలో policy నిర్వచించాలి.

### 8. Recommendations విఫలమైతే ఏమి చూపాలి?
**సమాధానం:** Playback, catalog browsing‌ను recommendations‌పై ఆధారపడనివ్వను. గతంలో cache చేసిన లేదా సాధారణ popular/genre-based ఎంపికలు fallback‌గా చూపవచ్చు.

### 9. Listening history privacy‌ను ఎలా కాపాడుతారు?
**సమాధానం:** అవసరమైన telemetry మాత్రమే సేకరించి, user controls ద్వారా history pause/delete/export అందిస్తాను. Analytics datasets‌లో identifiers‌ను పరిమితం చేసి, access, retention నియంత్రిస్తాను.

### 10. Music streaming ఆరోగ్యాన్ని ఏ metrics‌తో కొలుస్తారు?
**సమాధానం:** Play-start latency, rebuffer rate, decode failure, CDN hit ratio, rights denial, playlist sync conflict, telemetry completenessలను device/region ఆధారంగా చూస్తాను.

