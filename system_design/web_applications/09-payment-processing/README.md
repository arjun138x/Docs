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

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Payment APIలో idempotency key ఎందుకు అవసరం?
**సమాధానం:** Client timeout తర్వాత అదే request‌ను retry చేయవచ్చు. స్థిరమైన idempotency key‌ను నిల్వ చేసి, retryకి కొత్త charge సృష్టించకుండా మొదటి payment attempt స్థితినే తిరిగి ఇస్తాను.

### 2. Processor timeout అయితే payment‌ను failed‌గా గుర్తించాలా?
**సమాధానం:** వెంటనే కాదు. Processor charge పూర్తి చేసి response మాత్రమే కోల్పోయి ఉండవచ్చు. Payment‌ను pending/unknown‌గా ఉంచి, అదే reference‌తో provider status query లేదా reconciliation చేస్తాను.

### 3. Payment ledger‌ను append-onlyగా ఎందుకు ఉంచుతారు?
**సమాధానం:** ఆర్థిక చరిత్రను audit చేయడానికి పాత entryలను మార్చకుండా ఉంచాలి. తప్పును సరిచేయడానికి అసలు entry తొలగించకుండా compensating debit/credit entries జతచేస్తాను.

### 4. Payment state, ledger entryల సంబంధం ఏమిటి?
**సమాధానం:** Payment state machine ప్రస్తుత workflow స్థితిని సూచిస్తుంది; ledger మాత్రం జరిగిన ఆర్థిక ప్రభావాల రికార్డు. State update, అవసరమైన ledger posting ఒకే నియంత్రిత transactionలో లేదా idempotent event workflowలో ఉండాలి.

### 5. Webhook‌ను ఎలా సురక్షితంగా ప్రాసెస్ చేస్తారు?
**సమాధానం:** Signature, timestamp, provider account ధృవీకరించి, event IDతో duplicateలను నిరోధిస్తాను. Event‌ను durableగా స్వీకరించిన తర్వాతే acknowledgement ఇస్తాను; business processing‌ను retry చేయగలిగేలా చేస్తాను.

### 6. Refund‌ను ఎలా నిర్వహిస్తారు?
**సమాధానం:** Refund‌ను అసలు payment‌కు link చేసి, మొత్తం refunded విలువ capture చేసిన మొత్తాన్ని మించకుండా constraint పెడతాను. Partial refundలు, retryలు, provider confirmationలను ప్రత్యేకంగా ట్రాక్ చేస్తాను.

### 7. Reconciliation ఎందుకు అవసరం?
**సమాధానం:** Internal API, network, webhookలు విఫలమైనా provider వద్ద వాస్తవంగా ఏం జరిగిందో వేరుగా ఉండవచ్చు. Provider reports‌ను ledger‌తో పోల్చి missing, duplicate, mismatched transactions‌ను గుర్తించి పరిష్కరిస్తాను.

### 8. Card data భద్రతను ఎలా పరిమితం చేస్తారు?
**సమాధానం:** సాధ్యమైనప్పుడు hosted fields/tokenization ఉపయోగించి raw card data‌ను మా backend‌కు రానివ్వను. అవసరమైన భాగాలను వేరుచేసి, access, logging, encryption, retention‌ను నియంత్రిస్తాను; సంబంధిత PCI బాధ్యతలను పరిశీలిస్తాను.

### 9. External processor adapter ఎందుకు ఉపయోగపడుతుంది?
**సమాధానం:** Provider-specific APIలు, retry semantics, status mappingలను adapter‌లో పరిమితం చేయవచ్చు. అయినా వేర్వేరు providerల ప్రవర్తన ఒకేలా ఉంటుందని ఊహించకుండా ప్రతి adapter‌కు contract tests అవసరం.

### 10. Payment service ఆరోగ్యాన్ని ఏ metrics‌తో కొలుస్తారు?
**సమాధానం:** Authorization rate, provider latency, unknown state age, webhook lag, duplicate suppression, ledger imbalance, settlement varianceలను చూస్తాను. డబ్బు తేడాలు సాధారణ API errors కంటే ప్రత్యేకంగా alert కావాలి.

