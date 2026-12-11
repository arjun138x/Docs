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

