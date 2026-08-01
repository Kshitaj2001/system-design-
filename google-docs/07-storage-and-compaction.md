# Storage & Compaction

## Why storage growth is a real problem here
Every keystroke is an operation appended to the Operations DB, forever, by
default. At billions of documents:
- Even a modest 50KB average document size across billions of documents is
  tens of terabytes just for "current state," and the *full operation
  history* (every insert/delete ever made) is much larger than that.
- Any client joining a long-lived, heavily-edited document would need to
  replay potentially millions of tiny operations just to reconstruct
  current state — slow, and needlessly expensive in both CPU and bandwidth.
- The Document Service needs the *live* state of every actively-open
  document in memory to serve edits quickly — if that working set is
  bloated with untrimmed history, you become memory-bound far sooner than
  necessary.

Choosing OT over CRDTs already helps somewhat (no permanent tombstones/IDs
per character), but the operation log itself still needs active
management.

## The fix: periodic snapshotting / compaction
The idea: you rarely need *every* historical operation kept around forever
— you need **current state**, reconstructable quickly. So periodically
collapse a long run of operations into a single materialized snapshot of
the document, and drop (or archive) the operations that produced it.

**Snapshot strategies** (what the compacted representation looks like):
1. **Full-state snapshot** — store the complete current text as a blob
   (e.g. in S3 or a Postgres row), and only keep the ops log tail *since*
   that snapshot. Loading a document becomes "load latest snapshot, replay
   the small tail of ops after it" instead of replaying from the beginning
   of time.
2. **Log compaction** — merge/cancel out redundant adjacent operations
   before they're even snapshotted (e.g. an insert immediately followed by
   a delete of the same range cancels out; a burst of single-character
   inserts by the same user in the same region can often be merged into one
   range-insert). Conceptually similar to LSM-tree compaction collapsing
   redundant writes to the same key.
3. **Cold storage tiering** — documents that haven't been opened in a long
   time get their operations log fully materialized into a snapshot and
   moved out of the hot Cassandra cluster into cheaper archival storage
   (e.g. S3), and only rehydrated back into the Operations DB / memory if
   someone reopens the document for editing.
4. **In-memory eviction** — the Document Service itself should only hold
   actively-open documents' state in memory (LRU-style eviction), rebuilding
   from the latest snapshot + tail on demand rather than assuming every
   document ever opened stays resident.

**When to trigger a snapshot** (the policy question):
1. **Time-based** — e.g. every N minutes of active editing.
2. **Operation-count-based** — e.g. after every 1,000 operations, regardless
   of elapsed time.
3. **On last-editor-disconnect** — when a document goes from "has active
   editors" to "idle," snapshot it and free its Document Service memory,
   since there's no more urgency to keep replaying from a raw tail.

In practice you'd likely combine these: snapshot on whichever of (time
elapsed, op count, or everyone leaving) happens first.

## Trade-off to flag explicitly
If you throw away raw operations after snapshotting, you lose the ability
to do fine-grained undo/redo or version history past that point — which is
exactly why [08-further-deep-dives.md](08-further-deep-dives.md) treats
versioning as its own deep dive: you'd need to *keep* certain snapshots
(named versions) rather than discard them, and reconstruct any point in
time by replaying ops between two retained snapshots.
