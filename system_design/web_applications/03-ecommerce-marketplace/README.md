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

