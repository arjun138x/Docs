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

