# Operational Transformation (OT)

This is the piece that makes collaborative editing actually work, and the
part worth understanding deeply rather than name-dropping.

## Setting up the problem

Represent every edit as an **operation**, not a document snapshot:
- `Insert(pos, content)` — insert `content` starting at index `pos`
- `Delete(pos, length)` — remove `length` characters starting at index `pos`

The problem: an operation is only meaningful **relative to the document
state it was created against**. If two users edit concurrently from the
same starting state, their operations' positions can conflict the instant
either one is applied — the second operation is now talking about the
*wrong* position.

## The two failed attempts (build the intuition first)

**Sending full snapshots**: whoever's write lands last wins, the other
user's edit is silently discarded. Also wildly wasteful bandwidth-wise.

**Sending raw operations, applied as-is**: solves the bandwidth problem but
not the conflict problem — see the worked example below.

## Worked example

Document: `Hello!`. Indices (0-based): `H`0 `e`1 `l`2 `l`3 `o`4 `!`5 (length 6).

Two users edit concurrently, both starting from this exact state:
- **User A**: insert `", world"` at position 5 → intends `Hello, world!`
- **User B**: delete 1 character at position 5 (the `!`) → intends `Hello`

### Without transformation (broken)
If B's delete is applied *after* A's insert without adjustment, `DELETE(5)`
now deletes the `,` in `Hello, world!` instead of the `!`, producing
`Hello world!` — wrong, and a different result than if the ops had arrived
in the other order. This is the bug: **the meaning of "position 5" changed
once A's insert landed, and B's operation doesn't know that.**

### With transformation (correct)

The fix: before applying an operation that was generated concurrently with
another, **transform its position** to account for what already happened.

**Case 1: server applies A first, then B**
1. Apply `Insert(5, ", world")` to `Hello!` → `Hello, world!` (len 13).
2. B's op was generated against the *old* state (`Delete(5, 1)`). Transform
   it against A's op: A inserted 7 chars at position ≤ 5, so shift B's
   position forward by 7 → `Delete(12, 1)`.
3. Apply `Delete(12, 1)` to `Hello, world!` → removes index 12, which is
   `!` → **`Hello, world`**. Correct.

**Case 2: server applies B first, then A**
1. Apply `Delete(5, 1)` to `Hello!` → `Hello` (len 5).
2. A's op was generated against the old state (`Insert(5, ", world")`).
   Transform it against B's op: B deleted at position 5 (at/before A's
   insert position), so A's insert position shifts back by 1 → effectively
   position 5 in the new 5-character string, i.e. "append at the end."
3. Apply `Insert(5, ", world")` to `Hello` → **`Hello, world`**. Same
   result, regardless of order.

That convergence — same final document no matter which order concurrent
ops are applied in — is the entire point of OT.

## The transform function, generalized

Define `transform(opA, opB) -> opA'`: given that `opB` has already been
applied, produce the version of `opA` that has the same *intent* but a
corrected position. You need rules for every pairing:

| | Insert vs Insert | Insert vs Delete | Delete vs Insert | Delete vs Delete |
|---|---|---|---|---|
| Rule | If `opB`'s insert position ≤ `opA`'s, shift `opA` right by `opB`'s length. Ties broken by a stable order (e.g. user/site ID) so both replicas pick the same winner. | If `opB` deleted before `opA`'s position, shift `opA` left by the deleted length. | If `opB` inserted before `opA`'s delete position, shift `opA` right by the inserted length. | If the ranges overlap, shrink/adjust `opA`'s range to avoid double-deleting characters `opB` already removed. |

This table is the crux of any OT implementation — real implementations
(Google's `Jupiter` protocol from Google Wave, and its descendants) formalize
this with two correctness properties:
- **TP1**: applying `opA` then `transform(opB, opA)` gives the same
  document as applying `opB` then `transform(opA, opB)` — this is the
  convergence property demonstrated above.
- **TP2**: needed only if operations might be transformed in different
  orders across replicas (relevant for fully decentralized/peer-to-peer OT
  without a central server); a centralized server design can often get away
  with just TP1 because the server defines one canonical order.

## The client/server protocol shape

1. Client optimistically applies its own edit locally *immediately* (for
   snappy UX) and sends it to the server tagged with the document version
   it was based on (`baseVersion`).
2. Server holds the canonical, ever-increasing sequence of applied
   operations. When an op arrives, the server transforms it against every
   op that has landed since the client's `baseVersion`, then applies the
   transformed result and appends it to the log.
3. Server broadcasts the *transformed* op to all other connected clients.
4. Every other client (who did **not** originate this op) also runs
   `transform` locally against any of their own pending, unacknowledged
   local edits before applying the incoming op — this is why the article's
   high-level design mentions the client performing OT too, not just the
   server.

## Why Google Docs chose OT over CRDTs
- Already has a natural centralized server (the Document Service) that can
  own the canonical ordering — OT leans into that rather than fighting it.
- Lower memory footprint per character (no need for permanent tombstones
  or globally unique per-character IDs, which CRDTs generally require).
  See [04-crdts.md](04-crdts.md) for the trade-off in the other direction.
