# 17. Event ticketing

**Reference pattern:** high-demand event discovery, seat selection, temporary holds, and checkout.

## Requirements and targets
- Search events, view seat/price inventory, reserve seats temporarily, pay, issue tickets, and support cancellations/transfers.
- Scarce inventory is the central correctness challenge; fairness and queue behavior matter during on-sale surges.

## High-level architecture
```mermaid
flowchart LR
  C[Fans] --> W[Waiting room / admission]
  W --> A[Ticket API]
  A --> I[Inventory authority]
  I --> D[(Seat + hold store)]
  A --> P[Payment]
  A --> O[Order service]
  O --> Q[Outbox]
  Q --> T[Ticket issuance]
  Q --> N[Notifications]
  C --> CDN[Event pages / static assets]
```

## Interfaces and data
- `GET /events/{id}/inventory`, `POST /holds` with seat IDs and expiry, `POST /orders` with idempotency key, ticket retrieval/transfer.
- Seat states: available -> held (owner + expiry) -> sold; cancellation returns via explicit policy. General admission uses atomic capacity counters.
- Order stores price/tax/fees and seat snapshot; ticket has unique signed/scannable credential and revocation status.

## Main flows
1. Waiting room issues bounded admission tokens, rate-limits clients, and distributes traffic fairly.
2. Inventory authority atomically holds requested seats with TTL and fencing/version; only one active hold can own a seat.
3. Checkout authorizes payment before hold expiry; successful payment converts hold to sold and issues ticket. Expired/failed holds release inventory.
4. Reconcile payment/order/seat mismatches; barcode validation uses signed offline-capable tokens with revocation strategy.

## Full-stack, scale, and operations
- Client: queue position, hold countdown, seat map accessible alternative, price breakdown, payment retry without losing the hold, and ticket wallet.
- Serve event pages via CDN; isolate each hot event inventory partition and protect DB from bots. Use server-side authoritative pricing and inventory.
- Bot/fraud controls, purchase limits, queue tokens, signed tickets, payment tokenization, anti-scalping policy, and personal data minimization.
- Monitor queue wait/admission, hold conflict, inventory invariants, checkout conversion, payment unknowns, ticket issuance delay, and bot rejection.
- Test simultaneous final-seat holds, expired hold during payment, duplicated checkout, queue bypass, transfer/revocation, and scan during network loss.

## Key trade-offs
- Strongly consistent inventory limits write throughput; partition by event and queue to control contention.
- Never show a seat as confirmed until authoritative reservation succeeds.

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Ticketing‌లో inventory correctness ఎందుకు కష్టం?
**సమాధానం:** ఒకే seat‌ను అనేక users ఒకేసారి కొనడానికి ప్రయత్నించవచ్చు; stale cache availabilityని తప్పుగా చూపవచ్చు. Seat ownership‌ను authoritative storeలో atomic reservation ద్వారా నిర్ణయించాలి.

### 2. Seat hold ఎలా అమలు చేస్తారు?
**సమాధానం:** Seat‌ను owner, expiry, version ఉన్న hold‌గా atomicగా మార్చుతాను. Hold గడువు ముగిసినా payment pendingగా ఉంటే race‌ను పరిష్కరించేందుకు fencing/version తనిఖీ చేసి, order state‌ను reconcile చేస్తాను.

### 3. General admission capacity‌ను ఎలా నియంత్రిస్తారు?
**సమాధానం:** Remaining capacityపై conditional atomic decrement లేదా transactional reservation counter వాడుతాను. Counter‌ను cacheలో మాత్రమే ఉంచను; cancellations/expiry తిరిగి inventoryకి రావడం idempotent కావాలి.

### 4. On-sale surge‌ను ఎలా నిర్వహిస్తారు?
**సమాధానం:** Waiting room ద్వారా admission rate‌ను పరిమితం చేసి, event ఆధారంగా trafficను partition చేస్తాను. Queue token‌ను server-side validate చేసి, API rate limits, purchase limitsతో bots/overload తగ్గిస్తాను.

### 5. Seat map cache stale అయితే ఏమి చూపాలి?
**సమాధానం:** Seat map availability ఒక snapshot మాత్రమే అని UIలో తెలియజేస్తాను. User selection తర్వాత authoritative hold ప్రయత్నించి, seat అప్పటికే తీసుకున్నట్లయితే refresh చేసి ప్రత్యామ్నాయాలను చూపిస్తాను.

### 6. Payment, seat reservation‌ను ఎలా coordinate చేస్తారు?
**సమాధానం:** Hold expiryలోపల payment authorization పూర్తి చేసి, తర్వాత seat‌ను sold‌గా మార్చి ticket issue చేస్తాను. Payment result unknown అయితే hold‌ను తగినంత పరిమితంగా పొడిగించి provider status‌ను తనిఖీ చేస్తాను; అనంతంగా lock చేయను.

### 7. Duplicate ticket ఎలా నివారిస్తారు?
**సమాధానం:** Order, seat, ticket issuance‌కు unique constraints మరియు idempotency key వాడుతాను. Ticket ID/signature ఒక్కసారి మాత్రమే సృష్టించి, retry వచ్చినప్పుడు అదే ticket‌ను తిరిగి ఇస్తాను.

### 8. Ticket transfer లేదా cancellation‌లో barcode‌ను ఎలా రక్షిస్తారు?
**సమాధానం:** Ticket‌కు unique signed credential ఇస్తాను; transfer సమయంలో పాత credential‌ను revoke చేసి కొత్తదాన్ని issue చేస్తాను. Scanner online కాకపోయే సందర్భానికి offline validation, revocation sync పరిమితులను నిర్వచించాలి.

### 9. Bot కొనుగోళ్లను ఎలా తగ్గిస్తారు?
**సమాధానం:** Waiting-room tokens, per-account/payment/device purchase caps, anomaly signals, rate limiting, challenge flows ఉపయోగిస్తాను. Legitimate users‌ను తప్పుగా నిరోధించకుండా review/appeal ప్రక్రియ ఉంచుతాను.

### 10. Ticketingలో ఏ metrics‌ను పర్యవేక్షిస్తారు?
**సమాధానం:** Queue wait/admission, hold conflict/expiry, inventory invariant, checkout conversion, payment unknown, ticket issue delay, bot rejectionలను event ఆధారంగా చూస్తాను. On-sale సమయంలో capacity alerts ముందుగానే సిద్ధం చేస్తాను.

