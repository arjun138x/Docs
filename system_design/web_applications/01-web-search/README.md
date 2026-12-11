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

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Search engine‌లో crawler మరియు query path‌ను ఎందుకు వేరు చేస్తారు?
**సమాధానం:** Crawling, parsing, indexing పనులు ఎక్కువ CPU/network వినియోగిస్తాయి; query path మాత్రం తక్కువ latencyతో ఫలితాలు ఇవ్వాలి. రెండింటిని వేరు చేస్తే crawler backlog వచ్చినా ఇప్పటికే ఉన్న index‌తో search అందించవచ్చు.

### 2. Inverted index అంటే ఏమిటి?
**సమాధానం:** ప్రతి పదానికి సంబంధించిన document IDs, వాటి స్థానాలు లేదా fields‌ను నిల్వ చేసే నిర్మాణం. Queryలోని పదాల postings‌ను కలిపి candidate documents‌ను త్వరగా పొందవచ్చు.

### 3. Crawl frontier‌ను ఎలా నిర్వహిస్తారు?
**సమాధానం:** కనుగొన్న URLs‌ను priority, చివరిసారి crawl చేసిన సమయం, host limits ఆధారంగా queue చేస్తాను. ఒక్క host‌పై అధిక requests పంపకుండా per-origin rate limit, robots/policy తనిఖీలు పాటిస్తాను.

### 4. Duplicate pages‌ను ఎలా గుర్తిస్తారు?
**సమాధానం:** URL normalization, canonical URL, content hash లేదా near-duplicate fingerprint ఉపయోగిస్తాను. Duplicate‌ను index చేయకుండా canonical document‌కు సూచించవచ్చు; కానీ వేర్వేరు భాషలు/ప్రాంతాల pages‌ను పొరపాటున కలపకూడదు.

### 5. Index freshness మరియు query availability మధ్య ఏ trade-off ఉంది?
**సమాధానం:** ప్రతి మార్పును వెంటనే index చేయడం ఖర్చుతో కూడుకున్నది. Immutable index segment‌లను background‌లో తయారుచేసి, పూర్తి అయిన generation‌ను atomically publish చేస్తాను; ingest విఫలమైతే పాత ఆరోగ్యకరమైన index‌తో సేవ కొనసాగుతుంది.

### 6. Search query latency‌ను ఎలా తగ్గిస్తారు?
**సమాధానం:** Query normalization, popular query cache, shard-level retrieval, bounded fanout, parallel ranking, చిన్న payloadలతో latency తగ్గిస్తాను. p95/p99 latency ఆధారంగా bottleneck‌ను గుర్తిస్తాను.

### 7. Index shards‌ను ఎలా scale చేస్తారు?
**సమాధానం:** Index‌ను shard చేసి, read-heavy workload కోసం replicas పెడతాను. Shard‌ల పరిమాణం, skew, query fanout‌ను గమనిస్తూ rebalancing చేస్తాను; ఒకే query అన్ని shards‌ను తప్పనిసరిగా తాకకుండా design చేస్తాను.

### 8. Ranking‌ను ఎలా మెరుగుపరుస్తారు?
**సమాధానం:** మొదట relevance, freshness, language, quality వంటి స్పష్టమైన signals‌తో baseline ranker నిర్మిస్తాను. Judged query set‌పై offline evaluation చేసి, పరిమిత canaryతో online metrics‌ను పోల్చుతాను; click data ఒక్కటినే relevance‌గా భావించను.

### 9. Crawler ద్వారా SSRF ప్రమాదాన్ని ఎలా తగ్గిస్తారు?
**సమాధానం:** Private/internal IP ranges‌ను నిరాకరిస్తాను, DNS resolution మరియు redirects‌ను మళ్లీ తనిఖీ చేస్తాను, egress‌ను isolate చేస్తాను, response size/time limits పెడతాను. Crawler‌కు internal credentials లేదా అనవసర network access ఇవ్వను.

### 10. Search‌లో ఏ metrics‌ను పర్యవేక్షిస్తారు?
**సమాధానం:** Query p95/p99, error rate, zero-result rate, index freshness, shard imbalance, crawl failures, queue lag, cache hit ratio‌ను చూస్తాను. Query logs‌లో వ్యక్తిగత లేదా సున్నితమైన పదాలు అవసరానికి మించి నిల్వ చేయను.

