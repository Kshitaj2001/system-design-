# Delivery Semantics & Exactly-Once

Kafka doesn't force one delivery guarantee on you — you get to choose, and
the choice is almost entirely about **when you commit the offset relative to
when you process the record**.

## At-most-once
**Commit before processing.**

```
1. poll() record
2. commit offset
3. process record   <-- crash here = message is gone forever
```
If the consumer dies between steps 2 and 3, the offset is already committed,
so on restart it resumes *after* this record — it's silently skipped. Use
this only when occasional data loss is acceptable (e.g. non-critical metrics).

## At-least-once (most common default)
**Commit after processing.**

```
1. poll() record
2. process record
3. commit offset   <-- crash here = record gets reprocessed on restart
```
If the consumer dies between steps 2 and 3, the offset was never committed,
so on restart the same record is delivered again. This means your processing
logic must be **idempotent** (safe to run twice) if duplicates would cause
problems — e.g. use an idempotency key, upsert instead of insert, etc.

This is the default behavior most Kafka consumers use in practice, because
losing data is usually worse than occasionally reprocessing it.

## Exactly-once
Exactly-once requires two separate Kafka features working together:

### 1. Idempotent producer (`enable.idempotence=true`)
Prevents a *producer* from writing duplicate records if it retries a send
(e.g. due to a network timeout where the broker actually received it but the
ack was lost). Kafka assigns each producer a `PID` (producer ID) and each
message a sequence number; the broker de-duplicates on `(PID, sequence)`.

### 2. Transactions (read-process-write pattern)
For a consume → transform → produce pipeline, Kafka transactions let you
bundle **the offset commit and the output write into one atomic unit**:

```java
producer.beginTransaction();
producer.send(outputRecord);
producer.sendOffsetsToTransaction(offsetsToCommit, consumerGroupMetadata);
producer.commitTransaction();
```

Either both the output record and the offset commit succeed, or neither
does — a consumer reading the output topic with `isolation.level=read_committed`
will never see a "half-done" result. This is what Kafka Streams uses under
the hood for its exactly-once guarantee.

### Important nuance
"Exactly-once" in Kafka really means **exactly-once for Kafka-to-Kafka
pipelines** (or Kafka + a transactional external store using the
same-transaction offset trick from
[02-consumer-offsets-and-commits.md](02-consumer-offsets-and-commits.md#manual--external-offset-storage)).
If your consumer's side effect is something non-transactional (e.g. calling
a third-party HTTP API), you're back to at-least-once + idempotent handling
as your practical guarantee, since there's no way to atomically bundle an
external HTTP call with an offset commit.

## Summary table

| Guarantee | Commit timing | Failure mode | Typical use |
|---|---|---|---|
| At-most-once | Before processing | Message loss on crash | Metrics, logs, non-critical events |
| At-least-once | After processing | Duplicate processing on crash | Default for most systems; requires idempotent consumers |
| Exactly-once | Offset commit + output write in one transaction | None (atomic) | Kafka Streams, financial/critical pipelines, Kafka-to-Kafka |
