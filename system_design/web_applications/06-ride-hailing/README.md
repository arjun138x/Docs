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

