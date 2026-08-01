# Requirements & Core Entities

## Functional Requirements (in scope)
1. Users can create new documents.
2. Multiple users can edit the same document concurrently.
3. Users see each other's changes in real-time.
4. Users see the cursor position and presence of other collaborators.

**Explicitly out of scope** (call this out to an interviewer — scoping
matters): rich document structure (assume plain text), permissions/access
control, document history & versioning (touched on as a stretch deep dive).

## Non-Functional Requirements
1. **Eventual consistency** — all users eventually converge on the same
   document state (we are *not* promising strict linearizability on every
   keystroke, just convergence).
2. **Low latency** — edits should propagate in under ~100ms.
3. **Massive scale** — millions of concurrent users, billions of documents.
4. **At most ~100 concurrent editors per document** — this is a real
   constraint Google Docs itself has (beyond a threshold, new joiners
   become read-only viewers). This is a gift: it means we never need to
   worry about thousands of writers contending on one document — only
   about having *millions of documents* active at once, which is a much
   more tractable partitioning problem.
5. **Durability** — documents survive server restarts/crashes.

## Core Entities
Naming these up front gives you and an interviewer shared vocabulary:

| Entity | Meaning |
|---|---|
| **Editor** | A user actively editing a document (implies a live connection). |
| **Document** | The text content, identified by a document ID. |
| **Edit / Operation** | A single change (insert or delete) submitted by an editor. |
| **Cursor** | An editor's current position in the document — ephemeral, tied to their live connection, not persisted. |

## Why the "100 editors per doc" constraint matters
It reframes the hard part of the problem: instead of "how do I make one
document handle unbounded concurrent writers," it becomes "how do I run
millions of independent, small (≤100-writer) collaboration sessions
efficiently." That's exactly the kind of constraint you want to notice out
loud in an interview — it changes where you spend your design effort.
