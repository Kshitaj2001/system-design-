# CRDTs — the alternative to OT

CRDT = **Conflict-free Replicated Data Type**: a data structure designed so
that operations on it **commute** — applying them in any order produces the
same final result — without any transform step and without a central
authority arbitrating order.

## The core trick: stable identity instead of position

OT's problem is that "position 5" means different things depending on what
else has already been applied. CRDTs sidestep this entirely by never
identifying a character by its numeric position. Instead, every character
(or block of text) gets a **unique, immutable ID** that never changes, and
the document is really "the sequence of currently-live IDs sorted by their
identity," not "an array indexed by position."

Common approaches:
- **Fractional/ordered identifiers** (e.g. Logoot, Treedoc): each character's
  ID is a value from a densely-ordered space (think: always room to insert a
  new value strictly between any two existing values), tagged with the
  originating site so ties break deterministically. Inserting between two
  characters just means picking a new ID between their two IDs — no
  reindexing of anything else, ever.
- **Sequence CRDTs with causal metadata** (RGA — Replicated Growable Array,
  WOOT, YATA — used by Yjs): each element carries a `(siteId, counter)` pair
  plus a reference to what it was inserted after, so every replica can
  independently reconstruct the same total order once it has seen the same
  set of operations, regardless of delivery order.

## Deletes: tombstones
You generally can't just remove an element on delete, because a concurrent
insert elsewhere in the document might still need to reference its ID as an
anchor point ("insert after character X"). So deleted elements are usually
kept as **tombstones** — marked dead but still present — which is the main
memory cost of CRDTs and requires its own garbage-collection strategy once
all replicas have acknowledged the delete.

## Trade-offs vs. OT

| | OT | CRDT |
|---|---|---|
| Needs central server for correctness | Effectively yes (or a much harder TP2-compliant algorithm) | No — works peer-to-peer |
| Memory overhead | Low (no permanent per-character metadata) | Higher (unique IDs + tombstones per character) |
| Good fit for | Centralized apps like Google Docs | Offline-first / P2P apps (e.g. Yjs, Automerge), or WebRTC-based collaboration |
| Conflict resolution | Requires careful transform functions, proven correctness properties (TP1/TP2) | Convergence is a mathematical guarantee of the data structure itself |
| Maturity for plain text | Very mature, battle-tested (Google Docs, Google Wave lineage) | Mature and increasingly popular (Yjs, Automerge power many modern collab tools) |

## When to reach for CRDTs instead
If the interview constraint changes — e.g. "support many more than 100
concurrent editors," or "the system must work peer-to-peer over WebRTC
without a always-on central server," or "clients must be able to edit fully
offline for long periods and merge later" — CRDTs become the stronger
choice, precisely because commutativity means there's no canonical
server-side order to maintain. Figma's real-time engine is a well-known
industrial example that takes a (customized, not textbook-pure) CRDT-like
approach for this reason.
