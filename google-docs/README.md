# Google Docs — Collaborative Text Editor (System Design)

Notes on designing a real-time collaborative document editor (the "Google
Docs" system design interview problem). Read in order — each file builds on
the last.

1. [Requirements & Core Entities](01-requirements-and-entities.md)
2. [API Design](02-api-design.md)
3. [Operational Transformation (OT)](03-operational-transformation.md) — the heart of the problem
4. [CRDTs — the alternative approach](04-crdts.md)
5. [High-Level Design](05-high-level-design.md) — write path, read path, presence
6. [Scaling WebSockets](06-scaling-websockets.md) — consistent hashing, ZooKeeper
7. [Storage & Compaction](07-storage-and-compaction.md)
8. [Further Deep Dives](08-further-deep-dives.md) — read-only mode, versioning, memory, offline

## The one-sentence version

Every edit a user makes is a small **operation** (insert/delete at a
position), not a full document snapshot. Operations are contextual — they
assume a specific document state — so when operations from different users
arrive out of order, the server (or peers, in a CRDT system) must
**transform** them so everyone converges on the same final document,
regardless of arrival order.

```mermaid
flowchart LR
    A[Editor A types] -->|INSERT op| DS[Document Service]
    B[Editor B types] -->|DELETE op| DS
    DS -->|transform against ops already applied| LOG[(Ops Log — append only)]
    LOG -->|broadcast transformed op| A
    LOG -->|broadcast transformed op| B
```

## Why this pairs well with the Kafka notes

The [Kafka notes](../kafka/README.md) in this repo cover an append-only,
ordered, partitioned log with consumers tracking their own read position.
This problem reuses that exact mental model for the **document operations
log** (append-only, partitioned by document ID, ordered by sequence) — and
one of the deep-dive questions (scaling read-only viewers) is a natural fit
for a Kafka-style pub/sub fan-out.
