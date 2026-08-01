# Kafka Quick Reference / Cheat Sheet

Fast answers for interviews or quick recall.

**Q: What is an offset?**
A monotonically increasing integer marking a record's position in a
partition. Unique per partition, not global to the topic.

**Q: What does "committing an offset" mean?**
Persisting "I've processed up to offset N in this partition" so that on
restart or rebalance, reading resumes from N+1 instead of from the
beginning or from wherever an in-memory pointer happened to be.

**Q: Where are committed offsets stored?**
In an internal Kafka topic, `__consumer_offsets` (compacted, replicated).
Pre-0.9 Kafka used Zookeeper for this.

**Q: Auto-commit vs manual commit?**
Auto-commit (`enable.auto.commit=true`) commits on a timer in the
background — simple but you don't control exact timing. Manual
(`commitSync`/`commitAsync`) gives you control over exactly when the commit
happens relative to processing, which is what determines your delivery
guarantee.

**Q: `commitSync()` vs `commitAsync()`?**
`commitSync()` blocks until acked (safe, slower, easy to reason about).
`commitAsync()` is non-blocking with a callback (faster, but responses can
arrive out of order — common pattern: `commitAsync()` in the main loop,
`commitSync()` on shutdown).

**Q: How do you get at-least-once semantics?**
Commit the offset *after* successfully processing the record. If a crash
happens before the commit, the record is redelivered — so your processing
must be idempotent.

**Q: How do you get at-most-once semantics?**
Commit the offset *before* processing. If a crash happens during
processing, the record is never redelivered — it's silently lost.

**Q: How do you get exactly-once semantics?**
Use an idempotent producer (`enable.idempotence=true`) plus Kafka
transactions, committing the offset (`sendOffsetsToTransaction`) in the
same transaction as the record you produce downstream. Only guarantees
exactly-once within Kafka-to-Kafka (or Kafka + transactional store)
pipelines.

**Q: What triggers a consumer group rebalance?**
A consumer joining, leaving (including crashing and missing heartbeats), or
a change in the number of partitions for a subscribed topic.

**Q: Why commit in `onPartitionsRevoked()`?**
Because it fires right before a partition is taken from you during a
rebalance — committing there ensures the next owner resumes exactly where
you left off, avoiding reprocessing or gaps.

**Q: What happens if there's no committed offset for a partition (new
consumer group)?**
`auto.offset.reset` decides: `earliest` (start from the beginning of the
log) or `latest` (start from new records only, default).

**Q: Can two consumers in the same group read the same partition at the
same time?**
No — Kafka guarantees each partition is owned by exactly one consumer
within a group at any given time. That's the whole mechanism that makes
"each message processed once by the group" work.
