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

