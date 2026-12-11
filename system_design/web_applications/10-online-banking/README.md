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

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Banking ledger‌లో double-entry accounting ఎందుకు ఉపయోగిస్తారు?
**సమాధానం:** ప్రతి ఆర్థిక మార్పుకు సమానమైన debit, credit postings ఉండటం వల్ల journal balance‌ను ధృవీకరించవచ్చు. Balancing invariant‌ను database transactionలో enforce చేసి, correction కోసం compensating entries వాడతాను.

### 2. Balance‌ను ఎలా లెక్కిస్తారు?
**సమాధానం:** Posted ledger entries నుంచి authoritative balance వస్తుంది; pending holds‌ను వేరుగా చూపించి available balance‌ను policy ప్రకారం లెక్కిస్తాను. Read projection వాడితే దాని freshness‌ను వినియోగదారునికి స్పష్టంగా తెలియజేయాలి.

### 3. ఒకేసారి రెండు transfers వల్ల overdraft కాకుండా ఎలా చేస్తారు?
**సమాధానం:** Account-level balance/limit check మరియు hold creation‌ను transactionally serialize లేదా conditional update చేస్తాను. కేవలం ముందుగా చదివిన balance‌పై నిర్ణయం తీసుకోను; concurrency testలతో invariant‌ను నిర్ధారిస్తాను.

### 4. External transfer timeout అయితే?
**సమాధానం:** Rail request స్వీకరించబడిందో లేదో తెలియకపోవచ్చు. Transfer‌ను pendingగా ఉంచి idempotent reference‌తో rail status/reconciliation చేస్తాను; మళ్లీ కొత్త transfer‌ను సృష్టించను.

### 5. Available balance, posted balance మధ్య తేడా ఏమిటి?
**సమాధానం:** Posted balance ఇప్పటికే ledger‌లో స్థిరపడిన లావాదేవీల మొత్తం. Available balance‌లో pending holds, authorizations, policy limits పరిగణించబడతాయి; UIలో రెండింటినీ గందరగోళం లేకుండా చూపాలి.

### 6. Banking audit trail ఎలా రూపొందిస్తారు?
**సమాధానం:** Actor, action, account/reference, timestamp, outcome వంటి tamper-evident audit event‌లను append చేస్తాను. సున్నితమైన credential లేదా పూర్తి రహస్యాలను logs‌లో రాయకుండా, staff access‌ను కూడా audit చేస్తాను.

### 7. Fraud checks‌ను ఏ దశలో అమలు చేస్తారు?
**సమాధానం:** Login, beneficiary మార్పు, transfer సృష్టి వంటి కీలక దశల్లో risk, limits, velocity నియమాలను అమలు చేస్తాను. అవసరమైతే step-up authentication లేదా reviewకు పంపుతాను; fraud signal‌ను client‌కు బహిర్గతం చేయను.

### 8. Banking‌లో read replica ఉపయోగించవచ్చా?
**సమాధానం:** Statement/history వంటి reads‌కు replica ఉపయోగించవచ్చు, కానీ stale balance‌పై కొత్త debit నిర్ణయం తీసుకోకూడదు. Money movement authoritative ledger/transaction path‌లోనే consistencyతో జరగాలి.

### 9. Failover తర్వాత ledger integrity ఎలా ధృవీకరిస్తారు?
**సమాధానం:** Backup restore, journal balance, sequence continuity, external rail reconciliationలను పరీక్షిస్తాను. Failover runbook‌లో write fencing ఉండాలి, లేకపోతే రెండు regions ఒకేసారి conflicting postings చేయవచ్చు.

### 10. Banking system‌లో ఏ trade-off ముఖ్యమైనది?
**సమాధానం:** Availability కోసం authorization లేదా balance correctness‌ను దాటవేయలేం. అవసరమైతే money movement‌ను తాత్కాలికంగా నిలిపి read-only సమాచారం అందిస్తాను; customer‌కు pending స్థితి స్పష్టంగా తెలియజేస్తాను.

