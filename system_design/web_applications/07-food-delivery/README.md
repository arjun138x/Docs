# 07. Food delivery

**Reference pattern:** customer ordering from a restaurant with courier dispatch and live status.

## Requirements and targets
- Discover restaurants, browse menus, place/pay for an order, let restaurant accept/prepare, assign courier, and track delivery.
- Coordination spans customer, restaurant, courier, payment, and dispatch. Each actor may be offline or late.

## High-level architecture
```mermaid
flowchart LR
  C[Customer app] --> G[API]
  R[Restaurant portal] --> G
  D[Courier app] --> L[Location + availability]
  G --> O[Order orchestrator]
  O --> M[Menu / availability]
  O --> P[Payment]
  O --> E[Outbox / events]
  E --> X[Dispatch + ETA]
  X --> L
  E --> N[Notifications]
  E --> S[Order status projection]
```

## Interfaces and data
- `GET /restaurants`, `GET /menus`, `POST /orders` with idempotency key, `POST /orders/{id}/accept`, courier offer/accept, and status subscription.
- Snapshot menu item, price, modifiers, taxes, delivery address, and promised estimate into each order.
- Model order, payment authorization/capture/refund, restaurant decision, courier assignment, status timeline, and delivery proof independently.

## Main flows
1. Validate menu and service area; quote total and delivery estimate. On submit, authorize payment and create order. Duplicate client retry returns the same order.
2. Restaurant accepts or rejects within a deadline; rejection triggers payment void/refund and customer update.
3. Dispatch selects eligible couriers using location, capacity, and pickup ETA. Offers expire; reassignment is an explicit event.
4. Capture/settle on policy-defined milestone; reconcile with provider webhooks. Never derive paid status solely from the client redirect.

## Full-stack, scale, and operations
- Client/portals: role-specific flows, kitchen order queue, accessible status timeline, real-time reconnect, substitutions, and cancellation outcomes.
- Partition dispatch by service zone; cache menus but honor availability/price revalidation. Use event-driven projections for customer tracking.
- Secure customer address/location, restaurant and courier tenant access, payment data, signed proof-of-delivery media, and webhook processing.
- Track restaurant acceptance time, courier assignment time, cancellation/refund rate, ETA error, late delivery, and status/event lag.
- Test restaurant timeout, duplicate acceptance, courier reassignment, missing location, partial refund, and out-of-order provider events.

## Key trade-offs
- Batch dispatch can improve efficiency but increase delivery delay; use constraints and an explicit maximum wait.
- Favor correct order/payment state over real-time map freshness.

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Food delivery order‌ను ఏ భాగాలుగా విభజిస్తారు?
**సమాధానం:** Order, payment, restaurant preparation, courier assignment, delivery tracking వేర్వేరు lifecycle‌లుగా ఉంటాయి. ఒకే status field‌తో అన్ని actors స్థితులను కలపకుండా, స్పష్టమైన transitions/event‌లతో సమన్వయం చేస్తాను.

### 2. Restaurant order‌ను అంగీకరించకపోతే ఏమి చేయాలి?
**సమాధానం:** అంగీకారానికి deadline పెడతాను. Reject లేదా timeout అయితే order‌ను ఆపి, payment authorization‌ను void/refund చేసి, customer‌కు స్పష్టమైన update పంపుతాను.

### 3. Menu cache పాతదైతే తప్పు ధర ఎలా నివారిస్తారు?
**సమాధానం:** Menu cache browsing కోసం మాత్రమే. Checkoutలో ధర, item availability, modifiers‌ను authoritative source‌తో మళ్లీ తనిఖీ చేసి, మార్పు ఉంటే user‌కు confirm చేయిస్తాను.

### 4. Courier dispatch ఎలా పనిచేస్తుంది?
**సమాధానం:** Pickup location, courier location, capacity, current workload, ETA ఆధారంగా eligible courier‌లను ఎంపిక చేస్తాను. Offer‌కు expiry ఉంటుంది; decline/timeout వస్తే తదుపరి courier‌ను ప్రయత్నిస్తాను.

### 5. Order status update‌లు కోల్పోకుండా ఎలా చూస్తారు?
**సమాధానం:** Order state change‌తో outbox event‌ను అదే transaction‌లో రాస్తాను. Notification మరియు tracking projection consumerలు event ID ఆధారంగా idempotent‌గా update చేస్తాయి.

### 6. Courier location లభించకపోతే customer అనుభవం ఎలా ఉంచుతారు?
**సమాధానం:** చివరి location‌తో పాటు దాని timestamp చూపిస్తాను లేదా map‌ను తాత్కాలికంగా నిలిపి text status అందిస్తాను. Location లేకపోవడం వల్ల order lifecycle లేదా payment processing ఆగకూడదు.

### 7. Restaurant, courier, customer permissions ఎలా వేరు చేస్తారు?
**సమాధానం:** ప్రతి API request‌లో actor identityతో పాటు ఆ order‌పై వారి సంబంధాన్ని తనిఖీ చేస్తాను. Restaurant‌కు తన orders మాత్రమే, courier‌కు assign అయిన delivery మాత్రమే, customer‌కు తన order మాత్రమే అందుబాటులో ఉండాలి.

### 8. Duplicate order submission వల్ల రెండుసార్లు charge కాకుండా ఎలా నిరోధిస్తారు?
**సమాధానం:** Checkout‌కు idempotency key తీసుకొని order/payment attempt‌ను దానితో అనుసంధానిస్తాను. Provider request‌కూ స్థిరమైన key పంపి, webhook duplicateలను event IDతో deduplicate చేస్తాను.

### 9. Delivery ETA‌ను ఎలా అంచనా వేస్తారు?
**సమాధానం:** Restaurant preparation estimate, pickup travel time, courier availability, route/travel conditions కలిపి estimate చేస్తాను. ఇది estimate అని స్పష్టంగా చూపించి, కొత్త events వచ్చినప్పుడు update చేస్తాను.

### 10. Food delivery platform‌లో ఏ metrics‌ను పర్యవేక్షిస్తారు?
**సమాధానం:** Restaurant acceptance time, courier assignment time, ETA error, cancellation/refund, late delivery, status event lag, payment reconciliationలను చూస్తాను. ప్రతి దశకు owner, timeout, failure reason స్పష్టంగా ఉండాలి.

