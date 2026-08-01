# High-Level Design

Walking through each functional requirement and what it demands of the
architecture.

```mermaid
flowchart TB
    Client1[Editor A] <-->|WebSocket| DS[Document Service]
    Client2[Editor B] <-->|WebSocket| DS
    Client3[Editor C] <-->|WebSocket| DS
    DS <--> OpsDB[(Document Operations DB — Cassandra)]
    DS <--> MetaDB[(Document Metadata — Postgres)]
    DS -.->|in-memory only| Presence[Cursor / presence state]
```

## 1) Creating documents
Plain CRUD: `POST /docs` → write a row to a **Postgres** metadata table
(title, owner, docId, timestamps, and later: permissions, tags). This is
deliberately kept separate from the document *content*, which has an
entirely different access pattern (high-frequency small appends vs.
low-frequency metadata reads/writes).

## 2) Concurrent editing — the write path
1. Client sends an `insert`/`delete` operation over its WebSocket,
   tagged with the version it was based on.
2. The **Document Service** node that owns this document's connections
   transforms the incoming operation (see
   [03-operational-transformation.md](03-operational-transformation.md))
   against any operations applied since that version.
3. The transformed operation is appended to the **Document Operations DB**
   — Cassandra is a good fit: partition by `documentId`, cluster/order by a
   server-assigned sequence number or timestamp. It's a write-heavy,
   append-only, no-update workload — exactly Cassandra's sweet spot.
4. Once durably written, the server acknowledges the client and broadcasts
   the transformed op to every other client connected to that document.

Durability requirement is satisfied here: the op isn't acknowledged until
it's recorded, so a server crash after that point doesn't lose data.

## 3) Real-time propagation — the read path
Two distinct moments need handling:

**Initial load** (client just connected, or document hasn't been open in a
while): the Document Service loads the operation history (or a snapshot +
tail of ops — see [07-storage-and-compaction.md](07-storage-and-compaction.md))
from the Operations DB and sends it down the socket so the client can
reconstruct current state. Because every connected client for a document is
routed to the *same* server (see
[06-scaling-websockets.md](06-scaling-websockets.md)), everyone is
guaranteed to be building from the same baseline.

**Live updates**: when the Document Service applies a new op, it simply
forwards the transformed op to every other socket it's holding open for
that document — no cross-server coordination needed, because they're all
on the same node.

**Why the client also runs OT, not just the server**: a client applies its
own edits locally *immediately* (optimistic UI — you don't want to wait on
a round trip to see your own keystroke appear). That means by the time a
remote operation arrives, the client may have local pending edits the
server doesn't know about yet. The client must transform the incoming
remote op against its own not-yet-acknowledged local ops before applying
it — otherwise its local view diverges from the server's canonical state.

## 4) Cursor position & presence
Presence is fundamentally different from document content: it's **ephemeral
and connection-scoped** — nobody cares where your cursor was after you
disconnect, and it doesn't need to be durable. So it's kept **in memory**
on the Document Service node, not persisted to any database:
- On `updateCursor`, the server updates its in-memory map and broadcasts
  the new position to the other connected clients on that document.
- On new connection, the server sends the current in-memory presence list
  for that document to the newly-joined client.
- On disconnect (including ungraceful hangups, detected via heartbeat/ping
  timeout), the server removes that editor from the in-memory map and
  broadcasts the departure.

This keeps presence cheap and fast, at the cost of it being lost if that
Document Service node crashes — which is the correct trade-off, since
presence has no durability requirement in the first place.
