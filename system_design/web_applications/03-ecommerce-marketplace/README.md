# 03. E-commerce marketplace

**Reference pattern:** a multi-seller online store with catalog, cart, checkout, and fulfillment.

## Requirements and targets
- Browse/search products, manage cart, quote shipping/tax, place orders, pay, track delivery, and request returns.
- Catalog reads can be eventually consistent; stock reservation, payment state, and order transitions need explicit correctness rules.
- Peak events create bursty reads and checkout contention; protect checkout rather than promise unlimited throughput.

## High-level architecture
```mermaid
flowchart LR
  C[Web / mobile] --> G[Edge + API gateway]
  G --> B[Catalog + search]
  G --> K[Cart]
  G --> O[Order / checkout]
  O --> I[Inventory reservation]
  O --> P[Payment provider]
  O --> Q[Outbox / event bus]
  Q --> F[Fulfillment]
  Q --> N[Notifications]
  B --> S[Search index]
  B --> D[(Product DB)]
  K --> R[(Cart store)]
```

## Interfaces and data
- `GET /products`, `POST /carts/{id}/items`, `POST /checkout/quote`, `POST /orders` with idempotency key, `GET /orders/{id}`.
- Product and seller, SKU/variant, price history, inventory by location, cart, order line snapshot, payment attempt, shipment, refund, and return.
- Snapshot price, tax, shipping, and product description used at purchase into the order; never recompute an old order from mutable catalog data.

## Main flows
1. Cart is a convenience view, not an inventory guarantee. Checkout revalidates price, eligibility, address, and availability.
2. Reserve inventory with an expiring reservation ID; authorize payment; commit order and publish `OrderPlaced` through transactional outbox. On failure release reservation/void authorization.
3. Consume fulfillment and notification events idempotently; model cancellation/refund as explicit state transitions, not deletion.

## Full-stack, scale, and operations
- Client: variant/stock clarity, accessible product pages, persistent cart, checkout validation, order status and retry-safe payment UX.
- Cache product reads and CDN assets; index catalog asynchronously. Partition inventory by SKU/location; queue or virtual-wait-room flash-sale traffic.
- Use strong authorization and seller/tenant isolation, payment tokenization, webhook signature verification, fraud controls, rate limits, and audit trails.
- Observe conversion funnel, checkout p95/error rate, reservation expiry, oversell/underfill, payment reconciliation gaps, search lag, and refund aging.
- Test concurrent last-unit purchase, duplicate checkout, payment timeout with unknown result, late webhook, partial shipment, and return/refund.

## Key trade-offs
- Overselling prevention vs inventory throughput; reserve only near checkout to avoid abandoned-cart stock locks.
- A saga coordinates stock, payment, and shipping; no distributed database transaction spans external providers.

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Cart‌లో చూపిన stock‌ను ఎందుకు హామీగా పరిగణించకూడదు?
**సమాధానం:** Cart‌లో ఉంచినంత మాత్రాన stock‌ను reserve చేస్తే abandoned carts inventoryని నిలిపేస్తాయి. Checkout సమయంలో availability, ధరను మళ్లీ నిర్ధారించి, పరిమిత గడువుతో reservation సృష్టిస్తాను.

### 2. Checkout‌లో inventory, payment‌ను ఎలా సమన్వయం చేస్తారు?
**సమాధానం:** Inventory reservation, payment authorization, order creation‌ను స్పష్టమైన state machine/saga‌గా నడుపుతాను. ఏ దశ విఫలమైనా reservation release లేదా authorization void వంటి compensation చేయాలి.

### 3. ఒకే చివరి వస్తువును ఇద్దరు కొనకుండా ఎలా నివారిస్తారు?
**సమాధానం:** Inventory authority వద్ద atomic conditional update లేదా reservation constraint ఉపయోగిస్తాను. Cache‌లోని stock సంఖ్యను నిర్ణయాత్మకంగా నమ్మను; చివరి నిర్ణయం transactional store‌లో జరుగుతుంది.

### 4. Duplicate checkout request వల్ల duplicate order రాకుండా ఎలా చూస్తారు?
**సమాధానం:** Client idempotency key పంపుతుంది; server ఆ key‌ను order/customer సందర్భంలో నిల్వ చేసి, retry వచ్చినప్పుడు అదే ఫలితాన్ని తిరిగి ఇస్తుంది. Payment provider‌కు కూడా స్థిరమైన idempotency reference పంపుతాను.

### 5. Product catalog‌ను ఎలా వేగవంతం చేస్తారు?
**సమాధానం:** CDN ద్వారా images/static content, cache ద్వారా ఎక్కువగా చదివే product details, search index ద్వారా filtering అందిస్తాను. ధర/stock వంటి మార్పులు event ద్వారా update అవుతాయి; checkoutలో మళ్లీ validate చేస్తాను.

### 6. Orderలో ధర మరియు product వివరాలను ఎందుకు snapshot చేస్తారు?
**సమాధానం:** Catalog తర్వాత మారినా కొనుగోలు జరిగినప్పుడు అంగీకరించిన ధర, tax, shipping, item వివరాలు order‌లో ఉండాలి. లేకపోతే పాత order‌ను ప్రస్తుత catalog‌తో తప్పుగా చూపించే ప్రమాదం ఉంది.

### 7. Payment provider timeout వస్తే ఏమి చేస్తారు?
**సమాధానం:** Timeout అంటే payment విఫలమైందని నిర్ధారణ కాదు; provider charge చేసి response కోల్పోయి ఉండవచ్చు. Order/payment‌ను pending లేదా unknown‌గా ఉంచి అదే idempotency reference‌తో status query/reconciliation చేస్తాను.

### 8. Flash sale సమయంలో వ్యవస్థను ఎలా రక్షిస్తారు?
**సమాధానం:** Virtual waiting room, per-item limits, rate limits, bounded concurrency, inventory partitioning ఉపయోగిస్తాను. Product browsing‌ను cache చేస్తాను; checkout traffic‌ను నియంత్రించి oversell జరగకుండా authoritative reservation చేస్తాను.

### 9. Order events‌ను సురక్షితంగా ఎలా publish చేస్తారు?
**సమాధానం:** Order DB transaction‌లో outbox record‌ను కూడా రాస్తాను. Background publisher event‌ను పంపుతుంది; consumer event ID ఆధారంగా deduplicate చేస్తుంది. దీంతో DB commit అయ్యి event మాయమయ్యే పరిస్థితి తగ్గుతుంది.

### 10. E-commerce checkout విజయాన్ని ఎలా కొలుస్తారు?
**సమాధానం:** Checkout p95/error rate, conversion, reservation expiry, oversell, payment unknown, refund, fulfillment delay వంటి metrics చూస్తాను. Latencyతో పాటు order/payment reconciliation లోపాలపై alerts ఉంచుతాను.

