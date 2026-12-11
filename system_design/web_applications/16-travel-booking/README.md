# 16. Travel booking

**Reference pattern:** search and book flights/hotels through external suppliers.

## Requirements and targets
- Search by route/date/occupancy, compare offers, hold/price-check, book, and manage cancellation/refund.
- Supplier inventory and prices change outside our system; search offers are not a booking guarantee.

## High-level architecture
```mermaid
flowchart LR
  C[Web / mobile] --> A[Search + booking API]
  A --> S[Search orchestrator]
  S --> P[Supplier adapters]
  P --> X[Airline / hotel suppliers]
  S --> K[Offer cache]
  A --> B[Booking state machine]
  B --> H[(Booking DB)]
  B --> Pay[Payment service]
  B --> Q[Queue / reconciliation]
  Q --> N[Notifications + support]
```

## Interfaces and data
- `POST /searches`, `GET /offers/{id}`, `POST /bookings` with idempotency key, `GET /bookings/{id}`, cancel/change requests.
- Search request, supplier offer/reference, fare/rules snapshot, traveler data, booking attempt, payment state, ticket/confirmation, and cancellation/refund.
- Store provider response references and the price/rules presented at booking; protect passport and traveler PII separately.

## Main flows
1. Fan out search to suppliers with strict timeout; normalize offers while retaining source and expiry. Return partial results if some suppliers fail.
2. Revalidate offer/price with supplier, obtain payment authorization, request booking, then capture according to provider protocol.
3. Model timeout after booking request as unknown; query supplier before retrying. Reconcile bookings and payment; expose pending status until confirmation.
4. Cancellation invokes supplier and payment compensation; fees and refund timing are explicit.

## Full-stack, scale, and operations
- Client: search progress/partial results, fare rules, passenger validation, price-change confirmation, pending booking, and cancellation policy.
- Cache search results briefly with supplier TTL; cap parallel fanout and isolate slow suppliers using circuit breakers.
- Encrypt traveler records, limit staff access, secure supplier credentials, verify callbacks, and define retention/erasure obligations.
- Monitor search supplier latency/coverage, offer expiry, price-change rate, unknown booking state, confirmation time, refunds, and reconciliation backlog.
- Test supplier timeout/partial outage, price jump, duplicate booking, callback reorder, passenger validation, and refund failure.

## Key trade-offs
- Broad supplier coverage increases completeness but raises latency and operational complexity.
- Saga + reconciliation is mandatory across suppliers and payment rails; never assume a network timeout means the supplier did nothing.

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Search resultలో చూపిన offer‌ను booking guaranteeగా ఎందుకు పరిగణించకూడదు?
**సమాధానం:** Supplier inventory, ధరలు మా వ్యవస్థ వెలుపల మారుతాయి; search cache పాతబడవచ్చు. Booking ముందు supplier వద్ద offer, availability, fare rules‌ను మళ్లీ validate చేస్తాను.

### 2. చాలా suppliers‌ను ఒకేసారి ఎలా query చేస్తారు?
**సమాధానం:** Search orchestrator supplier adapters‌కు bounded parallel requests పంపి, ప్రతి supplier‌కు timeout/circuit breaker ఉంచుతుంది. కొందరు suppliers ఆలస్యం అయితే అందుబాటులో ఉన్న partial results‌ను తిరిగి ఇవ్వవచ్చు.

### 3. Booking request timeout అయితే duplicate booking‌ను ఎలా నివారిస్తారు?
**సమాధానం:** Booking attempt‌కు stable idempotency/reference ID ఇస్తాను. Timeout వచ్చినప్పుడు అదే supplier reference‌తో status query చేస్తాను; supplier outcome తెలియకుండానే కొత్త booking సృష్టించను.

### 4. Booking మరియు payment మధ్య workflow ఎలా ఉంటుంది?
**సమాధానం:** Supplier revalidation, payment authorization, booking confirmation, captureలను saga/state machineగా నిర్వహిస్తాను. ప్రతి దశకు timeout, retry policy, compensation/unknown state స్పష్టంగా ఉండాలి.

### 5. Supplier adapter layer ఎందుకు ఉపయోగపడుతుంది?
**సమాధానం:** వేర్వేరు supplier API formats, error codes, authenticationను adapterలో normalize చేయవచ్చు. అయినా supplier semantics భిన్నంగా ఉంటాయి కాబట్టి contract tests, provider-specific state mapping అవసరం.

### 6. Search offer cache‌ను ఎలా నియంత్రిస్తారు?
**సమాధానం:** Supplier expiry లేదా చిన్న TTL ఆధారంగా cache చేస్తాను; price/availability freshnessను responseలో చూపిస్తాను. Cache hit అయినా final booking సమయంలో supplier revalidation తప్పనిసరి.

### 7. Cancellation, refund‌లను ఎలా నిర్వహిస్తారు?
**సమాధానం:** Supplier cancellation success, applicable fee, refund amount, provider status‌ను వేర్వేరుగా ట్రాక్ చేస్తాను. ఒక దశ విఫలమైతే booking‌ను pending actionగా ఉంచి retry/reconciliation చేస్తాను.

### 8. Traveler data భద్రతకు ఏమి చేస్తారు?
**సమాధానం:** Passport వంటి సున్నితమైన PII‌ను encrypt చేసి, అవసరమైన సేవలు/సిబ్బందికే least-privilege access ఇస్తాను. Logsలో పూర్తి విలువలు రాయకుండా retention, deletion, regional complianceను పాటిస్తాను.

### 9. Supplier latency ఎక్కువైతే user experience ఎలా మెరుగుపరుస్తారు?
**సమాధానం:** Search‌లో timeout budget, partial results, progress state చూపిస్తాను. Slow supplierను circuit breakerతో isolate చేసి, అవసరమైతే cached result‌ను stale అని గుర్తించి చూపిస్తాను.

### 10. Travel booking వ్యవస్థలో ఏ metrics ముఖ్యం?
**సమాధానం:** Supplier p95 latency/coverage, offer expiry, price-change rate, booking unknown state, confirmation time, refund delay, reconciliation backlogలను supplier ఆధారంగా చూస్తాను.

