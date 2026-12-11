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

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Video‌ను నేరుగా ఒకే పెద్ద file‌గా ఎందుకు stream చేయకూడదు?
**సమాధానం:** Segment‌లుగా విభజించి manifest ద్వారా అందిస్తే player network పరిస్థితికి అనుగుణంగా bitrate మార్చగలదు. దీనివల్ల rebuffering తగ్గి, seek మరియు CDN caching మెరుగుపడతాయి.

### 2. Adaptive bitrate streaming ఎలా పనిచేస్తుంది?
**సమాధానం:** ఒకే video‌కు వేర్వేరు resolution/bitrate rendition‌లు సిద్ధం చేస్తాను. Player throughput, buffer స్థితిని అంచనా వేసి తదుపరి segment‌కు తగిన rendition ఎంచుకుంటుంది.

### 3. CDN ఎందుకు అవసరం?
**సమాధానం:** పెద్ద media bytes‌ను వినియోగదారుల దగ్గర ఉన్న edge locations నుంచి అందించడం వల్ల origin load, latency, egress bottleneck తగ్గుతాయి. Immutable segment‌లకు cache చేయడం సులభం.

### 4. Video ingest pipeline‌ను ఎలా రూపొందిస్తారు?
**సమాధానం:** Upload‌ను multipart‌గా స్వీకరించి, queue ద్వారా validation, malware scan, transcode, package పనులు నడుపుతాను. అవసరమైన rendition‌లు సిద్ధమయ్యాక మాత్రమే catalog‌లో publish చేస్తాను.

### 5. Playback entitlement‌ను ఎలా రక్షిస్తారు?
**సమాధానం:** Playback session సృష్టించే సమయంలో subscription, region, device policy తనిఖీ చేసి, తక్కువ గడువు ఉన్న signed manifest/segment access ఇస్తాను. Token‌ను user/title‌కు కట్టిపెట్టి, CDN cache key‌లో authorization పొరపాట్లు రాకుండా చూస్తాను.

### 6. Catalog API పనిచేయకపోతే ఇప్పటికే జరుగుతున్న playback ఆగాలా?
**సమాధానం:** కాదు. Playback data plane, catalog/control plane‌ను వేరు చేస్తాను. ఇప్పటికే జారీ చేసిన చెల్లుబాటు అయ్యే session మరియు CDN segment‌లతో playback కొనసాగాలి; కొత్త session ప్రారంభం మాత్రం విఫలమవవచ్చు.

### 7. Playback quality‌ను ఎలా కొలుస్తారు?
**సమాధానం:** Startup time, rebuffer ratio, playback failure, bitrate, CDN hit ratio వంటి metrics‌ను region/device/codec ఆధారంగా విభజిస్తాను. సగటు విలువ మాత్రమే కాక p95, segment errorలూ చూస్తాను.

### 8. Video upload retryలు duplicate asset‌లను సృష్టించకుండా ఎలా చూస్తారు?
**సమాధానం:** Upload session‌కు స్థిరమైన ID, chunk number/checksum వాడుతాను. Finalize operation idempotent‌గా ఉండాలి; content validation పూర్తయ్యాక immutable asset version‌ను ఒకసారి మాత్రమే publish చేస్తాను.

### 9. CDN లేదా origin వైఫల్యానికి ఎలా సిద్ధమవుతారు?
**సమాధానం:** Health-aware origin failover, అవసరమైతే multi-CDN, immutable asset replication ఏర్పాటు చేస్తాను. Failover‌ను నిజమైన playback పరీక్షలతో ధృవీకరించి, cache miss storm‌ను నియంత్రిస్తాను.

### 10. Video platform‌లో భద్రత, గోప్యత అంశాలు ఏమిటి?
**సమాధానం:** Signed URLs, upload validation, encryption, DRM/license policy, account/device limits, viewing history privacy, data retention ముఖ్యమైనవి. DRM అవసరం product/licensingపై ఆధారపడుతుంది; అది ఇతర access controls‌కు బదులు కాదు.

