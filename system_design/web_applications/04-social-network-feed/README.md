# 04. Social network and feed

**Reference pattern:** profiles, follow graph, posts, reactions, and a personalized home feed.

## Requirements and targets
- Create/view profiles and posts, follow/unfollow, react/comment, report content, and scroll a ranked feed.
- New posts should appear promptly; feeds may be eventually consistent. Privacy and block relationships must be enforced at read time or safely materialized.

## High-level architecture
```mermaid
flowchart LR
  C[Web / mobile] --> A[API]
  A --> P[Post service] --> D[(Post DB)]
  A --> G[Graph service] --> R[(Follow graph)]
  P --> E[Outbox / event bus]
  E --> F[Feed fanout workers]
  F --> H[(Feed candidate store)]
  C --> Q[Feed API] --> H
  Q --> S[Ranker]
  S --> P
  E --> M[Media processing + CDN]
  E --> T[Moderation]
```

## Interfaces and data
- `POST /posts`, `GET /feed?cursor=`, `POST /users/{id}/follow`, `POST /posts/{id}/reactions`, `POST /reports`.
- Users, follow edges, posts/media, reactions, comments, feed candidates, blocks/mutes, and moderation decisions.
- Store the canonical post separately from derived feed entries. Cursor pagination uses stable sort keys (time plus ID), not offset scans.

## Main flows
1. Post write stores metadata and outbox event; media uploads directly to object storage and is scanned/transcoded before public delivery.
2. Fanout-on-write populates follower timelines for ordinary accounts. For high-follower accounts, fanout-on-read merges their recent posts into the candidate set.
3. Feed read filters blocked/private/removed content, ranks candidates, hydrates bounded details, and returns a cursor. Cache short-lived feed pages carefully.

## Full-stack, scale, and operations
- Client: virtualized feed, optimistic reactions with rollback, upload progress, privacy controls, moderation/report UX, and accessible media alternatives.
- Partition posts by author/time; shard graph/feed stores by user. Avoid unbounded fanout; batch writes and cap candidate hydration.
- Enforce audience visibility and blocks on every relevant path, including caches and search. Add abuse detection, content reporting, rate limits, and deletion propagation.
- Track feed latency, freshness, fanout lag, ranker quality, cache hit rate, moderation SLA, report backlog, and privacy-filter drops.
- Test concurrent follow/unfollow, deleted/private posts in cached feeds, duplicate reactions, viral-post load, and ranking rollback.

## Key trade-offs
- Fanout-on-write improves read latency but amplifies writes; hybrid fanout handles celebrity accounts.
- Ranking is a quality product decision: keep an understandable chronological fallback and avoid making moderation dependent on ranking availability.

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. Feed‌ను fanout-on-write లేదా fanout-on-read ఎలా ఎంచుకుంటారు?
**సమాధానం:** సాధారణ account‌ల కోసం publish సమయంలో followers feed‌కు candidate చేర్చడం read‌ను వేగవంతం చేస్తుంది. చాలా followers ఉన్న account‌లను ప్రతి follower‌కు fanout చేయడం ఖరీదైనది కాబట్టి, వారి posts‌ను feed read సమయంలో merge చేసే hybrid విధానం వాడుతాను.

### 2. Feed pagination‌ను స్థిరంగా ఎలా ఉంచుతారు?
**సమాధానం:** Offset pagination‌కు బదులుగా timestamp‌తో పాటు unique post ID కలిపిన cursor ఇస్తాను. కొత్త posts వచ్చినా ఇప్పటికే చదువుతున్న feed‌లో duplicate లేదా skip తగ్గుతుంది.

### 3. Feedలో post delete లేదా private అయితే ఏమి చేయాలి?
**సమాధానం:** Feed entry ఒక derived candidate మాత్రమే; అది access‌ను హామీ ఇవ్వదు. Read సమయంలో canonical post status, audience, block/privacy నియమాలను మళ్లీ తనిఖీ చేసి, cache‌లను కూడా invalidate లేదా expire చేస్తాను.

### 4. Viral post వల్ల fanout వ్యవస్థ overload కాకుండా ఎలా చూస్తారు?
**సమాధానం:** High-follower accounts‌ను fanout-on-readగా గుర్తించి, worker batch size, queue concurrency, per-author limits నియంత్రిస్తాను. Queue lag, hot partition‌లను scale කරి backpressure ఇస్తాను.

### 5. Post creation మరియు fanout మధ్య event loss నివారించేది ఎలా?
**సమాధానం:** Post database transaction‌తో పాటు outbox event రాస్తాను. Publisher retry చేయగలదు; fanout consumer post ID, follower ID ఆధారంగా idempotent‌గా పనిచేస్తుంది.

### 6. Ranking service విఫలమైతే feed ఎలా అందిస్తారు?
**సమాధానం:** Ranking‌ను core post read path‌కి పూర్తిగా coupled చేయను. Ranking అందుబాటులో లేకపోతే chronological లేదా సరళమైన fallback feed ఇస్తాను; privacy/moderation checks మాత్రం తప్పనిసరిగా అమలు చేస్తాను.

### 7. Social graph‌ను ఎలా నిల్వ చేసి scale చేస్తారు?
**సమాధానం:** User-to-following, follower-to-user adjacency‌ను query pattern‌కు అనుగుణంగా నిల్వ చేస్తాను; read/write దిశలు వేర్వేరు indexలుగా ఉండవచ్చు. User ID ఆధారంగా partition చేసి, celebrity nodeలు సృష్టించే hot partition‌లను ప్రత్యేకంగా నిర్వహిస్తాను.

### 8. Reaction endpoint‌ను idempotent‌గా ఎలా చేస్తారు?
**సమాధానం:** ఒక user-post జంటకు ఒకే reaction record ఉండే uniqueness నియమం పెడతాను. Toggle request కంటే explicit add/remove operation సులభంగా retry చేయవచ్చు; client optimistic state‌ను server response‌తో సమన్వయం చేస్తాను.

### 9. Media upload భద్రతను ఎలా నిర్వహిస్తారు?
**సమాధానం:** Client‌కు short-lived upload URL ఇచ్చి, file type/size పరిమితులు, malware scan, transcoding, moderation checks చేస్తాను. Validation పూర్తయ్యే వరకు media‌ను public‌గా అందించను.

### 10. Feed నాణ్యత మరియు ఆరోగ్యాన్ని ఎలా కొలుస్తారు?
**సమాధానం:** Feed latency, freshness, candidate count, ranking fallback, fanout lag, cache hit ratio, report/moderation SLAలను కొలుస్తాను. Quality కోసం offline evaluation మరియు user feedback వాడతాను; raw engagement ఒక్కటే విజయంగా పరిగణించను.

