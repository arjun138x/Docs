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

