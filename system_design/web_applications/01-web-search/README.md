# 01. Web search

**Reference pattern:** a public web search engine. This is a conceptual design, not a description of any particular provider's internals.

## Requirements and targets
- Users submit text queries and receive relevant, safe results quickly; support suggestions, filters, pagination, and spelling help.
- Crawl public pages politely, index updates, and handle deletions. Separate indexing freshness from query availability.
- Example targets to refine: search p95 below 300 ms, highly available query path, and index freshness within minutes for frequently crawled pages.

## High-level architecture
```mermaid
flowchart LR
  C[Browser / app] --> E[Edge + WAF]
  E --> Q[Query API]
  Q --> A[Autocomplete]
  Q --> R[Retrieval + ranking]
  R --> I[Inverted index shards]
  Q --> K[Query cache]
  S[Scheduler] --> F[Fetch workers]
  F --> W[Web documents]
  F --> P[Parse + canonicalize]
  P --> D[Deduplicate + policy]
  D --> X[Document store]
  D --> B[Index builder]
  B --> I
```

## Interfaces and data
- `GET /search?q=&cursor=&locale=` returns ranked snippets, canonical URLs, facets, and a continuation cursor. Validate length, encoding, and query complexity.
- `GET /suggest?q=` is independently rate-limited and may return approximate suggestions.
- Store crawled documents and metadata separately from inverted index postings. Index term -> document IDs, field positions, language, freshness, and quality signals.
- Use canonical URL/document IDs, crawl frontier state, robots/policy decisions, and index generation/version records. Avoid treating the index as the source of truth.

## Main flows
1. Query API normalizes text and locale, checks safe-search/policy constraints, retrieves candidate documents from multiple index shards, merges/ranks, then fetches snippets.
2. Crawler scheduler prioritizes discovered URLs by value and revisit age. Workers enforce per-origin limits, parse links/metadata, and send normalized documents to an indexing pipeline.
3. Publish immutable index segments and atomically switch an index-generation pointer; retain the prior generation for rollback.

## Full-stack, scale, and operations
- Browser: accessible result list, query history controls, keyboard navigation, debounced suggestions, URL-addressable query state, and clear no-result/error UI.
- Shard indexes by document ID or term ranges; replicate read shards, cache normalized popular queries, and bound fanout for expensive queries.
- Protect crawler against SSRF, private-address fetches, redirect abuse, malware, and unbounded decompression. Respect crawl policy; implement user privacy/deletion workflows.
- Track query p50/p95/p99, zero-result rate, click feedback, index age, crawl errors by host, queue lag, shard imbalance, and freshness. Do not log raw sensitive queries by default.
- Test ranking on judged query sets, crawl policy, parser fuzzing, index consistency, failover, and query load. Roll out ranking/index changes with offline evaluation and canaries.

## Key trade-offs
- Freshness vs indexing cost; recall vs latency; global index replication vs regional locality; query personalization vs privacy.
- Crawling and search are separate availability domains: keep serving a previous healthy index during ingestion failures.

