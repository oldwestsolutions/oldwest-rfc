# RFC-0001: Platform Architecture

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Author(s)** | @oldwest/core-team |
| **Created** | 2026-07-01 |
| **Updated** | 2026-07-09 |

## Summary

Define the high-level architecture for OldWest as a modular, microservice-ready monolith evolving toward distributed services.

## Motivation

OldWest must scale from a small contributor team to thousands of developers and millions of users over a decade. We need an architecture that supports incremental growth without premature complexity.

## Detailed Design

### Phase 1 (v0.1–0.5): Modular Monolith

```
oldwest-web (Next.js) → oldwest-api (Node.js/Fastify) → PostgreSQL + Redis
```

### Phase 2 (v1.0): Service Extraction

Extract when independent scaling is needed:
- oldwest-search (Rust/Meilisearch)
- oldwest-media (Go/asset pipeline)
- oldwest-ai (Python/inference)

### Phase 3 (v2.0+): Federation

ActivityPub-compatible federation for cross-instance communities.

### Core Services

| Service | Responsibility |
|---------|---------------|
| Identity | Auth, profiles, reputation |
| Communities | Subreddits/Discord-like servers |
| Content | Posts, threads, messages |
| Real-time | WebSocket chat, notifications |
| Rewards | Contribution tracking, EtherBranch |
| Search | Full-text and semantic search |
| Media | Upload, transcode, CDN |
| Moderation | Policy enforcement, reports |

### Data Store

- **PostgreSQL** — primary data (users, content, governance)
- **Redis** — cache, sessions, pub/sub
- **S3-compatible** — media objects
- **Meilisearch** — search index

## Drawbacks

- Monolith may require careful module boundaries
- Federation adds significant complexity in v2.0

## Alternatives

- **Microservices from day one** — Rejected: premature for v0.1
- **Single SQLite database** — Rejected: won't scale

## Implementation Plan

1. v0.1: Monolith with clear module boundaries
2. v0.5: Extract search service
3. v1.0: Extract media pipeline
4. v2.0: Federation protocol
