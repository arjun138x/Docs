# 09. Payment processing

**Reference pattern:** merchant-facing payment API with card authorization/capture and webhooks.

## Requirements and targets
- Create payment intent, authorize/capture/void/refund, query status, and notify merchant systems.
- Money movement must be auditable, retry-safe, and reconciled with external processor state. Availability is important, but never invent success when provider outcome is unknown.

## High-level architecture
```mermaid
flowchart LR
  M[Merchant backend] --> A[Payment API]
  A --> I[Intent service]
  I --> L[(Append-only ledger)]
  I --> R[Risk checks]
  I --> P[Processor adapter]
  P --> X[External processor]
  X --> W[Webhook ingress]
  W --> E[Event bus]
  E --> N[Merchant webhook delivery]
  E --> C[Reconciliation]
```

## Interfaces and data
- `POST /payment-intents` with merchant idempotency key; confirm/capture/void/refund; `GET /payment-intents/{id}`; signed webhook events.
- Store integer minor units plus ISO currency; immutable ledger entries, payment state transitions, provider references, fee, settlement, and refund linkage.
- Never store raw card data unless appropriately certified; use hosted fields/tokenization and isolate PCI-sensitive components.

## Main flows
1. Validate merchant, amount, currency, idempotency key, and risk policy; persist intent before calling provider.
2. Send provider request with a stable idempotency reference. On timeout mark outcome unknown/pending and query/reconcile; do not retry as a new charge.
3. Verify provider webhook signature and timestamp, deduplicate event ID, validate transition, append ledger record, then asynchronously deliver merchant webhook with retry/backoff.
4. Daily reconciliation compares internal ledger with provider reports and opens operational exceptions for mismatches.

## Full-stack, scale, and operations
- Merchant dashboard: clear pending/failed/succeeded states, searchable audit trail, role-based refund approval, webhook replay, and secret rotation.
- Partition by merchant/payment ID; ledger writes are authoritative and append-only. Read models can be asynchronously projected.
- Use mutual TLS where supported, encrypted/tokenized data, least privilege, dual control for sensitive actions, anomaly detection, and immutable audit records.
- Track authorization rate, unknown outcome age, webhook delivery lag, ledger imbalance, duplicate suppression, provider latency, and settlement variance.
- Test duplicate requests, timeout after provider success, out-of-order webhooks, partial refunds, currency rounding, reconciliation, and processor outage.

## Key trade-offs
- Prefer explicit `pending/unknown` over a false failure that might cause a second charge.
- Exactly-once delivery is not assumed: idempotency, immutable ledger entries, and reconciliation provide effectively-once business outcomes.

