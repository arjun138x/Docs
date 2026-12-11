# 10. Online banking

**Reference pattern:** authenticated accounts, balances, statements, and transfers. Real deployments require jurisdiction-specific controls and expert review.

## Requirements and targets
- View accounts/transactions, initiate internal or external transfers, manage beneficiaries, and receive alerts.
- Ledger postings must be durable and balanced; displayed balances must clearly distinguish posted and pending amounts.
- Design for sensitive data, fraud, audit, and recovery; regulatory requirements vary by country.

## High-level architecture
```mermaid
flowchart LR
  C[Web / mobile] --> E[WAF + identity]
  E --> B[Banking API]
  B --> A[Account service]
  B --> T[Transfer orchestrator]
  T --> F[Fraud / limits]
  T --> L[(Double-entry ledger)]
  T --> X[Payment rail adapter]
  X --> R[External rail]
  L --> S[Statement projection]
  T --> N[Notifications]
```

## Interfaces and data
- `GET /accounts`, `GET /accounts/{id}/transactions?cursor=`, `POST /transfers` with idempotency key and step-up authentication.
- Account, ledger account, debit/credit posting, hold, transfer, beneficiary, authorization, limits, and immutable audit event.
- Amount is integer minor units with currency. Enforce balanced journal entries and immutable corrections via compensating entries.

## Main flows
1. Authenticate strongly and check account ownership, device/risk signals, beneficiary policy, limits, and available balance.
2. Create transfer intent and place hold atomically with ledger rules. For external rails, use a durable state machine: submitted -> pending -> settled/returned.
3. Consume signed rail/provider updates idempotently; reconcile settlement files. Return results to the customer without exposing internal fraud signals.

## Full-stack, scale, and operations
- Client: accessible transaction history, clear pending/posted distinction, confirmation with recipient/amount, step-up flow, and safe session expiry.
- Strongly consistent ledger per account/transfer; replicas and statement projections can serve reads with visible freshness semantics.
- MFA/passkeys, secure session management, transaction signing/step-up, encryption, role separation, velocity controls, fraud review, and tamper-evident audit.
- Monitor ledger balance invariants, transfer state age, rail rejection/return rates, login anomalies, reconciliation breaks, and recovery drills.
- Test simultaneous debits, retry/timeout ambiguity, returned payments, hold expiry, daylight-saving/timezone display, and disaster restore.

## Key trade-offs
- A transfer spanning ledger and external rail is a saga; design compensations and customer-visible pending states rather than a distributed ACID transaction.
- Availability must not bypass authorization, balance, or fraud controls.

