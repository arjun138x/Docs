# 11. URL shortener

**Reference pattern:** create short links, redirect visitors, and provide basic analytics.

## Requirements and targets
- Authenticated or anonymous user creates a short code for a validated destination, optionally with expiry/custom alias.
- Redirect reads dominate writes. Redirect service should be highly available; analytics may be delayed.

## High-level architecture
```mermaid
flowchart LR
  C[Browser / client] --> E[Edge + abuse controls]
  E --> R[Redirect service]
  R --> K[Cache]
  R --> D[(Code mapping DB)]
  R --> Q[Click event queue]
  Q --> A[Analytics workers]
  U[Web dashboard] --> M[Management API]
  M --> D
```

## Interfaces and data
- `POST /links` -> code, destination, expiry; `GET /{code}` -> redirect; `GET /links/{id}/stats?cursor=`.
- Mapping has code, destination, owner, created/expiry times, status, and policy result. Analytics events are separate and may be sampled/aggregated.
- Use base62/random collision-checked IDs or allocated ID ranges with encoding. Avoid leaking sensitive sequential IDs.

## Main flows
1. Validate scheme and destination; block dangerous protocols and known abuse. Create unique code with database constraint and return it only after durable write.
2. Redirect checks cache then database, verifies status/expiry, emits a bounded click event asynchronously, and returns 301/302 according to editability and cache policy.
3. Link update/disable invalidates cache and may require CDN purge; define behavior for already-cached redirects.

## Full-stack, scale, and operations
- Dashboard: copy link, edit/expire, ownership controls, analytics with privacy-safe aggregation, and accessible error states.
- Cache hot mappings at edge with TTL bounded by link expiry and update policy; shard mapping by code. Protect against cache stampedes and random-code enumeration.
- Rate limit creation, scan destinations, prevent phishing/malware, protect management APIs from CSRF, and minimize IP/user-agent retention.
- Monitor redirect p95/availability, cache hit ratio, missing-code rate, abuse reports, write collisions, and event queue lag.
- Test expired links, cache invalidation, collision retry, destination update, malicious URL inputs, and analytics queue outage.

## Key trade-offs
- Permanent redirect caching is efficient but makes edits/disable harder; choose redirect code/status to match product semantics.
- Keep redirect path lean; analytics should never block a valid redirect.

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Short code‌ను ఎలా తయారు చేస్తారు?
**సమాధానం:** Random collision-checked code లేదా unique ID‌ను base62 encode చేయవచ్చు. Sequential code సులభమైనా ఊహించగలిగేది; ఎంపికలో uniqueness, enumeration ప్రమాదం, scale పరిగణిస్తాను.

### 2. Redirect path‌ను వేగంగా ఎలా ఉంచుతారు?
**సమాధానం:** Mapping‌ను cache చేసి, cache miss‌లో మాత్రమే database‌ను చదువుతాను. Redirect‌లో analytics‌ను queueకి పంపి, analytics outage వల్ల redirect ఆలస్యం కాకుండా చూస్తాను.

### 3. 301, 302 మధ్య ఏది ఎంచుకుంటారు?
**సమాధానం:** 301 browser/CDNలో ఎక్కువకాలం cache కావచ్చు కాబట్టి destination మార్పు లేదా disable కష్టమవుతుంది. Link సవరించగలిగే product‌కు 302 లేదా నియంత్రిత cache policy సరైనది.

### 4. Link expiry‌ను cache‌తో ఎలా సమన్వయం చేస్తారు?
**సమాధానం:** Cache TTL‌ను link expiry కంటే ఎక్కువగా ఉంచను; expiry సమయంలో redirect service కూడా status‌ను తనిఖీ చేస్తుంది. Link‌ను disable/update చేస్తే cache invalidation లేదా తక్కువ TTL అవసరం.

### 5. Code collision వస్తే?
**సమాధానం:** Database unique constraint తుది రక్షణగా ఉంటుంది. Collision వచ్చినప్పుడు కొత్త code ఉత్పత్తి చేసి పరిమితంగా retry చేస్తాను; insert విజయవంతమయ్యే వరకు code‌ను user‌కు ఇవ్వను.

### 6. URL shortener‌ను phishing‌కు వాడకుండా ఎలా నిరోధిస్తారు?
**సమాధానం:** Scheme validation, domain/reputation checks, abuse reporting, creation quotas, suspicious-link review అమలు చేస్తాను. Redirect ముందే warning/interstitial చూపాల్సిన సందర్భాలను policyతో నిర్వచిస్తాను.

### 7. Analytics event‌లు పోయినా redirect ప్రభావితం కాకుండా ఎలా చేస్తారు?
**సమాధానం:** Redirect response‌కు ముందు durable analytics write కోసం వేచి ఉండను. Event queue/edge collector ఉపయోగించి, lag/drop rate‌ను గమనిస్తాను; analytics ఆలస్యంగా రావచ్చు లేదా కొంత పరిమితంగా ఉండవచ్చని productలో స్పష్టం చేస్తాను.

### 8. Popular short link వల్ల hot key సమస్య ఎలా పరిష్కరిస్తారు?
**సమాధానం:** Edge/CDN, distributed cacheలో mapping‌ను replicate చేసి, request coalescing లేదా TTL jitter వాడతాను. Database‌ను ప్రతి click‌కు query చేయకుండా cache stampede నియంత్రిస్తాను.

### 9. Link ownership, permissions ఎలా అమలు చేస్తారు?
**సమాధానం:** Management endpoint ప్రతి request‌లో owner/tenant authorization తనిఖీ చేస్తుంది. Public redirect మరియు private link-management APIలను వేరు చేసి, administrative changes‌ను audit చేస్తాను.

### 10. Shortener‌లో ఏ metrics ముఖ్యమైనవి?
**సమాధానం:** Redirect p95/availability, cache hit ratio, not-found/expired rate, code collision, abuse report, analytics queue lag, destination update delayలను పర్యవేక్షిస్తాను. Redirect, management pathలను వేరుగా కొలుస్తాను.

