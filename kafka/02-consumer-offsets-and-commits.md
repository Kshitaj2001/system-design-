# Consumer Offsets & Commits

This is the mechanism most people mean when they ask "how does committing
work in Kafka?"

## The core idea
Kafka brokers **do not track what each consumer has read**. Tracking is the
consumer's job. Each consumer (or consumer group) remembers, per partition,
the offset of the next record it needs to read. **Committing** an offset
means persisting that number back to Kafka so that:

- if the consumer crashes and restarts, it knows where to resume
- if the consumer group rebalances (a member joins/leaves), the new owner of
  a partition knows where to resume

## Where committed offsets live
Since Kafka 0.9, committed offsets are stored in an internal, compacted,
replicated topic called `__consumer_offsets` (before that, Zookeeper was
used — you may still see this in old diagrams).

- Key: `(group.id, topic, partition)`
- Value: `(offset, metadata, timestamp)`
- Because the topic is **log-compacted**, only the latest offset per key is
  kept long-term — old commits are garbage collected, but the topic behaves
  like normal Kafka data otherwise (replicated, durable, ordered per
  partition).

A **group coordinator** — one broker per consumer group — owns this topic's
relevant partition and handles `OffsetCommitRequest` / `OffsetFetchRequest`
calls from consumers.

```mermaid
sequenceDiagram
    participant Consumer
    participant Coordinator as Group Coordinator (broker)
    participant Log as __consumer_offsets topic

    Consumer->>Coordinator: poll() records from assigned partitions
    Consumer->>Consumer: process records
    Consumer->>Coordinator: OffsetCommitRequest(topic, partition, offset)
    Coordinator->>Log: append (group, topic, partition) -> offset
    Log-->>Coordinator: ack
    Coordinator-->>Consumer: commit success
```

## Commit APIs (Java client, conceptually the same in other languages)

| API | Behavior |
|---|---|
| `enable.auto.commit=true` (default) | Client library commits the latest *returned* offset automatically in the background every `auto.commit.interval.ms` (default 5000ms). Simple, but you don't control exactly when it happens relative to your processing. |
| `commitSync()` | Blocks until the broker acknowledges the commit. Safe (you know it succeeded or get an exception), but adds latency to your processing loop. Typically retried automatically by the client on retriable errors. |
| `commitAsync()` | Non-blocking; takes an optional callback for success/failure. Faster, but responses can arrive out of order — a stale success callback could overwrite a newer commit if you're not careful, so it's common to use `commitSync()` only on shutdown/rebalance and `commitAsync()` in the steady-state loop. |
| `commitSync(Map<TopicPartition, OffsetAndMetadata>)` | Commit specific partitions/offsets rather than "everything consumed so far" — used for fine-grained or batched control. |

## Granularity
- Commits are **per partition** offset, but one call can atomically commit a
  batch of partitions at once (a map of partition → offset).
- You can commit after every single record (safest against reprocessing,
  highest overhead) or after a batch from `poll()` (typical: process N
  records, then commit once).

## Rebalances and commits
When a consumer joins or leaves a group, Kafka triggers a **rebalance**:
partitions get reassigned among the group's members. This matters for
commits because:

- The `ConsumerRebalanceListener` callback `onPartitionsRevoked()` fires
  *before* a partition is taken away from you — this is the right place to
  do a final `commitSync()` so the next owner resumes exactly where you left
  off, instead of reprocessing or skipping records.
- `onPartitionsAssigned()` fires when you're handed new partitions — you can
  optionally seek to a specific offset here (e.g. for custom offset storage).

## Committing before vs after processing
This single decision point is what determines your delivery guarantee — see
[03-delivery-semantics.md](03-delivery-semantics.md) for the full breakdown:

```mermaid
flowchart LR
    subgraph "Commit BEFORE processing"
        A1[poll record] --> A2[commit offset] --> A3[process record] --> A4{crash?}
        A4 -->|yes, mid-process| A5[message lost — never reread: at-most-once]
    end
```

```mermaid
flowchart LR
    subgraph "Commit AFTER processing"
        B1[poll record] --> B2[process record] --> B3{crash before commit?}
        B3 -->|yes| B4[message reprocessed on restart: at-least-once]
        B3 -->|no| B5[commit offset]
    end
```

## Manual / external offset storage
Some systems don't use `__consumer_offsets` at all — they store the offset
in their own database, **in the same transaction as the processing result**.
E.g., "process record, write result to Postgres row, and store the consumed
offset in the same Postgres transaction." On restart, the consumer reads the
last offset from Postgres and calls `seek()` to that position instead of
relying on Kafka's stored commit. This gives you exactly-once semantics with
respect to that external system, because the offset update and the side
effect are atomic together.
