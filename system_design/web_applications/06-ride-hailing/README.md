# 06. Ride-hailing

**Reference pattern:** rider/driver matching, trip lifecycle, location updates, and payment.

## Requirements and targets
- Riders request trips; drivers publish availability/location; system matches, tracks, completes, and charges trips.
- Matching and trip state need low latency and clear ownership. Location can be approximate and briefly stale.

## High-level architecture
```mermaid
flowchart LR
  R[Rider app] --> A[API gateway]
  D[Driver app] --> L[Location ingest]
  L --> G[Geo index]
  A --> T[Trip service]
  T --> M[Matching service] --> G
  T --> E[Trip event stream]
  E --> W[WebSocket gateway]
  W --> R
  W --> D
  E --> P[Pricing / payment]
  E --> N[Notifications]
```

## Interfaces and data
- `POST /trips/quote`, `POST /trips`, `POST /trips/{id}/accept`, `POST /trips/{id}/transitions`, location stream, and trip status subscription.
- Trip state machine: requested -> searching -> accepted -> pickup -> in_progress -> completed; include cancellation and timeout transitions.
- Store trip/order facts durably; keep rapidly updated driver coordinates in a geospatial index with TTL and timestamp.

## Main flows
1. Driver app sends batched location with timestamp/accuracy. Ingest rejects stale or implausible jumps and updates nearby-cell index.
2. Trip service creates request with idempotency key. Matcher queries nearby eligible drivers, scores ETA/constraints, and offers atomically to one driver at a time with an expiring lease.
3. Accept/cancel/completion are compare-and-set state transitions; publish trip events through outbox. Fare calculation and payment settlement are auditable.

## Full-stack, scale, and operations
- Client: map permission/error handling, approximate pickup pin, quote expiry, live trip state, reconnect, safety contact, and clear cancellation UX.
- Geo-partition by city/cell; route only relevant cells. Backpressure location streams and degrade map precision before losing trip control.
- Protect precise location and trip history; short retention where possible, consent, role-based access, encrypted transport, fraud/safety escalation, and audit logs.
- Monitor match time, offer acceptance, stale-location ratio, state-transition conflicts, trip completion, ETA error, payment reconciliation, and city-specific saturation.
- Test double accept, driver disconnect, GPS jumps, city boundary, cancellation races, network loss, and dependency outage.

## Key trade-offs
- Search radius vs match quality and latency; expand radius gradually.
- Separate high-volume ephemeral telemetry from durable financial/trip records.

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Driver location updates‌ను ఎలా నిర్వహిస్తారు?
**సమాధానం:** Timestamp, accuracy, sequence ఉన్న updates‌ను ingest చేసి, పాత లేదా అసాధ్యమైన jump‌లను reject చేస్తాను. తాజా coordinate‌ను TTL ఉన్న geospatial store‌లో ఉంచి, అవసరమైన telemetryను వేరుగా పరిమితంగా నిల్వ చేస్తాను.

### 2. Nearby driver‌ను ఎలా వెతుకుతారు?
**సమాధానం:** నగరాన్ని geo-cell/geohash ప్రాంతాలుగా విభజించి, rider చుట్టుపక్కల cells‌లో active drivers‌ను కనుగొంటాను. తర్వాత distance మాత్రమే కాక ETA, eligibility, capacity ఆధారంగా rank చేస్తాను.

### 3. ఒక driver‌కు రెండు trips assign కాకుండా ఎలా చూస్తారు?
**సమాధానం:** Driver availability‌ను atomic state transition లేదా expiring lease‌తో claim చేస్తాను. Offer‌కు గడువు పెడతాను; acceptance‌ను trip మరియు driver స్థితులతో compare-and-set చేస్తాను.

### 4. Trip lifecycle‌ను state machine‌గా ఎందుకు మోడల్ చేస్తారు?
**సమాధానం:** Request, search, accept, pickup, in-progress, completion, cancellation వంటి చెల్లుబాటు అయ్యే transitions స్పష్టంగా ఉంటాయి. Race condition, duplicate request వచ్చినా invalid transition‌ను తిరస్కరించవచ్చు.

### 5. Location data కొద్దిసేపు పాతదైనా సరిపోతుందా?
**సమాధానం:** Matching కోసం చిన్న stale window‌లో approximate location ఉపయోగించవచ్చు; కానీ timestamp, staleness‌ను పరిగణించాలి. Trip state, fare, payment‌లను location cache ఆధారంగా నిర్ణయించను.

### 6. Rider మరియు driver app‌లకు live status ఎలా పంపుతారు?
**సమాధానం:** Trip event‌ను durableగా publish చేసి, WebSocket gateway ద్వారా సంబంధిత parties‌కు పంపుతాను. Connection కోల్పోతే client status API/cursor ద్వారా ప్రస్తుత state‌ను తిరిగి పొందుతుంది.

### 7. Location privacy‌ను ఎలా కాపాడుతారు?
**సమాధానం:** అవసరమైన సమయంలో, అవసరమైన trip‌కు మాత్రమే ఖచ్చితమైన location‌ను ఉపయోగిస్తాను. Data access‌ను role ఆధారంగా పరిమితం చేసి, transport/storage encrypt చేసి, retention, deletion విధానాలు నిర్వచిస్తాను.

### 8. Peak hour లేదా ఒక నగరంలో overload వస్తే?
**సమాధానం:** City/cell ఆధారంగా workload partition చేస్తాను; ingest batching, queue backpressure, bounded matching radius ఉపయోగిస్తాను. Non-critical analytics‌ను తగ్గించినా trip state transitions‌కు capacity కేటాయిస్తాను.

### 9. Fare మరియు payment‌ను trip‌తో ఎలా కలుపుతారు?
**సమాధానం:** Fare calculation version, distance/time inputs, adjustments‌ను trip record‌కు అనుసంధానిస్తాను. Payment provider‌తో idempotent request, webhook verification, reconciliation వాడి client redirect‌ను మాత్రమే ఆధారంగా తీసుకోను.

### 10. Ride-hailing‌లో ఏ operational metrics చూస్తారు?
**సమాధానం:** Match time, offer acceptance, stale location ratio, ETA error, trip transition conflicts, cancellations, payment reconciliation, city saturationలను చూస్తాను. నగరం/గంటల వారీగా విభజించి సమస్య కనిపించేలా చేస్తాను.

