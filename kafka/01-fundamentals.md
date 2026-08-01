# Kafka Fundamentals

## What Kafka is
Kafka is a distributed, append-only log system. Producers write records to
**topics**; consumers read them back. Unlike a traditional queue, records are
not deleted when read — they're retained per a retention policy (time or
size based), so multiple independent consumers can read the same data at
their own pace.

## Core building blocks

| Concept | What it is |
|---|---|
| **Broker** | A single Kafka server. A cluster is made of many brokers. |
| **Topic** | A named stream of records (e.g. `orders`, `payments`). |
| **Partition** | A topic is split into ordered, append-only partitions. Order is only guaranteed *within* a partition, not across partitions. |
| **Offset** | A monotonically increasing integer identifying a record's position within a partition. |
| **Replica** | A copy of a partition kept on another broker for fault tolerance. One replica is the **leader** (handles all reads/writes); others are **followers** (replicate from the leader). |
| **Producer** | Writes records to a topic, optionally choosing a partition (by key hash, round-robin, or explicitly). |
| **Consumer** | Reads records from a partition, tracking its own offset. |
| **Consumer Group** | A set of consumers that cooperatively read a topic — each partition is assigned to exactly one consumer within the group at a time, so the group as a whole processes every message once. |

## Why partitions matter
Partitions are Kafka's unit of **parallelism** and **ordering**:
- Throughput scales by adding partitions (more parallel consumers).
- Ordering guarantees only apply per-partition — if you need strict ordering
  for a given entity (e.g. a specific user's events), you route all its
  records to the same partition via a partition key.

```mermaid
flowchart TB
    subgraph Topic: orders
        P0["Partition 0: [msg0][msg1][msg2][msg3]..."]
        P1["Partition 1: [msg0][msg1][msg2]..."]
        P2["Partition 2: [msg0][msg1]..."]
    end
    Producer --> P0
    Producer --> P1
    Producer --> P2
    P0 --> C1[Consumer A]
    P1 --> C2[Consumer B]
    P2 --> C2
```

Here, Consumer A and Consumer B are in the same consumer group. Kafka assigns
partitions 0 to A, and partitions 1 & 2 to B — no two consumers in the same
group ever read the same partition simultaneously.

## Replication and leaders
- Each partition has a **leader** replica (handles all reads and writes) and
  zero or more **follower** replicas (replicate the log from the leader).
- If the leader broker dies, one of the in-sync followers (an **ISR** — In-Sync
  Replica) is elected as the new leader.
- `acks` on the producer controls durability: `acks=0` (fire and forget),
  `acks=1` (leader only), `acks=all`/`-1` (leader + all ISR followers must
  acknowledge before the write is considered successful).

## Next
See [Consumer Offsets & Commits](02-consumer-offsets-and-commits.md) for how
consumers track and persist their read position — the "commit" mechanism.
