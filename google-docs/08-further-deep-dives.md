# Further Deep Dives (open discussion)

Google Docs is built by thousands of engineers — no single design doc
covers everything. These are natural follow-up questions an interviewer
might push into, with a starting-point answer for each.

## 1) Read-only mode
Beyond the ~100-editor cap, additional joiners become viewers only. Viewers
don't need to participate in OT at all (they never generate ops), which
changes the scaling shape completely: instead of "a small number of
tightly-coupled writers on one server," you need "fan out one stream of
updates to a potentially unbounded number of passive readers."

A natural fit: don't route viewers through the same tightly-coupled
WebSocket-per-document-owner model at all. Instead, fan updates out through
a **pub/sub layer** (this is where the [Kafka notes](../kafka/README.md) in
this repo connect directly — a topic per popular document, or a sharded
topic scheme, lets you fan out to arbitrarily many read replicas/edge
servers without every viewer connection needing to be co-located with the
writers). Viewers can also tolerate slightly more staleness than editors,
loosening the low-latency requirement in exchange for scale.

## 2) Versioning
Extends the snapshot/compaction idea from
[07-storage-and-compaction.md](07-storage-and-compaction.md): instead of
*discarding* old operations once a snapshot is taken, keep periodic **named
snapshots** (e.g. hourly, or on explicit "save version" actions) and retain
the operations between them. Reconstructing any historical point in time
becomes "load the nearest earlier snapshot, replay ops forward to the
target time/version." The storage/compute trade-off is explicit: more
retained snapshots and operations = more storage, but finer-grained
history.

## 3) Memory optimization
The Document Service holding every actively-open document's full state (and
recent ops) in memory is a real bottleneck at scale. Angles worth exploring:
- Use a more memory-efficient in-memory representation than a raw string —
  a **rope** or **piece table** data structure supports efficient
  insert/delete without repeated full-string copies.
- Evict idle documents' state from memory (rebuild from snapshot + tail on
  reopen), rather than assuming "opened once" means "resident forever."
- Compress the operations tail kept in memory once it's been durably
  written, since you mostly need it for replay-to-newcomers, not
  per-character random access.

## 4) Offline mode
This is where the OT-vs-CRDT choice matters most. A client that edits while
disconnected accumulates a queue of local operations against a
`baseVersion` that may be very stale by the time it reconnects — the server
now has to transform potentially many missed operations against potentially
many queued local operations, which is a much bigger reconciliation than
OT's "usual" single-op-against-a-few-ops case, and starts to strain OT's
correctness properties (this is closer to the TP2 scenario mentioned in
[03-operational-transformation.md](03-operational-transformation.md)).

CRDTs ([04-crdts.md](04-crdts.md)) are generally considered a better fit for
long offline periods precisely because commutativity doesn't degrade with
however many operations you've missed — merging is merging, regardless of
how stale you are. This is a large part of why offline-first collaborative
tools (Yjs, Automerge-based apps) lean CRDT rather than OT.
