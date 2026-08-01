# Kafka Learning Notes

A structured set of notes for learning Apache Kafka, from basic architecture
to the details of how consumer offset commits work. Read in order.

1. [Fundamentals](01-fundamentals.md) — brokers, topics, partitions, producers, consumers
2. [Consumer Offsets & Commits](02-consumer-offsets-and-commits.md) — the core mechanism: how Kafka tracks "what have I read"
3. [Delivery Semantics & Exactly-Once](03-delivery-semantics.md) — at-most-once, at-least-once, exactly-once, and how commit timing decides which one you get
4. [Quick Reference / Cheat Sheet](04-quick-reference.md) — interview-style quick answers

## Why this matters

Kafka's big architectural trick is that **the broker doesn't track per-consumer
read progress**. Consumers track their own progress via **offsets**, and
"committing" an offset is just writing a small record that says "I'm done up
to here." Everything about delivery guarantees (at-least-once vs
at-most-once vs exactly-once) falls out of *when* that commit happens
relative to *when processing happens*.

```mermaid
flowchart LR
    P[Producer] -->|writes records| T[(Topic Partition Log)]
    T -->|poll/read| C[Consumer]
    C -->|process record| APP[App logic / side effects]
    APP -->|commit offset| OFF[(__consumer_offsets topic)]
    OFF -.->|resume point on restart/rebalance| C
```
